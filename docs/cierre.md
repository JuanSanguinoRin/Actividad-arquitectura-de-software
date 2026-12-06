# Cierre: una mirada atrás

## ¿Qué decisión tomaríamos distinto hoy?

En el ADR-003, si la pasarela no responde en 15 s, la orden pasa a `sin_respuesta` y la silla se libera igual que con un cobro rechazado, como pide RNF-06. Si volviéramos a escribir el ADR, ante un timeout dejaríamos la silla bloqueada y la orden en `pago_en_verificacion` hasta que la pasarela responda, ya sea a un reintento con la misma llave `orden_id` o por el webhook. La silla volvería a la venta solo si la pasarela rechaza el pago o si vence el bloqueo de 10 minutos, de modo que, con la pasarela caída, tardaría más en liberarse.

Lo que aprendimos después es que un timeout solo indica que no conocemos la respuesta de la pasarela, que bien pudo haber cobrado, y que esa duda se resuelve preguntando otra vez con la misma llave en lugar de liberar la silla. Esa llave existe desde la táctica 2, pero con la regla actual todo pago aprobado después de los 15 s termina en `reembolso_pendiente`, aunque nadie más haya tomado la silla, y el manejador de reembolsos aún no existe. Además, si la app le muestra "pago no procesado, intenta de nuevo", como propone la P7 de la visión, el comprador vuelve a bloquear la silla con otra orden y otra llave, así que puede pagar dos veces.

## ¿Qué atajo queda en el sistema?

El worker del ADR-001, que emite el QR, lee la tabla outbox por sondeo dentro del monolito y comparte la base de datos con el bloqueo de sillas y el cobro. Decidimos no poner una cola externa porque una venta deja del orden de 15.000 filas, una por entrada, y la tabla ya las guarda en la misma transacción que confirma el pago. La señal de que toca corregir este atajo sería que el p95 de bloquear una silla suba más de 10 % cuando el worker procesa tareas frente a cuando está detenido, con la medición y el límite de RNF-15. Un aumento así mostraría que el worker ya compite con el camino crítico, y entonces tocaría sacarlo a un proceso aparte con su propia cola, como anticipa el ADR-001.
