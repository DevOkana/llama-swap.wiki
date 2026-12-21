# Problemas frecuentes

| Síntoma | Posible causa | Qué comprobar |
|---|---|---|
| El modelo no cabe | Presupuesto, margen, presión externa o `singleMiB`/`splitMiB` no dejan una colocación viable. | Revisa `/api/placement`, la configuración y el uso del driver; ajusta contexto o modelo con mediciones reales. |
| La cola no avanza | Instancias ocupadas, carga o salud de GPU, presupuesto, política estricta o salud del proceso. | Revisa estado, razón de la petición, logs y `queueTimeoutSeconds`; no multipliques reintentos sin control. |
| GPU sospechosa o fuera de línea | Fallos de consulta, muestra antigua o dispositivo no disponible. | Comprueba `nvidia-smi`, permisos y logs; espera recuperación del monitor cuando el dispositivo responda. |
| Configuración rechazada | Una clave desconocida o un valor inválido. | Lee el error y contrasta con `config.example.yaml`; ejecuta `-validate`. |
| No aparece una réplica | Opción desactivada, límite de concurrencia distinto de las ranuras reales, GPU no vacía, capacidad insuficiente o ahorro no acreditado. | Consulta [[Replicas-elasticas]], métricas de carga/servicio y el estado de la cola. |

[Diagnóstico de modelos](https://github.com/DevOkana/llama-swap/blob/main/docs/kb/guides/model-runtime/troubleshooting-model-wont-load.md) · [[API]]
