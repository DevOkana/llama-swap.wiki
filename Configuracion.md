# Configuración

Este ejemplo completo usa UUID ficticios y presupuestos explícitos en MiB. Sustituye UUID, capacidades y ruta del modelo por los de tu equipo.

```yaml
routing:
  router:
    use: capacity
    settings:
      capacity:
        placement:
          queueTimeoutSeconds: 120
          evictionPolicy: lru
          gpus:
            - {uuid: GPU-11111111-1111-1111-1111-111111111111, capacityMiB: 24576, marginMiB: 512}
            - {uuid: GPU-22222222-2222-2222-2222-222222222222, capacityMiB: 24576, marginMiB: 512}
  scheduler:
    use: fifo
    settings:
      fifo:
        serialLoads: true
models:
  example:
    cmd: 'llama-server --model /path/to/model.gguf --port ${PORT} -np 2'
    concurrencyLimit: 2
    placement:
      singleMiB: 18000
```

`singleMiB` reserva el proceso en una GPU; `splitMiB` define un mapa para cargas repartidas. Para modelos locales añade `placement` a cada modelo que use este modo. `capacity.placement` y `capacity.pools` son alternativas. Puedes omitir la lista de GPU o la capacidad de cada una para detección NVIDIA. [[Colocacion-en-GPU]] explica los límites y [[Replicas-elasticas]] las opciones por modelo.

La configuración es estricta: las claves desconocidas causan error. Ejecuta `llama-swap -config config.yaml -validate` después de editarla. [Guía de configuración](https://github.com/DevOkana/llama-swap/blob/main/docs/kb/guides/configuration/configuration-overview.md).
