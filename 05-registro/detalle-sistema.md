# Registro detallado del sistema

Usá este archivo para cambios en las reglas generales, estructura, modos, plantillas o proceso de documentación del cerebro.

## Historial

### 2026-12-10 — Se cataloga Paperclip para orquestación multiagente

- **Motivo:** conservar la referencia exacta de Paperclip y distinguir la aplicación principal, documentación oficial y catálogo comunitario.
- **Cambio:** se creó la ficha [Orquestación de equipos de agentes](../03-catalogo/repositorios/orquestacion-agentes.md), se enlazó desde el índice de repositorios y desde el catálogo transversal de evolución.
- **Hallazgos:** Paperclip es una aplicación Node.js/React que organiza agentes externos con tareas, organigrama, skills compartidas, gates de aprobación, gastos reportados y rutinas/heartbeats. Declara compatibilidad con Codex. `paperclip-docs` es documentación oficial; `awesome-paperclip` es una lista comunitaria y sus plugins requieren evaluación individual.
- **Límites y estado:** no instalado ni conectado. Sus ejecuciones programadas pueden despertar agentes automáticamente y el corte por presupuesto puede retrasarse mientras se registra el uso o hay trabajo en curso. La ficha recomienda un entorno aislado, gasto bajo y acciones externas desactivadas o con aprobación.
- **Verificación:** README principal, documentación oficial y lista comunitaria consultados el 2026-12-10; sin instalación ni pruebas.

### 2026-12-10 — Se clasifican nuevos repositorios por área

- **Motivo:** ordenar la tanda nueva de repositorios para no mezclar finanzas con video, drones, análisis de binarios y control de escritorio.
- **Cambio:** se agregaron fichas separadas para generación visual/3D, drones/robótica, ingeniería inversa y agentes/control de escritorio; el índice ahora ubica cada tema por área. Los tres agentes de investigación financiera se incorporaron a la ficha de Finanzas y trading.
- **Estado:** catálogo documental; ningún repositorio nuevo fue instalado o ejecutado. Se registraron requisitos y límites conocidos, incluido que `computer-control-agents` está deprecado y que OSWorld es un benchmark/entorno de evaluación.
- **Ubicación:** índice [Repositorios evaluados](../03-catalogo/repositorios.md); fichas por [finanzas](../03-catalogo/repositorios/finanzas-y-trading.md), [video/3D](../03-catalogo/repositorios/generacion-visual-y-3d.md), [drones](../03-catalogo/repositorios/drones-y-robotica.md), [ingeniería inversa](../03-catalogo/repositorios/ingenieria-inversa.md) y [control de escritorio](../03-catalogo/repositorios/agentes-y-control-de-escritorio.md).
- **Verificación:** README y páginas públicas consultados el 2026-12-10; sin instalación ni pruebas de software.

### 2026-12-10 — Se incorpora Harness² como referencia transversal con cambios controlados

- **Motivo:** el usuario quiere que los agentes puedan mejorar con el uso en todas las áreas, sin que los cambios mezclen ni degraden las reglas del Cerebro.
- **Cambio:** se agregó `03-catalogo/harness2.md`, enlazado desde el índice del sistema, modo general, bots/VPN, finanzas, Office y catálogo de repositorios.
- **Alcance real:** Harness² es un framework experimental para refinar prompts, guardrails, memoria, herramientas, subagentes, skills, scripts y plugins mediante ejecuciones contrastadas. No integra automáticamente este cerebro ni aprende de todas las conversaciones. Las mejoras de un dominio se mantienen separadas.
- **Guardarraíl:** los cambios deben ir a una copia aislada, acompañados de evidencia y diff; las instrucciones compartidas requieren revisión antes de incorporarse. No se instaló ni ejecutó.
- **Seguridad/compatibilidad:** el ejecutor Codex del proyecto corre con el sandbox desactivado; la red no queda limitada por defecto. Se documentó usar red aislada/restringida. La guía pide Linux y Python 3.12 para benchmarks; los benchmarks con modelos pueden costar dinero.
- **Fuentes:** [README](https://github.com/google-research/harness2), [SETUP](https://github.com/google-research/harness2/blob/main/docs/SETUP.md), [EXPERIMENTS](https://github.com/google-research/harness2/blob/main/docs/EXPERIMENTS.md). Consultados el 2026-12-10.

### 2026-12-10 — Se amplía el catálogo transversal de evolución de agentes

- **Motivo:** comparar proyectos para que skills, memoria, workflows y prompts mejoren con retroalimentación sin aplicar cambios incorrectos a todas las áreas.
- **Cambio:** se creó `03-catalogo/evolucion-agentes.md` con Skill Evolver, Self-Improving Agent, EvoAgentX, Letta, Agent Zero, DSPy y TextGrad, separados por objetivo y mecanismo. El catálogo quedó enlazado desde el índice, los modos general/bots/finanzas/Office, Harness² y AGENTS.md.
- **Hallazgos de compatibilidad:** el repo `pskoett/self-improving-agent` actualmente declara ser solo OpenClaw y remite a otra versión para otros agentes. Letta informa que su código activo se movió a `letta-ai/letta-code`. El URL de Skill Evolver no fue accesible ni verificable desde esta revisión; quedó marcado como pendiente de validación.
- **Guardarraíl:** capturar observaciones y crear propuestas puede automatizarse en borradores aislados; promoverlas a instrucciones compartidas requiere métrica, evaluación de regresiones y revisión. Memoria persistente, optimización automática y autonomía de sistema operativo son capacidades distintas.
- **Estado:** evaluación documental; no se clonó, instaló, ejecutó ni conectó ningún proyecto de esta lista.
- **Verificación:** se revisaron README/documentación pública de los proyectos accesibles y los enlaces relativos del catálogo. No se ejecutaron pruebas de software.
- **Fuentes:** [Skill Evolver](https://github.com/jiahonglu12/skill-evolver), [Self-Improving Agent](https://github.com/pskoett/self-improving-agent), [EvoAgentX](https://github.com/EvoAgentX/EvoAgentX), [Letta](https://github.com/letta-ai/letta), [Agent Zero](https://github.com/agent0ai/agent-zero), [DSPy](https://github.com/stanfordnlp/dspy), [TextGrad](https://github.com/zou-group/textgrad).

### 2026-12-08 — Se crea el protocolo de cambios

- **Cambio:** se define que cada cambio guardado debe tener síntesis general y detalle por área.
- **Motivo:** conservar contexto útil para futuras IA y evitar reconstruir decisiones desde chats.
- **Ubicaciones:** `AGENTS.md`, `00-core/indice.md`, `05-registro/README.md` y plantillas de registro.
- **Estado:** creado; futuras modificaciones deben agregarse aquí y al resumen general.

### 2026-12-08 — Se agregan enlaces y puentes temáticos

- **Cambio:** se define que los archivos relacionados deben enlazarse entre sí; para cruces entre áreas se crea un puente con referencias y contexto compartido.
- **Ejemplo inicial:** finanzas + bots, para combinar datos financieros confirmados con información técnica del bot sin fusionar ambos modos.
- **Ubicaciones:** reglas, índice, modos, conexiones, catálogos, registros y `06-puentes/`.
- **Estado:** puente inicial creado; agregar otros solo cuando aparezcan cruces útiles.
