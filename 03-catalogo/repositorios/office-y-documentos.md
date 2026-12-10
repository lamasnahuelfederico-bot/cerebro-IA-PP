# Office y documentos

## MRNote (antes MROffice)

- [Repositorio vigente](https://github.com/mrnote-ai/MRNote). El enlace original de [XinaTian/MROffice](https://github.com/XinaTian/MROffice) anuncia la transición al proyecto MRNote.
- **Uso:** suite documental y herramientas MCP para crear, leer, editar, renderizar y exportar documentos Office.
- **Compatibilidad y requisitos:** ofrece MCP para clientes como Codex; servidor local requiere Node.js 22+.
- **Permisos/datos:** lectura y escritura documental. El hospedado usa cuenta/servicio MR Office y su política de retención; el modo local conserva documentos localmente pero puede usar recursos del servicio.
- **Licencia/estado:** AGPL-3.0; evaluado, no instalado ni conectado.
- **Decisión:** candidato para PP solo cuando haya una tarea documental concreta y tras decidir límites de acceso/datos.
- **Ficha técnica MCP:** [candidato MRNote/MR Office](../mcp.md).

## Conversión y estilo de escritura

- [MarkItDown](https://github.com/microsoft/markitdown) convierte PDF, Word y otros formatos a Markdown localmente con el paquete básico; licencia MIT. La versión actual requiere Python 3.10–3.14; OCR con plugin/servicios añade dependencias y potencial envío a proveedor. Evaluado, no instalado.
- [Humanizer](https://github.com/blader/humanizer) es skill MIT para revisión de prosa y declara compatibilidad con Codex; no crea un perfil de la voz personal. Candidata no instalada.
- [steipete/agent-scripts](https://github.com/steipete/agent-scripts) organiza skills/instrucciones del autor; no se verificó allí el generador de `STYLE.md`/`VOICE.md` mencionado.
- Procedimiento detallado para convertir PDFs, revisar OCR y perfilar voz: [PDF a Markdown y estilo](../flujo-pdf-y-estilo.md).

## Relacionado

- [Modo trabajo/Office](../../01-modos/trabajo-office.md)
- [Catálogo MCP](../mcp.md)
- [Registro de skills y MCP](../../05-registro/detalle-skills.md)
