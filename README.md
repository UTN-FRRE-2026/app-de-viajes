# app-viajes — Grupo 7 · Variante G (flotas y zonas)

Plataforma de viajes con microservicios. El pasajero pide un viaje; dispatch se lo ofrece a los choferes cercanos de las flotas que operan en la zona del origen; exactamente uno lo gana, y el viaje se sigue en tiempo real hasta el cobro.

- **Monorepo** con npm workspaces: tres servicios independientes (cada uno con su base, su imagen y su contenedor) que comparten repo, lockfile y CI.
- **Variante G:** flotas con un límite de choferes activos, zonas operativas en PostGIS y un reporte de viajes y facturación por flota.
- Plan completo: [PLAN.md](PLAN.md). Decisiones: [docs/adr](docs/adr). Guion de la demo: [docs/demo.md](docs/demo.md).

> **Para la cátedra, por dónde empezar:**
> 1. **Levantarla en local,** en macOS, Linux o Windows: [Requisitos](#requisitos) y [Levantar el sistema desde un clon limpio](#levantar-el-sistema-desde-un-clon-limpio), con lo propio de una Mac en [En macOS](#en-macos). **O usar el deploy**, sin instalar nada: https://viajes.blackandred.com.ar ([Acceso directo](#acceso-directo-el-deploy)).
> 2. **Probarla:** la [guía de pruebas](docs/guia-pruebas.md) lista [todo lo que hace la aplicación](docs/guia-pruebas.md#qué-hace-la-aplicación), rol por rol, con el caso de prueba de cada función, por pantalla y por API, y la variante G en un bloque propio.
> 3. **Entender el código:** la [guía de código](docs/guia-codigo.md), flujo por flujo, con los archivos, las funciones y los tests.

## Arquitectura en una vista

```mermaid
flowchart LR
  nav["Navegador<br/>React + Vite + Zustand"] -->|"HTTP :8080"| web["web<br/>nginx: frontend + reverse proxy"]
  web -->|"/api/identity/"| identity["identity :3001<br/>cuentas, login, JWT"]
  web -->|"/api/viajes/ (SSE sin buffer)"| dispatch["dispatch :3005<br/>viajes, flotas, tarifas"]
  web -->|"/api/ubicacion/"| location["location :3004<br/>ubicaciones, candidatos"]

  dispatch -->|"GET /interno/candidatos<br/>token de servicio, timeout 1 s"| location
  dispatch -->|"GET /interno/usuarios/:id"| identity
  location -->|"POST /interno/tramos-viaje"| dispatch
  dispatch -.->|"JWKS"| identity
  location -.->|"JWKS"| identity

  subgraph pg["Postgres 16 + PostGIS (un contenedor, una base por servicio)"]
    dbI[("identity")]
    dbD[("dispatch")]
    dbL[("location")]
  end
  identity --> dbI
  dispatch --> dbD
  location --> dbL

  redis[("Redis 7")]
  identity -->|"límite de login, idempotencia"| redis
  dispatch -->|"idempotencia, eventos, caché"| redis
  location -->|"GEO, cola del historial, publica posiciones"| redis
  redis -->|"Pub/Sub: eventos y posiciones"| dispatch
```

| Contenedor | Qué hace |
|---|---|
| `web` (nginx) | Único punto de entrada. Sirve el frontend y reenvía `/api/identity/`, `/api/viajes/` y `/api/ubicacion/`. No publica `/interno/*`, `/metrics` ni `/ready` |
| `identity` | Registro, login, JWT RS256 con JWKS, refresh con rotación, logout, límite de intentos de login |
| `dispatch` | Solicitudes, ofertas, asignación única, estados del viaje, historial, panel del operador, tiempo real (SSE), flotas y zonas, tarifas y cobro simulado |
| `location` | Ubicación de los choferes, búsqueda de candidatos (ingenua en Postgres u optimizada con Redis GEO), historial con retención, posición en vivo por Pub/Sub |
| `postgres` | `postgis/postgis:16-3.4`, con una base y un usuario por servicio: ningún servicio lee las tablas de otro |
| `redis` | Cerrojo de idempotencia, límite de login, Pub/Sub de eventos y posiciones, Redis GEO y caché de tarifas |

Detalle de los límites, la comunicación, el despliegue y la observabilidad: [docs/arquitectura.md](docs/arquitectura.md).

### Dónde está cada problema central

| Problema | Cómo se resuelve | Dónde |
|---|---|---|
| **6.3** Asignación única | `FOR UPDATE` de la solicitud y reserva única del chofer (`driver_active_assignment`). Test de 50 aceptaciones simultáneas: gana 1 | [ADR 0004](docs/adr/0004-asignacion-unica.md), `services/dispatch/tests/concurrencia/` |
| **6.6** Tarea pesada (500 choferes) | location aparte, en dos versiones: ingenua (un `INSERT` por ping) y optimizada (Redis GEO, historial en cola y escritura en lotes). Medidas con k6 | [ADR 0005](docs/adr/0005-tarea-pesada.md), [docs/mediciones.md](docs/mediciones.md) |
| **G** Límite de choferes activos por flota | `UPDATE … WHERE active_count < max_active` más un `CHECK`. Test de 50 activaciones con límite 10: quedan 10 | [docs/flotas.md](docs/flotas.md#la-carrera-g) |
| Reintentos sin doble efecto | `Idempotency-Key` obligatoria: cerrojo en Redis y registro en la misma transacción que el efecto | [ADR 0010](docs/adr/0010-idempotencia.md) |
| Tiempo real | Outbox → relay → Redis Pub/Sub → SSE, con reconexión por `Last-Event-ID` | [ADR 0007](docs/adr/0007-tiempo-real-sse.md), [docs/eventos.md](docs/eventos.md) |

## Tecnologías y para qué se usan

| Tecnología | Versión | Para qué |
|---|---|---|
| **Node.js** | 22 | Runtime de los tres servicios y de los scripts (`engines: >=22`) |
| **TypeScript** | 5.9 | Todo el backend y el frontend, en modo estricto y con módulos ES ([ADR 0001](docs/adr/0001-typescript-esm.md)) |
| **Express** | 5.3 | Servidor HTTP de cada servicio |
| **Zod** | 4.6 | Esquemas de `packages/contracts`: validación de cuerpo, query, parámetros y encabezados (lista blanca con `strictObject`), y de la configuración al arrancar |
| **Prisma** (`@prisma/client` + `@prisma/adapter-pg`) | 7.10 | Acceso a Postgres y migraciones de cada servicio. Los locks (`FOR UPDATE`, `SKIP LOCKED`) y PostGIS van en SQL |
| **PostgreSQL + PostGIS** | 16 + 3.4 | Una base por servicio. PostGIS guarda las zonas operativas (`geometry(Polygon, 4326)`) y resuelve la zona del origen |
| **Redis** (cliente `ioredis`) | 7 (ioredis 6) | Cerrojo de la `Idempotency-Key`, límite de intentos de login, Pub/Sub de eventos y posiciones, Redis GEO y la cola del historial (location optimizada), caché de tarifas |
| **jose** | 6.2 | Emisión (identity) y verificación (dispatch, location) de JWT RS256; las claves públicas por JWKS |
| **argon2** | 0.45 | Hash de contraseñas (argon2id) en identity |
| **helmet** | 8.3 | Encabezados de seguridad de la API, con una CSP `default-src 'none'` |
| **pino** | 10.4 | Logs JSON, con el `requestId` de cada pedido |
| **@prometheus-io/client** | 0.16 | `GET /metrics` en los tres servicios: lag del event loop, memoria, duración por ruta y métricas de negocio |
| **nginx** (`nginx-unprivileged`) | 1.27 | Contenedor `web`: frontend, reverse proxy, CSP de la página, SSE sin buffer |
| **Caddy** | 2.10.2 | Solo en el entorno publicado (`deploy/`): HTTPS con certificado automático de Let's Encrypt y HSTS, delante de nginx ([docs/despliegue.md](docs/despliegue.md)) |
| **React** | 19.3 | Frontend (`apps/web`) |
| **Vite** | 8.3 | Build y servidor de desarrollo del frontend |
| **Zustand** | 5.1 | Estado del frontend: sesión y un store por pantalla |
| **React Router** | 7.18 | Rutas del frontend, protegidas por rol |
| **Leaflet** + OpenStreetMap | 1.9.4 | El mapa del pasajero |
| **Vitest** + **supertest** | 4.1 / 7.3 | Tests de dominio, integración, concurrencia y seguridad, contra Postgres y Redis reales |
| **Playwright** | 1.64 | Siete flujos end to end contra el sistema en Docker Compose (`e2e/`) |
| **k6** (`grafana/k6`) | 1.8.2 | Simulador de 500 choferes, solicitudes bajo carga, estrés y la carrera de 6.3 (`carga/`) |
| **Grafana Alloy** (`grafana/alloy`) | 1.21.3 | Perfil opcional `obs` del Compose: lee `/metrics` y los logs JSON de los tres servicios y los manda a Grafana Cloud, con tres dashboards en `observabilidad/` ([docs/observabilidad.md](docs/observabilidad.md)) |
| **ESLint** + `typescript-eslint` | 10 / 8.72 | Lint, incluida la regla que impide que el dominio importe infraestructura |
| **tsx** | 4.23 | `npm run dev`: los servicios con recarga, sobre el código fuente |
| **Docker** + **Docker Compose** | — | Una imagen por servicio (`Dockerfile` genérico con `SERVICE`) y otra para `web`; el sistema entero con un `docker compose up` |
| **GitHub Actions** | — | CI con tres jobs: `verificar`, `e2e` y `sast` ([docs/ci.md](docs/ci.md)) |
| **Semgrep** | 1.182.1 | SAST en el CI, con reglas de JavaScript, TypeScript, Node, OWASP y secretos |
| `npm audit` | — | Dependencias con vulnerabilidades altas, en el CI |

Las versiones exactas están en los `package.json` y en `package-lock.json`.

## Requisitos

| Qué | En macOS | En Windows | Cómo comprobarlo |
|---|---|---|---|
| **Node.js 22** o superior, con npm (el repo exige `>=22`) | El instalador de [nodejs.org](https://nodejs.org) (la versión 22 LTS), o `nvm install 22` | El instalador de nodejs.org | `node -v` muestra `v22…` o más |
| **Docker con Compose,** abierto antes de empezar | Docker Desktop para Mac, en la variante de la máquina (Apple Silicon o Intel) | Docker Desktop, con WSL 2 | `docker compose version` muestra la versión, y `docker info` no da error |
| **Git** | Viene con las Xcode Command Line Tools: `xcode-select --install` | [git-scm.com](https://git-scm.com) | `git --version` |
| **Puertos libres:** 8080 (la web), 5434 (Postgres), 6379 (Redis), 3001, 3004 y 3005 | `lsof -nP -iTCP:8080 -sTCP:LISTEN` no muestra nada | `netstat -ano \| findstr :8080` no muestra nada | — |

- **Los comandos son los mismos** en macOS (Terminal), en Linux y en Windows (PowerShell): los scripts de `npm run …` son de Node, sin bash ni PowerShell. Las excepciones son los scripts de `carga/` y `npm run local`, que son de PowerShell.
- **Con Homebrew,** `brew install node@22` no deja `node` en el PATH por sí solo: seguí el aviso que imprime al terminar, o usá el instalador o nvm.
- **Lo propio de cada sistema** está en [En macOS](#en-macos) y [En Windows](#en-windows).
- **Para no instalar nada,** el [deploy](#acceso-directo-el-deploy) es el mismo sistema.

## Levantar el sistema desde un clon limpio

La secuencia completa, en la Terminal:

```bash
git clone https://github.com/UTN-FRRE-2026/app-de-viajes.git
cd app-de-viajes
npm ci                                # dependencias, exactamente las del package-lock.json
npm run setup                         # .env, clave RS256, Postgres y Redis, bases, migraciones y usuarios de prueba
docker compose up -d --build --wait   # identity, location, dispatch y web (nginx) en contenedores
npm run demo:flotas                   # zonas Resistencia y Corrientes, las dos flotas y el chofer del seed activo
```

**Qué se ve en cada paso:**

| Paso | Qué hace | Cómo se sabe que terminó bien |
|---|---|---|
| `npm ci` | Instala las dependencias de todo el monorepo | Termina con `added … packages`, sin errores |
| `npm run setup` | Crea el `.env` desde `.env.example`, genera la clave RS256, levanta Postgres y Redis con Docker, crea las seis bases, aplica las migraciones y carga los usuarios de prueba | Imprime los seis pasos, de `[setup 1/6] Archivo .env` a `[setup 6/6] Usuarios de prueba (seed de identity)`, y termina con `Listo. Desde acá:` |
| `docker compose up -d --build --wait` | Construye las cuatro imágenes y levanta los contenedores. Con `--wait` vuelve recién cuando están listos | Cada contenedor termina en `Healthy` |
| `npm run demo:flotas` | Crea por la API las dos zonas y las dos flotas, y deja habilitado y activo al chofer de prueba | Imprime `Demo de flotas y zonas lista:` con las zonas y las dos flotas |

Después, la aplicación está en **http://localhost:8080**: se entra con `pasajero@viajes.test` y la contraseña `solo-desarrollo-viajes-2026` ([Usuarios de prueba](#usuarios-de-prueba)). La colección de pedidos está en [docs/demo.http](docs/demo.http). Para recorrerla, la [guía de pruebas](docs/guia-pruebas.md) lista [todo lo que hace la aplicación](docs/guia-pruebas.md#qué-hace-la-aplicación) y empieza por un [recorrido rápido](docs/guia-pruebas.md#recorrido-rápido-para-el-profesor).

Los tests no son parte del arranque: se corren aparte, con `npm test` ([Tests](#tests)).

**Comprobado el 29/11/2026** en un clon nuevo, en Windows 10 con PowerShell, Node 22.23 y Docker Desktop 29.7, sobre el commit `219df49`:

| Paso | Tiempo |
|---|---|
| `npm ci` | 1 min 7 s |
| `npm run setup` | 1 min 13 s, con las imágenes de Postgres y Redis ya descargadas |
| `docker compose up -d --build` | 1 min 21 s |
| `npm run demo:flotas` | Unos segundos |

**Diferencias con la secuencia del enunciado (2.4):**
- **No hace falta copiar el `.env` a mano:** `npm run setup` lo crea desde `.env.example` si no existe. Funciona sin cambiar ningún valor.
- **`npm run setup` va antes de `docker compose up`.** Genera la clave RS256 que necesita identity y aplica las migraciones, que el Compose local no corre solo. Además, levanta él mismo Postgres y Redis.
- **`npm run demo:flotas` es la preparación de datos de dispatch:** las zonas, las dos flotas y el chofer del seed habilitado y activo. Va contra el sistema en contenedores, por la API, como lo haría un admin. Sin él no hay zonas, y toda solicitud da 422 `ORIGEN_FUERA_DE_ZONA`.
- **Los tests (paso 4 del enunciado)** se corren con `npm test`, cuando el sistema ya está preparado. Están en la sección [Tests](#tests), con lo que tardan y el resultado del CI.

**Comprobar que funciona:**

```bash
docker compose ps                                    # postgres, redis, identity, location, dispatch y web, en running (healthy)
curl -s http://localhost:8080/api/identity/health    # {"estado":"ok"}
curl -s http://localhost:8080/api/viajes/health      # {"estado":"ok"}
curl -s http://localhost:8080/api/ubicacion/health   # {"estado":"ok"}
npm run web:probar                                   # termina sin errores
```

En PowerShell, `curl` se escribe `curl.exe`. Después, en http://localhost:8080, entrar como `pasajero@viajes.test`: lleva a `/pasajero`, con el mapa de Resistencia.

**Si algo no sale:**

| Lo que pasa | Qué hacer |
|---|---|
| `npm run setup` dice «no encuentro Docker Compose», o `docker compose` da «Cannot connect to the Docker daemon» | Abrir Docker Desktop, esperar a que termine de iniciar y repetir el comando |
| `npm run demo:flotas` dice «no pude entrar como …» | Los servicios todavía no terminaron de arrancar: esperar unos segundos y repetirlo. Se puede correr las veces que haga falta |
| Al pedir un viaje, «No hay servicio en ese origen» con un lugar de la lista | Falta `npm run demo:flotas`: sin él no hay zonas |
| El puerto 8080 ocupado | Cambiar `WEB_PUERTO` en el `.env` y repetir `docker compose up -d`. La aplicación queda en ese puerto, y `demo:flotas` y `web:probar` lo leen del `.env` |
| El puerto 5434 ocupado (`npm run setup` falla al levantar Postgres) | En el `.env`, reemplazar `5434` por un puerto libre en **las siete líneas** donde aparece: `POSTGRES_PUERTO_HOST` y las seis URL de las bases (`DATABASE_URL`, `IDENTITY_DATABASE_URL`, `LOCATION_DATABASE_URL` y sus tres `_TEST`). Después, `npm run setup` de nuevo. Cambiar solo `POSTGRES_PUERTO_HOST` no alcanza: las migraciones, el seed y los tests se conectan con esas URL |
| El puerto 6379, 3001, 3004 o 3005 ocupado | Son fijos: hay que liberar el que esté en uso |
| «Pool overlaps with other one on this address space» en `docker compose up` | La red del proxy choca con otra red de Docker. Cambiar `WEB_RED` y `WEB_IP` en el `.env`, por ejemplo a `10.250.78.0/28` y `10.250.78.10` |
| Algo quedó a medias | `npm run setup` y `npm run demo:flotas` se pueden repetir: no borran datos. Para empezar de cero, `docker compose down -v` y la secuencia de nuevo |

### En macOS

- **La secuencia es la de arriba,** tal cual, en la Terminal (zsh), con Docker Desktop abierto.
- **En una Mac con Apple Silicon (M1 o posterior):** la imagen de Postgres con PostGIS se publica solo para amd64, así que Docker Desktop la corre emulada (el Compose ya lo declara con `platform: linux/amd64`). No hay que hacer nada, salvo tener activa la emulación, que viene activa por defecto: Docker Desktop → Settings → General → «Use Rosetta for x86_64/amd64 emulation on Apple Silicon». Las demás imágenes (Node, nginx y Redis) son nativas de arm64. Por la emulación, Postgres va más lento que en una máquina amd64: se nota en `npm run setup` y en `npm test`, no al usar la aplicación.
- **En una Mac con Intel:** `argon2` (el hash de las contraseñas) no trae binario precompilado para esa plataforma, y `npm ci` lo compila. Hacen falta las Xcode Command Line Tools, las mismas que instalan `git`: `xcode-select --install`. En Apple Silicon, Windows y Linux viene precompilado.
- **Para ver qué ocupa un puerto:** `lsof -nP -iTCP:8080 -sTCP:LISTEN`.
- **Los pedidos a mano** de la guía de pruebas van con `curl`, tal como están escritos en los bloques de bash.
- **Los scripts de `carga/`** (k6: los 500 choferes y la carrera de 6.3 contra los contenedores) son de PowerShell y los corrimos solo en Windows. En macOS, las mismas carreras se comprueban con los tests de concurrencia (`npm test`), y las corridas de k6 ya hechas están en [docs/mediciones.md](docs/mediciones.md), con sus datos en [docs/mediciones/](docs/mediciones).
- **Dónde lo comprobamos:** el clon limpio, en Windows (la tabla de arriba); los tests y los flujos end to end corren además en Linux en cada PR, en el CI. Si en la Mac algo no levanta, el [deploy](#acceso-directo-el-deploy) es el mismo sistema y no necesita instalar nada.

### En Windows

- **Los comandos son los mismos** en PowerShell. Para el stream SSE y otros pedidos a mano, usá `curl.exe` (en PowerShell, `curl` es otro comando).
- **Los scripts de `carga/`** se corren con `powershell -NoProfile -ExecutionPolicy Bypass -File …`.

**Para apagarlo:** `docker compose down`. Con `docker compose down -v` se borran también los datos, y la próxima vez hay que volver a correr `npm run setup` y `npm run demo:flotas`.

### Otras formas de correrlo

```bash
npm run dev           # identity (3001), location (3004) y dispatch (3005) en una terminal, con recarga
```

- **`npm run setup`** se puede correr las veces que haga falta: cada paso es idempotente y ninguno borra datos.
  - Si no hay `.env`, lo copia de `.env.example`. Si hay uno viejo, le **agrega** las variables nuevas de `.env.example` y avisa cuáles, sin tocar las que ya tenía.
  - Genera la clave RS256 de identity si falta.
  - Levanta Postgres y Redis con Docker Compose y crea las bases que falten (las de desarrollo y las `*_test`). El script de init de Postgres solo corre con el volumen vacío; un volumen anterior a un servicio queda sin su base. No hace falta `docker compose down -v`, que borra todos los datos.
  - Genera el cliente de Prisma, migra las tres bases de desarrollo y carga los usuarios de prueba (`npm run seed`).
  - Con `npm run setup -- --sin-docker` no toca Docker: Postgres y Redis los provee otro, por ejemplo el CI.
- **`npm run dev`** levanta los tres servicios en una sola terminal, con el `.env` cargado. Cada línea va con el nombre del servicio adelante. Ctrl+C los apaga ordenados. Si uno se cae, los otros siguen y tsx lo reinicia cuando guardás un archivo; el lanzador avisa cuando deja de responder y cuando vuelve. Si un puerto está ocupado, lo dice antes de arrancar.
- **`npm start`** hace lo mismo con el código compilado (`npm run build` antes). Acá, si uno se cae, apaga los otros dos y sale con error.
- **El frontend en desarrollo:** `npm run dev:web` (http://localhost:5173, con el mismo enrutamiento que nginx).
- **En contenedores**, en lugar de `npm run dev` o `npm start`:

  ```bash
  docker compose up -d --build   # postgres, redis, identity, location, dispatch y web
  npm run demo:flotas            # zonas Resistencia y Corrientes, las dos flotas y el chofer del seed activo
  ```

  - El punto de entrada es el contenedor `web` (nginx): http://localhost:8080 (`WEB_PUERTO`), con la API en `/api/identity/`, `/api/viajes/` y `/api/ubicacion/`. Usan las mismas bases ya migradas y la clave del `.env`.
  - **Sin `npm run demo:flotas` no hay zonas:** toda solicitud da 422 `ORIGEN_FUERA_DE_ZONA`. El script es idempotente.
  - `npm run web:probar` revisa la CSP, los encabezados, que lo interno no se publique y que el SSE pase sin buffer ([docs/web.md](docs/web.md#probarlo)).
- **Un solo servicio**, con el `.env` cargado y su puerto fijo: `npm run local -- identity` (o `location`, `dispatch`; solo en PowerShell). Más detalles en [docs/identity.md](docs/identity.md) y [docs/location.md](docs/location.md).

`DISPATCH_LOG_SQL=1` muestra cada query en el log, incluido el `SELECT ... FOR UPDATE`.

`npm run demo:chofer` es un chofer automático: acepta la oferta y maneja por las calles hasta el origen y el destino, informando su posición cada 1 s, mientras vos hacés de pasajero en el navegador ([docs/demo.md](docs/demo.md#con-un-chofer-automático-que-se-mueve-por-las-calles)).

`npm run demo:apagado` muestra el apagado ordenado: SIGTERM a dispatch con un pedido lento en curso; el pedido termina con 200, una conexión nueva se rechaza y el proceso sale con 0 (en macOS, Linux o WSL: en Windows no hay SIGTERM; no necesita nada levantado).

**Entorno publicado:** ver [Acceso directo: el deploy](#acceso-directo-el-deploy) y [docs/despliegue.md](docs/despliegue.md).

**Métricas:** los tres servicios publican `GET /metrics` en formato de Prometheus, con `Authorization: Bearer <METRICAS_TOKEN>` (del `.env`). Incluye el lag del event loop, la memoria y la duración por ruta; dispatch suma solicitudes, asignaciones, ofertas vencidas y el tiempo hasta la asignación. `/metrics` no se publica por nginx: se lee en el puerto de cada servicio.

## Acceso directo: el deploy

**https://viajes.blackandred.com.ar**: el mismo sistema, desplegado con Coolify en un VPS, con HTTPS ([docs/despliegue.md](docs/despliegue.md#coolify)). Sirve para recorrer la [guía de pruebas](docs/guia-pruebas.md) sin instalar nada.

- **Las cuentas:** las seis del seed (abajo) y dos choferes extra para la variante G. **Las contraseñas del deploy se entregan por privado:** no son las de `.env.example`.
- **La API** está en la misma dirección, con el prefijo `/api/`. Para la colección [docs/demo.http](docs/demo.http), cambiá `@base` a `https://viajes.blackandred.com.ar/api` y `@contrasena` por la del deploy.
- **Las diferencias con el local:**
  - la ruta va por las calles con OSRM (en local, por defecto, es una recta);
  - location corre en la versión optimizada;
  - `/metrics`, los puertos de los servicios y la base no se publican;
  - los tests, la carga y apagar un servicio solo se pueden hacer en local.
- **Es compartido:** si una prueba cambia la configuración (la tarifa, el límite de una flota, las zonas), la guía de pruebas dice cómo dejarla como estaba.

## Usuarios de prueba

Los carga `npm run seed` (lo corre `npm run setup`), desde `services/identity/src/infra/db/semilla.ts`. En local, todos tienen la misma contraseña: **`IDENTITY_SEED_CONTRASENA` del `.env`**, que en `.env.example` es `solo-desarrollo-viajes-2026`. En el deploy los crea el contenedor `semilla`, con otra contraseña, que se entrega por privado.

| Email | Rol | Id | Flota |
|---|---|---|---|
| `pasajero@viajes.test` | `pasajero` | `00000000-0000-4000-8000-000000000001` | — |
| `chofer@viajes.test` | `chofer` | `00000000-0000-4000-8000-000000000002` | Flota Demo, habilitado y activo (lo deja así `npm run demo:flotas`) |
| `operador@viajes.test` | `operador` | `00000000-0000-4000-8000-000000000003` | — |
| `admin@viajes.test` | `admin` | `00000000-0000-4000-8000-000000000004` | — |
| `admin.flota@viajes.test` | `admin_flota` | `00000000-0000-4000-8000-000000000005` | Flota Demo (`…0000000000f1`), opera en la zona Resistencia (Gran Resistencia) |
| `admin.flota2@viajes.test` | `admin_flota` | `00000000-0000-4000-8000-000000000006` | Flota Corrientes (`…0000000000f2`), opera en la zona Corrientes. Sirve para probar el aislamiento entre flotas |

**Solo en el deploy**, dos choferes extra para mostrar la variante G sin comandos:

| Email | Rol | Estado |
|---|---|---|
| `chofer2.demo@viajes.test` | `chofer` | En la Flota Demo, habilitado |
| `chofer3.demo@viajes.test` | `chofer` | En la Flota Demo, habilitado |

- **La pantalla `/operador/choferes`** está desplegada, y los tres choferes de demo ya fueron habilitados desde ahí.
- **El cupo de la Flota Demo y qué choferes están activos** pueden cambiar entre una prueba y otra: se consultan en `/flota`.
- **Para repetir el alta y la habilitación desde cero,** usá un chofer nuevo en local, registrado por la API (`POST /api/identity/registro` con `"rol": "chofer"`), como en la [guía de pruebas](docs/guia-pruebas.md#g2-alta-de-un-chofer). En local, chofer2 y chofer3 no existen.

- **Las flotas y las zonas** no las crea el seed (viven en dispatch): las crea `npm run demo:flotas` por la API. Si una flota no existe, la crea con límite 5; si existe, no toca su nombre ni su límite.
- **Por el registro público** (`POST /api/identity/registro`) solo se crean pasajeros y choferes. `operador`, `admin` y `admin_flota` salen solo del seed.
- **Los flujos de Playwright** registran choferes de un solo uso (`e2e-chofer-<sufijo>@viajes.test`) con la misma contraseña.

## Roles y permisos

Hay cinco roles (`Rol` en `packages/contracts/src/identity.ts`). El rol va en el JWT, que firma identity. Las rutas, con el prefijo de nginx:

| Ruta | `pasajero` | `chofer` | `operador` | `admin` | `admin_flota` |
|---|---|---|---|---|---|
| **identity** (`/api/identity`): `POST /registro`, `/login`, `/refresh`, `/logout`, `GET /.well-known/jwks.json` | públicas | públicas | públicas | públicas | públicas |
| `GET /api/viajes/tarifas/estimacion` | sí | — | sí | sí | — |
| `GET /api/viajes/rutas` (la ruta que dibuja el mapa) | sí | sí | sí | sí | — |
| `POST /api/viajes/solicitudes` (pedir un viaje) | sí | — | — | — | — |
| `GET /api/viajes/solicitudes/:id` | las propias | las asignadas a él | todas | todas | 404 |
| `POST /api/viajes/solicitudes/:id/cancelar` | la propia, hasta `EN_CAMINO` | la asignada, en `ASIGNADO` o `EN_CAMINO` | cualquier activa, con motivo | cualquier activa, con motivo | — |
| `POST /api/viajes/ofertas/:id/aceptar` | — | sus ofertas | — | — | — |
| `POST /api/viajes/solicitudes/:id/en-camino`, `/iniciar`, `/finalizar` | — | el chofer asignado | — | — | — |
| `POST /api/viajes/solicitudes/:id/cobrar` | el propio | — | todos | todos | — |
| `GET /api/viajes/historial` | el propio | el propio | — | — | — |
| `GET /api/viajes/eventos` (SSE) | los propios | los propios | — | — | — |
| `GET /api/viajes/chofer/estado`, `PUT /api/viajes/chofer/disponibilidad` | — | el propio | — | — | — |
| `GET /api/viajes/panel/viajes` (búsqueda con `q`) | — | — | sí | sí | — |
| `GET` y `PUT /api/viajes/admin/tarifas` | — | — | — | sí | — |
| `PUT /api/viajes/admin/flotas/:id`, `PUT /admin/flotas/:id/zonas`, `PUT /admin/zonas/:id`, `GET /admin/zonas` | — | — | — | sí | — |
| `POST /api/viajes/admin/choferes/:id/habilitar`, `/deshabilitar` | — | — | — | sí | — |
| `GET /api/viajes/flota`, `/flota/reporte`, `/flota/choferes`, `/flota/choferes/:id` | — | — | — | — | su flota |
| `POST /api/viajes/flota/choferes`, `/flota/choferes/:id/activar`, `/desactivar` | — | — | — | — | su flota |
| `POST /api/ubicacion/ubicaciones` | — | la propia | — | — | — |
| `POST /api/ubicacion/ubicaciones/pasajero` | la propia | — | — | — | — |
| **Pantalla** | `/pasajero`, `/pasajero/historial` | `/chofer` | `/operador` | `/operador` (lo demás, por la API) | `/flota` |

«—» es **403 `ROL_NO_PERMITIDO`**. Sin token o con uno vencido, **401 `NO_AUTENTICADO`**. Las rutas `/interno/*` no aceptan el JWT de ningún rol: solo el token de servicio, y nginx no las publica.

**Cómo se aplica.** Dos capas:
1. **El rol, en la ruta:** `requerirRol(...)` de `packages/platform` (`services/*/src/infra/http/*.ts`). El frontend también separa las pantallas por rol, pero la autorización de verdad es la de la API.
2. **El recurso, en el caso de uso:** lo ajeno responde **404**, el mismo error que lo inexistente, así no se revela que existe.

| Recurso | Regla | Lo ajeno |
|---|---|---|
| Quién hace el pedido | Sale siempre del `sub` del token, nunca del cuerpo. Los esquemas son `strictObject`: un `choferId`, `pasajeroId` o `fleetId` en el cuerpo da 400 `VALIDACION` | — |
| Viajes del pasajero | Ve, cancela y cobra solo sus solicitudes (`obtener-solicitud.ts`, `cancelar-solicitud.ts`, `cobrar.ts`). El historial sale del token | 404 `SOLICITUD_NO_ENCONTRADA` / `COBRO_NO_ENCONTRADO` |
| Viajes del chofer | Acepta solo sus ofertas; avanza y cancela solo el viaje que tiene asignado (`aceptar-oferta.ts`, `avanzar-viaje.ts`) | 404 `OFERTA_NO_ENCONTRADA` / `SOLICITUD_NO_ENCONTRADA` |
| Operador y admin | Ven todas las solicitudes y cancelan cualquier activa, siempre con motivo (sin motivo, 422 `MOTIVO_REQUERIDO`). El admin cancela como operador: queda `CANCELADO_OPERADOR` | — |
| Flota del `admin_flota` | La flota sale del `fleetId` del token. Cada operación sobre un chofer exige que sea de esa flota (`dominio/casos-uso/flotas.ts`) | 404 `CHOFER_NO_ENCONTRADO`. Sin `fleetId`: 403 `FLOTA_NO_ASIGNADA` |
| Eventos del viaje (SSE) | Cada evento se publica solo en el canal de su pasajero y de su chofer; la reposición filtra igual | No llegan |
| Posición en vivo | La del chofer la ve solo el pasajero de su viaje activo, y la del pasajero solo su chofer, mientras el viaje está `ASIGNADO`, `EN_CAMINO` o `EN_CURSO` (`infra/tiempo-real/seguimiento.ts`). location toma el id del token: nadie informa la posición de otro | No llega; un `choferId` en el cuerpo da 400 |

**Límites de tasa** (429, con encabezados `RateLimit-*` y `Retry-After`): el login, por email y por IP (`IDENTITY_LOGIN_MAX_POR_EMAIL`, `IDENTITY_LOGIN_MAX_POR_IP`); `POST /solicitudes`, por pasajero (`LIMITE_SOLICITUDES_POR_MINUTO`, 10 por minuto); los pings de `/ubicaciones`, por usuario (`LIMITE_UBICACIONES_POR_MINUTO`, 120 por minuto); y como mucho 3 streams SSE abiertos por usuario.

Detalle de las reglas de cada recurso: [docs/flotas.md](docs/flotas.md#alcance-por-flota), [docs/eventos.md](docs/eventos.md#posición-en-vivo), [docs/location.md](docs/location.md).

## Tests

```bash
npm run lint
npm run typecheck
npm test          # dominio en memoria + integración, concurrencia y seguridad contra Postgres y Redis
```

- `npm test` usa las bases `*_test` que crea `npm run setup`.
- Solo los tests de dominio, sin Docker: `npm run test:dominio -w @viajes/dispatch` (o `-w @viajes/identity`, `-w @viajes/location`).
- Un archivo: `npm test -w @viajes/dispatch -- tests/concurrencia/asignacion-unica.test.ts`.
- Cada test de concurrencia está comprobado: falla si se saca la protección que prueba (ver los ADR y [docs/flotas.md](docs/flotas.md#cómo-se-sabe-que-el-test-detecta-la-falta-de-la-protección)).

**El CI** corre `npm test` en cada PR, en el job `verificar`, junto con el typecheck, el lint y `npm audit` ([docs/ci.md](docs/ci.md)). El del PR #55 ([job `verificar`](https://github.com/UTN-FRRE-2026/app-de-viajes/actions/runs/45935634621/job/140298083247?pr=55)) pasó los 1.167 tests en 3 min 45 s.

**Cuánto tarda en local.** En el clon del 29/11/2026, con el disco de Docker mecánico, `npm test` tardó 41 min 47 s:

| Servicio | Tiempo |
|---|---|
| dispatch | 37 min |
| identity | 2 min 32 s |
| location | 1 min 48 s |
| web | 2 s |

**Nota del equipo:** en esa corrida local, la suite completa tuvo 12 timeouts en `zonas.test.ts`. Al ejecutar ese archivo por separado, pasaron los 16 tests.

**End to end** (Playwright, siete flujos: los cinco de PLAN 5.3, la conducción simulada y la habilitación de choferes, contra el sistema en Docker Compose):

```bash
npx -w @viajes/e2e playwright install chromium   # la primera vez (en Linux, con --with-deps)
npm run e2e:levantar   # Compose con la configuración del e2e y la demo de flotas
npm run e2e            # el reporte: npm run reporte -w @viajes/e2e
```

**SAST** (Semgrep) y los jobs del CI: [docs/ci.md](docs/ci.md).

**Carga con k6** (PowerShell, en Windows, en un entorno de Compose aislado, `viajes-carga`):

```powershell
node carga/preparar.mjs                                                                                   # secretos y 500 tokens de chofer
powershell -NoProfile -ExecutionPolicy Bypass -File carga/medir.ps1 -Estrategia optimizada -Corrida 1     # 500 choferes, 250 pings/s
powershell -NoProfile -ExecutionPolicy Bypass -File carga/medir.ps1 -Estrategia optimizada -Corrida 1 -Solicitudes   # más viajes en paralelo
powershell -NoProfile -ExecutionPolicy Bypass -File carga/estres.ps1 -Corrida 1                           # rampa de estrés
powershell -NoProfile -ExecutionPolicy Bypass -File carga/carrera.ps1 -Corrida 1                          # 50 aceptaciones a la vez (6.3)
node carga/resumir.mjs docs/mediciones/<fecha>                                                            # tablas del informe
```

Prueba corta de `medir.ps1`: `-Medicion 30 -Calentamiento 5`. Detalle: [carga/README.md](carga/README.md). Resultados e hipótesis: [docs/mediciones.md](docs/mediciones.md).

## Estructura

```
packages/kernel      lo único que el dominio puede importar (ErrorDeDominio, Reloj, GeneradorId)
packages/contracts   esquemas Zod de requests, respuestas y eventos (lista blanca con strictObject)
packages/platform    infraestructura HTTP compartida: app, logs, errores, JWT, idempotencia, métricas, cliente interno
services/<servicio>
  src/dominio/       entidades, casos de uso, puertos, errores — sin Express, Prisma ni Redis
  src/infra/         http, db (Prisma + SQL de locks), memoria, externos, tiempo real
  src/composicion.ts único lugar que elige adaptadores
  prisma/            schema y migraciones (una base por servicio)
  tests/             dominio, integracion, concurrencia, seguridad
apps/web             frontend React (lo compila y lo sirve el contenedor web)
infra/web            nginx: configuración y Dockerfile del contenedor web
infra/postgres/init  crea una base y un usuario por servicio
e2e/                 Playwright
carga/               k6 y el entorno de carga aislado
scripts/             setup, dev/start, seed de la demo de flotas, prueba de nginx
ataque/              scripts de carreras e idempotencia para el ataque cruzado
docs/                documentación, ADR y mediciones
```

## Documentación

**Para empezar**
- [docs/guia-pruebas.md](docs/guia-pruebas.md): todo lo que hace la aplicación, rol por rol, y cómo probar cada función, por pantalla y por API, en local o en el deploy, con la variante G en un bloque propio.
- [docs/guia-codigo.md](docs/guia-codigo.md): los flujos importantes en lenguaje sencillo, con la pantalla o el endpoint, el archivo, la función que aplica la regla y el test que la comprueba.
- [docs/arquitectura.md](docs/arquitectura.md): servicios y sus límites, comunicación entre servicios, nginx, despliegue con Compose, observabilidad, y por qué es un monorepo de microservicios y no un monolito.
- [docs/modelo.md](docs/modelo.md): el modelo de datos y la máquina de estados del viaje.
- [docs/api.md](docs/api.md): la API completa, con los errores de cada ruta.
- [docs/demo.md](docs/demo.md): el guion de la demo, paso a paso. La colección de pedidos: [docs/demo.http](docs/demo.http).
- [docs/despliegue.md](docs/despliegue.md): el entorno publicado para el ataque cruzado (Caddy con HTTPS, secretos, `deploy/desplegar.mjs`) y cómo congelarlo.

**Por servicio y módulo**
- [docs/identity.md](docs/identity.md): contrato de identity, token, contraseñas, límite de login, usuarios de prueba y prueba manual.
- [docs/location.md](docs/location.md): contrato de location, versiones ingenua y optimizada, retención del historial, posición en vivo y contrato con dispatch.
- [docs/flotas.md](docs/flotas.md): flotas, la carrera G, zonas en PostGIS, filtro de candidatos, revalidación al aceptar y reporte.
- [docs/tarifas.md](docs/tarifas.md): tarifa en centavos enteros, estimación, configuración por el admin, tarifa final y cobro.
- [docs/eventos.md](docs/eventos.md): outbox, relay, SSE, reconexión con `Last-Event-ID`, posición en vivo y catálogo de eventos.
- [docs/web.md](docs/web.md): el contenedor nginx, la CSP y las pantallas de cada rol.
- [docs/seguridad.md](docs/seguridad.md): la seguridad transversal de `packages/platform`, común a los tres servicios.

**Calidad y mediciones**
- [docs/ci.md](docs/ci.md): los jobs del CI, Playwright y Semgrep.
- [docs/observabilidad.md](docs/observabilidad.md): qué miden las métricas y los logs, Grafana Alloy (perfil `obs`), las credenciales de Grafana Cloud, los tres dashboards y qué mirar durante k6.
- [docs/mediciones.md](docs/mediciones.md): informe de mediciones (6.6, 6.3 y solicitudes bajo carga y estrés), con las corridas en [docs/mediciones/](docs/mediciones). Cómo reproducirlas: [carga/README.md](carga/README.md).
- [docs/ataque.md](docs/ataque.md): guía y bitácora del ataque cruzado. Los scripts de carreras e idempotencia, en [ataque/](ataque/README.md).

**Decisiones de arquitectura** ([docs/adr](docs/adr))
- [0001](docs/adr/0001-typescript-esm.md): TypeScript estricto con módulos ES.
- [0002](docs/adr/0002-postgres-prisma.md): PostgreSQL con PostGIS, una base por servicio, y Prisma con SQL a mano donde no llega.
- [0003](docs/adr/0003-jwt-autorizacion-recurso.md): JWT RS256 verificado por JWKS, y la autorización por recurso en el caso de uso.
- [0004](docs/adr/0004-asignacion-unica.md): asignación única con `FOR UPDATE` y restricción única del chofer.
- [0005](docs/adr/0005-tarea-pesada.md): la tarea pesada, con Redis GEO e historial en cola.
- [0006](docs/adr/0006-tres-microservicios.md): tres microservicios.
- [0007](docs/adr/0007-tiempo-real-sse.md): tiempo real con SSE, outbox y Redis Pub/Sub.
- [0008](docs/adr/0008-busqueda-geografica.md): búsqueda de candidatos con Redis GEO y el filtro por flota y zona en dispatch.
- [0009](docs/adr/0009-limite-flota.md): límite de choferes activos por flota con `UPDATE` condicional y `CHECK`.
- [0010](docs/adr/0010-idempotencia.md): `Idempotency-Key` obligatoria.
- [0011](docs/adr/0011-vencimiento-ofertas.md): vencimiento de ofertas con el reloj del servidor y barrido periódico.
- [0012](docs/adr/0012-inventario-carreras.md): inventario de carreras y qué garantiza cada invariante.

**Del equipo**
- [PLAN.md](PLAN.md): plan del proyecto, estado de cada requisito y de la rúbrica.
- [docs/reparto.md](docs/reparto.md): quién hace qué (Ivan, Agos, Maxi), dependencias y reglas de colaboración.
- [docs/consultas-catedra.md](docs/consultas-catedra.md): consultas a la cátedra y respuestas.
- [docs/repaso-problemas-centrales.html](docs/repaso-problemas-centrales.html): repaso de 6.3, 6.6 y la variante G con diagramas de tiempos (abrir en el navegador).
