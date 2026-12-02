# Guía de pruebas

Una lista de pruebas para recorrer toda la aplicación sin ayuda del equipo. Cada caso dice qué verifica, dónde hacerlo, con qué rol y datos, los pasos y qué se debería ver.

Para levantar el sistema en local, seguí el [README](../README.md#levantar-el-sistema-desde-un-clon-limpio). Para entender por qué funciona cada cosa, está la [guía de código](guia-codigo.md).

**El ataque cruzado** queda fuera de esta entrega.

## Qué hace la aplicación

Todo lo que hace la aplicación, por rol, con el caso donde se prueba. Si una función no tiene pantalla, se prueba por la API, y la tabla lo dice.

**Cualquier usuario**

| Qué hace | Dónde | Caso |
|---|---|---|
| Entrar con email y contraseña; cada rol va a su pantalla | `/login` | [S.1](#s1-entrar-con-cada-rol) |
| Rechazar credenciales incorrectas y frenar los intentos repetidos | `/login` | [S.2](#s2-credenciales-incorrectas-y-límite-de-intentos) |
| Mantener la sesión al recargar, y cerrarla | Todas las pantallas | [S.3](#s3-la-sesión-recargar-y-cerrar-sesión) |
| Registrar una cuenta de pasajero o de chofer | Solo API | [S.4](#s4-registro-de-una-cuenta) |
| Renovar la sesión (refresh con rotación) y cerrarla en el servidor | Solo API | [S.5](#s5-renovar-y-cerrar-la-sesión-por-la-api) |
| Usarla en el celular, o instalada como aplicación | Todas las pantallas | [11](#11-en-el-celular-y-como-aplicación-instalada) |

**Pasajero** (`/pasajero`)

| Qué hace | Dónde | Caso |
|---|---|---|
| Elegir origen y destino: de la lista, tocando el mapa o con su ubicación | `/pasajero` | [2.5](#25-elegir-el-origen-y-el-destino) |
| Ver la tarifa estimada antes de pedir | `/pasajero` | [2.1](#21-la-estimación-antes-de-confirmar-y-los-bordes-de-la-tarifa) |
| Pedir un viaje | `/pasajero` | [1.1](#11-en-pantalla) |
| Seguir el viaje en vivo: los pasos, el auto en el mapa, la distancia y los minutos | `/pasajero` | [1.1](#11-en-pantalla), [1.3](#13-el-tiempo-real-a-la-vista) |
| Compartir su ubicación con el chofer que lo viene a buscar | `/pasajero` | [2.6](#26-la-ubicación-del-pasajero-para-el-chofer) |
| Cancelar el viaje, hasta que empieza | `/pasajero` | [2.2](#22-cancelar-un-viaje) |
| Ver la tarifa final y el cobro | `/pasajero` | [2.7](#27-el-cobro) |
| Retomar el viaje al recargar la página | `/pasajero` | [2.8](#28-recargar-la-página-a-mitad-de-un-viaje) |
| Ver el historial de sus viajes | `/pasajero/historial` | [2.3](#23-el-historial) |

**Chofer** (`/chofer`)

| Qué hace | Dónde | Caso |
|---|---|---|
| Ver su código para que una flota lo dé de alta, y por qué todavía no puede trabajar | `/chofer` | [G2](#g2-alta-de-un-chofer), [G3](#g3-habilitación-por-el-admin-de-la-plataforma), [G4](#g4-activación-y-el-límite) |
| Ponerse disponible y enviar su ubicación (simulada, manual o GPS) | `/chofer` | [3.1](#31-disponibilidad-y-los-tres-modos-de-ubicación) |
| Recibir una oferta con cuenta regresiva y aceptarla | `/chofer` | [1.1](#11-en-pantalla), [3.2](#32-la-oferta-vence-con-la-aplicación-del-chofer-cerrada) |
| Avanzar el viaje: «Voy en camino», «Inició el viaje» y «Finalizar» | `/chofer` | [1.1](#11-en-pantalla), [3.5](#35-los-pasos-del-viaje-solo-en-orden) |
| Ver dónde está el pasajero mientras lo va a buscar | `/chofer` | [2.6](#26-la-ubicación-del-pasajero-para-el-chofer) |
| Cancelar el viaje que tiene asignado | Solo API | [3.4](#34-el-chofer-cancela-el-viaje) |
| Ver el historial de sus viajes | Solo API | [2.3](#23-el-historial) |

**Operador** (`/operador`)

| Qué hace | Dónde | Caso |
|---|---|---|
| Ver los viajes activos, filtrar por estado y buscar | `/operador` | [4.1](#41-panel-del-operador) |
| Cancelar cualquier viaje activo, con motivo | `/operador` | [4.2](#42-cancelar-con-motivo) |

**Administrador de la plataforma** (`/operador` y `/operador/choferes`)

| Qué hace | Dónde | Caso |
|---|---|---|
| Todo lo del operador | `/operador` | [4.1](#41-panel-del-operador), [4.2](#42-cancelar-con-motivo) |
| Habilitar y deshabilitar choferes | `/operador/choferes` | [G3](#g3-habilitación-por-el-admin-de-la-plataforma) |
| Configurar la tarifa | Solo API | [4.3](#43-tarifas-configurables) |
| Crear flotas y fijar su límite de choferes activos | Solo API | [G4](#g4-activación-y-el-límite) |
| Definir las zonas operativas y asignarlas a las flotas | Solo API | [G6](#g6-zonas-operativas) |

**Administrador de flota** (`/flota`)

| Qué hace | Dónde | Caso |
|---|---|---|
| Ver el cupo de su flota y sus choferes | `/flota` | [G1](#g1-el-cupo-de-la-flota) |
| Dar de alta un chofer con su vehículo | `/flota` | [G2](#g2-alta-de-un-chofer) |
| Activar y desactivar choferes, hasta el límite | `/flota` | [G4](#g4-activación-y-el-límite) |
| Ver el reporte de viajes y facturación | `/flota` | [G8](#g8-reporte-de-viajes-y-facturación) |
| No ver nada de otra flota | `/flota` | [G7](#g7-aislamiento-entre-flotas) |

**Lo que hace el sistema sin que nadie lo pida**

| Qué hace | Caso |
|---|---|
| Ofrecer el viaje a los choferes cercanos, solo de las flotas que operan en la zona del origen | [G6.c](#g6c-la-oferta-va-solo-a-flotas-con-esa-zona) |
| Asignar el viaje a un solo chofer, aunque acepten varios a la vez | [7](#7-concurrencia-y-carga) |
| Vencer la oferta a los 15 s y pasar al siguiente chofer, aunque el chofer haya cerrado la aplicación | [3.2](#32-la-oferta-vence-con-la-aplicación-del-chofer-cerrada) |
| Avisar cada cambio en vivo y reponer lo perdido al reconectar | [1.3](#13-el-tiempo-real-a-la-vista) |
| Calcular la tarifa final y cobrar al terminar el viaje | [1.1](#11-en-pantalla), [2.7](#27-el-cobro) |
| No repetir un efecto si el mismo pedido llega dos veces | [2.4](#24-idempotencia-pedir-dos-veces-no-crea-dos-viajes) |
| Rechazar lo que no corresponde al rol o no es del usuario, y limitar la cantidad de pedidos | [5](#5-seguridad-y-errores) |
| Rechazar el pedido con un error claro si el servicio de ubicación no responde | [6](#6-fallar-cerrado-location-detenido) |
| Soportar 500 choferes informando su posición | [7](#7-concurrencia-y-carga) |
| Publicar métricas y un log por pedido | [9](#9-métricas-y-logs) |
| Validar la configuración al arrancar, informar su estado y apagarse en orden | [10](#10-requisitos-comunes-del-enunciado) |

## Recorrido rápido para el profesor

Diez pasos que cubren la aplicación de punta a punta. Cada paso se puede hacer **por pantalla** o, si preferís revisar el backend, **por API**, con la colección [`docs/demo.http`](demo.http) o el pedido que se indica. La última columna lleva al caso completo, con los detalles y cómo dejar el entorno listo.

> **El recorrido principal son los pasos 1, 2, 7, 8 y 9:** el sistema arriba, el viaje completo y la variante G. Los pasos 3, 4, 5, 6 y 10 son **casos para ampliar**, si queda tiempo o interés.

**Antes:**
- **El entorno:** el local levantado según el [README](../README.md#levantar-el-sistema-desde-un-clon-limpio), o el deploy (https://viajes.blackandred.com.ar).
- **Las cuentas:** las de [Las cuentas](#las-cuentas).
- **Las pantallas:** una pestaña por rol.
- **La colección:** con `@base` y `@contrasena` del entorno ([Herramientas](#herramientas)).

### Recorrido principal

| # | Qué se prueba | Por pantalla | Por API | Resultado esperado | Caso |
|---|---|---|---|---|---|
| 1 | El sistema responde | Abrir la web y entrar como `pasajero@viajes.test` | `GET /api/identity/health`, `/api/viajes/health` y `/api/ubicacion/health` | 200 en los tres; el login lleva a `/pasajero` | [0](#0-el-sistema-responde) |
| 2 | **El viaje completo**, con estimación, oferta, aceptación, seguimiento y cobro | Chofer: «Ponerme disponible». Pasajero: Plaza 25 de Mayo → Terminal de Ómnibus y «Pedir viaje». Chofer: «Aceptar», y al llegar al origen, «Inició el viaje» | Colección, secciones 1 a 6, en orden | En pantalla, la estimación antes de pedir, la oferta con su cuenta regresiva, el auto moviéndose en las dos pantallas, «Terminado» con la tarifa final y «Cobrado». Por API, `COMPLETADA` con `tarifa.finalCentavos` y el cobro `APROBADO` | [1.1](#11-en-pantalla), [1.2](#12-por-la-api) |
| 7 | **Variante G:** alta, habilitación, activación y cupo | **En local,** con un chofer nuevo: alta en `/flota` con su código, «Habilitar» en `/operador/choferes` y «Activar» en `/flota`. **En el deploy,** «Activar» y «Desactivar» a un chofer que `/flota` muestre habilitado e inactivo | Colección, sección 8, con el límite de la flota en los activos que tiene | Alta: «Pendiente de habilitación». Habilitado: «Activar» disponible. Con la flota llena: 409 `LIMITE_FLOTA_ALCANZADO`, y el chofer queda inactivo | [G2](#g2-alta-de-un-chofer), [G3](#g3-habilitación-por-el-admin-de-la-plataforma), [G4](#g4-activación-y-el-límite) |
| 8 | **Variante G:** zonas y aislamiento entre flotas | El pasajero marca en el mapa un origen fuera de Gran Resistencia y pide. El chofer de la Flota Demo, puesto cerca de un origen en Corrientes, no recibe la oferta. `admin.flota2` en `/flota` no ve los choferes de la Flota Demo | `POST /api/viajes/solicitudes` con origen en Buenos Aires; con origen en Corrientes y el chofer de la Flota Demo al lado; `admin.flota2`: `GET /api/viajes/flota/choferes/00000000-0000-4000-8000-000000000002` | Fuera de zona: 422 `ORIGEN_FUERA_DE_ZONA`, sin crear el viaje. En Corrientes, el chofer de la Flota Demo **queda fuera aunque esté cerca**, porque su flota no opera en esa zona. Si no hay otro chofer apto y disponible en Corrientes, la solicitud queda `SIN_CHOFERES`. Aislamiento: 404 `CHOFER_NO_ENCONTRADO`, igual que uno inexistente | [G6](#g6-zonas-operativas), [G6.c](#g6c-la-oferta-va-solo-a-flotas-con-esa-zona), [G7](#g7-aislamiento-entre-flotas) |
| 9 | **Variante G:** reporte de la flota | `admin.flota` en `/flota`, «Viajes y facturación», con el día del viaje del paso 2 | `GET /api/viajes/flota/reporte?inicio=…&fin=…` con ese día | El viaje cuenta en los completados, y «Facturado» suma su tarifa final: solo los cobros `APROBADO` | [G8](#g8-reporte-de-viajes-y-facturación) |

### Casos para ampliar

| # | Qué se prueba | Por pantalla | Por API | Resultado esperado | Caso |
|---|---|---|---|---|---|
| 3 | El tiempo real y la reconexión | Durante el paso 2, cada cambio se prende solo en la línea de tiempo del pasajero | Stream SSE con `curl -N` (`curl.exe` en PowerShell); cortarlo, provocar «Inició el viaje» y reconectar con `Last-Event-ID` | Llega el `TripStarted` perdido, sin repetidos. Las posiciones van sin `id` y siguen con el próximo ping | [1.3](#13-el-tiempo-real-a-la-vista) |
| 4 | Idempotencia | — | Colección, sección 4: la misma solicitud con la misma `Idempotency-Key` | El mismo 201 con `Idempotent-Replayed: true`. La misma clave con otro cuerpo da 422, y sin clave, 400 | [2.4](#24-idempotencia-pedir-dos-veces-no-crea-dos-viajes) |
| 5 | La oferta vence con la aplicación del chofer cerrada | Chofer disponible; cerrar su pestaña; el pasajero pide antes de 30 s y espera unos 17 s | `GET /api/viajes/solicitudes/:id` del pedido, pasados unos 17 s | El pasajero ve «Anulado» con «No hubo choferes disponibles»; la solicitud queda `SIN_CHOFERES` | [3.2](#32-la-oferta-vence-con-la-aplicación-del-chofer-cerrada) |
| 6 | El operador cancela con motivo | `operador@viajes.test` en `/operador`: «Cancelar» en un viaje activo, con motivo | Colección, sección 7 | Sin motivo, 422 `MOTIVO_REQUERIDO`; con motivo, 200 `CANCELADO_OPERADOR`, y el pasajero ve quién canceló y por qué | [4.2](#42-cancelar-con-motivo) |
| 10 | Seguridad | Con la sesión del pasajero, abrir `/operador` | Colección, sección 9 | «Esta pantalla no es para tu rol». Por API, 403 `ROL_NO_PERMITIDO` por rol, 401 sin token, 400 con un `choferId` en el cuerpo de la ubicación, y 404 para lo ajeno | [5](#5-seguridad-y-errores) |

**Solo en local:**
- **la concurrencia:** `npm test -w @viajes/dispatch -- tests/concurrencia/asignacion-unica.test.ts` (50 aceptaciones a la vez: 1×200 y 49×409) y `tests/concurrencia/flotas.test.ts` (50 activaciones con límite 10: quedan 10). Ver el [caso 7](#7-concurrencia-y-carga);
- **fallar cerrado:** con location detenido, pedir un viaje da 503 `UBICACION_NO_DISPONIBLE` ([caso 6](#6-fallar-cerrado-location-detenido));
- **los requisitos comunes del enunciado** (sección 4): la variable de entorno que falta, `/health` y `/ready`, el SIGTERM durante un pedido lento y el error encontrado por su `requestId` ([caso 10](#10-requisitos-comunes-del-enunciado)).

**Lo que sigue en esta guía** son todos los casos, como referencia: los del recorrido con más detalle, y los demás (la sesión, tarifas configurables, historial, cancelaciones, el cobro, el celular, carga, end to end, métricas y los requisitos comunes). La lista completa está en [Qué hace la aplicación](#qué-hace-la-aplicación).

## Cómo usar esta guía

### Dos entornos

| | Local | Deploy |
|---|---|---|
| Dirección | http://localhost:8080 | https://viajes.blackandred.com.ar |
| Contraseña de las cuentas | `solo-desarrollo-viajes-2026` (la de `.env.example`) | La entregamos por privado |
| Sirve para | Todo, incluidos los tests, la carga y apagar un servicio | Las pruebas con pantalla y por API, sin instalar nada |
| No sirve para | — | Los tests, la carga, `docker compose stop` y las métricas: no se publican |
| Sistema operativo | macOS, Linux o Windows. Solo la carga con k6 es de Windows ([caso 7](#7-concurrencia-y-carga)) | Cualquiera, con un navegador |

En el deploy, **las pruebas que cambian la configuración** (la tarifa, el límite de una flota, las zonas) afectan a todos los que lo usan. Cada una dice cómo volver al estado anterior. Si no hace falta mostrarlas ahí, conviene hacerlas en local.

### Las cuentas

**La contraseña es la misma para todas.** En local, `solo-desarrollo-viajes-2026`. En el deploy es otra, y la entregamos por privado.

| Cuenta | Rol | Pantalla | Para qué |
|---|---|---|---|
| `pasajero@viajes.test` | pasajero | `/pasajero` | Pedir viajes |
| `chofer@viajes.test` | chofer | `/chofer` | Chofer de la Flota Demo, habilitado y activo |
| `operador@viajes.test` | operador | `/operador` | Panel de viajes y cancelación con motivo |
| `admin@viajes.test` | admin | `/operador` y `/operador/choferes` | Habilitar choferes; tarifas, flotas y zonas por la API |
| `admin.flota@viajes.test` | admin_flota | `/flota` | Administrador de la Flota Demo (zona Resistencia) |
| `admin.flota2@viajes.test` | admin_flota | `/flota` | Administrador de la Flota Corrientes (zona Corrientes) |
| `chofer2.demo@viajes.test` | chofer | `/chofer` | **Solo en el deploy.** Chofer de la Flota Demo, ya habilitado: sirve para «Activar» y «Desactivar» |
| `chofer3.demo@viajes.test` | chofer | `/chofer` | **Solo en el deploy.** Chofer de la Flota Demo, ya habilitado: sirve para «Activar» y «Desactivar» |

**En el deploy:**
- **La pantalla `/operador/choferes`** está desplegada.
- **Los tres choferes de demo** ya fueron habilitados desde ahí. Por eso el alta y la habilitación no se pueden repetir con ellos.
- **El cupo de la Flota Demo y qué choferes están activos** pueden cambiar entre una prueba y otra: consultalos en `/flota` («Activos N de M» y las marcas de cada chofer) antes de empezar.

**Para repetir el alta y la habilitación desde cero,** usá un chofer nuevo en local, registrado por la API como en el [caso G2](#g2-alta-de-un-chofer). En local, chofer2 y chofer3 no existen.

### Herramientas

- **Pantallas:** un navegador, con **una pestaña por rol**. La sesión se guarda por pestaña, así que pasajero, chofer y administradores pueden estar abiertos a la vez en el mismo navegador. No uses «Duplicar pestaña», que copia la sesión.
- **API:** la colección [`docs/demo.http`](demo.http), en el formato de REST Client de VS Code (extensión `humao.rest-client`).
  - Se ejecuta de arriba hacia abajo: los pedidos de abajo usan las respuestas de los de arriba.
  - **Contra el deploy,** cambiá dos variables al principio del archivo: `@base = https://viajes.blackandred.com.ar/api` y `@contrasena` con la contraseña que te pasamos.
- **Los pedidos que no están en la colección** van acá en el mismo formato. Cada uno lleva `Authorization: Bearer <token>`; el token sale de la sección 1 de la colección.
- **Terminal:** los comandos `npm …` y `docker compose …` son los mismos en macOS, Linux y Windows. Donde cambian (los pedidos con `curl`), hay un bloque de **bash** para macOS y Linux, y otro de **PowerShell** para Windows.

### Reglas que conviene saber antes

- **Una oferta dura 15 s.** Si vence, el viaje se ofrece al siguiente chofer o termina `SIN_CHOFERES`.
- **El chofer viene en modo «Simulada (demo)».** El auto maneja solo por las calles a 120 km/h, marca solo «Voy en camino» y «Finalizar», y deja «Inició el viaje» para el chofer. Con **GPS** o **Manual (demo)**, todos los pasos se tocan a mano.
- **Un pasajero tiene como mucho un viaje activo.** Si una prueba anterior dejó uno, pedir da 409 `SOLICITUD_ACTIVA_EXISTENTE`: el operador lo cancela desde `/operador` ([caso 4.2](#42-cancelar-con-motivo)).
- **Límites de tasa:** 10 solicitudes de viaje por minuto por pasajero (429 `DEMASIADOS_PEDIDOS`); hay que esperar un minuto.
- **`Idempotency-Key`:** la exigen **todas las escrituras de dispatch** (`POST` y `PUT` bajo `/api/viajes/`) y **`POST /api/identity/registro`** ([docs/api.md](api.md#idempotency-key)).
  - Va de 16 a 128 letras, números, `-` o `_`. Sin ella, 400 `CLAVE_IDEMPOTENCIA_INVALIDA`. La colección la genera sola con `{{$guid}}`.
  - **No la llevan** el login, el refresh, el logout ni las posiciones (`POST /api/ubicacion/ubicaciones`): una posición repetida no tiene efecto que proteger.
- **Los errores** tienen siempre la forma `{ "error": { "code", "message", "requestId" } }`.

### Índice

| # | Caso | Dónde | Pantalla | API |
|---|---|---|---|---|
| 0 | [El sistema responde](#0-el-sistema-responde) | Los dos | — | sí |
| S | [Cuentas y sesión](#s-cuentas-y-sesión) | Los dos | sí | sí |
| 1 | [El viaje completo](#1-recorrido-principal-el-viaje-completo) | Los dos | sí | sí |
| 2 | [Pasajero](#2-pasajero) | Los dos | sí | sí |
| 3 | [Chofer](#3-chofer) | Los dos | sí | sí |
| 4 | [Operador y administrador](#4-operador-y-administrador) | Los dos | sí | sí |
| G | [Variante G: flotas y zonas](#variante-g-flotas-y-zonas) | Los dos | sí | sí |
| 5 | [Seguridad y errores](#5-seguridad-y-errores) | Los dos | parte | sí |
| 6 | [Fallar cerrado: location detenido](#6-fallar-cerrado-location-detenido) | Local | sí | sí |
| 7 | [Concurrencia y carga](#7-concurrencia-y-carga) | Local | — | tests |
| 8 | [End to end y CI](#8-end-to-end-y-ci) | Local | — | tests |
| 9 | [Métricas y logs](#9-métricas-y-logs) | Local | — | sí |
| 10 | [Requisitos comunes del enunciado](#10-requisitos-comunes-del-enunciado) | Local | — | sí, y tests |
| 11 | [En el celular y como aplicación instalada](#11-en-el-celular-y-como-aplicación-instalada) | Los dos | sí | — |

## 0. El sistema responde

**Verifica:** que los tres servicios y nginx estén arriba.

**Dónde:** local o deploy. **Rol:** ninguno.

**Pasos:**
1. Abrir `<dirección>/api/identity/health`, `<dirección>/api/viajes/health` y `<dirección>/api/ubicacion/health`.
2. En local, además: `docker compose ps` y `npm run web:probar`.

**Se ve:**
- cada `health` responde 200;
- `docker compose ps` muestra `postgres`, `redis`, `identity`, `location`, `dispatch` y `web` en `running` (los cuatro primeros, `healthy`);
- `web:probar` termina sin errores: revisa la CSP, los encabezados, que `/interno`, `/metrics` y `/ready` no se publiquen, y que el SSE pase sin buffer.

## S. Cuentas y sesión

Lo que hace identity: registro, login, renovación de la sesión y logout (6.1).

### S.1 Entrar con cada rol

**Verifica:** que cada rol entre y llegue a su pantalla, con su menú.

**Dónde:** local o deploy. **Roles:** todos.

**Pasos:** en `<dirección>/login`, entrar con cada cuenta de [Las cuentas](#las-cuentas), cada una en su pestaña.

**Se ve:**

| Cuenta | Va a | Menú | Arriba dice |
|---|---|---|---|
| `pasajero@viajes.test` | `/pasajero` | «Mi viaje» e «Historial» | el nombre y «Pasajero» |
| `chofer@viajes.test` | `/chofer` | «Viajes» | el nombre y «Chofer» |
| `operador@viajes.test` | `/operador` | «Panel» | el nombre y «Operador» |
| `admin@viajes.test` | `/operador` | «Panel» y «Choferes» | el nombre y «Operador» |
| `admin.flota@viajes.test` | `/flota` | «Choferes» | el nombre y «Admin de flota» |

- **Sin sesión,** cualquier dirección lleva al login. Después de entrar, vuelve a la que se había pedido: abrir `<dirección>/pasajero/historial` sin sesión y entrar como pasajero termina en el historial.
- **Una dirección que no existe** (`<dirección>/nada`) muestra «No existe esa página» y «Volver al inicio».

**Por la API:** colección, sección 1. Cada login da 200 con `token` (vale 15 minutos), `refreshToken` y `usuario`, con su `rol`; el `admin_flota` trae además `fleetId`.

### S.2 Credenciales incorrectas y límite de intentos

**Verifica:** que una contraseña incorrecta no entre, que la respuesta no diga si el email existe, y que los intentos repetidos se frenen.

**Dónde:** local o deploy. **Rol:** ninguno.

> **Usá un email que no exista,** por ejemplo `nadie@viajes.test`. El límite es por email: con cinco intentos fallidos sobre una cuenta de la demo, esa cuenta queda bloqueada 15 minutos, también con la contraseña correcta.

**Pasos:**
1. En el login, `pasajero@viajes.test` con una contraseña incorrecta, **una sola vez.**
2. Con `nadie@viajes.test` y cualquier contraseña, seis veces seguidas.

**Se ve:**
- en los dos casos, «Email o contraseña incorrectos.»: el mismo texto para una cuenta que existe y para una que no;
- al sexto intento con el mismo email, «Demasiados intentos. Probá de nuevo en 15 min.».

**Por la API:** `POST /identity/login` da 401 `CREDENCIALES_INVALIDAS` las cinco primeras veces, con `RateLimit-Remaining` bajando de 4 a 0, y a la sexta, 429 `DEMASIADOS_INTENTOS` con `Retry-After: 900`.

**Dejar listo:** nada, si usaste un email que no existe. El bloqueo se levanta solo a los 15 minutos. Hay además un límite de 30 logins por IP en 15 minutos, que también cuenta los correctos.

### S.3 La sesión: recargar y cerrar sesión

**Verifica:** que la sesión siga al recargar, que sea de una sola pestaña y que se pueda cerrar.

**Dónde:** local o deploy. **Rol:** cualquiera.

| # | Qué hacer | Qué se ve |
|---|---|---|
| 1 | Entrar y recargar la página (Cmd+R en macOS, F5 en Windows) | «Cargando la sesión…» un instante, y la misma pantalla: no pide el login de nuevo |
| 2 | Abrir la misma dirección en una pestaña nueva | El login: la sesión es de la pestaña. Por eso cada rol puede tener la suya |
| 3 | «Cerrar sesión», arriba a la derecha | Vuelve al login |
| 4 | Tocar «Atrás» en el navegador, o escribir la dirección de la pantalla | Sigue en el login |

Cerrar la pestaña también termina la sesión: no queda nada guardado en el navegador.

### S.4 Registro de una cuenta

**Verifica:** que por el registro público solo se creen pasajeros y choferes.

**Dónde:** local o deploy. **Es solo por la API:** no hay pantalla de registro.

```http
### Un pasajero nuevo: 201 con { id, email, nombre, rol, creadoEn }. No devuelve la contraseña ni un token.
POST {{base}}/identity/registro
Idempotency-Key: {{$guid}}
Content-Type: application/json

{ "email": "pasajero-prueba-1@viajes.test", "contrasena": "{{contrasena}}", "nombre": "Pasajero de prueba", "rol": "pasajero" }
```

| Pedido | Resultado |
|---|---|
| El de arriba | 201. Con esa cuenta ya se puede entrar en `/login` y pedir un viaje |
| El mismo email otra vez | 409 `IDENTIFICADOR_EN_USO` |
| Con `"rol": "admin"` (o `operador`, o `admin_flota`) | 400 `VALIDACION`: esos roles no se registran |
| Sin el encabezado `Idempotency-Key` | 400 `CLAVE_IDEMPOTENCIA_INVALIDA` |
| Con una contraseña de menos de 12 caracteres | 400 `VALIDACION` |

Un chofer se registra igual, con `"rol": "chofer"`. Para trabajar le falta el alta en una flota: [caso G2](#g2-alta-de-un-chofer).

**Dejar listo:** nada. Las cuentas de prueba quedan creadas; si repetís la prueba, cambiá el email.

### S.5 Renovar y cerrar la sesión por la API

**Verifica:** que el refresh sirva una sola vez, que usar uno viejo cierre la sesión entera, y que el logout la cierre en el servidor.

**Dónde:** local o deploy. **Rol:** pasajero.

Pegá estos pedidos al final de la colección y ejecutalos en orden:

```http
### 1. Login: abre una sesión.
# @name sesion
POST {{base}}/identity/login
Content-Type: application/json

{ "email": "pasajero@viajes.test", "contrasena": "{{contrasena}}" }

### 2. Renovar: 200, con un token y un refresh nuevos.
# @name renovada
POST {{base}}/identity/refresh
Content-Type: application/json

{ "refreshToken": "{{sesion.response.body.$.refreshToken}}" }

### 3. El refresh del paso 1 otra vez: 401 REFRESH_INVALIDO. Ya se había usado, así que se revoca la sesión entera.
POST {{base}}/identity/refresh
Content-Type: application/json

{ "refreshToken": "{{sesion.response.body.$.refreshToken}}" }

### 4. Por eso el refresh nuevo, el del paso 2, tampoco sirve: 401 REFRESH_INVALIDO.
POST {{base}}/identity/refresh
Content-Type: application/json

{ "refreshToken": "{{renovada.response.body.$.refreshToken}}" }

### 5. Otra sesión.
# @name sesionB
POST {{base}}/identity/login
Content-Type: application/json

{ "email": "pasajero@viajes.test", "contrasena": "{{contrasena}}" }

### 6. Logout: 204, sin cuerpo. Repetido, el mismo 204.
POST {{base}}/identity/logout
Content-Type: application/json

{ "refreshToken": "{{sesionB.response.body.$.refreshToken}}" }

### 7. Renovar después del logout: 401 REFRESH_INVALIDO.
POST {{base}}/identity/refresh
Content-Type: application/json

{ "refreshToken": "{{sesionB.response.body.$.refreshToken}}" }
```

**Se ve:** lo que dice cada título. El token de acceso ya emitido sigue valiendo hasta que vence, a los 15 minutos: es una decisión, explicada en [docs/identity.md](identity.md#post-logout).

**En pantalla,** la renovación es automática: con la pestaña abierta más de 15 minutos, la aplicación sigue andando sin pedir el login.

## 1. Recorrido principal: el viaje completo

**Verifica:**
- el chofer disponible y con ubicación;
- la estimación;
- la solicitud y la oferta;
- la aceptación;
- el seguimiento en vivo;
- el inicio y la finalización;
- la tarifa final y el cobro.

Es el ciclo de 6.2 y la primera demo de 6.8.

**Dónde:** local o deploy.

**Roles:** `chofer@viajes.test` y `pasajero@viajes.test`.

**Datos:** origen «Plaza 25 de Mayo», destino «Terminal de Ómnibus», de la lista de lugares. Los dos están en la zona Resistencia.

### 1.1 En pantalla

Dos pestañas, el chofer a la izquierda y el pasajero a la derecha.

| # | Quién | Qué hacer | Qué se ve |
|---|---|---|---|
| 1 | Chofer | Entrar en `/chofer` y tocar «Ponerme disponible» | «Disponible». Abajo, la ubicación en **Simulada (demo)**: el auto quieto a 1,5 km de la plaza, con «El auto maneja solo, a 120 km/h por la ruta · enviando cada 1 s» |
| 2 | Pasajero | Entrar en `/pasajero`, elegir «Plaza 25 de Mayo» en DESDE y «Terminal de Ómnibus» en HASTA | La ruta en el mapa y, abajo, la **tarifa estimada** con la distancia y los minutos. Todavía no se creó nada. En el deploy la ruta va por las calles (OSRM); en local, por defecto, es una recta punteada (ver la nota de abajo) |
| 3 | Pasajero | «Pedir viaje» | La línea de tiempo enciende «Pedido» |
| 4 | Chofer | — | La oferta aparece sola, con la cuenta regresiva de 15 s, el origen, el destino y la tarifa estimada |
| 5 | Chofer | «Aceptar» | El viaje pasa a la hoja del chofer |
| 6 | Pasajero | — | «Chofer asignado» con cuánto tardó («en N s») y el auto en el mapa |
| 7 | Chofer | — | En simulada, marca solo «Voy en camino» y el auto arranca hacia el origen |
| 8 | Pasajero | — | «En camino», y el auto que se mueve hacia el origen al mismo tiempo que en la pantalla del chofer. Los casilleros muestran la distancia y los minutos |
| 9 | Los dos | — | Al llegar, el auto frena. El chofer ve «Llegaste a buscar al pasajero en Plaza 25 de Mayo» y «Llegaste · esperá al pasajero»; el pasajero, «Tu chofer llegó». Es solo de pantalla: no hay un estado nuevo |
| 10 | Chofer | «Inició el viaje» | El auto arranca hacia la terminal; el pasajero ve «En viaje» |
| 11 | Chofer | — | Al llegar al destino, marca solo «Finalizar» |
| 12 | Pasajero | — | «Terminado» con la **tarifa final** y, en unos 2 s, «Cobrado» con «Cobro aprobado». La final usa la misma versión tarifaria que la estimación, pero con la duración real del viaje: si difiere, lo dice («cambió por la duración») |
| 13 | Pasajero | `/pasajero/historial` | El viaje, con su estado y su importe |

**La ruta en local:**
- **Por defecto,** el `.env` trae `MAPAS_PROVEEDOR=simulado`: la distancia sale de la línea recta por un factor de desvío, y en el mapa se ve una recta punteada.
- **Para ver la ruta por las calles,** como en el deploy: `MAPAS_PROVEEDOR=osrm` en el `.env` y `docker compose up -d dispatch`. Usa el ruteo público de OpenStreetMap; si no responde, vuelve a la recta.

**A mano, sin la simulada:** en el paso 1, elegir **Manual (demo)** y cargar coordenadas cerca de la plaza (por ejemplo `-27.4515`, `-58.9869`) o tocar «Ubicarme en el mapa». Después, «Voy en camino», «Inició el viaje» y «Finalizar» se tocan a mano.

**Dejar listo:** el viaje terminó y el chofer sigue disponible. No hace falta nada más.

### 1.2 Por la API

[`docs/demo.http`](demo.http), secciones 1 a 6, en orden:

| Sección | Pedido | Resultado esperado |
|---|---|---|
| 1 | `POST /identity/login` de cada rol | 200 con `token`, `refreshToken` y `usuario` (con `rol`; el `admin_flota` trae `fleetId`) |
| 2 | `PUT /viajes/chofer/disponibilidad` y `POST /ubicacion/ubicaciones` | 200 con `disponible: true`, y 204 |
| 3 | `GET /viajes/tarifas/estimacion?origenLat…` | 200 con `tarifaCentavos`, `distanciaMetros`, `duracionSegundos`, `desglose` y `tarifaVersion` |
| 4 | `POST /viajes/solicitudes` con `Idempotency-Key` | 201 `BUSCANDO` con la tarifa estimada |
| 5 | `GET /viajes/chofer/estado`, `POST /viajes/ofertas/:id/aceptar`, `/en-camino`, `/iniciar`, `/finalizar` | 200 `ASIGNADO`, `EN_CAMINO`, `EN_CURSO` y `COMPLETADA`, con `tarifa.finalCentavos` y `motivosDiferencia` |
| 6 | `POST /viajes/solicitudes/:id/cobrar` y `GET /viajes/historial` | El cobro `APROBADO`, y el viaje en el historial |

**Tené en cuenta:**
- **La oferta dura 15 s:** mandá la ubicación justo antes de solicitar y aceptá enseguida.
- **Con el chofer en simulada:** cerrá su pestaña antes de usar la colección; si no, la pantalla y la colección mandan posiciones distintas.

### 1.3 El tiempo real a la vista

**Verifica:** que el estado del viaje llegue por SSE y que, al reconectar, se recuperen los eventos perdidos sin repetidos (6.5).

**Dónde:** local o deploy. **Rol:** pasajero.

Primero se pide un token y después se abre el stream. En el deploy, cambiá la dirección y la contraseña.

En macOS o Linux (bash o zsh):

```bash
TOKEN=$(curl -s -X POST http://localhost:8080/api/identity/login \
  -H 'Content-Type: application/json' \
  -d '{"email":"pasajero@viajes.test","contrasena":"solo-desarrollo-viajes-2026"}' \
  | node -pe 'JSON.parse(require("fs").readFileSync(0, "utf8")).token')
curl -N -H "Authorization: Bearer $TOKEN" http://localhost:8080/api/viajes/eventos
```

En Windows (PowerShell):

```powershell
$token = (Invoke-RestMethod -Method Post http://localhost:8080/api/identity/login -ContentType 'application/json' `
  -Body '{"email":"pasajero@viajes.test","contrasena":"solo-desarrollo-viajes-2026"}').token
curl.exe -N -H "Authorization: Bearer $token" http://localhost:8080/api/viajes/eventos
```

**Pasos:**
1. Dejar el stream abierto y hacer el caso 1.1 hasta que el chofer esté en camino.
2. Anotar el último `id:` que llegó y cortar con Ctrl+C.
3. **Con el stream cortado, provocar un cambio de estado:** cuando el auto llega al origen, el chofer toca «Inició el viaje».
4. Volver a conectar con el mismo `curl`, agregando `-H "Last-Event-ID: <ese id>"`.

**Se ve:**
- **los eventos del viaje,** cada uno con `id:`, `event:` y `data:`: `RideRequested`, `TripAssigned`, `DriverEnRoute`, `TripStarted`, `RideCompleted` y `PaymentCaptured`. Son los que se guardan en el outbox;
- **las posiciones en vivo** (`DriverLocationUpdated`), **sin `id:`**: no se guardan ni se reponen, y la próxima llega con el siguiente ping del chofer;
- cada 15 s, `: latido`;
- **al reconectar,** llega enseguida el `TripStarted` que se perdió, sin repetir los anteriores. Las posiciones que se emitieron con el stream cortado no vuelven; siguen con el ping siguiente, en 1 s con la simulada.

## 2. Pasajero

### 2.1 La estimación antes de confirmar, y los bordes de la tarifa

**Verifica:** que la estimación se calcule en el servidor antes de crear nada, y que un viaje demasiado largo se rechace (6.5).

**Dónde:** local o deploy. **Rol:** pasajero.

**En pantalla:** en `/pasajero`, cambiar el destino. La tarifa estimada, la distancia y los minutos se recalculan, y no se crea ningún viaje (no aparece en `/pasajero/historial`).

**Por la API**, un destino a más de 100 km (Buenos Aires):

```http
GET {{base}}/viajes/tarifas/estimacion?origenLat=-27.4511&origenLng=-58.9865&destinoLat=-34.6037&destinoLng=-58.3816
Authorization: Bearer {{tokenPasajero}}
```

**Se ve:** 422 `VIAJE_FUERA_DE_RANGO`. El borde de distancia cero lo cubre el test `services/dispatch/tests/dominio/tarifas.test.ts` ([caso 7](#7-concurrencia-y-carga)).

### 2.2 Cancelar un viaje

**Verifica:** que el pasajero cancele su viaje mientras se busca chofer, está asignado o el chofer está en camino, y no después.

**Dónde:** local o deploy. **Roles:** pasajero y chofer.

**Pasos:**
1. Pedir un viaje, como en el caso 1.1, hasta «Chofer asignado».
2. En la pestaña del pasajero, «Cancelar viaje» y confirmar.

**Se ve:**
- el pasajero, «Anulado» en rojo, con quién canceló;
- el chofer queda libre y vuelve a «Esperando ofertas…».

Ya «En viaje», el pasajero no tiene el botón: solo el operador puede cancelar.

**Por la API:** `POST /viajes/solicitudes/:id/cancelar` con el token del pasajero da 200 `CANCELADO_PASAJERO`. Con el viaje `EN_CURSO`, 409.

**Dejar listo:** nada.

### 2.3 El historial

**Verifica:** el historial por pasajero (6.2).

**Dónde:** local o deploy. **Rol:** pasajero.

En `/pasajero/historial`, los viajes del más nuevo al más viejo, de a 10 con «Ver más». Por la API, `GET /viajes/historial` (colección, sección 6). El chofer tiene el suyo en la misma ruta, con su token.

### 2.4 Idempotencia: pedir dos veces no crea dos viajes

**Verifica:** que un reintento con la misma `Idempotency-Key` no repita el efecto.

**Dónde:** local o deploy. **Rol:** pasajero.

Colección, sección 4. **Antes, cambiá `@claveSolicitud`:** la respuesta se guarda 24 h.

| Pedido | Resultado |
|---|---|
| Solicitar con la clave | 201 |
| Repetirlo igual | El mismo 201, con `Idempotent-Replayed: true`, sin segunda solicitud |
| La misma clave con otro destino | 422 `CLAVE_IDEMPOTENCIA_REUTILIZADA` |
| Sin la clave | 400 `CLAVE_IDEMPOTENCIA_INVALIDA` |

**Dejar listo:** la solicitud quedó `BUSCANDO` y después `SIN_CHOFERES` o asignada. Si quedó activa, cancelala ([2.2](#22-cancelar-un-viaje) o [4.2](#42-cancelar-con-motivo)).

### 2.5 Elegir el origen y el destino

**Verifica:** las tres formas de elegir un punto.

**Dónde:** local o deploy. **Rol:** pasajero, sin un viaje en curso.

| Forma | Cómo | Qué se ve |
|---|---|---|
| **De la lista** | Elegir un lugar en DESDE o en HASTA | El punto en el mapa. Debajo: «Los lugares de la lista están dentro de la zona de la demo.» |
| **En el mapa** | «Marcar en el mapa» en DESDE o en HASTA, y un toque en el mapa | «Punto marcado en el mapa». Si cae a menos de 60 m de un lugar de la lista, toma su nombre |
| **Con la ubicación** | «Usar mi ubicación» en DESDE, y aceptar el permiso del navegador | El origen pasa a donde está el navegador. Sin permiso: «No diste permiso para usar la ubicación.» |

Con los dos puntos elegidos aparecen la ruta y la tarifa estimada. Cada cambio de un punto las recalcula.

**Con «Usar mi ubicación» fuera de Gran Resistencia,** al pedir sale «No hay servicio en ese origen: elegí un punto dentro de la zona de la demo.» Es el comportamiento esperado: [caso G6.b](#g6b-un-origen-fuera-de-toda-zona).

**Por la API,** la ruta que dibuja el mapa:

```http
GET {{base}}/viajes/rutas?origenLat=-27.4511&origenLng=-58.9865&destinoLat=-27.4369&destinoLng=-58.9808
Authorization: Bearer {{tokenPasajero}}
```

Da 200 con `distanciaMetros`, `duracionSegundos`, `puntos` y `fuente`: `"calles"` en el deploy (OSRM) y `"recta"` en local, con la configuración por defecto.

### 2.6 La ubicación del pasajero para el chofer

**Verifica:** que el pasajero comparta su posición con el chofer que lo viene a buscar, y solo con él (6.4).

**Dónde:** local o deploy. **Roles:** pasajero y chofer.

**Antes:** el chofer en **Manual (demo)**, con «Ubicarme en el mapa» cerca de la plaza. Así el viaje no avanza solo y hay tiempo para mirar.

**Pasos:**
1. Pedir y aceptar un viaje, como en el caso 1.1.
2. En la pestaña del pasajero, bajar hasta «Tu ubicación para el chofer», elegir **Manual (demo)**, cargar `-27.4511` y `-58.9865` y tocar «Usar estas coordenadas».

**Se ve:**
- **el pasajero:** «Enviando cada 5 s · último envío hace N s.»;
- **el chofer:** antes, «Pasajero: todavía sin posición. Llega con su próximo envío.»; después, «Pasajero a N m de vos en línea recta · posición de hace N s»;
- **cuando el chofer toca «Inició el viaje»,** el control desaparece de la pantalla del pasajero: la posición se comparte solo mientras lo vienen a buscar.

**Por la API** (colección, sección 5): `POST /ubicacion/ubicaciones/pasajero` `{ "lat", "lng" }` da 204, y el stream SSE del chofer recibe `PassengerLocationUpdated`. Con un `pasajeroId` en el cuerpo, 400 `VALIDACION`: la posición es siempre la del token.

**Dejar listo:** terminar el viaje con «Voy en camino», «Inició el viaje» y «Finalizar», o cancelarlo. El chofer vuelve a «Simulada (demo)».

### 2.7 El cobro

**Verifica:** que el viaje terminado se cobre una sola vez, con la tarifa final (6.2).

**Dónde:** local o deploy. **Rol:** pasajero.

**En pantalla,** al terminar el viaje del caso 1.1:
- «Terminado» muestra la **tarifa final**. Mientras el cobro no llegó: «El cobro se procesa solo en unos segundos.» y el botón «Ver el cobro ahora»;
- en unos 2 s, la señal «Cobrado» y «Cobro aprobado: $ …», con el mismo importe que la tarifa final;
- «Ver el cobro ahora» lo procesa en el momento, si todavía estaba pendiente;
- «Pedir otro viaje» limpia la pantalla para el siguiente.

**Por la API** (colección, sección 6), con `POST /viajes/solicitudes/:id/cobrar`:

| Pedido | Resultado |
|---|---|
| El pasajero cobra su viaje terminado | 200 con `estado: "APROBADO"`, `montoCentavos` igual a `tarifa.finalCentavos`, y una `referencia` |
| El mismo pedido otra vez, con otra `Idempotency-Key` | 200 con el mismo cobro: el mismo `id` y la misma `referencia`. No se cobra dos veces |
| Antes de que el viaje termine | 404 `COBRO_NO_ENCONTRADO` |
| El chofer | 403 `ROL_NO_PERMITIDO` |
| Otro pasajero | 404 `COBRO_NO_ENCONTRADO` |

**Un cobro rechazado,** solo en local: el proveedor de pagos es simulado y aprueba todo, salvo los importes mayores a `PAGOS_RECHAZAR_DESDE_CENTAVOS`.
1. En el `.env`, `PAGOS_RECHAZAR_DESDE_CENTAVOS=1`, y `docker compose up -d dispatch`.
2. Hacer un viaje completo.
3. **Se ve:** la señal «Cobrado» en rojo con «Rechazado: fondos insuficientes (simulado)» y, abajo, «El cobro fue rechazado: fondos insuficientes (simulado)». Por la API, el cobro con `estado: "RECHAZADO"` y `motivoRechazo`. El viaje sigue `COMPLETADA`, y en el reporte de la flota cuenta como viaje completado y va con los rechazados, sin sumar a lo facturado ([G8](#g8-reporte-de-viajes-y-facturación)).
4. **Dejar listo:** vaciar la variable (`PAGOS_RECHAZAR_DESDE_CENTAVOS=`) y `docker compose up -d dispatch`.

Los tests: `services/dispatch/tests/integracion/tarifa-final-cobro.test.ts`. Detalle: [docs/tarifas.md](tarifas.md).

### 2.8 Recargar la página a mitad de un viaje

**Verifica:** que lo que se muestra salga del servidor: una recarga no pierde el viaje.

**Dónde:** local o deploy. **Roles:** pasajero y chofer.

**Pasos:** con un viaje asignado o en camino, recargar la pestaña del pasajero y después la del chofer.

**Se ve:**
- **el pasajero** vuelve al mismo viaje, con sus pasos y el auto en el mapa. Los pasos que ocurrieron antes de recargar quedan sin hora, salvo el pedido;
- **el chofer** vuelve al viaje activo, o a las ofertas que siguen vigentes. En simulada, el auto sigue desde donde estaba;
- cada pantalla muestra el estado de la conexión: «En vivo» para el pasajero y «En línea» para el chofer. Si se corta la red, «Reconectando…», y al volver se pone al día sola.

## 3. Chofer

### 3.1 Disponibilidad y los tres modos de ubicación

**Verifica:** que el chofer se declare disponible y, mientras lo está, envíe su ubicación (6.2 y 6.4).

**Dónde:** local o deploy. **Rol:** chofer.

| Modo | Cómo | Qué se ve |
|---|---|---|
| **Simulada (demo)**, por defecto | Nada: viene elegido | El auto en el mapa y «… · enviando cada 1 s» |
| **Manual (demo)** | Coordenadas a mano, o «Ubicarme en el mapa» y un toque en el mapa | «Enviando cada 5 s» |
| **GPS** | Aceptar el permiso del navegador | «Enviando cada 5 s», o el aviso si no se dio permiso |

«Dejar de estar disponible» corta los envíos: a los 30 s sin posición, location deja de contar al chofer como candidato.

**Por la API:** `PUT /viajes/chofer/disponibilidad` `{ "disponible": true }` y `POST /ubicacion/ubicaciones` `{ "lat", "lng" }` (colección, sección 2).

### 3.2 La oferta vence con la aplicación del chofer cerrada

**Verifica:** que el vencimiento lo decida el servidor, aunque el chofer haya cerrado la aplicación (6.5 y 6.8).

**Dónde:** local o deploy. **Roles:** chofer y pasajero.

**Pasos:**
1. El chofer, disponible.
2. **Cerrar la pestaña del chofer.** Su última posición sigue valiendo 30 s.
3. Dentro de esos 30 s, el pasajero pide un viaje desde la Plaza 25 de Mayo.
4. Esperar unos 17 s: los 15 de la oferta y hasta 2 del barrido.

**Se ve:**
- el pasajero, la señal roja «Anulado» con «No hubo choferes disponibles»;
- en `/operador`, con el filtro «Sin choferes disponibles», el viaje.

**Que pase al siguiente chofer:** lo muestra el flujo 3 de Playwright, con dos choferes; la oferta va primero al más cercano, vence y la acepta el otro ([caso 8](#8-end-to-end-y-ci)).

**Dejar listo:** volver a abrir `/chofer` y ponerse disponible.

### 3.3 Un chofer con viaje no recibe otro

**Verifica:** que un chofer tenga como mucho un viaje activo (6.3).

**Dónde:** local o deploy, con dos pasajeros, o local con el test.

**Con dos pasajeros:** el segundo pasajero se registra por la API (`POST /identity/registro` con `"rol": "pasajero"`, como el registro de la colección, sección 8). Con el primer viaje asignado, el segundo pedido no le llega al chofer ocupado: queda `SIN_CHOFERES` si no hay otro chofer.

**El test:** en `services/dispatch/tests/concurrencia/asignacion-unica.test.ts`, «un chofer acepta dos solicitudes distintas a la vez: una sola gana» ([caso 7](#7-concurrencia-y-carga)).

### 3.4 El chofer cancela el viaje

**Verifica:** que el chofer asignado pueda cancelar antes de que el viaje empiece, y no después.

**Dónde:** local o deploy. **Es solo por la API:** la pantalla del chofer no tiene un botón para cancelar.

**Roles:** chofer y pasajero.

**Pasos:**
1. Pedir y aceptar un viaje con la colección, secciones 2 a 5, hasta `ASIGNADO` o `EN_CAMINO`. Con el pasajero en pantalla se ve el aviso.
2. Enviar este pedido, pegado al final de la colección:

```http
POST {{base}}/viajes/solicitudes/{{solicitar.response.body.$.id}}/cancelar
Authorization: Bearer {{tokenChofer}}
Idempotency-Key: {{$guid}}
Content-Type: application/json

{}
```

**Se ve:**
- 200 con `"estado": "CANCELADO_CHOFER"`. El motivo es opcional para el chofer;
- el pasajero, la señal roja «Anulado» con «El chofer canceló», y el importe «Sin cargo»;
- el chofer queda libre para otro viaje;
- repetir el pedido, con otra clave: 409 `SOLICITUD_NO_CANCELABLE`;
- con el viaje ya `EN_CURSO`, el mismo 409, para el chofer y para el pasajero: desde ahí solo cancela el operador.

**Dejar listo:** nada.

### 3.5 Los pasos del viaje, solo en orden

**Verifica:** la máquina de estados: un paso fuera de orden se rechaza y no cambia nada (6.2).

**Dónde:** local o deploy. **Rol:** chofer, con un viaje `ASIGNADO` (colección, sección 5, justo después de aceptar).

| Pedido, con el viaje `ASIGNADO` | Resultado |
|---|---|
| `POST /viajes/solicitudes/:id/finalizar` | 409 `TRANSICION_INVALIDA` |
| `POST /viajes/solicitudes/:id/iniciar` | 409 `TRANSICION_INVALIDA` |
| `POST /viajes/solicitudes/:id/en-camino` | 200 `EN_CAMINO`: es el paso que sigue |
| Cualquiera de los tres, sobre un viaje que no es suyo o que todavía no aceptó | 404 `SOLICITUD_NO_ENCONTRADA` |

**En pantalla** no se puede saltear un paso: la hoja del chofer muestra solo el botón del paso que sigue.

Los estados y quién dispara cada cambio: [docs/modelo.md](modelo.md#la-máquina-de-estados-del-viaje).

## 4. Operador y administrador

### 4.1 Panel del operador

**Verifica:** el panel con los viajes en curso y la búsqueda (6.1 y 6.2).

**Dónde:** local o deploy. **Rol:** `operador@viajes.test`.

**Pasos y lo que se ve,** en `/operador`:
1. **Sin filtro:** los viajes activos. Se refresca solo cada 10 s y dice hace cuánto.
2. **Filtrar por estado** (por ejemplo `COMPLETADA`) y **buscar** un pedazo del id del pasajero (`000000000001`): los viajes de ese pasajero.
3. **Por la API,** la búsqueda `' OR 1=1 --` se busca como texto y no trae nada (colección, sección 7).

### 4.2 Cancelar con motivo

**Verifica:** que el operador cancele cualquier viaje activo, siempre con motivo.

**Dónde:** local o deploy. **Rol:** operador.

**Pasos:**
1. Con un viaje activo, «Cancelar» en su fila.
2. Escribir el motivo (de 3 a 200 caracteres) y confirmar.

**Se ve:** el viaje sale de los activos, y el pasajero ve que lo canceló un operador, con el motivo.

**Por la API** (colección, sección 7): sin motivo, 422 `MOTIVO_REQUERIDO`; con motivo, 200 `CANCELADO_OPERADOR`.

### 4.3 Tarifas configurables

**Verifica:**
- que el admin configure la tarifa, que cada cambio sea una versión nueva con auditoría;
- que un viaje ya pedido conserve la tarifa con la que se estimó (6.5).

**Dónde:** mejor en local. En el deploy, volvé a la tarifa original al terminar.

**Rol:** `admin@viajes.test`. Es solo por la API.

```http
### La tarifa vigente: anotá los cinco valores para restaurarla.
GET {{base}}/viajes/admin/tarifas
Authorization: Bearer {{tokenAdmin}}

### Una versión nueva: reemplaza la tarifa completa (los cinco campos son obligatorios).
PUT {{base}}/viajes/admin/tarifas
Authorization: Bearer {{tokenAdmin}}
Idempotency-Key: {{$guid}}
Content-Type: application/json

{ "bajadaCentavos": 200000, "centavosPorKm": 90000, "centavosPorMinuto": 10000, "minimoCentavos": 300000, "maxMetros": 120000 }
```

**Se ve:**
- el `PUT` da 200 con `version` siguiente (por ejemplo `v2`) y `actualizadaPor` con el id del admin;
- una estimación nueva usa la versión nueva (`tarifaVersion`);
- un viaje pedido **antes** del cambio conserva su versión tarifaria: la tarifa final usa la misma fórmula y la versión guardada en la solicitud. El importe final igual puede variar respecto del estimado, por la duración real del viaje;
- con un campo de más (por ejemplo `"moneda"`) o un número como texto, 400;
- con el pasajero o el operador, 403 `ROL_NO_PERMITIDO`.

**Dejar listo:** otro `PUT` con los valores que anotaste. Queda como una versión más, con los valores de antes.

Detalle de la fórmula y de la tarifa final: [docs/tarifas.md](tarifas.md).

### 4.4 Habilitar choferes

Es parte de la variante G: [caso G3](#g3-habilitación-por-el-admin-de-la-plataforma).

## Variante G: flotas y zonas

Los requisitos (6.7, G):
- flotas con un administrador propio, que ve solo lo suyo;
- zonas operativas configurables;
- un límite de choferes activos por flota;
- un reporte por flota;
- la carrera: dos administradores activan choferes a la vez y superan el límite.

**Cómo está armada la demo** (`npm run demo:flotas` en local; ya está hecho en el deploy):

| Flota | Administrador | Zona | Límite |
|---|---|---|---|
| Flota Demo (`…0000000000f1`) | `admin.flota@viajes.test` | Resistencia (Gran Resistencia) | 5 |
| Flota Corrientes (`…0000000000f2`) | `admin.flota2@viajes.test` | Corrientes (la ciudad, del otro lado del río) | 5 |

**Tres estados de un chofer, y quién decide cada uno:**
- **habilitado:** el admin de la plataforma;
- **activo** (ocupa un cupo): el admin de su flota, y exige estar habilitado;
- **disponible:** el chofer, y exige estar activo.

**Qué ve el chofer en `/chofer` en cada paso** (después de recargar la página, porque los cambios de la flota no le llegan en vivo):

| Estado del chofer | En pantalla | `PUT /viajes/chofer/disponibilidad` |
|---|---|---|
| Sin flota (recién registrado) | «Tu usuario no está en una flota: pedile al admin de tu flota que te dé de alta.» y «Tu código de chofer, para el alta», con «Copiar» | 404 `CHOFER_NO_ENCONTRADO` |
| Dado de alta, sin habilitar ([G2](#g2-alta-de-un-chofer)) | Su vehículo y su patente, y «Falta que la plataforma te habilite.» | 409 `CHOFER_NO_ACTIVO` |
| Habilitado, inactivo ([G3](#g3-habilitación-por-el-admin-de-la-plataforma)) | «Tu flota todavía no te activó.» | 409 `CHOFER_NO_ACTIVO` |
| Activo ([G4](#g4-activación-y-el-límite)) | El botón «Ponerme disponible» | 200 con `disponible: true` |

### G1. El cupo de la flota

**Verifica:** el límite de choferes activos.

**Dónde:** local o deploy. **Rol:** `admin.flota@viajes.test`.

**En `/flota`:** «Activos N de M» (los activos y el límite de la flota) y la lista de choferes, cada uno con sus marcas (habilitado, activo, disponible). En el deploy, los activos dependen de lo que haya quedado de otras pruebas: el número de esta pantalla es el que vale.

La lista muestra de a 10, con «Ver más». No se actualiza sola: «Actualizar», o volver a la pestaña, relee el cupo y los choferes. Así se ve, por ejemplo, que un chofer se puso disponible.

**Por la API:** `GET /viajes/flota` da `{ id, nombre, maxActivos, activos }` (colección, sección 8).

### G2. Alta de un chofer

**Verifica:** que el admin de flota dé de alta en **su** flota a una cuenta de chofer real, con su vehículo.

**Dónde:** local, con un chofer nuevo. En el deploy, los choferes de demo ya están dados de alta y habilitados, así que esta prueba no se repite ahí desde cero.

**Roles:** el chofer nuevo y `admin.flota@viajes.test`.

**El chofer,** uno nuevo por la API:

  ```http
  POST {{base}}/identity/registro
  Idempotency-Key: {{$guid}}
  Content-Type: application/json

  { "email": "chofer-prueba-1@viajes.test", "contrasena": "{{contrasena}}", "nombre": "Chofer de prueba", "rol": "chofer" }
  ```

  Da 201 con el `id` del chofer. Cambiá el email si lo repetís: uno ya usado da 409 `IDENTIFICADOR_EN_USO`.

**Pasos:**
1. **El chofer** entra en `/chofer`. Como no está en ninguna flota, ve «Tu código de chofer, para el alta» con su código (un UUID) y un botón para copiarlo.
2. **El admin de flota,** en `/flota`, completa el alta con ese código y un vehículo. La patente va en formato argentino (`ABC123` o `AB123CD`), por ejemplo `AE456FG`, Fiat Cronos.

**Se ve:**
- el chofer en la lista, «Pendiente de habilitación por el admin de la plataforma», con «Activar» deshabilitado;
- el cupo no cambia.

**Errores con su texto:**

| Caso | Respuesta |
|---|---|
| Un código que no es de un chofer (o que no existe) | 422 `CUENTA_NO_ES_CHOFER` |
| Un chofer que ya está en una flota | 409 `CHOFER_YA_REGISTRADO` |
| Una patente repetida | 409 `PATENTE_YA_REGISTRADA` |
| Una patente con otro formato | 400 `VALIDACION` |

**Por la API:** `POST /viajes/flota/choferes` `{ "choferId", "vehiculo": { "patente", "marca", "modelo" } }` da 201 (colección, sección 8).

### G3. Habilitación por el admin de la plataforma

**Verifica:** que la habilitación sea del admin de la plataforma, no de la flota.

**Dónde:** local, con el chofer de G2. En el deploy, la pantalla está y los choferes de demo ya fueron habilitados desde ahí: «Habilitar» sobre uno de ellos repite el resultado, sin cambiar nada.

**Rol:** `admin@viajes.test`.

**Pasos:**
1. En `/operador`, el menú «Choferes» (`/operador/choferes`).
2. Pegar el código del chofer de G2 y tocar «Habilitar».

**Se ve:**
- «Habilitado: Fiat Cronos (AE456FG). Ya lo puede activar el admin de su flota.»;
- en `/flota`, después de «Actualizar», el chofer «Habilitado», con «Activar» disponible.

**Por la API:** `POST /viajes/admin/choferes/:id/habilitar` da 200. Un código que no está en ninguna flota da 404 `CHOFER_NO_ENCONTRADO`, y en pantalla: «Ese chofer no está en ninguna flota: primero lo tiene que dar de alta el admin de su flota.» El operador no ve el menú, y por la URL recibe «Esta pantalla no es para tu rol». El admin de flota no puede habilitar: 403 `ROL_NO_PERMITIDO`.

**Deshabilitar.** Mejor en local, con el chofer de G2, **después de G4**, cuando ya está activo. En el deploy, deja sin trabajar a un chofer de la demo: volvé a habilitarlo y a activarlo al terminar.
1. En `/operador/choferes`, el chofer queda en «Choferes de esta sesión» con sus marcas y el botón contrario: «Deshabilitar».
2. Tocar «Deshabilitar».

**Se ve:**
- el chofer pasa a «Sin habilitar», «Inactivo» y «No disponible»: deshabilitar lo saca de trabajar del todo;
- **libera su cupo:** en `/flota`, después de «Actualizar», «Activos N de M» baja en uno;
- el chofer ya no puede ponerse disponible (409 `CHOFER_NO_ACTIVO`), ni su flota activarlo (409 `CHOFER_NO_HABILITADO`), hasta que el admin lo habilite de nuevo.

Por la API: `POST /viajes/admin/choferes/:id/deshabilitar` da 200 con `habilitado`, `activo` y `disponible` en `false`.

### G4. Activación y el límite

**Verifica:** que activar ocupe un cupo, que con la flota llena se rechace, y que el límite no se pueda bajar por debajo de los activos.

**Dónde:** mejor en local. En el deploy, el límite se restaura al final.

**Roles:** `admin.flota@viajes.test` (activar) y `admin@viajes.test` (el límite, solo por la API).

**Hace falta:** un chofer de la Flota Demo **habilitado e inactivo**:
- **en local,** el de G2 y G3, sin activar;
- **en el deploy,** uno de los choferes de demo que `/flota` muestre habilitado e inactivo. Si están todos activos, desactivá uno primero y volvé a activarlo al final.

**Antes de habilitarlo** (entre G2 y G3), «Activar» da 409 `CHOFER_NO_HABILITADO`, y en pantalla el botón está deshabilitado.

**Pasos.** El límite de la prueba es el cupo ocupado que devuelve `GET /flota`, así la flota queda llena sin tocar a ningún chofer:

| # | Quién | Pedido | Resultado |
|---|---|---|---|
| 1 | admin de flota | `GET {{base}}/viajes/flota`. **Anotá** `nombre`, `activos` (A) y `maxActivos` (L) | 200, por ejemplo `{ "nombre": "Flota Demo", "maxActivos": 5, "activos": 1 }` |
| 2 | admin | `PUT {{base}}/viajes/admin/flotas/{{flotaDemo}}` con `{ "nombre": "<nombre>", "maxActivos": A }` | 200: la flota queda llena, «Activos A de A» en `/flota` |
| 3 | admin de flota | «Activar» al chofer habilitado e inactivo, o `POST {{base}}/viajes/flota/choferes/<id>/activar` | 409 `LIMITE_FLOTA_ALCANZADO`, y el chofer **queda inactivo**. En pantalla: «La flota llegó a su límite de A choferes activos. Para activar a otro, desactivá uno: así se libera un cupo» |
| 4 | admin | El mismo `PUT` con `"maxActivos": A - 1` (si A es 0, salteá este paso: un límite negativo da 400) | 409 `LIMITE_MENOR_QUE_ACTIVOS`, y no cambia nada |
| 5 | admin | **Restaurar:** el mismo `PUT` con `"maxActivos": L` | 200 |
| 6 | admin de flota | «Activar» de nuevo | 200 con `activo: true`; «Activos A+1 de L» |
| 7 | admin de flota | «Desactivar» | 200: libera el cupo y vuelve a «Activos A de L» |

Los dos `PUT` llevan `Authorization: Bearer {{tokenAdmin}}`, `Idempotency-Key: {{$guid}}` y `Content-Type: application/json`. El `nombre` es obligatorio: mandá el mismo que devolvió el paso 1, así no cambia.

La colección (sección 8) hace lo mismo con el límite fijo en 1, que solo llena la flota si hay exactamente un activo. Antes de usarla, cambiá ese 1 por el `activos` del paso 1, y el 5 del final por el límite que anotaste.

**Dejar listo:**
- el límite, en el valor que anotaste (paso 5);
- el chofer de la prueba, inactivo (paso 7);
- el contador, en los activos del principio.

### G5. La carrera G: dos administradores superan juntos el límite

**Verifica:** que muchas activaciones a la vez no pasen el límite ni desincronicen el contador.

**Dónde:** local; es un test.

```bash
npm test -w @viajes/dispatch -- tests/concurrencia/flotas.test.ts
```

**Se ve:** los cinco casos en verde:
- **50 activaciones simultáneas con límite 10:** 10 respuestas 200 y 40 con 409. En Postgres, 10 activos y el contador en 10;
- **dos pedidos para el mismo chofer:** ocupan un solo cupo;
- **20 pedidos con la misma clave:** un solo efecto;
- **activaciones y desactivaciones mezcladas:** el contador siempre coincide con los activos;
- **dos flotas a la vez:** llenar una no consume el cupo de la otra.

Qué falla si se saca cada protección: [docs/flotas.md](flotas.md#cómo-se-sabe-que-el-test-detecta-la-falta-de-la-protección). Decisión: [ADR 0009](adr/0009-limite-flota.md).

### G6. Zonas operativas

**Verifica:** que el admin configure las zonas, y que un chofer solo reciba ofertas de las zonas habilitadas para su flota.

**Dónde:** local o deploy. Los `PUT` de zonas, mejor en local.

**Roles:** `admin@viajes.test`, pasajero y chofer.

#### G6.a Las zonas definidas

```http
GET {{base}}/viajes/admin/zonas
Authorization: Bearer {{tokenAdmin}}
```

**Se ve:** 200 con Resistencia y Corrientes, cada una con su polígono (GeoJSON).

#### G6.b Un origen fuera de toda zona
- **en pantalla,** el pasajero toca «Marcar en el mapa» en DESDE, toca un punto fuera de Gran Resistencia (por ejemplo, al oeste de Fontana) y pide: «No hay servicio en ese origen: elegí un punto dentro de la zona de la demo.» (422 `ORIGEN_FUERA_DE_ZONA`), y no se crea el viaje;
- **por la API,** `POST /viajes/solicitudes` con un origen en Buenos Aires (`-34.6037`, `-58.3816`) da el mismo 422.

#### G6.c La oferta va solo a flotas con esa zona

Demuestra que un chofer cercano **queda fuera** si su flota no opera en la zona del origen.
1. El chofer de la Flota Demo (zona Resistencia) se pone en **Manual (demo)** con una posición en Corrientes, por ejemplo `-27.4692`, `-58.8306`, y queda disponible.
2. El pasajero pide un viaje con DESDE en Corrientes, tocando el mapa cerca de esa posición.

**Se ve:** el chofer de la Flota Demo **queda fuera aunque esté cerca**: no recibe la oferta, porque su flota no opera en Corrientes. Si no hay otro chofer apto y disponible en Corrientes, la solicitud queda `SIN_CHOFERES` (por la API, 201 con `"estado": "SIN_CHOFERES"`), y el pasajero ve «No hubo choferes disponibles».

**Dejar listo:** el chofer vuelve a «Simulada (demo)», que lo pone de nuevo en Resistencia.

#### G6.d Reglas de las zonas

Solo en local: cambian la configuración.

```http
### Una zona que se superpone con Resistencia: 409 ZONAS_SUPERPUESTAS, y no se crea.
PUT {{base}}/viajes/admin/zonas/00000000-0000-4000-8000-00000000abcd
Authorization: Bearer {{tokenAdmin}}
Idempotency-Key: {{$guid}}
Content-Type: application/json

{ "nombre": "Prueba", "area": { "type": "Polygon", "coordinates": [[[-59.0, -27.5], [-58.9, -27.5], [-58.9, -27.4], [-59.0, -27.4], [-59.0, -27.5]]] } }

### Un polígono que se cruza consigo mismo (moño): 422 ZONA_INVALIDA.
PUT {{base}}/viajes/admin/zonas/00000000-0000-4000-8000-00000000abcd
Authorization: Bearer {{tokenAdmin}}
Idempotency-Key: {{$guid}}
Content-Type: application/json

{ "nombre": "Prueba", "area": { "type": "Polygon", "coordinates": [[[-60.0, -28.0], [-59.5, -27.5], [-59.5, -28.0], [-60.0, -27.5], [-60.0, -28.0]]] } }
```

Las zonas de cada flota se cambian con `PUT /viajes/admin/flotas/:id/zonas` `{ "zonas": ["<id de zona>"] }`, que reemplaza las anteriores. Si lo probás, volvé a dejar la Flota Demo con Resistencia (`00000000-0000-4000-8000-0000000ca8a0`) y la Flota Corrientes con Corrientes (`00000000-0000-4000-8000-0000000a07e0`), o corré `npm run demo:flotas`.

**Los tests:** `services/dispatch/tests/integracion/zonas.test.ts` cubre cada condición del filtro, la regla del borde y dos `PUT` simultáneos. `tests/concurrencia/aceptar-vs-flota.test.ts` cubre la aceptación contra quitar la zona. Detalle: [docs/flotas.md](flotas.md#zonas-operativas-pr-2).

### G7. Aislamiento entre flotas

**Verifica:** que el administrador de una flota no pueda ver nada de otra.

**Dónde:** local o deploy.

**Roles:** `admin.flota@viajes.test` y `admin.flota2@viajes.test`, en dos pestañas.

**En pantalla:** cada uno ve en `/flota` solo su flota, sus choferes y su reporte. Los de la Flota Corrientes no aparecen en la Flota Demo, ni al revés.

**Por la API:**

| Pedido | Resultado |
|---|---|
| `admin.flota2` pide un chofer de la Flota Demo: `GET /viajes/flota/choferes/00000000-0000-4000-8000-000000000002` (colección, sección 8) | 404 `CHOFER_NO_ENCONTRADO`, igual que uno que no existe |
| El reporte con `&fleetId=…f2` en la query | 400 `VALIDACION`: la flota sale siempre del token |
| `admin.flota` pide un viaje: `GET /viajes/solicitudes/:id` | 404 `SOLICITUD_NO_ENCONTRADA` |

### G8. Reporte de viajes y facturación

**Verifica:** el reporte por flota: viajes completados y lo facturado (solo los cobros aprobados).

**Dónde:** local o deploy. **Rol:** `admin.flota@viajes.test`.

**Pasos:**
1. Hacer el viaje completo del caso 1, hasta «Cobrado».
2. En `/flota`, «Viajes y facturación». **Poné en «desde» y «hasta» el día de ese viaje** (hoy). Al abrir, viene el mes en curso, que también lo incluye.
3. Elegir un período sin viajes, por ejemplo un mes del año anterior.

**Se ve:**
- **con el día del viaje,** «Facturado» suma la tarifa final de ese viaje, y los viajes completados lo cuentan. Si en el entorno hubo otros viajes ese día, también suman.
  - **Solo un cobro `APROBADO` cuenta como facturado.** Los pendientes y los rechazados van en una nota, aparte, y no se suman. Si el cobro todavía no se aprobó (tarda unos 2 s), «Actualizar»;
- **con el período sin viajes,** «No hay viajes completados en ese período»;
- **`admin.flota2`** no ve ese viaje en su reporte.

**Por la API,** con el día del viaje. Reemplazá `AAAA-MM-DD` por esa fecha y `AAAA-MM-DD+1` por la del día siguiente, en hora de Argentina:

```http
GET {{base}}/viajes/flota/reporte?inicio=AAAA-MM-DDT00:00:00-03:00&fin=AAAA-MM-DD+1T00:00:00-03:00
Authorization: Bearer {{tokenFlota}}
```

Por ejemplo, para un viaje del 30/11/2026: `inicio=2026-11-30T00:00:00-03:00&fin=2026-12-01T00:00:00-03:00`.

**Lo que devuelve:**
- 200 con `viajesCompletados`, `facturadoCentavos` (solo los cobros aprobados) y `cobros`, con los aprobados, pendientes y rechazados por separado (cantidad y centavos);
- un período sin viajes da 200 con todo en cero;
- fechas sin zona horaria, `inicio` ≥ `fin` o más de 366 días dan 400 `VALIDACION`.

**Qué cuenta:** los viajes `COMPLETADA` cuya flota, guardada al aceptar, es la del token, dentro de `[inicio, fin)` según el inicio del viaje. Los viajes de antes de las zonas, sin flota guardada, no entran. El test: `services/dispatch/tests/integracion/reporte-flota.test.ts`.

## 5. Seguridad y errores

**Dónde:** local o deploy, salvo donde se aclara.

**Con los pedidos de la colección,** sección 9:

| Caso | Resultado |
|---|---|
| El chofer manda su ubicación con un `choferId` en el cuerpo | 400 `VALIDACION`: la posición es siempre la del token |
| Un pasajero manda una ubicación de chofer | 403 `ROL_NO_PERMITIDO` |
| Un chofer pide un viaje; el operador abre el stream de eventos; el pasajero pide el panel | 403 `ROL_NO_PERMITIDO` |
| Latitud 200, una clave de más (`__proto__`) o JSON mal formado | 400 `VALIDACION` o `JSON_INVALIDO` |
| Registrar un `admin` por el registro público | 400 `VALIDACION` |
| Sin token | 401 `NO_AUTENTICADO` |
| El admin de flota pide un viaje que no es suyo | 404 `SOLICITUD_NO_ENCONTRADA`, igual que uno inexistente |
| `/api/ubicacion/interno/candidatos` o `/api/viajes/metrics` por nginx | 404: lo interno no se publica |

**Los límites de cantidad:**

| Caso | Resultado |
|---|---|
| Un cuarto stream SSE del mismo usuario (el caso [1.3](#13-el-tiempo-real-a-la-vista) en cuatro terminales, o cuatro pestañas del mismo pasajero) | 429 `DEMASIADAS_CONEXIONES`: hay como mucho 3 por usuario |
| Más de 10 solicitudes de viaje del mismo pasajero en un minuto | 429 `DEMASIADOS_PEDIDOS`, con `Retry-After` |
| Un segundo viaje con uno activo | 409 `SOLICITUD_ACTIVA_EXISTENTE`. En pantalla: «Ya tenés un viaje en curso.» |
| Seis logins fallidos con el mismo email | 429 `DEMASIADOS_INTENTOS` ([caso S.2](#s2-credenciales-incorrectas-y-límite-de-intentos)) |

**En pantalla,** con la sesión del pasajero, abrir `/operador` en la URL: «Esta pantalla no es para tu rol», con «Ir a tu inicio». Lo mismo con el operador en `/operador/choferes` y con cualquier rol en la pantalla de otro.

**Un error en pantalla** muestra siempre el mensaje y su `requestId`, el mismo identificador que queda en el log ([caso 10.4](#104-un-error-y-su-log-por-el-requestid)). Si no hubo respuesta o el servidor falló, ofrece «Reintentar».

**La ubicación de un viaje ajeno** (6.4 y 6.8): la posición del chofer la recibe solo el pasajero de su viaje activo, y la del pasajero solo su chofer.
- **Para verlo:** durante el caso 1, abrir el stream SSE de otro pasajero (uno registrado para la prueba, como en el caso 3.3). No recibe ningún `DriverLocationUpdated`.
- **Los tests** (local): `services/dispatch/tests/integracion/posicion-chofer.test.ts` y `posicion-pasajero.test.ts`, con «nadie más la ve: ni el chofer, ni otro pasajero, ni otro chofer».

**Login:** demasiados intentos fallidos para el mismo email dan 429. Lo cubre `services/identity/tests/seguridad/limite-login.test.ts`.

## 6. Fallar cerrado: location detenido

**Verifica:** que, si location no responde, la solicitud falle con un error claro sin crear nada, y que el resto siga andando (3.7).

**Dónde:** solo local. **Rol:** pasajero.

**Pasos:**
1. `docker compose stop location`.
2. El pasajero pide un viaje (en pantalla, o la colección, sección 10).
3. Cualquier usuario entra.
4. `docker compose start location`.

**Se ve:**
- el pedido da **503 `UBICACION_NO_DISPONIBLE`**, y no se crea la solicitud. La pantalla muestra el mensaje con su `requestId`;
- el login da 200: identity y dispatch siguen;
- después del `start`, el pedido vuelve a andar, una vez que el chofer manda su ubicación de nuevo.

Con `docker compose pause location`, el 503 llega cuando vence el timeout de dispatch (1 s). Después, `docker compose unpause location`.

## 7. Concurrencia y carga

Todo en local, con lo que deja `npm run setup` (las bases `*_test`).

**Según el sistema operativo:**
- **Los tests de concurrencia** (la tabla de abajo) corren igual en macOS, Linux y Windows: son las mismas carreras de 6.3 y de la variante G, y verifican el dato final en Postgres.
- **Las pruebas con k6** (la carrera contra los contenedores y los 500 choferes) son scripts de PowerShell y las corrimos solo en Windows. En macOS o Linux, los resultados de esas corridas están en [docs/mediciones.md](mediciones.md), con los datos de cada una en [docs/mediciones/](mediciones), y las mostramos en vivo en la defensa.

**Los tests de concurrencia,** contra Postgres y Redis reales:

| Qué verifica | Comando | Qué tiene que dar |
|---|---|---|
| **50 aceptaciones simultáneas** sobre el mismo viaje (6.3) | `npm test -w @viajes/dispatch -- tests/concurrencia/asignacion-unica.test.ts` | Exactamente 1×200 y 49×409. Además: un chofer que acepta dos viajes a la vez gana uno; cancelar contra aceptar termina siempre cancelada y sin chofer bloqueado; un pasajero que pide 10 viajes a la vez obtiene uno |
| **Cancelación simultánea** con la aceptación, y tres cancelaciones a la vez | `npm test -w @viajes/dispatch -- tests/concurrencia/cancelaciones.test.ts` | Siempre uno de los dos estados documentados, nunca un chofer ocupado sin viaje |
| **Aceptar contra vencer** la oferta, y dos barridos a la vez | `npm test -w @viajes/dispatch -- tests/concurrencia/ofertas-vencidas.test.ts` | Un solo `OfferExpired` y una sola tanda nueva |
| **La carrera G** | `npm test -w @viajes/dispatch -- tests/concurrencia/flotas.test.ts` | Ver [G5](#g5-la-carrera-g-dos-administradores-superan-juntos-el-límite) |
| **Aceptar contra desactivar** al chofer o quitarle la zona a su flota | `npm test -w @viajes/dispatch -- tests/concurrencia/aceptar-vs-flota.test.ts` | En los dos órdenes, nunca un viaje asignado a un chofer no apto |
| **Todo junto** | `npm test` | Todos en verde |

El inventario de todas las carreras y qué test cubre cada una: [ADR 0012](adr/0012-inventario-carreras.md).

**La carrera de 6.3 contra el sistema en contenedores,** con k6 (PowerShell, en Windows):

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File carga/carrera.ps1 -Corrida 1
```

**Se ve:** en `docs/mediciones/<fecha>/carrera-1/resultado.json`:
- `ok: true`;
- 1×200 y 49×409 `SOLICITUD_NO_DISPONIBLE`;
- una sola asignación activa, la del ganador;
- el ganador y el pasajero liberados al cancelar.

Ya hay tres corridas en [docs/mediciones.md](mediciones.md#63--carrera-de-la-asignación-única-con-k6-contra-el-sistema-en-contenedores).

**500 choferes (6.6),** prueba corta de 30 s, en un Compose aparte que no toca el de desarrollo (PowerShell, en Windows):

```powershell
node carga/preparar.mjs
powershell -NoProfile -ExecutionPolicy Bypass -File carga/medir.ps1 -Estrategia ingenua -Corrida 1 -Medicion 30 -Calentamiento 5
powershell -NoProfile -ExecutionPolicy Bypass -File carga/medir.ps1 -Estrategia optimizada -Corrida 1 -Medicion 30 -Calentamiento 5
```

**Se ve:** cada corrida deja su carpeta en `docs/mediciones/<fecha>/` y, con la ingenua, el p95 de los pings en segundos; con la optimizada, en milisegundos. Las corridas completas y la conclusión están en [docs/mediciones.md](mediciones.md). Cómo se miden: [carga/README.md](../carga/README.md).

**Limitación de esta máquina:** el disco de Docker es mecánico, y eso adelanta la degradación del estrés a 16 viajes/s ([docs/mediciones.md](mediciones.md)).

## 8. End to end y CI

**Dónde:** local, con Docker.

```bash
npx -w @viajes/e2e playwright install chromium   # la primera vez
npm run e2e:levantar   # el Compose con ofertas de 6 s y la demo de flotas
npm run e2e
```

**Se ve:** los siete flujos en verde:
1. login por rol;
2. viaje completo con dos navegadores;
3. oferta que vence y pasa al siguiente chofer;
4. límite de la flota y aislamiento;
5. errores;
6. conducción simulada;
7. habilitación de choferes.

Para ver uno en el navegador: `npx -w @viajes/e2e playwright test 03-oferta-vence --headed`.

**Al terminar:** `npm run e2e:levantar` deja el Compose con la configuración de los tests. Para volver a la normal, `docker compose up -d`.

Los mismos flujos corren en el CI (job `e2e`), junto con `verificar` (lint, typecheck, tests y build) y `sast` (Semgrep): [docs/ci.md](ci.md).

## 9. Métricas y logs

**Dónde:** solo local. `/metrics` no se publica por nginx.

En macOS o Linux (bash o zsh), desde la raíz del repo:

```bash
curl -s -H "Authorization: Bearer $(grep '^METRICAS_TOKEN=' .env | cut -d= -f2)" http://localhost:3005/metrics
docker compose logs dispatch --tail 20
```

En Windows (PowerShell):

```powershell
curl.exe -H "Authorization: Bearer <METRICAS_TOKEN del .env>" http://localhost:3005/metrics
docker compose logs dispatch --tail 20
```

**Se ve:**
- **en `/metrics` de dispatch:** `dispatch_solicitudes_total`, `dispatch_asignaciones_total`, `dispatch_ofertas_vencidas_total` (sube con el caso 3.2), `dispatch_tiempo_hasta_asignacion_seconds` y el lag del event loop;
- **en el log,** una línea JSON por pedido, con el mismo `requestId` que devuelve un error.

Grafana Cloud: [docs/observabilidad.md](observabilidad.md).

## 10. Requisitos comunes del enunciado

Lo que pide la sección 4 del enunciado y no depende de un rol ni de una pantalla: la configuración, el arranque y el apagado, los errores y los tests. Son las comprobaciones de la autoevaluación (10.6).

**Dónde:** solo local, con el sistema levantado según el [README](../README.md#levantar-el-sistema-desde-un-clon-limpio). Los comandos son los mismos en macOS, Linux y Windows, salvo donde se aclara. En PowerShell, `curl` se escribe `curl.exe`.

### 10.1 Falta una variable de entorno

**Verifica:** que la configuración se valide al arrancar, y que el proceso nombre la variable y no arranque a medias (bloque 3).

```bash
docker compose run --rm --no-deps -e JWKS_URL= dispatch
echo $?            # en PowerShell: $LASTEXITCODE
```

**Se ve:**
- `[config] variable JWKS_URL: Invalid URL`, y el proceso termina;
- el código de salida es 1.

Es un contenedor aparte, de un solo uso: el dispatch que está corriendo no se toca. Con cualquier otra variable obligatoria pasa lo mismo, y el mensaje la nombra. El esquema está en `services/dispatch/src/config/index.ts`, y lo aplica `cargarConfig` (`packages/platform/src/config.ts`).

### 10.2 `/health` y `/ready` no responden lo mismo

**Verifica:** que `/health` diga que el proceso está vivo, y `/ready`, que puede atender pedidos (bloque 3).

Se leen en el puerto del servicio, porque nginx no publica `/ready`: 3005 es dispatch, 3001 identity y 3004 location.

```bash
curl -s http://localhost:3005/health
curl -s http://localhost:3005/ready
docker compose pause redis
curl -s -i http://localhost:3005/ready
curl -s http://localhost:3005/health
docker compose unpause redis
```

**Se ve:**

| Pedido | Con todo arriba | Con Redis pausado |
|---|---|---|
| `/health` | 200 `{"estado":"ok"}` | El mismo 200: el proceso sigue vivo |
| `/ready` | 200 `{"estado":"listo","chequeos":{"postgres":"ok","migraciones":"ok","redis":"ok"}}` | **503** `{"estado":"no_listo", …, "redis":"Command timed out"}`, en 1 s |

**Dejar listo:** `docker compose unpause redis`. `/ready` vuelve a 200.

### 10.3 SIGTERM durante un pedido lento

**Verifica:** el apagado ordenado: deja de aceptar conexiones, termina el pedido en curso, cierra los recursos y recién entonces sale (bloque 3).

**Dónde:** macOS, Linux o WSL. En Windows no existe SIGTERM (Node termina el proceso sin avisarle), y el script lo dice.

```bash
npm run demo:apagado
```

No necesita nada levantado, ni choca con el sistema que está corriendo: levanta un dispatch propio en el puerto 3195, sin base ni Redis, con un mapa simulado que tarda 4 s. Le pide una estimación y, 1 s después, le manda SIGTERM.

**Se ve,** en unos 5 s:

```
pido una estimación (el mapa simulado tarda 4 s)
mando SIGTERM a dispatch
  dispatch: apagado: dejo de aceptar conexiones y drenando pedidos (SIGTERM)
conexión nueva después de la señal: rechazada: dispatch ya no acepta conexiones
el pedido lento terminó: 200 en … s (tarifa … centavos)
  dispatch: apagado: pedidos drenados, cerrando recursos
  dispatch: apagado: listo
dispatch salió con código 0

OK: el pedido en curso terminó antes de salir, y el proceso salió limpio.
```

### 10.4 Un error y su log, por el `requestId`

**Verifica:** que la respuesta de error tenga el formato único, sin detalles internos, y que el log del pedido se encuentre por el mismo identificador (bloque 4).

```bash
curl -s http://localhost:8080/api/viajes/historial
docker compose logs dispatch --since 5m | grep <requestId de la respuesta>
```

En PowerShell, el filtro es `| Select-String <requestId>`.

**Se ve:**
- **la respuesta:** 401 `{"error":{"code":"NO_AUTENTICADO","message":"Falta el token","requestId":"…"}}`. Sin stack trace ni mensajes de la base;
- **el log:** una línea JSON con el mismo `requestId`, el método, la ruta, el estado (401) y la duración.

Un error 500 tampoco muestra detalles: lo cubre `services/dispatch/tests/seguridad/log-pedidos.test.ts`, con «un error 500: la respuesta no tiene detalles y el log se relaciona por requestId».

### 10.5 El dominio, sin base ni HTTP

**Verifica:** que las reglas del negocio se prueben sin levantar Express ni la base, y que el dominio no importe infraestructura (bloques 2 y 8).

```bash
npm run test:dominio -w @viajes/dispatch     # también -w @viajes/identity y -w @viajes/location
npm run lint
```

**Se ve:**
- los tests de dominio en verde, en segundos: usan los adaptadores en memoria y no tocan Postgres ni Redis;
- el lint sin errores. La regla está en `eslint.config.js`: un archivo de `services/*/src/dominio/` que importe Express, Prisma, Redis o algo de `infra/` hace fallar `npm run lint`. Para verlo, agregá `import express from 'express';` en un archivo del dominio y volvé a correrlo.

### 10.6 Los tests de seguridad

**Verifica:** los tests que pide el bloque 5.

```bash
npm test -w @viajes/dispatch -- tests/seguridad
npm test -w @viajes/identity -- tests/seguridad
npm test -w @viajes/location -- tests/seguridad
npm audit --audit-level=high
```

| Qué pide el enunciado | Dónde está |
|---|---|
| Un recurso ajeno, cambiando el id: 404 | `services/dispatch/tests/seguridad/http.test.ts` («leer la solicitud de otro pasajero → 404», «aceptar la oferta de otro chofer → 404») y `tests/seguridad/flotas.test.ts` |
| Prototype pollution (`__proto__`) | `tests/seguridad/http.test.ts` de los tres servicios: 400, y el objeto no se contamina. Las claves no declaradas se rechazan por lista blanca (`strictObject`), no por una lista negra |
| Inyección SQL | `services/dispatch/tests/seguridad/http.test.ts`: la búsqueda del panel va parametrizada, y un id que no es uuid no llega al SQL |
| Límite de tasa: 429 con `RateLimit-*` y `Retry-After` | `services/identity/tests/seguridad/limite-login.test.ts` (el login) y `services/dispatch/tests/seguridad/limite-tasa.test.ts` (las solicitudes) |
| Idempotencia | `services/dispatch/tests/seguridad/idempotencia.test.ts` y `tests/concurrencia/idempotencia.test.ts` |
| Dependencias | `npm audit --audit-level=high` termina sin vulnerabilidades altas ni críticas. Corre en el CI en cada PR |

A mano, los mismos casos están en el [caso 5](#5-seguridad-y-errores).

## 11. En el celular y como aplicación instalada

**Verifica:** que las pantallas del pasajero y del chofer estén pensadas para el celular, y que la aplicación se pueda instalar (PWA).

**Dónde:** local o deploy. Desde un celular de verdad, el deploy: hace falta HTTPS.

**Roles:** pasajero y chofer.

**En el navegador de la computadora:**
1. Abrir `/pasajero` y achicar la ventana, o usar la vista de celular de las herramientas del navegador (en Chrome, Cmd+Option+I en macOS o F12 en Windows, y el ícono del celular).
2. Agrandarla de nuevo, a más de 960 px de ancho.

**Se ve:**
- **angosta:** el mapa arriba, fijo; la hoja del viaje sube por encima al desplazarse; el menú baja a una barra al pie;
- **ancha:** el mapa a la izquierda y la hoja al costado, con el menú arriba.

**Instalarla** (el nombre exacto de cada opción cambia con el idioma y la versión del navegador):

| Dónde | Cómo |
|---|---|
| Chrome o Edge, en macOS o Windows | El ícono de instalar, a la derecha de la barra de direcciones, o el menú → «Instalar Viajes» |
| Safari, en macOS | Archivo → «Agregar al Dock» |
| iPhone (Safari) | Compartir → «Agregar a inicio» |
| Android (Chrome) | Menú → «Instalar aplicación» |

**Se ve:** «Viajes» se abre en su propia ventana, sin la barra del navegador, con su ícono. Anda igual que en la pestaña: pide el login y sigue el viaje en vivo.

**Límite conocido:** una aplicación web no envía la ubicación con la pantalla apagada o en segundo plano, sobre todo en iPhone. Para la demo alcanza; el detalle está en [docs/web.md](web.md#diseño-y-pwa).

## Dejar el entorno listo para la próxima prueba

| Si quedó… | Qué hacer |
|---|---|
| Un viaje activo de un pasajero | El operador lo cancela con motivo en `/operador` |
| El chofer no disponible o con la pestaña cerrada | Abrir `/chofer` y «Ponerme disponible» |
| Choferes activados en una prueba | «Desactivar» en `/flota` |
| El límite de una flota cambiado | `PUT /viajes/admin/flotas/:id` con el `nombre` y el `maxActivos` que devolvía `GET /flota` antes de la prueba ([G4](#g4-activación-y-el-límite)) |
| La tarifa cambiada | `PUT /viajes/admin/tarifas` con los valores anotados |
| Un chofer deshabilitado ([G3](#g3-habilitación-por-el-admin-de-la-plataforma)) | «Habilitar» en `/operador/choferes` y «Activar» en `/flota`. Si es el chofer del seed, en local alcanza con `npm run demo:flotas` |
| `PAGOS_RECHAZAR_DESDE_CENTAVOS` con un valor ([caso 2.7](#27-el-cobro)) | Vaciarla en el `.env` y `docker compose up -d dispatch` |
| Una cuenta bloqueada por intentos de login ([caso S.2](#s2-credenciales-incorrectas-y-límite-de-intentos)) | Esperar 15 minutos |
| Zonas o flotas cambiadas (local) | `npm run demo:flotas` |
| `location` detenido o pausado | `docker compose start location` o `unpause location` |
| Redis pausado ([caso 10.2](#102-health-y-ready-no-responden-lo-mismo)) | `docker compose unpause redis` |
| El Compose con la configuración del e2e | `docker compose up -d` |
