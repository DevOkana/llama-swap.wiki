# Contexto por petición

`placement.maxContextTokens` habilita un máximo para `X-Llama-Swap-Context-Tokens` en un modelo. El valor debe ser un entero decimal positivo que no supere ese máximo. Una cabecera vacía única no solicita cambio.

La petición necesita una credencial real y un permiso `allowHeaderFlag` que coincida con `context-tokens`. El permiso `gpu` es distinto; un comodín también puede concederlo. El router retira la cabecera antes de reenviar. Una petición no autorizada puede recibir 403; una cabecera inválida o un override deshabilitado, 400.

Un contexto distinto puede necesitar otro proceso. El planificador comprueba capacidad y espera a que terminen las peticiones activas antes de cambiarlo. Una petición sin cabecera usa el contexto configurado. Reserva memoria suficiente para el contexto máximo y compruébalo en tu hardware.

[Contrato de autorización y API](https://github.com/DevOkana/llama-swap/blob/main/docs/development/placement-api.md) · [[API]]
