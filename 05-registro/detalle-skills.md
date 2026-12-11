# Registro detallado de skills y MCP

Este registro explica las incorporaciones y cambios. El catálogo indica qué existe; las instrucciones completas siguen en el `SKILL.md` o en la documentación original.

### 2026-12-10 — Se agregan copias portables de tres skills al repositorio

- **Motivo:** el usuario pidió que al clonar el repositorio en otra computadora también estén disponibles las skills, no solo sus nombres en el catálogo.
- **Cambio:** se copiaron `frontend-design`, `humanizer` y `markdown-converter` a `.agents/skills/`, conservando archivos auxiliares y licencias Apache-2.0, MIT y CC0, respectivamente. Se actualizaron los catálogos para distinguir el contenido portable de las skills propias de una instalación de Codex.
- **Límite:** `self-improvement` no se copió porque su repositorio fuente no publica licencia de redistribución. Las skills globales y del sistema de Codex tampoco forman parte de este repositorio.
- **Verificación y publicación:** las tres carpetas contienen `SKILL.md` y se conservan las licencias correspondientes; Codex documenta `.agents/skills/` como ubicación de skills del proyecto. Gitleaks escaneó aproximadamente 1,79 MB de contenido y no encontró secretos. Los cambios y archivos nuevos se publicaron en `main` mediante el commit `06caa652b56634b00895206d0d9e7769e8821184`; se confirmó la lectura remota de los tres `SKILL.md`.

### 2026-12-10 — Se agregan herramientas de análisis de skills, memoria y acceso web

- **SkillSpector:** se añadió a la guía de análisis como herramienta específica para revisar `SKILL.md`, carpetas, repositorios y ZIP antes de instalar skills; complementa Semgrep/Gitleaks, no los reemplaza. Apache-2.0. Quedó candidato prioritario pero no instalado. El modo LLM envía archivos elegibles al proveedor; `--no-llm` conserva el análisis del contenido local, mientras las consultas OSV envían coordenadas de dependencias si no se configura una base local. El README advierte de posible bloqueo de extensiones nativas bajo Windows Application Control; el Python local reportado previamente es 3.15.2, para el cual faltan ruedas YARA en PyPI.
- **Claude-Mem:** memoria automática por hooks compatible según su README con Codex. Captura actividad de herramientas, genera observaciones mediante un observer/modelo, las guarda en SQLite e inyecta contexto en siguientes sesiones; cloud sync e imágenes tienen opciones de configuración. Apache-2.0; candidato no instalado. Requiere revisar qué se captura y a qué modelo/proveedor se envía antes de habilitarlo.
- **Agent Reach:** CLI/adaptadores de lectura web y social; algunos canales usan cookies/sesiones de navegador. MIT; no instalado. Su documentación recomienda cuentas secundarias y hay un reporte de auditoría sobre extracción/persistencia amplia de cookies; verificar la versión y el alcance antes de configurar una plataforma.
- **Caveman:** skill `$caveman` y proxy opcional para salida concisa/compresión reversible. MIT; candidato no instalado, porque puede cambiar el nivel de detalle y el estilo global.
- **Free LLM API Resources:** se distingue el directorio comunitario de APIs gratuitas de la aplicación/router `tashfeenahmed/freellmapi` ya registrada. El repositorio de recursos no pudo abrirse directamente en esta revisión y no es una herramienta ejecutable confirmada; queda como lista por verificar.
- **Ubicaciones:** [análisis de repositorios y skills](../03-catalogo/analisis-repositorios.md), [modelos/memoria](../03-catalogo/repositorios/modelos-y-memoria.md), [acceso web/social](../03-catalogo/repositorios/acceso-web-social.md), [catálogo de skills](../03-catalogo/skills.md).
- **Fuentes:** [SkillSpector](https://github.com/NVIDIA/SkillSpector), [Claude-Mem](https://github.com/thedotmack/claude-mem), [Agent Reach](https://github.com/Panniantong/Agent-Reach), [reporte de cookies](https://github.com/Panniantong/Agent-Reach/issues/446), [Caveman](https://github.com/JuliusBrussee/caveman), [Free LLM API Resources](https://github.com/cheahjs/free-llm-api-resources). Consultadas el 2026-12-10.

### 2026-12-10 — Humanizer se agrega como candidata para revisión de textos

- **Propósito:** reducir patrones comunes de prosa generada por IA en una pasada de edición.
- **Origen/licencia/compatibilidad:** [blader/humanizer](https://github.com/blader/humanizer), MIT; el repo declara que funciona con Codex y otros agentes que soportan skills.
- **Límites:** no extrae ni imita por sí misma el estilo de Nahuel; su propio README dice que no busca evadir detectores. Usarla solo como revisión optativa después de construir un perfil de voz, comparando el resultado para no borrar sus rasgos personales.
- **Estado:** candidata no instalada. El proceso de análisis de voz y documentos está en [flujo PDF y estilo](../03-catalogo/flujo-pdf-y-estilo.md); ficha y alcance en el registro de PP.
- **Verificación:** README consultado el 2026-12-10. No se instaló la skill ni se procesaron archivos Word/PDF.

### 2026-12-10 — Se organiza el catálogo de repositorios por área

- **Motivo:** el catálogo reunía proyectos de seguridad, modelos, memoria, trading, aprendizaje por YouTube y documentos, lo que podía hacer parecer que todos se instalan o cumplen la misma función.
- **Cambio:** `03-catalogo/repositorios.md` quedó como índice y las fichas se distribuyeron en `repositorios/desarrollo-y-seguridad.md`, `modelos-y-memoria.md`, `finanzas-y-trading.md`, `youtube-y-conocimiento.md` y `office-y-documentos.md`.
- **Clasificación:** se separaron herramientas de CLI, skills, plugins, MCP, gateways, memoria y motores de backtesting; se identificaron como alternativas FreeLLMAPI/OmniRoute y como opciones de captura LLM Wikid/Fabric. Se agregó Headroom como candidato MCP. ECC mantiene su estado de no instalado y aprobación pendiente tras rechazo automático.
- **Precauciones documentadas:** usar Semgrep/Gitleaks como prioridad de inspección, sin asumir que un escaneo demuestra seguridad; aislar herramientas que escriben o guardan conversaciones; no conectar brokers ni operar en vivo; registrar procedencia al resumir material de YouTube; evaluar licencia, scripts, permisos y tratamiento de datos antes de instalar.
- **Alcance:** se ordenó documentación local del Cerebro. No se descargó, instaló ni ejecutó ninguno de los repositorios listados, y no se editaron proyectos externos Juan o PP.
- **Enlaces actualizados:** índice core, catálogo de skills y MCP, modos de finanzas y Office, resumen general y enlaces históricos principales.
- **Verificación:** se revisaron rutas Markdown y los enlaces relativos tras el cambio; no se ejecutaron pruebas de software ni escaneos de repositorios.
- **Ubicación:** [índice de repositorios](../03-catalogo/repositorios.md).
- **Fuentes:** páginas y README de los repositorios enlazados desde cada ficha; la lista de Nasdaq se normalizó a la ficha directa `dws-data/nas-orb-backtester` en vez del índice temático recibido.

## Ficha requerida para cada skill propia

- **Nombre y versión:**
- **Propósito:** para qué sirve.
- **Qué hace:** tareas o resultados que produce.
- **Cuándo usarla:** señales o tipos de pedido que deben activarla.
- **Cuándo no usarla:** límites y casos fuera de alcance.
- **Entradas y resultado esperado:**
- **Requisitos o dependencias:**
- **IA y compatibilidad:**
- **Ubicación de la fuente:**
- **Instalación y actualización:**
- **Origen, licencia y fecha de revisión:**

## Historial

### 2026-12-09 — Se evalúan Anthropic Financial Services y MROffice/MRNote

- **Anthropic Financial Services:** repositorio oficial con licencia Apache-2.0; ofrece skills, agentes y 11 conectores MCP financieros para Claude Cowork o Managed Agents. No lista integración nativa Codex; varios conectores requieren suscripciones o claves. El README lo describe como borradores para revisión profesional y excluye asesoría y ejecución de operaciones. Se registró como revisado/no instalado, sin copiar skills al modo de finanzas.
- **MROffice:** licencia AGPL-3.0; su README indica que ahora continúa en `mrnote-ai/MRNote`. El sucesor ofrece un MCP compatible con Codex para crear, abrir, leer, modificar, renderizar y exportar documentos. El servidor hospedado usa OAuth y procesamiento/retención MR Office; el local requiere Node.js 22+ y guarda documentos localmente, pero utiliza recursos/servicios MR Office. No se instaló ni conectó por sus permisos de escritura sobre documentos y el flujo de datos.
- **Ubicaciones:** repositorios en `03-catalogo/repositorios.md`, skills financieras en `03-catalogo/skills.md` y candidato MCP en `03-catalogo/mcp.md`.
- **Fuentes:** [Anthropic Financial Services](https://github.com/anthropics/financial-services), [MROffice](https://github.com/XinaTian/MROffice), [MRNote](https://github.com/mrnote-ai/MRNote), [guía MCP](https://mr-note.com/en-GB/developers/mcp/install), [retención](https://mr-note.com/en-GB/developers/trust/data-retention).


### 2026-12-09 — Se evalúa el plugin ECC para Codex

- **Origen y licencia:** [affaan-m/ECC](https://github.com/affaan-m/ECC), MIT; manifiesto `2.2.3` al revisar.
- **Propósito:** colección de workflows y skills de programación, TDD, revisión de código, seguridad y arquitectura para Codex y otros agentes.
- **Contenido Codex:** el manifiesto declara `skills/`, `.mcp.json` y `hooks/codex-hooks.json`. Las notas del plugin indican 281 skills, un MCP predeterminado `chrome-devtools` y un hook `SessionStart`; el hook requiere revisión y confianza explícitas en Codex. El manifiesto declara capacidades interactivas de lectura y escritura.
- **Requisitos y ruta oficial:** Codex con soporte de plugins. El repositorio indica `codex plugin marketplace add affaan-m/ECC` y luego `codex plugin add ecc@ecc`.
- **Evaluación de seguridad:** se revisaron README, manifiesto Codex, notas del plugin y SECURITY.md. ECC señala que hooks pueden ejecutar comandos y que MCP puede manejar credenciales; su guía también aclara que AgentShield requiere una instalación/versionado revisados por separado.
- **Estado:** evaluado, no instalado. El intento de instalación fue rechazado por el revisor automático por agregar un hook persistente y configuración MCP desde un repositorio público. No se intentó eludir la revisión. El usuario debe autorizar explícitamente esa instalación antes de reintentarlo.
- **Ubicación:** ficha en `03-catalogo/repositorios.md`; estado en `03-catalogo/skills.md`.
- **Fuentes:** [README](https://github.com/affaan-m/ECC), [manifiesto](https://github.com/affaan-m/ECC/blob/main/.codex-plugin/plugin.json), [notas del plugin](https://github.com/affaan-m/ECC/blob/main/.codex-plugin/README.md), [política de seguridad](https://github.com/affaan-m/ECC/blob/main/SECURITY.md).


### 2026-12-09 — Se evalúa FreeLLMAPI

- **Origen y licencia:** [tashfeenahmed/freellmapi](https://github.com/tashfeenahmed/freellmapi), MIT; se revisaron README, política de seguridad e instrucciones de instalación.
- **Propósito:** servidor local de API compatible que enruta solicitudes entre modelos/proveedores configurados; puede servir a clientes compatibles y ofrece una opción MCP.
- **Clasificación:** aplicación/servidor, no es una skill ni una herramienta de análisis de código. No reemplaza Semgrep o Gitleaks.
- **Requisitos:** app de escritorio para Windows o Docker/Node.js; hacen falta claves de proveedores para usar modelos.
- **Privacidad y límites:** el proyecto indica que cifra las claves en su base SQLite local y que las solicitudes se envían a los proveedores habilitados, sujetos a sus propias condiciones. El proyecto se declara para experimentación personal, sin SLA para niveles gratuitos. No enviar código privado o secretos a esos proveedores sin revisar términos y retención.
- **Estado:** evaluado y registrado en `03-catalogo/repositorios.md`; no instalado ni conectado a Codex. El comando `docker` no está disponible en el PATH revisado; no se comprobaron instalaciones alternativas de Node ni Microsoft Store.
- **Decisión:** se conserva como candidato separado para experimentar con modelos. No modificar la configuración de Codex ni activar un MCP sin una elección explícita del proveedor y los límites de datos.


### 2026-12-09 — Se priorizan Semgrep y Gitleaks para revisar repositorios

- **Motivo:** el usuario pidió instalar estos proyectos y priorizarlos para buscar código malicioso o problemas en otros repositorios.
- **Cambio:** Semgrep 1.189.0 se instaló con `uv tool install --python 3.14 semgrep`; Gitleaks 8.30.1 se instaló con WinGet (`Gitleaks.Gitleaks`). La prioridad y los comandos quedaron en `03-catalogo/analisis-repositorios.md`; el catálogo lista Semgrep, Semgrep Rules y Gitleaks.
- **Uso:** Semgrep busca patrones estáticos de código y vulnerabilidades. Gitleaks busca secretos en directorios e historial Git. Usar ambos al inspeccionar un repositorio, sin ejecutar sus scripts.
- **Verificación:** `gitleaks version` respondió `8.30.1`. `semgrep --version` falló porque Control de aplicaciones de Windows bloqueó su binario interno (`WinError 4551`); está instalado pero no operativo en este equipo. No se escaneó ningún repositorio.
- **Límites:** los hallazgos requieren revisión y pueden incluir falsos positivos; la ausencia de hallazgos no certifica que el repo sea seguro. `--config auto` puede consultar el registro remoto.
- **Origen:** [Semgrep](https://github.com/semgrep/semgrep), [Semgrep Rules](https://github.com/semgrep/semgrep-rules), [Gitleaks](https://github.com/gitleaks/gitleaks). Revisar licencias antes de redistribuir herramientas o reglas.


### 2026-12-09 — Se evalúan tres repositorios para skills y conversión

- **Repositorios:** `vercel-labs/skills`, `intellectronica/agent-skills` y `microsoft/markitdown`.
- **Vercel Skills CLI:** recomendado como administrador para instalar skills seleccionadas en agentes compatibles. No es una skill y no se instaló. El lock de proyecto permite restaurar las selecciones del proyecto; el alcance global tiene un lock separado.
- **Colección Intellectronica:** no instalar en bloque. `markdown-converter` fue elegida como candidata útil para PP/Office y conversión de documentos a Markdown; queda recomendada, no instalada. Las skills de APIs y servicios quedan pendientes hasta que se confirme que se usan esos servicios.
- **MarkItDown:** motor de conversión complementario. La CLI basta para conversiones puntuales. Su MCP se revisó y quedó no instalado porque puede acceder a URI locales/remotas con los permisos del proceso; requiere límites de acceso y no es necesario para el uso previsto.
- **Compatibilidad local:** el equipo tiene Node 24.21.0, compatible con el requisito del CLI consultado (22.20+). El Python detectado es 3.15.2, fuera del rango 3.10–3.14 indicado por MarkItDown; si se usa, debe hacerse en entorno aislado con una versión soportada.
- **Licencias consultadas:** repositorio de skills de Intellectronica CC0-1.0; MarkItDown MIT. Revisar de nuevo antes de redistribuir componentes.
- **Verificación:** revisión de README, documentación del CLI y manifiesto MCP el 2026-12-09. No se instalaron ni ejecutaron estos componentes.
- **Fuentes:** [Vercel Labs Skills](https://github.com/vercel-labs/skills), [Intellectronica Agent Skills](https://github.com/intellectronica/agent-skills), [skill markdown-converter](https://raw.githubusercontent.com/intellectronica/agent-skills/main/skills/markdown-converter/SKILL.md), [Microsoft MarkItDown](https://github.com/microsoft/markitdown).
- **Ubicación:** [catálogo de repositorios](../03-catalogo/repositorios.md), [catálogo de skills](../03-catalogo/skills.md), [catálogo MCP](../03-catalogo/mcp.md), [guía de migración](../03-catalogo/instalacion-y-migracion.md).

### 2026-12-09 — Se instala y clasifica el plugin oficial Obsidian

- **Cambio:** se agregó el marketplace `obsidian-skills` y se instaló el plugin `obsidian` en Codex.
- **Versión y estado:** 1.2.3; Codex lo muestra como `installed, enabled`.
- **Origen y licencia:** repositorio oficial `obsidianmd/obsidian-skills`; licencia MIT.
- **Propósito:** brindar siete skills para notas Obsidian, Bases, Canvas, CLI, Headless, extracción web y plantillas.
- **Ubicación por área:** Juan es la bóveda Obsidian existente; `defuddle` y `knap` son herramientas generales bajo demanda; Canvas puede usarse para mapas del cerebro; Bases y Headless quedan bajo pedido explícito.
- **Reinstalación:** instrucciones en `03-catalogo/instalacion-y-migracion.md`.
- **Límites:** no incluye MCP. Las herramientas CLI tienen dependencias documentadas en `03-catalogo/obsidian-skills.md`.
- **Verificación:** `codex plugin list --marketplace obsidian-skills` confirmó `installed, enabled`, versión 1.2.3.

### 2026-12-08 — Se fija la regla de documentación

- **Cambio:** toda skill agregada, modificada o retirada debe actualizar `03-catalogo/skills.md`, la ficha o descripción correspondiente y el resumen general.
- **Motivo:** permitir que otra IA encuentre la skill, entienda cuándo usarla y pueda instalarla al migrar de cuenta.
- **Inventario encontrado:** 26 skills globales y 6 skills del sistema en esta instalación de Codex; sus propósitos y señales de uso están en `03-catalogo/skills-codex.md`.
- **Skill de proyecto:** `token-saver` está en el repositorio Juan y sirve como mapa compacto para tareas de QUANTUM FX / INVICTUS TRADING OS. Su archivo original contiene el alcance y las instrucciones completas.
- **MCP:** todavía no hay conectores registrados como instalados.
- **Estado:** reglas e inventario documentados; no se instalaron ni copiaron skills.

## Relacionado

- [Catálogo de skills](../03-catalogo/skills.md)
- [Mapa de skills Codex](../03-catalogo/skills-codex.md)
- [Mapa de skills Obsidian](../03-catalogo/obsidian-skills.md)
- [Catálogo de repositorios](../03-catalogo/repositorios.md)
- [Guía de instalación y migración](../03-catalogo/instalacion-y-migracion.md)
- [Resumen general](resumen-general.md)

### 2026-12-09 — Se evalúan ocho repositorios del ecosistema Obsidian

- **Cambio:** se clasificaron ocho repositorios en una ficha nueva, con recomendación según aporte al Cerebro. No se instaló ningún plugin, tema, extensión o repositorio.
- **Ya disponible:** `obsidian-skills` está instalado en Codex y ya tiene un mapa individual de las siete skills. No duplicar ni instalar de nuevo para esta evaluación.
- **Mayor utilidad potencial:** Web Clipper como captura de fuentes web si se elige Obsidian para ese flujo; JSON Canvas para diagramas opcionales de modos y puentes; Obsidian Help como documentación oficial consultada por demanda.
- **Inspiración estructural:** Kepano muestra una bóveda personal de abajo hacia arriba, útil como referencia para notas relacionadas; sus categorías y carpetas personales no se copian al Cerebro.
- **Bajo demanda/opcional:** Importer solo durante migración real; Minimal solo por preferencia visual; Sample Plugin solo si se decide desarrollar una extensión propia.
- **Propuestas de mejora:** definir propiedades Markdown comunes y escasas, una bandeja de captura con revisión y procedencia, y campos claros para puentes entre áreas.
- **Verificación:** README y documentación de los repositorios consultados el 2026-12-09; sin instalaciones ni cambios en bóvedas externas.
- **Fuentes y decisión por repositorio:** [ficha del ecosistema Obsidian](../03-catalogo/obsidian-ecosistema.md).

### 2026-12-10 — Se instalan skills globales para uso bajo demanda

- **Motivo:** el usuario pidió instalar skills y capacidades de agentes provenientes de los repositorios compartidos y conservarlas para tareas futuras.
- **Skills instaladas:** `frontend-design` desde `anthropics/skills/skills/frontend-design`; `humanizer` desde `blader/humanizer`; `markdown-converter` desde `intellectronica/agent-skills/skills/markdown-converter`; y `self-improvement` portable desde `pskoett/pskoett-skills/skills/self-improvement`.
- **Ubicación:** `C:\Users\NAHUEL\.codex\skills\<nombre>\SKILL.md`. Se confirmó que las cuatro carpetas y sus archivos `SKILL.md` existen tras ejecutar el instalador oficial de Codex.
- **Activación:** quedan disponibles globalmente para que Codex las seleccione cuando la descripción coincida con la tarea. No se habilitaron hooks, MCP, procesos al inicio de sesión ni automatización de captura.
- **Uso y límites:** `markdown-converter` invoca `uvx markitdown`; la primera ejecución descarga dependencias. `humanizer` es una revisión de prosa opcional y no crea un perfil de voz. `frontend-design` se usa al diseñar interfaces. `self-improvement` registra aprendizajes manualmente; en este Cerebro manda el protocolo local, y toda promoción a instrucciones requiere revisión. Su skill menciona recursos complementarios `self-healing` que no se instalaron.
- **No instalado:** Playwright Skill quedó fuera porque el `SKILL.md` publicado presenta frontmatter YAML inválido; no se corrigió ni se ejecutó. Skill Evolver continúa sin verificarse. El repo `pskoett/self-improving-agent` del enlace original es OpenClaw; se instaló una skill portable separada del mismo autor, sin hooks. ECC conserva el rechazo del revisor automático para su combinación de hook persistente y MCP. Agentes/runtimes como Agent Zero, Letta, EvoAgentX, DSPy, TextGrad, Agent Reach y Claude-Mem no son skills portables o requieren servicios, credenciales, captura amplia o entornos separados; siguen documentados en sus fichas.
- **Verificación:** se revisaron los encabezados de los cuatro `SKILL.md` instalados y el inventario de carpetas en `C:\Users\NAHUEL\.codex\skills`. No se ejecutaron las skills ni se probaron conversiones.
- **Fuentes:** [Frontend Design](https://github.com/anthropics/skills/tree/main/skills/frontend-design), [Humanizer](https://github.com/blader/humanizer), [Markdown Converter](https://github.com/intellectronica/agent-skills/tree/main/skills/markdown-converter), [skill portable Self-Improvement](https://github.com/pskoett/pskoett-skills/tree/main/skills/self-improvement), [repo original Self-Improving Agent](https://github.com/pskoett/self-improving-agent).
- **Ubicación:** [catálogo](../03-catalogo/skills.md), [mapa Codex](../03-catalogo/skills-codex.md), [catálogo de evolución](../03-catalogo/evolucion-agentes.md) y [flujo PDF/estilo](../03-catalogo/flujo-pdf-y-estilo.md).
