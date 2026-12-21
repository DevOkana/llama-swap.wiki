# Instalación

Descarga el binario adecuado para tu sistema desde las [releases del fork](https://github.com/DevOkana/llama-swap/releases). Instala por separado un servidor de inferencia compatible, como `llama-server`, y prepara los archivos de modelo.

La detección automática de capacidad y el sondeo de placement de este fork usan NVIDIA y `nvidia-smi` accesible al proceso. El router también permite otros modos de configuración; consulta [[Limitaciones]].

```bash
llama-swap -config config.yaml -validate
llama-swap -config config.yaml -listen localhost:8080
```

`-validate` comprueba la configuración y las fuentes de autenticación sin iniciar el servidor. La detección automática de GPU puede necesitar el driver durante la carga de configuración. Usa la configuración y permisos de tu propio entorno.

[Configuración general](https://github.com/DevOkana/llama-swap/blob/main/docs/kb/guides/configuration/configuration-overview.md) · [[Configuracion]]
