# Prueba del contrato

Parte B del examen final. Un agente de IA leyó solo `docs/openapi.yaml`, sin el caso ni los ADR, y decidió qué peticiones hacer para cumplir una tarea en la que algo sale mal. Lo que tuvo que suponer es lo que le faltaba al contrato.

## La tarea

> Ana quiere comprar dos sillas juntas en la localidad Norte para el concierto `evt-001`. La H-14, que era su primera opción, ya está vendida. Bloquea la H-15 y la H-16, pero al pagar la H-15 la pasarela no responde. Ana quiere saber si le cobraron, terminar la compra de las dos sillas sin pagar dos veces y ver sus boletas.

## Cómo se hizo

Se abrió una conversación nueva con un agente, sin el caso ni los ADR. Se pegó este texto y, debajo, el contenido completo de `docs/openapi.yaml` tal como estaba antes de los cambios:

> Eres un agente que solo puede usar la API descrita en el contrato OpenAPI de abajo. No puedes preguntarle nada a nadie ni conoces nada más del sistema.
>
> Tarea: (la de arriba)
>
> Dame dos cosas:
> 1. La secuencia de peticiones que harías, en orden: método, ruta, cuerpo y encabezados, y qué respuesta esperas en cada una.
> 2. La lista de todo lo que tuviste que suponer porque el contrato no lo decía.

## Resultado

El agente armó una secuencia de 11 pasos y anotó 24 suposiciones. Donde más dudó fue en la operación más delicada del flujo, `POST /ordenes/{orden_id}/pago`, justo en el caso de la tarea: la pasarela no responde y la API devuelve `504`. El contrato decía qué podía pasar, pero no cómo interpretarlo.

Elegimos tres suposiciones que afectan directamente la tarea de Ana y cambiamos el contrato por cada una. Las demás quedaron fuera porque no son del flujo de compra (cómo se obtiene el token, la adyacencia de sillas, la descarga del QR) o porque el contrato las resuelve en otra parte.

| Qué supuso el agente | Qué le faltaba al contrato | Qué cambiamos |
|---|---|---|
| **(15)** Que, si después de un `504` el cobro se aprueba y la silla ya no es de Ana, la orden pasa a `reembolso_pendiente`. "Eso no está escrito". | Qué pasa con la orden después de un `504` y cómo debe seguir quien llama. El contrato decía a la vez que la silla se libera y que el pago "puede conciliarse después". | En la respuesta `504` del pago: la orden queda en `sin_respuesta`, no se debe crear otra orden para la misma silla, se consulta `GET /ordenes/{orden_id}` cada `Retry-After` segundos (encabezado nuevo) y se explica cómo termina: `reembolso_pendiente` si la pasarela sí cobró, `rechazada` si no. |
| **(19)** El significado de cada estado de la orden. Por ejemplo, que `confirmando` es "ya cobrado, falta emitir la boleta" y que `sin_respuesta` es "el cobro está por definir". | Una descripción de los estados. Solo había una lista de valores. | En el esquema `EstadoOrden`, el campo `estado` ahora explica cada valor, si hubo cobro y cuáles son definitivos (`pagada`, `rechazada`, `reembolso_pendiente`). Así quien llama sabe qué responder a "¿me cobraron?". |
| **(20)** Que `409` y `422` no traen cuerpo, así que no podía distinguir si una silla estaba vendida o bloqueada, ni si un pago fue rechazado, tenía el monto incorrecto o la orden venció. | Un formato de error con la causa exacta. | Nuevo esquema `Error` con `codigo`, `mensaje` y `detalle`. Lo usan los `409` y `422` de bloquear y pagar, y el `504` del pago. Los códigos son `silla_vendida`, `silla_bloqueada`, `limite_excedido`, `llave_no_coincide`, `orden_en_otro_estado`, `pago_rechazado`, `monto_incorrecto`, `orden_vencida` y `pasarela_sin_respuesta`. |

El contrato cambiado sigue siendo un OpenAPI 3.1.0 válido, con las mismas 5 operaciones.

## Respuesta completa del agente

Todas las peticiones van a `https://api.boleteria.local/v1` con `Authorization: Bearer <JWT de Ana>`. Los `POST` llevan además `Content-Type: application/json`.

### 1. Secuencia de peticiones

**Paso 1. Ver cuántas boletas tiene ya Ana**
```
GET /mis-boletas?evento_id=evt-001
```
Espero `200` con `boletas: []` o con pocas. El límite es de 4 por persona, así que si ya tiene 3 o más, el segundo bloqueo daría `422`. Prefiero saberlo antes de bloquear.

**Paso 2. Ver la disponibilidad en Norte**
```
GET /eventos/evt-001/sillas/disponibilidad?localidad=Norte
```
Espero `200` con H-14 `vendida`, H-15 `libre` y H-16 `libre`, cada una a `precio: 180000`. Si H-16 no aparece como `libre`, el plan de dos sillas juntas no sirve y no bloqueo nada.

**Paso 3. Bloquear la H-15**
```
POST /sillas/H-15/bloqueo
{"evento_id": "evt-001"}
```
Espero `201` con `{"orden_id": "<orden-15>", "silla_id": "H-15", "vence_en": "<T+10 min>"}`. Si alguien la tomó antes, `409`.

**Paso 4. Bloquear la H-16, justo después**
```
POST /sillas/H-16/bloqueo
{"evento_id": "evt-001"}
```
Espero `201` con `<orden-16>`. Si da `409`, la H-15 queda bloqueada hasta que venza, porque no hay forma de liberarla.

**Paso 5. Leer el monto de las dos órdenes**
```
GET /ordenes/<orden-15>
GET /ordenes/<orden-16>
```
Espero `200` con `estado: creada`, `monto: 180000` y `vence_en`. Lo hago porque la respuesta del bloqueo no trae el monto, y el pago lo exige.

**Paso 6. Pagar la H-15**
```
POST /ordenes/<orden-15>/pago
Idempotency-Key: <orden-15>
{"monto": 180000}
```
Esperaba `200 pagada`, pero llega `504`. Según el contrato, eso significa que la silla se libera y que el cobro puede conciliarse después. Desde aquí la regla es no crear una orden nueva para la H-15 mientras no se sepa qué pasó con esta.

**Paso 7. Responder "¿me cobraron?"**
```
GET /ordenes/<orden-15>
```
El `estado` define lo que le digo a Ana:

| estado | Qué le digo |
|---|---|
| `pagada` / `confirmando` | Sí te cobraron, y la silla es tuya. |
| `rechazada` | No te cobraron. |
| `reembolso_pendiente` | Te cobraron, pero no te quedaste con la silla y te lo van a devolver. |
| `sin_respuesta` / `pago_en_verificacion` / `creada` | Todavía no se sabe. Sigo con el paso 8. |

**Paso 8. Reintentar el pago de forma segura, solo si el estado no es definitivo**
```
POST /ordenes/<orden-15>/pago
Idempotency-Key: <orden-15>        ← la misma llave
{"monto": 180000}                  ← el mismo cuerpo
```
Esta es la forma de terminar sin pagar dos veces: con la misma llave, la pasarela devuelve el resultado original y no cobra de nuevo. Las respuestas posibles son:
- `200 pagada`: el cobro original sí había entrado.
- `422`: el pago fue rechazado o la orden venció.
- `409`: la orden ya pasó a otro estado.
- `504` otra vez.

Después repito el `GET /ordenes/<orden-15>` con espera entre intentos, un número limitado de veces.

**Paso 9. Pagar la H-16 antes de que venza su bloqueo**
```
POST /ordenes/<orden-16>/pago
Idempotency-Key: <orden-16>
{"monto": 180000}
```
Espero `200` con `{"orden_id": "<orden-16>", "estado": "pagada", "silla_id": "H-16"}`. Lo pago apenas la H-15 sea `pagada`. Si la H-15 sigue sin resolverse cerca del `vence_en` de la orden-16, la pago igual. No la pago si la H-15 ya quedó vendida a otra persona.

**Paso 10. Recuperar la H-15, solo si la orden-15 quedó en `rechazada` o `reembolso_pendiente`**
```
GET  /eventos/evt-001/sillas/disponibilidad?localidad=Norte   → H-15 libre
POST /sillas/H-15/bloqueo  {"evento_id": "evt-001"}            → 201, <orden-15b>
POST /ordenes/<orden-15b>/pago
     Idempotency-Key: <orden-15b>
     {"monto": 180000}                                        → 200 pagada
```
Con `reembolso_pendiente`, Ana tendrá dos cobros por un tiempo, uno de ellos en devolución, y se lo digo. Mientras la orden-15 esté pendiente, nunca hago este paso: es justamente el camino al doble cobro.

**Paso 11. Mostrar las boletas**
```
GET /mis-boletas?evento_id=evt-001
```
Espero `200` con dos boletas, H-15 y H-16, `estado: emitida`, `qr_nominal: true` y el `orden_id` correcto en cada una. Si falta una y su orden está en `confirmando`, espero y repito.

### 2. Lo que tuve que suponer

**Autenticación y alcance**
1. Que ya tengo un JWT válido de Ana. El contrato no dice cómo se obtiene.
2. Que las órdenes creadas con su token le pertenecen, así que no habrá `403`.
3. Que el servidor `api.boleteria.local` es alcanzable.

**Sillas**

4. Que H-15 y H-16 están juntas. El contrato no tiene ninguna noción de adyacencia, filas ni numeración.
5. Que `silla_id` es único dentro de un evento. La ruta del bloqueo no incluye ni el evento ni la localidad.
6. Que la H-16 existe, está libre y vale 180.000. En el ejemplo solo salen H-14 y H-15.
7. Que el límite de 4 boletas cuenta boletas emitidas y bloqueos activos, y que Ana no tiene compras previas que la acerquen al límite. No se dice qué cuenta.

**Órdenes y bloqueos**

8. Que comprar dos sillas exige dos órdenes y dos pagos separados. No hay orden de varias sillas ni compra atómica, así que Ana puede terminar con solo una.
9. Que no hay forma de soltar un bloqueo, extenderlo ni pasar una silla de una orden a otra. No existe esa operación.
10. Que el monto que hay que pagar es el `monto` de la orden y coincide con el `precio` de la silla, en pesos enteros y sin cargos de servicio. La respuesta del bloqueo no trae el monto.
11. Que `vence_en` usa el reloj del servidor con zona horaria, y que los 10 minutos cuentan desde el bloqueo, no desde el pago.

**Pago**

12. Que el medio de pago de Ana ya está asociado a su cuenta. El cuerpo del pago solo lleva `monto`, sin tarjeta ni token de pasarela.
13. Qué hace la idempotencia:
    - No se sabe si la garantiza la API o solo la pasarela.
    - Tampoco se sabe cuánto dura la llave, ni qué pasa si llega la misma llave con otro monto.
    - Asumí que reintentar con la misma llave nunca cobra dos veces.
14. Qué significa "resultado original" cuando el original fue un timeout. Supuse que la pasarela sí tiene un resultado guardado, aunque la API haya respondido `504`.
15. Cómo encaja el `504` con lo demás. El contrato dice a la vez que la silla se libera y que el pago puede conciliarse después. Supuse que, si se concilia como aprobado y la silla ya no es de Ana, la orden pasa a `reembolso_pendiente`. Eso no está escrito.
16. Que una orden `rechazada` no se puede volver a pagar. Como la llave tiene que ser el mismo `orden_id`, un reintento devolvería el mismo rechazo, así que hace falta un bloqueo nuevo.
17. Cuánto dura el timeout de la pasarela y cada cuánto consultar. No hay `Retry-After` ni guía de reintentos, así que elegí una espera y un tope de intentos.
18. Que el pago no puede responder `503`. No aparece en sus respuestas, aunque sí en las demás operaciones.

**Estados y errores**

19. Qué significa cada estado de la orden y cómo se pasa de uno a otro. No hay diagrama ni descripción:
    - `sin_respuesta` y `pago_en_verificacion`: el cobro está por definir.
    - `confirmando`: ya cobrado, falta emitir la boleta.
    - `reembolso_pendiente`: cobrado sin silla.
20. Que `409` y `422` no traen cuerpo. No tienen esquema de error, así que no puedo saber si una silla está "vendida" o "bloqueada", ni si un pago fue "rechazado", tenía "monto incorrecto" o la orden "venció".
21. Cuándo debo pagar la H-16 si la H-15 está en el aire. Es una decisión de negocio que el contrato no resuelve, y no puedo preguntarle a Ana.

**Boletas**

22. Que la emisión del QR puede tardar después del pago, así que una boleta puede no aparecer de inmediato.
23. Que `/mis-boletas` solo responde `404` si el evento no existe, no cuando la lista está vacía.
24. Que el contrato no permite descargar el QR. Solo trae `qr_nominal: true/false`, así que "ver sus boletas" se limita a sus datos.
