# Modelos, contexto y memoria

Estas herramientas no inspeccionan código en busca de malware. Los gateways enrutan inferencia; las otras gestionan contexto o recuerdos. No habilitar varias capas a la vez sin una necesidad concreta.

| Proyecto | Función | Estado y notas |
|---|---|---|
| [FreeLLMAPI](https://github.com/tashfeenahmed/freellmapi) | Servidor/router local compatible con API de modelos. | Evaluado, no instalado; requiere proveedor y sus claves. Prompts salen hacia el proveedor habilitado. |
| [OmniRoute](https://github.com/cheaper-inference/omniroute) | Gateway compatible OpenAI con enrutamiento, fallback y caché. | Candidato, no instalado; se solapa con FreeLLMAPI. Requiere Node moderno o Docker según su guía. |
| [Headroom](https://github.com/headroomlabs-ai/headroom) | Librería/proxy/MCP para comprimir resultados de herramientas y recuperar contexto. | Candidato, no instalado; Python 3.11+. Revisar cuidadosamente el destino de solicitudes y la configuración del endpoint antes de pasar claves. |
| [MemPalace](https://github.com/MemPalace/mempalace) | Memoria local de conversaciones literales con búsqueda. | Candidato, no instalado. Retener conversaciones completas es sensible; limitar explícitamente qué fuentes puede ingerir. |
| [Claude-Mem](https://github.com/thedotmack/claude-mem) | Captura actividad de herramientas con hooks, un observer la convierte en observaciones persistentes y las inyecta en sesiones posteriores. | Apache-2.0; README actual declara compatibilidad con Codex. Candidato, no instalado. Captura acciones y resultados, guarda SQLite local, ejecuta worker/modelo de observación y ofrece sincronización cloud opcional: revisar proveedor, exclusiones, imágenes y borrado. El bloque `<private>` evita captura automática de ese texto, pero el guardado explícito puede conservarlo. |
| [Caveman](https://github.com/JuliusBrussee/caveman) | Skill `$caveman` para respuestas compactas más un proxy local opcional para comprimir salidas de herramientas y recuperar originales. | MIT; candidata no instalada. Puede cambiar el estilo y omitir detalles si no se solicita recuperación. Activarla solo en tareas donde primen brevedad/token ahorro. |
| [Free LLM API Resources](https://github.com/cheahjs/free-llm-api-resources) | Directorio comunitario de recursos y cuotas gratuitas de inferencia, no un gateway. | Repositorio directo no fue accesible desde la consulta actual; verificar proveedores, cuota, condiciones y privacidad antes de usar. El enlace alternativo `zukixa/cool-ai-stuff` queda sin verificar. No asumir servicio estable ni gratis permanente. |

## Cómo elegir sin duplicar capas

- Si solo se necesita experimentar con proveedores, comparar FreeLLMAPI y OmniRoute y elegir uno; no ambos por defecto.
- Si el problema es el tamaño del contexto, evaluar Headroom en una sesión de prueba sin secretos ni datos privados.
- Si se requiere memoria literal de conversaciones, evaluar MemPalace en una bóveda aislada, nunca apuntarlo indiscriminadamente a historiales de cuenta o al cerebro.
- Claude-Mem es otra opción, más automatizada: no habilitar la captura global hasta definir qué proyectos, herramientas, medios y proveedores pueden intervenir. No es equivalente a guardar solo aprendizajes redactados a mano.
- Caveman es optativo y afecta cómo responde el agente; no dejarlo activo globalmente en tareas que requieran redacción personal, precisión o detalle.
- Un listado de APIs gratuitas no es un proxy. Revisar si los prompts se usan para entrenamiento, retención y límites de cuota de cada proveedor; no ingresar código privado o secretos.
- No configurar un MCP ni compartir claves hasta revisar permisos, proveedor y retención. Ninguno reemplaza Semgrep o Gitleaks.

## Relacionado

- [Catálogo MCP](../mcp.md)
- [Guía de análisis de repositorios](../analisis-repositorios.md)
- [Registro de skills y MCP](../../05-registro/detalle-skills.md)
