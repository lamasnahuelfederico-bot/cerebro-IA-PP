# Orquestación de equipos de agentes

Fichas para coordinar agentes existentes. No son skills individuales ni se instalan en bloque.

## Paperclip

- **Aplicación:** [paperclipai/paperclip](https://github.com/paperclipai/paperclip), plataforma open source con servidor Node.js y UI React. Declara compatibilidad con Codex, Claude Code, Gemini CLI y otros runtimes.
- **Funciones:** tareas/tickets, organigrama, metas, skills compartidas, adaptadores/MCP, permisos, aprobaciones, seguimiento de costos y ejecuciones periódicas (“heartbeats” y rutinas). Organiza agentes externos; no reemplaza sus runtimes.
- **Licencia:** MIT según el repositorio principal.
- **Requisitos actuales:** Node.js 24.11+ y pnpm 9.15+ para desarrollo; el quickstart oficial usa `npx paperclipai@latest onboard --yes`. Las opciones de autenticación, modo de acceso y entorno se deben revisar en la guía vigente antes de configurar.
- **Costos:** muestra gasto reportado y permite límites/pausas; la documentación advierte que la contabilidad usa consumo registrado y que uso en curso o retrasos pueden demorar el corte. Un presupuesto configurado no es garantía de detener instantáneamente cada solicitud.
- **Gobernanza:** soporta gates de revisión y aprobación, conexiones con permisos y controles por organización. La presencia de esos controles no hace inocuas las tareas: heartbeats y rutinas pueden despertar agentes sin intervención manual.
- **Estado:** candidato de alto interés para coordinar varios agentes Codex; no instalado ni conectado. Antes de probar, usar un entorno aislado, límite de presupuesto pequeño, solo un agente y un proyecto de prueba, con acciones externas en modo Ask/Off.

### Repositorios asociados

- **Documentación oficial:** [paperclipai/paperclip-docs](https://github.com/paperclipai/paperclip-docs) y [docs.paperclip.ing](https://docs.paperclip.ing/). Incluye guías, referencia de API/CLI, adaptadores y despliegue. No es otro runtime.
- **Directorio comunitario:** [gsxdsm/awesome-paperclip](https://github.com/gsxdsm/awesome-paperclip) lista plugins, integraciones, MCP, memoria y plantillas. Es comunitario, no un conjunto oficial/verificado por Paperclip; revisar licencia, permisos, código, acceso a secretos y mantenimiento de cada extensión por separado.

## Relacionado

- [Evolución de agentes](../evolucion-agentes.md)
- [Agentes y control de escritorio](agentes-y-control-de-escritorio.md)
- [Índice de repositorios](../repositorios.md)
