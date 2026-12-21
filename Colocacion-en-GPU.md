# Colocación en GPU

Con el router `capacity` en modo `placement`, el planificador reutiliza una instancia compatible y lista cuando puede atender la petición. Para cargas nuevas comprueba presupuestos, memoria externa, residentes y reservas. Si hace falta, elige víctimas inactivas y no protegidas; una petición puede esperar en la cola.

- Al omitir `capacityMiB`, la capacidad detectada es el total menos la memoria reservada por el driver. Una capacidad explícita permanece como presupuesto configurado. `marginMiB` añade colchón y `externalMiB` declara presión externa fija.
- `singleMiB` reserva un proceso en una GPU; `splitMiB` describe el reparto por UUID. El router puede aprender un uso mayor para la misma firma efectiva y GPU. La atribución de PID y memoria puede ser aproximada.
- La salud de GPU se vigila; fallos o muestras obsoletas pueden impedir cargas nuevas en el dispositivo. Una instancia lista también está sujeta a la salud de la tarjeta y a la compatibilidad de la petición.
- `evictionPolicy` acepta `lru` y `demand`; `lru` es la opción predeterminada. `queueTimeoutSeconds` usa 120 segundos cuando se omite o vale 0.
- Con `serialLoads: true`, una carga de placement mayor de 2 GiB espera si hay otra carga activa; las de hasta 2 GiB pueden continuar.

[Detalles de capacidad y réplicas](https://github.com/DevOkana/llama-swap/blob/main/docs/kb/guides/operations/capacity-placement.md) · [[Problemas-frecuentes]]
