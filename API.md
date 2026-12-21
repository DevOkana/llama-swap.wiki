# API de placement y gestor

Los endpoints de placement requieren el router de capacidad con placement configurado y el permiso `operator`. Los ejemplos usan una clave de operador en la variable `LLAMA_SWAP_KEY`; no incluyas credenciales reales en archivos compartidos.

```bash
curl -H "Authorization: Bearer $LLAMA_SWAP_KEY" http://localhost:8080/api/placement
curl -H "Authorization: Bearer $LLAMA_SWAP_KEY" http://localhost:8080/api/events
```

`GET /api/placement` devuelve modelos, GPU, instancias, peticiones y movimientos. `PUT /api/placement/policy` cambia la política en ejecución. `POST /api/placement/move/preview` previsualiza un traslado; `POST /api/placement/move` lo confirma; `DELETE /api/placement/move` lo cancela. `POST /api/placement/requests/{id}` reasigna una petición pendiente con su revisión. `GET /api/events` es un flujo de eventos.

El gestor expone rutas bajo `/api/manager/`, por ejemplo `GET /api/manager/status` y `GET /api/manager/tasks`; además del acceso general necesita `X-Manager-Key`.

```bash
curl -H "Authorization: Bearer $LLAMA_SWAP_KEY" -H "X-Manager-Key: $MANAGER_KEY" http://localhost:8080/api/manager/status
```

[Contratos, cuerpos JSON y errores](https://github.com/DevOkana/llama-swap/blob/main/docs/development/placement-api.md) · [Guía del gestor](https://github.com/DevOkana/llama-swap/blob/main/docs/kb/guides/operations/model-manager.md).
