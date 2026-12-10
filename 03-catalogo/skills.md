# Catálogo de skills

Este archivo es el inventario central. Las skills propias y portables nuevas van en `.agents/skills/` dentro de este repositorio. Las skills de plugins o del sistema se registran aquí, pero no se copian automáticamente.

## Skills propias o de proyecto

| Skill | Ubicación | Alcance | Estado |
|---|---|---|---|
| `token-saver` | `C:\Users\NAHUEL\Documents\juan\junchito-el-botcito\.agents\skills\token-saver\SKILL.md` | Solo QUANTUM FX / INVICTUS TRADING OS | Skill del proyecto Juan; leer antes de trabajar allí, no mover |
| Plugin oficial `obsidian` | Marketplace `obsidian-skills` | Notas Obsidian, bases, canvas, CLI, captura web, plantillas y Sync/Publish | Instalado y habilitado en Codex 1.2.3; ver [mapa de sus skills](obsidian-skills.md) |
| `markdown-converter` | Repositorio `intellectronica/agent-skills` | Convertir documentos y otros formatos a Markdown para revisar o importar contenido; especialmente útil en PP/Office | Recomendada para uso puntual; no instalada. Ver [evaluación de repositorios](repositorios/desarrollo-y-seguridad.md) |
| Plugin ECC | `affaan-m/ECC`, integración nativa de Codex | Workflows y skills de programación, TDD, revisión, seguridad y arquitectura; incluye configuración MCP y hook | Evaluado; instalación pendiente de aprobación explícita. Ver [evaluación y permisos](repositorios/desarrollo-y-seguridad.md#ecc) |
| Playwright Skill | `testdino-hq/playwright-skill` | Prácticas para automatización y pruebas web con Playwright | Candidata de terceros; no instalada. Ver [ficha](repositorios/desarrollo-y-seguridad.md) |
| Frontend Design | `anthropics/skills`, `frontend-design` | Guía de diseño visual para interfaces | Candidata; no instalada. Verificar términos en [ficha](repositorios/desarrollo-y-seguridad.md) |
| Skill Evolver | `jiahonglu12/skill-evolver` | Según el enlace recibido, propone parches para mejorar skills `SKILL.md` usando retroalimentación de uso | Pendiente de validar: el repositorio no se pudo consultar en esta revisión. No instalar todavía. Ver [catálogo transversal](evolucion-agentes.md) |
| Self-Improving Agent | `pskoett/self-improving-agent` | Registra errores, correcciones y aprendizajes estructurados para revisión y posible promoción | El repositorio actual indica que es solo para OpenClaw; no instalar como skill de Codex. Ver [catálogo transversal](evolucion-agentes.md) |
| Humanizer | `blader/humanizer` | Revisión opcional para reducir patrones comunes de prosa generada por IA | MIT; declara compatibilidad con Codex. Candidata no instalada; no perfila la voz del usuario ni busca evadir detectores. Ver [flujo PDF y estilo](flujo-pdf-y-estilo.md) |
| Anthropic Financial Services | `anthropics/financial-services` | Skills y agentes para modelado y operaciones financieras institucionales | Revisado; diseñado para Claude Cowork/Managed Agents, no instalable como plugin nativo Codex. Ver [evaluación](repositorios/finanzas-y-trading.md#anthropic-financial-services) |

## Skills disponibles en esta cuenta de Codex

- Globales encontradas en `C:\Users\NAHUEL\.agents\skills`: 26 (`automate`, `autopilot`, `canvas`, `create-hook`, `create-rule`, `create-skill`, `create-subagent`, `deploy-with-vercel`, `goal`, `loop`, `migrate-to-skills`, `new-repo`, `onboard`, `origin`, `rename-chat`, `review`, `review-bugbot`, `review-security`, `sdk`, `share`, `shell`, `split-to-prs`, `statusline`, `update-cli-config`, `update-cursor-settings`, `visualize`).
- Del sistema encontradas en `C:\Users\NAHUEL\.codex\skills\.system`: 6. Son `create-statusline`, `imagegen`, `openai-docs`, `review-agent`, `skill-creator` y `skill-installer`.
- Estas 32 skills pertenecen a la instalación/cuenta actual de Codex; no se copian a este repositorio. Al migrar, comprobar si Codex las vuelve a proporcionar en la otra cuenta.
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
