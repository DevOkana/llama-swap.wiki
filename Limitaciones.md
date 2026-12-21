# Limitaciones

- La detección automática y el sondeo de placement documentados aquí usan NVIDIA y `nvidia-smi`. Otras GPU no están cubiertas por ese mecanismo ([incidencia #21](https://github.com/DevOkana/llama-swap/issues/21)).
- `singleMiB`, la memoria aprendida y la atribución de memoria externa son estimaciones. En espacios de nombres de PID distintos no siempre se identifica de forma inequívoca cada proceso. Mide y deja margen.
- Las réplicas son optativas; las pruebas automatizadas no sustituyen una validación de carga en el equipo de destino.
- La recarga prepara un servidor nuevo, espera hasta el plazo de drenaje de peticiones, detiene el anterior y después ejecuta precargas. Los modelos residentes del servidor anterior se detienen incluso si su configuración no cambió.
- La clave de Manager y las claves de API deben protegerse por separado. El campo `clientIP` del log procede de `RemoteAddr`; la fuente de actividad puede mostrar cabeceras reenviadas marcadas como `xff:`, que pueden falsificarse.

[Guía de Fulcro](https://github.com/DevOkana/llama-swap/blob/main/docs/fulcro/guia-fulcro.md) · [[Problemas-frecuentes]]
