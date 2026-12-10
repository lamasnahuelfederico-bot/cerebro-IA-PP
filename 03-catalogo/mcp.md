# Catálogo de MCP

MCP sirve para conectar una IA con herramientas o datos. No es necesario para que Codex lea archivos Markdown de este cerebro.

Por cada servidor MCP, registrar:

- Nombre y propósito.
- Repositorio y versión revisada.
- Aplicaciones compatibles.
- Permisos y carpetas/datos accesibles.
- Forma de instalación y desinstalación.
- Ubicación de secretos: nunca en este repositorio.
- Estado: pendiente, revisado, instalado o retirado.

No instalar conectores ni dar acceso a carpetas hasta revisar qué pueden leer o modificar.

## Candidato evaluado: MarkItDown MCP

- **Origen:** [`microsoft/markitdown`](https://github.com/microsoft/markitdown), paquete `markitdown-mcp`.
- **Propósito:** ofrecer conversión a Markdown mediante una herramienta MCP.
- **Estado:** revisado; no instalado.
- **Decisión actual:** no hace falta para convertir archivos manualmente; usar CLI o `markdown-converter` cuando haya una tarea concreta.
- **Permisos:** procesa URI `file`, HTTP(S) y otros esquemas documentados con los permisos del proceso. Un servidor sin autenticación debe quedar limitado a localhost y con acceso restringido a los archivos necesarios.
- **Requisitos:** Python; consultar la versión compatible en el README del proyecto antes de instalar.
- **Desactivación:** retirar la entrada MCP de la configuración de la aplicación y cerrar el proceso del servidor.

No conectar este MCP a una bóveda completa ni exponerlo a una red hasta definir límites de acceso.

## Candidato evaluado: MRNote / MR Office MCP

- **Origen actual:** [MRNote](https://github.com/mrnote-ai/MRNote); `XinaTian/MROffice` indica que el proyecto continuó allí. La suite fuente usa AGPL-3.0.
- **Propósito:** crear, abrir, leer, editar, renderizar y exportar archivos Word, Excel, PowerPoint y otros formatos.
- **Compatibilidad:** Codex y otros clientes MCP. La documentación ofrece servidor hospedado por HTTP+OAuth y servidor local por stdio con `npx -y mroffice-mcp`.
- **Permisos:** las herramientas incluyen lectura y escritura de documentos; los cambios se guardan como revisiones. Revisar las pistas read-only/destructive de cada herramienta y confirmar antes de sobrescribir/exportar.
- **Datos:** el hospedado opera con la cuenta MR Office y aplica su política de retención; archivos y revisiones del plan gratuito pueden mantenerse hasta 7 días tras la última sesión. El MCP local guarda los documentos en el equipo, pero utiliza el motor/servicio MR Office para funciones de cuenta y conversión.
- **Estado:** evaluado; no instalado ni conectado.
- **Instalación si se decide habilitar:** hospedado: `codex mcp add mroffice --url https://mcp.mroffice.ai/mcp`; local: Node.js 22+ y `codex mcp add mroffice -- npx -y mroffice-mcp`. Desinstalación: `codex mcp remove mroffice`.
- **Fuentes:** [guía de instalación](https://mr-note.com/en-GB/developers/mcp/install), [lista de herramientas](https://mr-note.com/en-GB/developers/mcp/tools), [retención](https://mr-note.com/en-GB/developers/trust/data-retention), [seguridad](https://mr-note.com/en-GB/developers/trust/security).

## Candidato por evaluar: Headroom MCP

- **Origen:** [headroomlabs-ai/headroom](https://github.com/headroomlabs-ai/headroom).
- **Propósito:** comprimir salidas de herramientas y permitir recuperación de contenido desde un servicio MCP.
- **Compatibilidad/requisitos:** el repositorio ofrece MCP; Python 3.11+ según su README.
- **Permisos/datos:** puede procesar contenido de prompts y herramientas; confirmar configuración de proveedor/endpoint antes de conectar. No enviar secretos en pruebas.
- **Estado:** solo registrado como candidato; no instalado ni conectado. No es una herramienta de análisis de repositorios.
- **Ficha:** [modelos, contexto y memoria](repositorios/modelos-y-memoria.md).

## Relacionado

- [Índice de repositorios](repositorios.md)
- [Skills](skills.md)
- [Guía de instalación y migración](instalacion-y-migracion.md)
- [Registro de skills y MCP](../05-registro/detalle-skills.md)
