# Mapa de skills de Codex encontradas

Resumen para decidir si abrir una skill. Antes de aplicarla, leé el `SKILL.md` original en la ruta indicada. Estas descripciones ayudan a encontrarla; no reemplazan sus instrucciones.

## Globales de `C:\Users\NAHUEL\.agents\skills`

| Skill | Para qué sirve / cuándo usarla |
|---|---|
| `automate` | Crear una automatización de Codex cuando el usuario pide recordatorios, tareas recurrentes o informes programados. |
| `autopilot` | Mantener un PR listo para integrar: revisar comentarios, conflictos claros y CI. |
| `canvas` | Crear un artefacto analítico o interactivo que el usuario pueda volver a abrir, como análisis, auditorías, gráficos o herramientas. |
| `create-hook` | Crear o cambiar hooks de Codex y sus scripts de eventos. |
| `create-rule` | Crear reglas persistentes del agente, como `AGENTS.md` o reglas por archivos. |
| `create-skill` | Diseñar o actualizar una skill de Codex con `SKILL.md` y recursos. |
| `create-subagent` | Crear tipos de subagentes para tareas especializadas. |
| `deploy-with-vercel` | Conectar el proyecto con Vercel y desplegarlo usando sus herramientas. |
| `goal` | Crear un objetivo de Codex cuando el usuario pide que el trabajo continúe hasta completarse. |
| `loop` | Repetir una instrucción o skill en intervalos durante la sesión actual. |
| `migrate-to-skills` | Convertir reglas `.mdc` o comandos de Cursor en skills. |
| `new-repo` | Crear y publicar un repositorio en Codex cuando el usuario solicita guardar o subir un proyecto sin remoto. |
| `onboard` | Guiar una incorporación inicial a Codex y ayudar a elegir un primer objetivo. |
| `origin` | Instalar o reparar Origin CLI y la autenticación de repositorios alojados en Codex. |
| `rename-chat` | Cambiar el título del chat cuando el usuario invoca esa acción. |
| `review` | Solicitar una revisión de cambios mediante Bugbot o Security Review. |
| `review-bugbot` | Revisar cambios de código con Bugbot. |
| `review-security` | Revisar cambios de código con el agente de seguridad. |
| `sdk` | Ayudar a integrar el SDK de Codex en apps, scripts o automatizaciones. |
| `share` | Guardar, respaldar o compartir el proyecto en Codex creando un repositorio privado. |
| `shell` | Ejecutar texto como comando literal solo cuando el usuario invoca `/shell`. |
| `split-to-prs` | Dividir un conjunto de cambios en varios PR pequeños cuando el usuario lo pide. |
| `statusline` | Configurar la línea de estado del CLI de Codex. |
| `update-cli-config` | Consultar o cambiar preferencias del Codex CLI en `cli-config.json`. |
| `update-cursor-settings` | Cambiar ajustes de usuario de Codex/VS Code en `settings.json`. |
| `visualize` | Crear gráficos, diagramas o comparaciones compactas dentro de la conversación. |

Ubicación de cada archivo: `C:\Users\NAHUEL\.agents\skills\<nombre>\SKILL.md`.

## Skills del sistema en `C:\Users\NAHUEL\.codex\skills\.system`

| Skill | Para qué sirve / cuándo usarla |
|---|---|
| `create-statusline` | Crear y activar una integración MCP de línea de estado para el CLI. |
| `imagegen` | Generar o editar imágenes rasterizadas cuando la tarea requiere un recurso visual. |
| `openai-docs` | Consultar documentación oficial para preguntas sobre Codex, ChatGPT o la API de OpenAI. |
| `review-agent` | Hacer una revisión de código de solo lectura, centrada en defectos. |
| `skill-creator` | Crear o actualizar skills siguiendo las convenciones de Codex. |
| `skill-installer` | Instalar skills de Codex desde fuentes admitidas. |

Estas skills son administradas por la instalación de Codex. No las copies a `.agents/skills/`; comprobá si están disponibles en la cuenta nueva.

## Skills portables instaladas globalmente en `C:\Users\NAHUEL\.codex\skills`

| Skill | Cuándo activarla |
|---|---|
| `frontend-design` | Al crear o rediseñar una interfaz. |
| `humanizer` | Al revisar prosa para que suene más natural, preservando datos y sentido. |
| `markdown-converter` | Cuando haya que convertir PDFs, documentos Office u otros formatos a Markdown; requiere `uvx` y descarga dependencias al primer uso. |
| `self-improvement` | Cuando una tarea amerite registrar una corrección o aprendizaje estructurado. No instala hooks; en este Cerebro se prioriza el protocolo local y toda promoción requiere revisión. |

Las copias de `frontend-design`, `humanizer` y `markdown-converter` están incluidas en `.agents/skills/` de este repositorio. `self-improvement` permanece solo en la instalación actual: su fuente no publica licencia de redistribución.

Codex podrá seleccionar estas skills cuando la descripción coincida con la tarea. No se configuró activación por defecto ni ejecución al iniciar una sesión.

## Skill localizada en el proyecto Juan

- `token-saver`: compacta el contexto de QUANTUM FX / INVICTUS TRADING OS y señala qué archivos inspeccionar para evitar leer el repositorio entero. Usarla para preguntas, cambios de código, revisiones de arquitectura o documentación de ese proyecto. Fuente: `C:\Users\NAHUEL\Documents\juan\junchito-el-botcito\.agents\skills\token-saver\SKILL.md`.

## Relacionado

- [Catálogo principal de skills](skills.md)
- [Guía para instalar y migrar](instalacion-y-migracion.md)
- [Registro de cambios de skills y MCP](../05-registro/detalle-skills.md)
- [Skills del plugin Obsidian](obsidian-skills.md)
