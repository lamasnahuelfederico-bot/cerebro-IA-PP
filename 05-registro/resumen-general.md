# Resumen general de cambios

Registro breve para que cualquier IA entienda qué se agregó al cerebro y encuentre el detalle sin leer todos los archivos.

| Fecha | Área | Resumen | Detalle |
|---|---|---|---|
| 2026-12-10 | GitHub y PP | Publicado el contenido del Cerebro IA en el repositorio privado `cerebro-IA-PP`; rama `main`, 559 archivos, Gitleaks sin hallazgos. | [Conexión PP](../02-conexiones/proyectos.md#pp) · [Registro PP](detalle-pp.md) |
| 2026-12-09 | Finanzas y Office | Evaluados los plugins financieros de Anthropic (solo Claude) y MROffice, trasladado a MRNote. MRNote ofrece MCP con escritura de documentos; quedó como candidato sin instalar. | [Evaluación Office](../03-catalogo/repositorios/office-y-documentos.md) · [Evaluación financiera](../03-catalogo/repositorios/finanzas-y-trading.md) · [Registro](detalle-skills.md) |
| 2026-12-09 | Skills de programación | Evaluado ECC para Codex: skills, MCP de Chrome DevTools y hook SessionStart. La instalación quedó pendiente: el revisor automático rechazó el hook persistente y MCP. | [Ficha ECC](../03-catalogo/repositorios/desarrollo-y-seguridad.md#ecc) · [Registro detallado](detalle-skills.md) |
| 2026-12-09 | Diseño Obsidian del Cerebro | Evaluados ocho repositorios. Propuestas: esquema común de notas, captura con revisión y procedencia, y puentes trazables; no se instaló nada. | [Evaluación del ecosistema](../03-catalogo/obsidian-ecosistema.md) · [Registro](detalle-skills.md) |
| 2026-12-09 | Herramientas de IA | Evaluado FreeLLMAPI: es un servidor local para enrutar llamadas a modelos, no un escáner ni una skill. Quedó registrado como candidato; no se instaló ni conectó. | [Evaluación](../03-catalogo/repositorios/modelos-y-memoria.md) · [Registro](detalle-skills.md) |
| 2026-12-09 | Seguridad de repositorios | Se priorizaron Semgrep y Gitleaks para analizar código y secretos; Gitleaks funciona y Windows bloquea el binario de Semgrep. | [Guía de análisis](../03-catalogo/analisis-repositorios.md) · [Registro de herramientas](detalle-skills.md) |
| 2026-12-09 | Skills y repositorios | Evaluados Vercel Skills CLI, colección Intellectronica y MarkItDown. Se recomienda administrar skills con `npx skills` al empezar a compartirlas y usar `markdown-converter` bajo demanda en PP; MarkItDown MCP queda revisado y no instalado. | [Registro detallado](detalle-skills.md) · [Índice](../03-catalogo/repositorios.md) |
| 2026-12-09 | Skills Obsidian | Instalado y habilitado el plugin oficial Obsidian para Codex v1.2.3. Las siete skills quedaron clasificadas por área, uso y requisitos; no se configuró MCP. | [Detalle y mapa de skills](../03-catalogo/obsidian-skills.md) · [Registro de skills/MCP](detalle-skills.md) |
| 2026-12-08 | Enlaces y puentes | Se agregó una regla para enlazar temas relacionados y un puente que combina finanzas con bots sin mezclar sus reglas. | [Detalle del sistema](detalle-sistema.md) · [Puente finanzas + bots](../06-puentes/finanzas-bots.md) |
| 2026-12-08 | Sistema y documentación | Se agregó el protocolo de registrar cada cambio en un resumen general y en el área correspondiente. Finanzas conserva fuente, período, moneda, valores, supuestos y cálculos; skills incluyen propósito, funciones, activación, límites, requisitos y compatibilidad. | [Sistema](detalle-sistema.md) · [Finanzas](detalle-finanzas.md) · [Juan](detalle-juan.md) · [PP](detalle-pp.md) · [Skills y MCP](detalle-skills.md) |
| 2026-12-10 | Organización de repositorios | Se separó el catálogo mixto en cinco fichas temáticas; se clasificaron alternativas, skills, MCP y herramientas de trading con estados y límites. No se instaló nada. | [Índice](../03-catalogo/repositorios.md) · [Registro detallado](detalle-skills.md) |
| 2026-12-10 | Mejora transversal de agentes | Harness² quedó catalogado y enlazado desde todas las áreas como método experimental. Sus propuestas deben probarse aisladas y revisarse antes de modificar el Cerebro; no se instaló. | [Ficha Harness²](../03-catalogo/harness2.md) · [Registro del sistema](detalle-sistema.md) |
| 2026-12-10 | Evolución de skills y agentes | Se compararon siete proyectos de evolución de skills, memoria, workflows y prompts. Se documentaron diferencias de compatibilidad y se estableció promoción revisada desde borradores; no se instaló nada. | [Catálogo de evolución](../03-catalogo/evolucion-agentes.md) · [Registro del sistema](detalle-sistema.md) |
| 2026-12-10 | Office, PDFs y estilo | Se preparó un flujo para convertir PDFs a Markdown, revisar OCR y analizar una muestra de textos propios por género. Humanizer quedó como candidato; no se instaló ni se procesaron documentos. | [Guía PDF/voz](../03-catalogo/flujo-pdf-y-estilo.md) · [Registro PP](detalle-pp.md) · [Skill Humanizer](detalle-skills.md) |

## Regla de lectura

Leé este resumen para orientarte. Abrí el detalle de un área solo cuando la tarea trate ese tema o cuando vayas a modificarlo.



