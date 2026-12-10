# Evolución de agentes, skills y prompts

Catálogo transversal para investigar mejoras con retroalimentación. Se enlaza desde todas las áreas, pero cada área conserva sus propios ejemplos, métricas, memoria y reglas. Los repositorios están evaluados documentalmente; ninguno se instaló ni conectó.

## Mapa rápido

| Si se quiere mejorar… | Revisar primero | Cómo funciona | Límite principal |
|---|---|---|---|
| Skills `SKILL.md` | [Skill Evolver](https://github.com/jiahonglu12/skill-evolver) | Según la descripción aportada, observa fricciones y propone parches a una skill. | La página y README no se pudieron verificar en esta revisión. No instalar hasta confirmar contenido, licencia, compatibilidad y escritura. |
| Aprendizajes del trabajo diario | [Self-Improving Agent](https://github.com/pskoett/self-improving-agent) | Registra correcciones, fallos y pedidos en Markdown; las reglas recurrentes se pueden promover al workspace. | La versión de este enlace es solo OpenClaw; el hook opcional revisa la sesión y tiene que habilitarse. No es plug-and-play para Codex. |
| Workflows multiagente | [EvoAgentX](https://github.com/EvoAgentX/EvoAgentX) | Construye/evalúa workflows y usa optimizadores como TextGrad, MIPRO o AFlow con métricas. | Framework de investigación/aplicación; necesita tareas y evaluación reproducible, y llamadas a modelos pueden costar. |
| Memoria persistente de un agente | [Letta](https://github.com/letta-ai/letta) | Runtime de agentes con memoria/state que se conserva y puede actualizarse entre sesiones. | Es una plataforma/runtime separado. El repositorio señala que el código activo pasó a [`letta-ai/letta-code`](https://github.com/letta-ai/letta-code). |
| Agente autónomo con herramientas/sistema operativo | [Agent Zero](https://github.com/agent0ai/agent-zero) | Da al agente un entorno Linux, terminal, navegador y memoria/herramientas persistentes. | No es una skill para Codex; puede acceder a archivos locales si se montan. Mantenerlo aislado y limitar conexiones. |
| Prompts de programa con métrica | [DSPy](https://github.com/stanfordnlp/dspy) | Declara un programa LM y optimiza instrucciones/ejemplos con métricas; MIPROv2 y GEPA exploran y comparan candidatos. | Requiere programa evaluable, conjunto de ejemplos y métrica; no cambia automáticamente este cerebro ni sustituye validación independiente. |
| Instrucciones mediante crítica textual | [TextGrad](https://github.com/zou-group/textgrad) | Usa críticas textuales de un LLM como “gradientes” para iterar sobre variables/prompts. | La analogía de retropropagación es conceptual; los cambios dependen del evaluador/modelo y requieren criterios de aceptación. |
| Harness general del agente | [Harness²](harness2.md) | Propone, prueba y compone cambios en prompts, skills, herramientas, memoria y orquestación con evidencia de ejecución. | Ejecutor Codex con sandbox desactivado y red sin restringir por defecto; ver ficha antes de cualquier prueba. |

## Diferencias prácticas

- **Capturar experiencia**: Self-Improving Agent. Conserva observaciones estructuradas; la promoción de una nota al comportamiento permanente es otro paso.
- **Cambiar una skill**: Skill Evolver, si su repo puede verificarse. Hasta entonces, tratarlo como pista sin validar.
- **Optimizar un flujo multiagente**: EvoAgentX o Harness² con benchmark y línea base.
- **Mantener memoria de un agente en producción**: Letta. Esto guarda estado/contexto, no demuestra que la conducta haya mejorado.
- **Probar un agente autónomo aislado**: Agent Zero, que es un entorno completo y no una integración pequeña.
- **Buscar el mejor prompt/programa con ejemplos y una métrica**: DSPy; TextGrad es otra ruta basada en crítica textual.

No combinar varios optimizadores en una cadena al principio. Usar una herramienta por experimento y comparar con la línea base; si la métrica está mal diseñada, el sistema puede aprender a maximizar el número sin mejorar la utilidad real.

## Ciclo recomendado para el Cerebro

1. **Captura**: anotar una corrección o fallo mínimo, sin transcripciones enteras, credenciales ni datos sensibles.
2. **Clasificación**: asignar un área concreta —general, bots, finanzas, Office, seguridad o conocimiento— y marcar el aprendizaje como pendiente.
3. **Propuesta**: crear una copia de `SKILL.md`, prompt o modo en un área temporal; generar un diff pequeño.
4. **Evaluación**: comparar versión base y candidata con ejemplos aprobados que no incluyan información privada; fijar antes una métrica de calidad y criterios de no regresión.
5. **Aprobación**: aceptar solo mejoras demostradas, revisar instrucciones y scripts, y usar Semgrep/Gitleaks si se cambia código.
6. **Promoción**: mover manualmente el cambio al área correcta y registrarlo según el [protocolo](../05-registro/README.md). Revertir si aparecen regresiones.

La captura y las propuestas pueden automatizarse en una carpeta de borradores. No se habilita la promoción automática a `AGENTS.md`, modos, puentes o skills globales: una corrección de una tarea puede ser local, incompleta o equivocada en otra área.

## Selección sugerida

- **Para este Cerebro/Codex:** empezar con un registro Markdown de propuestas y una carpeta de pruebas separada. No instalar el Self-Improving Agent enlazado como si fuera compatible: su repo actual es OpenClaw-only. Investigar Skill Evolver solo después de poder inspeccionar la fuente.
- **Para una app propia con dataset y métrica:** DSPy es el candidato más enfocado en optimización cuantitativa de instrucciones/programas.
- **Para arquitectura multiagente experimental:** EvoAgentX o Harness² en sandbox aislado, usando un conjunto pequeño y costo acotado.
- **Para memoria de agentes:** Letta solo si se decide operar un runtime separado y definir políticas de retención.
- **Para autonomía con terminal y navegador:** Agent Zero únicamente en instancia aislada, sin montar carpetas privadas ni credenciales al principio.

## Estado y enlaces por área

- **Estado de todos:** no instalados, no ejecutados ni conectados.
- [Harness²](harness2.md) · [modo general](../01-modos/general.md) · [bots/VPN](../01-modos/bots-vpn.md) · [finanzas](../01-modos/finanzas.md) · [Office](../01-modos/trabajo-office.md).

## Fuentes consultadas

- [Self-Improving Agent README](https://github.com/pskoett/self-improving-agent) y [versión multiagente referida por su README](https://github.com/pskoett/pskoett-ai-skills/tree/main/skills/self-improvement)
- [EvoAgentX README](https://github.com/EvoAgentX/EvoAgentX)
- [Letta README](https://github.com/letta-ai/letta)
- [Agent Zero README](https://github.com/agent0ai/agent-zero)
- [DSPy README](https://github.com/stanfordnlp/dspy), [MIPROv2](https://github.com/stanfordnlp/dspy/blob/main/docs/docs/api/optimizers/MIPROv2.md), [guía de optimizadores](https://github.com/stanfordnlp/dspy/blob/main/docs/docs/diving-deeper/choosing-an-optimizer.md)
- [TextGrad README](https://github.com/zou-group/textgrad)
- [Skill Evolver](https://github.com/jiahonglu12/skill-evolver) — enlace proporcionado; no se pudo validar la página o su contenido en esta revisión.
