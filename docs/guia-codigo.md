# Guía de código

Para estudiar el código en equipo, empezando de cero. Cada flujo dice dónde empieza (la pantalla o el endpoint), qué servicio lo atiende, el archivo y la función que aplica la regla, qué datos usa o modifica, y qué test lo comprueba.

**Los números de línea** son los de `main` al 29/11/2026: si cambian, buscá la función por su nombre. Para probar todo esto con la aplicación andando, está la [guía de pruebas](guia-pruebas.md).

## Cómo leer el código

### Tres servicios, y nginx adelante

| Servicio | Qué hace | Su base |
|---|---|---|
| [`services/identity`](../services/identity) | Cuentas, login y tokens | `identity` |
| [`services/dispatch`](../services/dispatch) | Viajes, ofertas, asignación, tarifas, cobro, flotas, zonas y el tiempo real | `dispatch` (con PostGIS) |
| [`services/location`](../services/location) | Dónde está cada chofer, quién está cerca y el historial | `location` |

- **El navegador habla solo con nginx** (`infra/web`), que reparte por prefijo: `/api/identity/`, `/api/viajes/` y `/api/ubicacion/`.
- **Entre servicios** se habla por HTTP interno, con un token de servicio, y por Redis. Ningún servicio lee la base de otro.
- **Por qué tres:** [ADR 0006](adr/0006-tres-microservicios.md).

### Adentro de cada servicio: dominio e infraestructura

Arquitectura hexagonal: **las reglas del negocio no saben nada de Express, Prisma ni Redis**.

| Carpeta | Qué hay | Ejemplo en dispatch |
|---|---|---|
| `src/dominio/entidades` | Las cosas del negocio y sus reglas | `SolicitudViaje` sabe a qué estados puede pasar |
| `src/dominio/casos-uso` | Cada acción, de punta a punta | `crearSolicitud`, `aceptarOferta` |
| `src/dominio/puertos` | Interfaces de lo que el dominio necesita de afuera | el repositorio, el buscador de candidatos, los mapas, los pagos |
| `src/infra/http` | Las rutas de Express: validan y llaman al caso de uso | `rutas.ts`, `rutas-flotas.ts` |
| `src/infra/db` | Prisma y el SQL de los locks | `repositorio-prisma.ts`, `flotas-prisma.ts` |
| `src/infra/externos` | Adaptadores hacia otros servicios, siempre con timeout | location, identity, OSRM, pagos simulado |
| `src/composicion.ts` | Elige qué adaptador va en cada puerto | memoria o Postgres, OSRM o simulado |
| `src/servidor.ts` | Arranca HTTP y los barridos periódicos | ofertas vencidas, relay de eventos, cobros |

Una regla de ESLint impide que el dominio importe infraestructura. Por eso los tests de dominio corren en memoria, sin Docker.

**Lo compartido:**
- [`packages/contracts`](../packages/contracts/src): la forma de cada pedido, respuesta y evento, en Zod. Los usan los servicios y el frontend;
- [`packages/platform`](../packages/platform/src): arrancar Express, verificar tokens, idempotencia, límites de tasa, logs, métricas, barridos y apagado ordenado.

### Cómo seguir un pedido

1. **La ruta,** en `src/infra/http/rutas.ts`: el rol (`requerirRol`), la validación (`validar`) y la idempotencia.
2. **El caso de uso** que llama, en `src/dominio/casos-uso/`.
3. **Lo que el caso de uso pide al repositorio** (`deps.repo…`), implementado en `src/infra/db/`.
4. **Los tests,** en `tests/`: `dominio` (en memoria), `integracion` (Postgres y Redis reales), `concurrencia` (pedidos a la vez) y `seguridad` (401, 403 y validación).

## Los flujos

### 1. Login y token

| | |
|---|---|
| **Empieza en** | `/login` · `POST /api/identity/login` |
| **Servicio** | identity |
| **Regla** | [`iniciarSesion`](../services/identity/src/dominio/casos-uso/iniciar-sesion.ts#L11): verifica la contraseña (argon2id) y arma la sesión con [`armarSesion`](../services/identity/src/dominio/casos-uso/sesion.ts#L16) |
| **Datos** | Lee el usuario; crea un refresh token. El JWT lleva `sub`, `rol` y, para el `admin_flota`, `fleetId` |
| **Test** | [`tests/integracion/registro-login.test.ts`](../services/identity/tests/integracion/registro-login.test.ts), [`tests/seguridad/limite-login.test.ts`](../services/identity/tests/seguridad/limite-login.test.ts) |

**En simple:** identity firma el token con su clave privada (RS256). dispatch y location bajan una vez la clave pública (`/.well-known/jwks.json`) y verifican la firma solos, sin preguntarle a identity en cada pedido.

**Una regla para todo el sistema:** quién hace el pedido sale siempre del token, nunca del cuerpo. Decisión: [ADR 0003](adr/0003-jwt-autorizacion-recurso.md).

### 2. La ubicación del chofer

| | |
|---|---|
| **Empieza en** | `/chofer` (cada 1 s en la simulada, 5 s en GPS o manual) · `POST /api/ubicacion/ubicaciones` ([`rutas.ts:30`](../services/location/src/infra/http/rutas.ts#L30)) |
| **Servicio** | location |
| **Regla** | [`registrarUbicacion`](../services/location/src/dominio/casos-uso/index.ts#L51); en la versión optimizada, [`RepositorioGeo.guardar`](../services/location/src/infra/redis/repositorio-geo.ts#L83) |
| **Datos** | Redis: el índice geográfico (`GEOADD`) con la posición vigente, la cola del historial y un aviso por Pub/Sub para el tiempo real. Postgres: el historial, escrito en lotes |
| **Test** | [`tests/integracion/optimizada.test.ts`](../services/location/tests/integracion/optimizada.test.ts), [`ingenua.test.ts`](../services/location/tests/integracion/ingenua.test.ts), [`equivalencia.test.ts`](../services/location/tests/integracion/equivalencia.test.ts) |

**En simple:** es la tarea pesada de 6.6, con 500 choferes mandando su posición.
- **La versión ingenua** hace un `INSERT` por ping y espera cada commit: con esa carga, Postgres no da abasto.
- **La optimizada** guarda la posición vigente en Redis y el historial en una cola que se escribe en lotes.
- **Una posición vale 30 s:** si el chofer deja de mandar, deja de ser candidato.

Decisión: [ADR 0005](adr/0005-tarea-pesada.md). Las mediciones: [mediciones.md](mediciones.md).

### 3. Estimación y tarifa

| | |
|---|---|
| **Empieza en** | `/pasajero`, al elegir el destino · `GET /api/viajes/tarifas/estimacion` ([`rutas.ts:91`](../services/dispatch/src/infra/http/rutas.ts#L91)) |
| **Servicio** | dispatch (con OSRM para la ruta) |
| **Regla** | [`estimarTarifa`](../services/dispatch/src/dominio/casos-uso/estimar-tarifa.ts#L50) usa [`calcularTarifa`](../services/dispatch/src/dominio/tarifas/calculo.ts#L49) (la fórmula, abajo) |
| **Datos** | Lee la tarifa vigente (cacheada en Redis) y la ruta. No escribe nada |
| **Test** | [`tests/dominio/tarifas.test.ts`](../services/dispatch/tests/dominio/tarifas.test.ts) (distancia cero, redondeo y máximo), [`estimar-tarifa.test.ts`](../services/dispatch/tests/dominio/estimar-tarifa.test.ts), [`tests/integracion/tarifa-final-cobro.test.ts`](../services/dispatch/tests/integracion/tarifa-final-cobro.test.ts) |

**La fórmula**, en centavos:

```
recorrido = redondeo( metros / 1000 × centavosPorKm  +  segundos / 60 × centavosPorMinuto )
total     = max( minimoCentavos, bajadaCentavos + recorrido )
```

- **Los metros pasan a kilómetros y los segundos a minutos,** porque los precios son por km y por minuto.
- **Un solo redondeo,** sobre el importe del recorrido, a centavo entero y mitad hacia arriba. Distancia y tiempo se suman antes de redondear: redondear cada parte por separado podría sumar un centavo de más, y hay un test para eso.
- **Todo en enteros** (`BigInt`): no hay coma flotante en ningún paso.

**En simple:**
- **La misma función** calcula la estimación y la tarifa final.
- **El viaje conserva su versión tarifaria:** la solicitud guarda la versión con la que se estimó, y la final se calcula con esa misma. Si el admin cambia la tarifa en el medio, ese viaje no cambia de precios.
- **El importe final puede variar** igual: se calcula con la **duración real** del viaje (de «Inició el viaje» a «Finalizar») y la distancia de la estimación. Si cambia, la respuesta lo explica en `motivosDiferencia` (`DURACION`).
- **Un viaje de más de 100 km** se rechaza al estimar y al pedir (`exigirDentroDeRango`). La tarifa final, en cambio, no rechaza por largo: al finalizar se calcula la tarifa y queda un cobro **`PENDIENTE`**, que el barrido de cobros después aprueba (`APROBADO`) o rechaza (`RECHAZADO`) ([flujo 7](#7-avanzar-el-viaje-tarifa-final-y-cobro)).

Más: [tarifas.md](tarifas.md).

### 4. Pedir un viaje y ofrecerlo

| | |
|---|---|
| **Empieza en** | «Pedir viaje» · `POST /api/viajes/solicitudes` ([`rutas.ts:84`](../services/dispatch/src/infra/http/rutas.ts#L84)) |
| **Servicio** | dispatch (le pregunta a location) |
| **Regla** | [`crearSolicitud`](../services/dispatch/src/dominio/casos-uso/crear-solicitud.ts#L14) → [`buscarAptos`](../services/dispatch/src/dominio/casos-uso/buscar-aptos.ts#L35) → [`ofrecerACandidatos`](../services/dispatch/src/dominio/casos-uso/ofrecer.ts#L9) |
| **Datos** | Crea la solicitud (`ride_requests`, `BUSCANDO`, con la zona y la tarifa estimada), las ofertas (`offers`, a 3 choferes, vencen en 15 s) y los eventos en el `outbox` |
| **Test** | [`tests/integracion/flujo.test.ts`](../services/dispatch/tests/integracion/flujo.test.ts), [`tests/dominio/zonas-busqueda.test.ts`](../services/dispatch/tests/dominio/zonas-busqueda.test.ts), «un pasajero que pide 10 viajes a la vez obtiene uno solo» en [`asignacion-unica.test.ts:131`](../services/dispatch/tests/concurrencia/asignacion-unica.test.ts#L131) |

**En simple, en orden:**
1. **La zona del origen.** Si no está en ninguna, 422 y no se crea nada.
2. **La estimación.** Si el servicio de mapas no responde, 503: no hay viaje sin precio.
3. **Los candidatos, fuera de la transacción:** le pide a location los choferes cercanos (con timeout de 1 s) y los filtra en su base. Quedan los habilitados, activos, disponibles, sin viaje y de una flota que opera en esa zona. Si no alcanzan, pide más: 10, 20, 40… hasta 100.
4. **Una sola transacción:** guarda la solicitud, las ofertas y los eventos. O se guarda todo, o nada.

Si no hay ningún apto, la solicitud queda `SIN_CHOFERES`.

### 5. La oferta que vence

| | |
|---|---|
| **Empieza en** | Nadie: es un barrido cada 2 s ([`servidor.ts:8`](../services/dispatch/src/servidor.ts#L8)) |
| **Servicio** | dispatch |
| **Regla** | [`vencerOfertas`](../services/dispatch/src/dominio/casos-uso/vencer-ofertas.ts#L11) |
| **Datos** | Marca las ofertas `VENCIDA`, emite `OfferExpired` y ofrece a los siguientes candidatos; si no quedan, `SIN_CHOFERES` |
| **Test** | [`tests/concurrencia/ofertas-vencidas.test.ts`](../services/dispatch/tests/concurrencia/ofertas-vencidas.test.ts): aceptar contra vencer, en los dos órdenes, y dos barridos a la vez |

**En simple:** el vencimiento lo decide el servidor con su reloj. Aunque el chofer haya cerrado la aplicación, la oferta vence igual. Decisión: [ADR 0011](adr/0011-vencimiento-ofertas.md).

### 6. Aceptar: la asignación única (6.3)

| | |
|---|---|
| **Empieza en** | «Aceptar» en `/chofer` · `POST /api/viajes/ofertas/:id/aceptar` ([`rutas.ts:220`](../services/dispatch/src/infra/http/rutas.ts#L220)) |
| **Servicio** | dispatch |
| **Regla** | [`aceptarOferta`](../services/dispatch/src/dominio/casos-uso/aceptar-oferta.ts#L28), con el lock de la solicitud en [`obtenerSolicitudParaActualizar`](../services/dispatch/src/infra/db/repositorio-prisma.ts#L240) y la reserva del chofer en [`reservarChofer`](../services/dispatch/src/infra/db/repositorio-prisma.ts#L307) |
| **Datos** | La solicitud pasa a `ASIGNADO` con el chofer y su flota (`fleet_id`); una fila en `driver_active_assignment`; las otras ofertas, `CANCELADA`; el evento `TripAssigned` |
| **Test** | [`asignacion-unica.test.ts:43`](../services/dispatch/tests/concurrencia/asignacion-unica.test.ts#L43) (50 aceptaciones: 1×200 y 49×409), [`:72`](../services/dispatch/tests/concurrencia/asignacion-unica.test.ts#L72) (un chofer, dos viajes) y [`:92`](../services/dispatch/tests/concurrencia/asignacion-unica.test.ts#L92) (cancelar contra aceptar) |

**En simple:** dos recursos limitados, el viaje y el chofer, cada uno con su protección.

1. **El viaje:** `SELECT … FOR UPDATE` de la solicitud. Las aceptaciones del mismo viaje pasan de a una; la primera lo asigna, y las demás lo ven `ASIGNADO` y reciben 409 `SOLICITUD_NO_DISPONIBLE`.
2. **El chofer:** antes de asignar, se vuelve a verificar que siga apto (`FOR SHARE` del chofer y de la zona de su flota).
3. **La reserva del chofer:** un `INSERT` en `driver_active_assignment`, con el chofer como clave única. Si ya tiene un viaje, no entra: un chofer nunca queda con dos.

**El orden de los locks** es siempre solicitud → chofer → zona, así no hay interbloqueo.

Decisión: [ADR 0004](adr/0004-asignacion-unica.md). Con k6 contra los contenedores: `carga/carrera.ps1`.

### 7. Avanzar el viaje, tarifa final y cobro

| | |
|---|---|
| **Empieza en** | «Voy en camino», «Inició el viaje» y «Finalizar» · `POST /solicitudes/:id/en-camino`, `/iniciar` y `/finalizar` |
| **Servicio** | dispatch |
| **Regla** | [`marcarEnCamino`, `iniciarViaje` y `finalizarViaje`](../services/dispatch/src/dominio/casos-uso/avanzar-viaje.ts#L36); las transiciones, en la entidad ([`SolicitudViaje.finalizar`](../services/dispatch/src/dominio/entidades/solicitud-viaje.ts#L246)); el cobro, en [`cobrarPendientes`](../services/dispatch/src/dominio/casos-uso/cobrar.ts#L84), otro barrido |
| **Datos** | El estado (`EN_CAMINO`, `EN_CURSO`, `COMPLETADA`), la tarifa final, la liberación del chofer, un cobro `PENDIENTE` → `APROBADO` o `RECHAZADO` (`payments`) y sus eventos |
| **Test** | [`asignacion-unica.test.ts:175`](../services/dispatch/tests/concurrencia/asignacion-unica.test.ts#L175) (20 finalizaciones: una sola gana), [`tests/concurrencia/cobro.test.ts`](../services/dispatch/tests/concurrencia/cobro.test.ts), [`tests/integracion/tarifa-final-cobro.test.ts`](../services/dispatch/tests/integracion/tarifa-final-cobro.test.ts) |

**En simple:**
- **Solo el chofer asignado** puede avanzar el viaje, y solo al estado siguiente. Repetir un paso da 409 `TRANSICION_INVALIDA`.
- **Al finalizar,** se calcula la tarifa final con la versión tarifaria guardada en la solicitud, la distancia de la estimación y la **duración real**, y se libera al chofer. Por eso el importe final puede ser distinto del estimado ([flujo 3](#3-estimación-y-tarifa)).
- **El cobro** lo hace un barrido contra un proveedor simulado. Si no contesta, queda `PENDIENTE` y se reintenta con la misma clave: nunca se cobra dos veces.
- **Solo un cobro `APROBADO` cuenta como pagado.** Uno `PENDIENTE` todavía no se resolvió y uno `RECHAZADO` no se cobró. El reporte de la flota factura solo los aprobados ([flujo 11.4](#114-reporte-de-la-flota)).

### 8. Cancelar

| | |
|---|---|
| **Empieza en** | «Cancelar viaje» (pasajero), la fila del panel (operador) · `POST /solicitudes/:id/cancelar` ([`rutas.ts:166`](../services/dispatch/src/infra/http/rutas.ts#L166)) |
| **Servicio** | dispatch |
| **Regla** | [`cancelarSolicitud`](../services/dispatch/src/dominio/casos-uso/cancelar-solicitud.ts#L26) y [`SolicitudViaje.cancelar`](../services/dispatch/src/dominio/entidades/solicitud-viaje.ts#L275) |
| **Datos** | El estado (`CANCELADO_PASAJERO`, `CANCELADO_CHOFER` o `CANCELADO_OPERADOR`), el motivo, la liberación del chofer y `RideCancelled` |
| **Test** | [`tests/concurrencia/cancelaciones.test.ts`](../services/dispatch/tests/concurrencia/cancelaciones.test.ts): aceptar contra cancelar, tres que cancelan a la vez, y «en camino» contra cancelar |

**En simple:**
- el pasajero cancela hasta `EN_CAMINO`;
- el chofer, en `ASIGNADO` o `EN_CAMINO`;
- el operador, cualquier viaje activo, con un motivo obligatorio.

Si alguien cancela mientras un chofer acepta, el lock de la solicitud los ordena. El resultado es siempre uno de dos estados documentados, nunca un chofer ocupado sin viaje.

### 9. Tiempo real: eventos y posición en vivo

| | |
|---|---|
| **Empieza en** | Las pantallas de pasajero y chofer abren `GET /api/viajes/eventos` ([`rutas.ts:78`](../services/dispatch/src/infra/http/rutas.ts#L78)) |
| **Servicio** | dispatch (y location publica las posiciones) |
| **Regla** | [`relayOutboxPrisma`](../services/dispatch/src/infra/tiempo-real/outbox-prisma.ts#L29) (cada 100 ms), [`sse.ts`](../services/dispatch/src/infra/tiempo-real/sse.ts) (el stream y `Last-Event-ID`), [`Seguimiento`](../services/dispatch/src/infra/tiempo-real/seguimiento.ts#L45) (a quién seguir) |
| **Datos** | La tabla `outbox` (cada evento, con su `seq`); los canales de Redis Pub/Sub por usuario y por posición |
| **Test** | [`tests/integracion/tiempo-real.test.ts`](../services/dispatch/tests/integracion/tiempo-real.test.ts), [`posicion-chofer.test.ts`](../services/dispatch/tests/integracion/posicion-chofer.test.ts) (incluido «nadie más la ve»), [`tests/concurrencia/relay.test.ts`](../services/dispatch/tests/concurrencia/relay.test.ts) |

**En simple, el camino de un evento:**
1. Cada cambio de estado anota su evento en el `outbox`, **en la misma transacción**.
2. El relay toma los nuevos, los publica en Redis y los marca publicados.
3. Cada stream SSE abierto está suscripto al canal de su usuario y le pasa el evento.

**Al reconectar:** el cliente manda `Last-Event-ID`, el `seq` del último evento que recibió. dispatch repone del `outbox` los **eventos persistidos del viaje** que tienen un `seq` mayor, sin repetidos, y después sigue con los nuevos. Así se recupera, por ejemplo, un `TripStarted` que ocurrió con el stream cortado.

**La posición en vivo** no pasa por el `outbox`:
- location publica cada ping en Redis, y dispatch se lo reenvía solo al pasajero del viaje activo de ese chofer (`DriverLocationUpdated`); la del pasajero, solo a su chofer;
- va **sin `id:`**: no se guarda, no se repone con `Last-Event-ID` y no mueve el último id del cliente. La que se perdió no vuelve, y la próxima llega con el siguiente ping;
- la pantalla, además, relee el estado del viaje al reconectar: la base es la fuente de verdad, y el stream solo avisa.

Decisión: [ADR 0007](adr/0007-tiempo-real-sse.md). Más: [eventos.md](eventos.md).

### 10. Idempotencia

| | |
|---|---|
| **Empieza en** | Las escrituras de dispatch (todo `POST` y `PUT` bajo `/api/viajes/`) y `POST /api/identity/registro`, con el encabezado `Idempotency-Key` |
| **Dónde** | [`packages/platform/src/idempotencia.ts`](../packages/platform/src/idempotencia.ts#L138) (`crearIdempotencia`) y [`idempotencia-sql.ts`](../packages/platform/src/idempotencia-sql.ts#L42) (`registrarIdempotenciaEnTransaccion`) |
| **Datos** | Un cerrojo en Redis mientras el pedido está en curso, y la respuesta guardada en `idempotency_keys`, en la misma transacción que el efecto |
| **Test** | [`tests/concurrencia/idempotencia.test.ts`](../services/dispatch/tests/concurrencia/idempotencia.test.ts), [`cerrojo-idempotencia.test.ts`](../services/dispatch/tests/concurrencia/cerrojo-idempotencia.test.ts), [`tests/seguridad/idempotencia.test.ts`](../services/dispatch/tests/seguridad/idempotencia.test.ts), y en identity [`registro-idempotente.test.ts`](../services/identity/tests/integracion/registro-idempotente.test.ts) |

**Dónde no va:** el login, el refresh y el logout de identity, y las posiciones de location (`POST /api/ubicacion/ubicaciones`). Una posición repetida no tiene efecto que proteger ([docs/api.md](api.md#idempotency-key)).

**En simple:**
- si la red se corta y el navegador reintenta con la misma clave, el servidor devuelve la respuesta guardada (`Idempotent-Replayed: true`) en lugar de repetir la acción;
- la misma clave con otro cuerpo da 422;
- un duplicado en curso da 409.

Decisión: [ADR 0010](adr/0010-idempotencia.md).

### 11. Variante G: flotas y zonas

#### 11.1 El cupo de la flota y la carrera G

| | |
|---|---|
| **Empieza en** | «Activar» en `/flota` · `POST /api/viajes/flota/choferes/:id/activar` |
| **Servicio** | dispatch |
| **Regla** | [`activarChofer`](../services/dispatch/src/dominio/casos-uso/flotas.ts#L213) y, en la base, [`ocuparCupo`](../services/dispatch/src/infra/db/flotas-prisma.ts#L111) |
| **Datos** | `fleets.active_count` (el contador) y `drivers.active` |
| **Test** | [`tests/concurrencia/flotas.test.ts:56`](../services/dispatch/tests/concurrencia/flotas.test.ts#L56) (50 activaciones con límite 10: quedan 10) |

**En simple:**
1. **Se bloquea al chofer** (`SELECT … FOR UPDATE`): dos pedidos sobre el mismo chofer no ocupan dos cupos.
2. **Comparar y sumar en una sola sentencia:**

   ```sql
   UPDATE fleets SET active_count = active_count + 1
   WHERE id = $1 AND active_count < max_active
   RETURNING active_count
   ```

   Si dos administradores activan a la vez, Postgres pone al segundo a esperar y vuelve a evaluar el `WHERE` con el valor nuevo. Si no devuelve filas, la flota está llena: 409 `LIMITE_FLOTA_ALCANZADO`.
3. **La red de seguridad:** un `CHECK` en la base impide un contador por encima del límite.

Decisión: [ADR 0009](adr/0009-limite-flota.md). Cada protección se sacó a propósito y su test falló: [flotas.md](flotas.md#cómo-se-sabe-que-el-test-detecta-la-falta-de-la-protección).

#### 11.2 Alta, habilitación y aislamiento

| | |
|---|---|
| **Empieza en** | El alta en `/flota` (`POST /flota/choferes`); «Habilitar» en `/operador/choferes` (`POST /admin/choferes/:id/habilitar`) |
| **Servicio** | dispatch (le pregunta a identity si la cuenta es de un chofer) |
| **Regla** | [`dominio/casos-uso/flotas.ts`](../services/dispatch/src/dominio/casos-uso/flotas.ts): cada operación lee al chofer y exige que sea de la flota del token |
| **Datos** | `drivers` (con el vehículo, `approved`, `active`, `available`) |
| **Test** | [`tests/integracion/flotas.test.ts`](../services/dispatch/tests/integracion/flotas.test.ts) (aislamiento: 404 idéntico al de un chofer inexistente), [`tests/seguridad/flotas.test.ts`](../services/dispatch/tests/seguridad/flotas.test.ts) |

**En simple:** la flota sale del `fleetId` del token, nunca del pedido. Un chofer de otra flota responde 404, como si no existiera.

#### 11.3 Zonas y el filtro de candidatos

| | |
|---|---|
| **Empieza en** | `PUT /api/viajes/admin/zonas/:id` y `PUT /admin/flotas/:id/zonas` (admin); se usan en cada solicitud |
| **Servicio** | dispatch, con PostGIS |
| **Regla** | [`zonaDelPunto`](../services/dispatch/src/infra/db/repositorio-prisma.ts#L184) (`ST_Covers`), [`buscarAptos`](../services/dispatch/src/dominio/casos-uso/buscar-aptos.ts#L35) y el filtro de `ElegibilidadPrisma` ([`zonas-prisma.ts`](../services/dispatch/src/infra/db/zonas-prisma.ts)); el caché de zonas, en [`infra/zonas/`](../services/dispatch/src/infra/zonas) |
| **Datos** | `zones` (polígonos), `fleet_zones` (qué flota opera dónde), `ride_requests.zone_id` y `fleet_id` |
| **Test** | [`tests/integracion/zonas.test.ts`](../services/dispatch/tests/integracion/zonas.test.ts), [`tests/concurrencia/aceptar-vs-flota.test.ts`](../services/dispatch/tests/concurrencia/aceptar-vs-flota.test.ts), [`tests/integracion/zonas-cache.test.ts`](../services/dispatch/tests/integracion/zonas-cache.test.ts) |

**En simple:**
- **la zona del origen** se resuelve una vez, al pedir;
- **a la oferta** solo llegan choferes de flotas con esa zona habilitada;
- **al aceptar** se vuelve a verificar (si a la flota le sacaron la zona, 409 `CHOFER_NO_APTO`);
- **dos zonas no se superponen** (409), y sus escrituras van en fila con un advisory lock.

#### 11.4 Reporte de la flota

| | |
|---|---|
| **Empieza en** | «Viajes y facturación» en `/flota` · `GET /api/viajes/flota/reporte?inicio&fin` |
| **Servicio** | dispatch |
| **Regla** | El caso de uso en [`flotas.ts:121`](../services/dispatch/src/dominio/casos-uso/flotas.ts#L121) y la consulta en [`reporteFlota`](../services/dispatch/src/infra/db/repositorio-prisma.ts#L538) |
| **Datos** | Lee `ride_requests` (`COMPLETADA`, con el `fleet_id` del token) y `payments`. No escribe nada |
| **Test** | [`tests/integracion/reporte-flota.test.ts`](../services/dispatch/tests/integracion/reporte-flota.test.ts): dos flotas, cobros en distintos estados y un período vacío |

**En simple:** cuenta los viajes completados de la flota, según la flota guardada al aceptar. Solo suman los cobros aprobados; los pendientes y rechazados se informan aparte. Más: [flotas.md](flotas.md#el-reporte-de-la-flota).

## Un fragmento para explicar cada uno

Sugerencias según quién hizo cada parte (PRs y commits de `main`). Cada una tiene una regla corta, el código que la aplica y un test que la demuestra.

### Agostina Jara: el cupo de la flota (carrera G)

**Por qué ella:** el PR #24 («flotas con límite de choferes activos y la carrera G») y el test de concurrencia son suyos. Siguió con el panel `/flota` (#35), las zonas (#36) y el reporte (#40).

**Qué mostrar:**
1. **El problema:** el límite es 5, hay 4 activos, y dos administradores tocan «Activar» a la vez. Si cada uno lee 4, compara en JavaScript y escribe 5, quedan 6 activos.
2. **La solución,** en [`ocuparCupo`](../services/dispatch/src/infra/db/flotas-prisma.ts#L111): el `UPDATE … WHERE active_count < max_active`, que compara y suma en una sola sentencia.
3. **El test,** [`flotas.test.ts:56`](../services/dispatch/tests/concurrencia/flotas.test.ts#L56): 50 activaciones a la vez con límite 10 dan exactamente 10.
4. **En la app:** «Activos N de 5» y el aviso de flota llena en `/flota`.

**Plan B:** el reporte de facturación (#40), que suma solo los cobros aprobados.

### Iván Sánchez: la asignación única y el tiempo real

**Por qué él:** escribió el test de 50 aceptaciones, completó el ciclo de vida del viaje (#15), la idempotencia (#17), la posición en vivo por SSE (#25) y el relay del outbox.

**Qué mostrar:**
1. **El problema:** 50 choferes tocan «Aceptar» en el mismo milisegundo.
2. **La solución,** en [`aceptarOferta`](../services/dispatch/src/dominio/casos-uso/aceptar-oferta.ts#L28): el `FOR UPDATE` de la solicitud y la reserva única del chofer.
3. **El test,** [`asignacion-unica.test.ts:43`](../services/dispatch/tests/concurrencia/asignacion-unica.test.ts#L43): 1×200 y 49×409.

**Plan B:** el camino de un evento, del outbox al relay y al SSE ([`relayOutboxPrisma`](../services/dispatch/src/infra/tiempo-real/outbox-prisma.ts#L29)), con la reconexión por `Last-Event-ID`.

### Maximiliano Stabile: la tarea pesada en location

**Por qué él:** hizo la versión optimizada con Redis GEO (#8), la retención del historial (#41 y #42), las mediciones con k6 (#30, #31 y #38) y el cálculo de tarifas (#18).

**Qué mostrar:**
1. **El problema:** 500 choferes mandan su posición cada 2 s. Con un `INSERT` por ping, Postgres no da abasto: el p95 pasa los 4 s.
2. **La solución,** en [`RepositorioGeo.guardar`](../services/location/src/infra/redis/repositorio-geo.ts#L83) y [`cercanos`](../services/location/src/infra/redis/repositorio-geo.ts#L107): la posición vigente en el índice GEO de Redis y el historial en una cola que se escribe en lotes.
3. **La evidencia,** en [mediciones.md](mediciones.md): el p95 de los pings baja de 4624 ms a 3,7 ms, con las tres corridas por versión.

**Plan B:** [`calcularTarifa`](../services/dispatch/src/dominio/tarifas/calculo.ts#L49), en centavos enteros y con un solo redondeo, con sus tests de bordes.

## Para seguir estudiando

- [repaso-problemas-centrales.html](repaso-problemas-centrales.html): diagramas de tiempos de 6.3, 6.6 y la variante G.
- [ADR 0012](adr/0012-inventario-carreras.md): todas las carreras del sistema y qué test cubre cada una.
- [modelo.md](modelo.md): las tablas y la máquina de estados del viaje.
- [api.md](api.md): cada ruta con sus errores.
