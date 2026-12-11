# Catálogo de skills

Este archivo es el inventario central. Las skills propias y portables nuevas van en `.agents/skills/` dentro de este repositorio. Las skills de plugins o del sistema se registran aquí, pero no se copian automáticamente.

## Skills propias o de proyecto

| Skill | Ubicación | Alcance | Estado |
|---|---|---|---|
| `token-saver` | `C:\Users\NAHUEL\Documents\juan\junchito-el-botcito\.agents\skills\token-saver\SKILL.md` | Solo QUANTUM FX / INVICTUS TRADING OS | Skill del proyecto Juan; leer antes de trabajar allí, no mover |
| Plugin oficial `obsidian` | Marketplace `obsidian-skills` | Notas Obsidian, bases, canvas, CLI, captura web, plantillas y Sync/Publish | Instalado y habilitado en Codex 1.2.3; ver [mapa de sus skills](obsidian-skills.md) |
| `markdown-converter` | `.agents/skills/markdown-converter/SKILL.md` | Convertir PDF, Word, Excel, PowerPoint y otros formatos a Markdown cuando una tarea lo requiera | Copia portable en este repositorio, CC0; requiere `uvx` y descarga dependencias al primer uso. Ver [flujo PDF/estilo](flujo-pdf-y-estilo.md) |
| Plugin ECC | `affaan-m/ECC`, integración nativa de Codex | Workflows y skills de programación, TDD, revisión, seguridad y arquitectura; incluye configuración MCP y hook | El revisor automático rechazó la instalación por el hook persistente y MCP. No se eludió el bloqueo. Ver [evaluación y permisos](repositorios/desarrollo-y-seguridad.md#ecc) |
| Playwright Skill | `testdino-hq/playwright-skill` | Prácticas para automatización y pruebas web con Playwright | No instalada: el `SKILL.md` publicado presenta frontmatter YAML inválido. Ver [ficha](repositorios/desarrollo-y-seguridad.md) |
| Frontend Design | `.agents/skills/frontend-design/SKILL.md` | Guía de dirección visual, tipografía y composición para interfaces | Copia portable en este repositorio, Apache-2.0; activar al diseñar o remodelar interfaces. Ver [ficha](repositorios/desarrollo-y-seguridad.md) |
| Skill Evolver | `jiahonglu12/skill-evolver` | Según el enlace recibido, propone parches para mejorar skills `SKILL.md` usando retroalimentación de uso | Pendiente de validar: el repositorio no se pudo consultar en esta revisión. No instalar todavía. Ver [catálogo transversal](evolucion-agentes.md) |
| Self-Improvement | `C:\Users\NAHUEL\.codex\skills\self-improvement\SKILL.md` | Registrar correcciones, fallos y aprendizajes en Markdown para revisión | Disponible solo en esta instalación: la fuente no publica licencia de redistribución y por eso no se copia aquí. No instala hooks. En este Cerebro respetar el [protocolo de registro](../05-registro/README.md). Ver [catálogo transversal](evolucion-agentes.md) |
| Humanizer | `.agents/skills/humanizer/SKILL.md` | Revisar prosa para conservar el contenido y reducir patrones formulaicos | Copia portable en este repositorio, MIT; no perfila por sí sola la voz del usuario ni busca evadir detectores. Ver [flujo PDF y estilo](flujo-pdf-y-estilo.md) |
| Caveman | `JuliusBrussee/caveman` | Respuestas más compactas; el proyecto también ofrece un proxy local opcional para comprimir salidas de herramientas y recuperar el original | MIT; candidato no instalado. Puede alterar el nivel de detalle; usar solo si se busca concisión, no como estilo global. Ver [ficha](repositorios/modelos-y-memoria.md) |
| Anthropic Financial Services | `anthropics/financial-services` | Skills y agentes para modelado y operaciones financieras institucionales | Revisado; diseñado para Claude Cowork/Managed Agents, no instalable como plugin nativo Codex. Ver [evaluación](repositorios/finanzas-y-trading.md#anthropic-financial-services) |
| LLM Council | `aiwithremy/claude-skills-llm-council` | Debate estructurado para decisiones con enfoques diversos y revisión cruzada; aplicado a planillas en Trabajo/Office | Skill fuente para Claude Code/Cowork; no instalada como skill de Codex. Método adaptado bajo demanda en el [modo Trabajo/Office](../01-modos/trabajo-office.md) y su [ficha](repositorios/office-y-documentos.md#llm-council) |

## Skills disponibles en esta cuenta de Codex

- Globales encontradas en `C:\Users\NAHUEL\.agents\skills`: 26 (`automate`, `autopilot`, `canvas`, `create-hook`, `create-rule`, `create-skill`, `create-subagent`, `deploy-with-vercel`, `goal`, `loop`, `migrate-to-skills`, `new-repo`, `onboard`, `origin`, `rename-chat`, `review`, `review-bugbot`, `review-security`, `sdk`, `share`, `shell`, `split-to-prs`, `statusline`, `update-cli-config`, `update-cursor-settings`, `visualize`).
- Del sistema encontradas en `C:\Users\NAHUEL\.codex\skills\.system`: 6. Son `create-statusline`, `imagegen`, `openai-docs`, `review-agent`, `skill-creator` y `skill-installer`.
- Instaladas globalmente desde repositorios para uso bajo demanda en `C:\Users\NAHUEL\.codex\skills`: `frontend-design`, `humanizer`, `markdown-converter` y `self-improvement`. Las primeras tres también tienen copia portable en `.agents/skills/` dentro de este repositorio. No se añadieron hooks, MCP ni ejecución automática al inicio de sesión.
- Las 26 skills globales de la cuenta y las 6 administradas por Codex no se copian aquí; su disponibilidad depende de la instalación nueva. `self-improvement` tampoco se incluye porque su fuente no publica licencia de redistribución.
- No encontré carpetas globales de skills de Claude Code ni Gemini CLI en sus ubicaciones habituales de este equipo.

## Agregar una skill

Guardá las skills propias en `.agents/skills/<nombre>/SKILL.md`. Para que una IA sepa cuándo usarla, registrá nombre, propósito, qué hace, cuándo activarla, alcance, límites, requisitos, plataformas compatibles, ubicación, instalación y fecha de revisión. Revisá su contenido y scripts antes de instalarla. Preferí el formato abierto `SKILL.md` y adaptá la instalación a cada plataforma.

Después de agregar, quitar o modificar una skill, actualizá este catálogo, `03-catalogo/skills-codex.md` si corresponde y `05-registro/detalle-skills.md`. Sumá una síntesis al registro general.

## Relacionado

- [Mapa de skills de Codex](skills-codex.md)
- [Mapa de skills de Obsidian](obsidian-skills.md)
- [Guía de instalación y migración](instalacion-y-migracion.md)
- [Índice de repositorios evaluados](repositorios.md)
- [PDF a Markdown y perfil de voz para Office](flujo-pdf-y-estilo.md)
- [Registro detallado de skills y MCP](../05-registro/detalle-skills.md)
- [Resumen general](../05-registro/resumen-general.md)
