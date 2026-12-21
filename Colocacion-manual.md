# Colocación manual

La política de un modelo admite `auto`, `prefer` (preferencia por una GPU), `force` (destino obligatorio) y `split` (conjunto que coincide con `splitMiB`). Cambiar la política en ejecución no mueve por sí solo un proceso residente; usa la vista previa y confirma el traslado si quieres moverlo.

El operador puede consultar `GET /api/placement`, solicitar `POST /api/placement/move/preview` y confirmar con `POST /api/placement/move`. También puede reasignar una petición pendiente mediante `POST /api/placement/requests/{id}` con su revisión actual; una petición ya despachada no se reasigna.

Por petición de inferencia, `X-Llama-Swap-GPU` acepta `auto`, `prefer:<UUID>`, `force:<UUID>`, `split:<UUID>,<UUID>` e `instance:<id>`. Se requiere una credencial real con `allowHeaderFlag: gpu`. Los valores estrictos no recurren a otra GPU si el destino no está disponible. Las cabeceras de control se retiran antes de enviar la petición al proceso.

[Contrato completo de la API](https://github.com/DevOkana/llama-swap/blob/main/docs/development/placement-api.md) · [[API]]
