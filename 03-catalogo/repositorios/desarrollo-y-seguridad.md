# Desarrollo y seguridad

Herramientas para revisar o construir software. Para inspeccionar repositorios ajenos, comenzar por la [guía prioritaria](../analisis-repositorios.md); no ejecutar sus scripts durante la revisión.

| Proyecto | Clasificación y estado | Decisión |
|---|---|---|
| [Semgrep](https://github.com/semgrep/semgrep) y [Semgrep Rules](https://github.com/semgrep/semgrep-rules) | Analizador estático y reglas. Semgrep instalado, pero Windows bloquea su binario interno; reglas documentadas. | Prioridad para patrones y vulnerabilidades; consultar detalles y límites en la guía. |
| [Gitleaks](https://github.com/gitleaks/gitleaks) | Escáner de secretos en archivos e historial Git; v8.30.1 reportado instalado. | Prioridad junto a Semgrep. Ninguno certifica que el repo sea seguro. |
| [NVIDIA SkillSpector](https://github.com/NVIDIA/SkillSpector) | Escanea skills, `SKILL.md`, MCP skills y paquetes en busca de prompt injection, exfiltración y patrones peligrosos. | Candidato prioritario antes de instalar skills externas; no instalado. Su análisis LLM puede enviar contenido al proveedor y su documentación advierte problemas de extensiones nativas bajo WDAC. Ver [protocolo de escaneo](../analisis-repositorios.md#escaneo-de-skills-y-paquetes-de-agentes). |
| [Playwright](https://github.com/microsoft/playwright) | Framework de automatización y pruebas de navegador, no escáner de seguridad. | Incorporar solo al trabajar con pruebas/UI. |
| [Playwright Skill](https://github.com/testdino-hq/playwright-skill) | Skill de terceros para flujos con Playwright. | Candidata no instalada; revisar instrucciones antes de agregar. |
| [Frontend Design](https://github.com/anthropics/skills/tree/main/skills/frontend-design) | Skill de diseño visual del repositorio de Anthropic. | Candidata no instalada; consultar sus términos en la fuente. |
| [Everything Claude Code (ECC)](https://github.com/affaan-m/ECC) | Plugin/colección para agentes de programación. | Evaluado; instalación pendiente de aprobación explícita tras rechazo automático por hook persistente y MCP. Ver [ficha ECC](#ecc). |
| [markdown-converter](https://github.com/intellectronica/agent-skills) y [MarkItDown](https://github.com/microsoft/markitdown) | Conversión documental, no análisis de código. | `markdown-converter` recomendada bajo demanda; MarkItDown MCP evaluado, no instalado. |

## ECC

- **Propósito:** workflows y skills para TDD, revisión, seguridad, arquitectura y programación.
- **Versión y compatibilidad:** versión 2.2.3 revisada; integración nativa para Codex según el repositorio.
- **Permisos:** declara muchas skills, MCP `chrome-devtools` y hook `SessionStart`; el hook puede persistir entre sesiones y el plugin tiene acciones interactivas de lectura/escritura.
- **Estado:** no instalado. El revisor automático rechazó la instalación por incorporar hook persistente y MCP desde repo público. No se reintentó ni se eludió el bloqueo.
- **Fuentes:** [README](https://github.com/affaan-m/ECC), [manifiesto](https://github.com/affaan-m/ECC/blob/main/.codex-plugin/plugin.json), [notas Codex](https://github.com/affaan-m/ECC/blob/main/.codex-plugin/README.md), [seguridad](https://github.com/affaan-m/ECC/blob/main/SECURITY.md).

## Límites de análisis

Semgrep y Gitleaks son las herramientas prioritarias registradas para inspección local. Un resultado limpio no prueba ausencia de malware, y los hallazgos requieren revisión. No introducir credenciales ni código sensible en servicios externos sin revisar el destino de datos.

## Relacionado

- [Catálogo de skills](../skills.md)
- [Registro de skills y MCP](../../05-registro/detalle-skills.md)
