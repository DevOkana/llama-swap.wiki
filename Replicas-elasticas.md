# Réplicas elásticas

Por defecto `maxReplicas: 0` o `1` mantiene una instancia. `maxReplicas: 2` permite una segunda copia compatible de un modelo que cabe en una GPU; no duplica una instancia repartida ni desaloja otros modelos para abrirla.

Para una réplica oportunista, la instancia existente debe estar ocupada o saturada según el plan de petición, y otra GPU debe estar vacía, inactiva y tener capacidad suficiente, sin reservas ni demanda incompatible. El planificador compara el tiempo estimado de espera de la copia existente con el coste de carga y servicio de la réplica. El ahorro debe superar `replicaMinSavingsSeconds`. Si faltan mediciones de carga y servicio, espera salvo que se configure un `replicaQueueThreshold` positivo y se alcance ese umbral. Las solicitudes con políticas estrictas y los arranques compartidos pasan además sus controles de compatibilidad y capacidad.

Ajusta `concurrencyLimit` para que coincida con `-np` o `--parallel` del comando efectivo de `llama-server`. El planificador usa `concurrencyLimit` para detectar saturación; si es mayor que las ranuras reales, las peticiones pueden quedarse en el servidor y la réplica no arrancar cuando esperas. La igualdad es una recomendación operativa, no una validación obligatoria de configuración.

`replicaTTLSeconds` positivo sustituye el TTL de la copia secundaria; si vale 0 o se omite, hereda el TTL del modelo. Las peticiones activas terminan antes de detener una réplica drenada.

La función es optativa. El repositorio incluye pruebas automatizadas; este documento no acredita una validación de carga real para tu equipo. [Política y condiciones completas](https://github.com/DevOkana/llama-swap/blob/main/docs/kb/guides/operations/capacity-placement.md).
