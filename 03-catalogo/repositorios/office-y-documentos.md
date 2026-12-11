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
- [Humanizer](https://github.com/blader/humanizer) es skill MIT instalada globalmente para revisión opcional de prosa; no crea un perfil de la voz personal.
- [steipete/agent-scripts](https://github.com/steipete/agent-scripts) organiza skills/instrucciones del autor; no se verificó allí el generador de `STYLE.md`/`VOICE.md` mencionado.
- Procedimiento detallado para convertir PDFs, revisar OCR y perfilar voz: [PDF a Markdown y estilo](../flujo-pdf-y-estilo.md).

## LLM Council

- [Repositorio exacto](https://github.com/aiwithremy/claude-skills-llm-council). Su `SKILL.md` describe cinco asesores con enfoques distintos, revisión cruzada anónima y una síntesis final; el README declara compatibilidad con Claude Code y Claude Cowork.
- **Uso en Trabajo/Office:** referencia para una revisión deliberativa de planillas, especialmente cuando se está definiendo su estructura, lógica, fórmulas, supuestos o presentación. Activar el flujo descrito en el [modo de trabajo/Office](../../01-modos/trabajo-office.md) para trabajos complejos o con decisiones importantes.
- **Adaptación a Codex:** el método original pide 5 subagentes asesores y otros 5 revisores; no se instala como skill Codex ni se afirma que se ejecutaron agentes/modelos independientes. Se usan cinco perspectivas de análisis y una síntesis; si se habilita delegación real en una tarea futura, diferenciarlo claramente.
- **Criterio para planillas:** verificar objetivo y usuarios, origen/unidades de datos, fórmulas y referencias, vacíos/duplicados/extremos, legibilidad y mantenimiento. Separar errores comprobados de preferencias y propuestas; no dar por correcta una fórmula solo porque varios enfoques coincidan.
- **Privacidad:** no guardar transcripciones por defecto ni enviar planillas o datos de trabajo a servicios externos. Usar los archivos del proyecto PP según su conexión y permisos.
- **Estado:** catalogado como método de referencia; no instalado como skill independiente en Codex.

## Relacionado

- [Modo trabajo/Office](../../01-modos/trabajo-office.md)
- [Catálogo MCP](../mcp.md)
- [Registro de skills y MCP](../../05-registro/detalle-skills.md)
