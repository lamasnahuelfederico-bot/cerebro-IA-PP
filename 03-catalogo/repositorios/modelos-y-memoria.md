# Modelos, contexto y memoria

Estas herramientas no inspeccionan código en busca de malware. Los gateways enrutan inferencia; las otras gestionan contexto o recuerdos. No habilitar varias capas a la vez sin una necesidad concreta.

| Proyecto | Función | Estado y notas |
|---|---|---|
| [FreeLLMAPI](https://github.com/tashfeenahmed/freellmapi) | Servidor/router local compatible con API de modelos. | Evaluado, no instalado; requiere proveedor y sus claves. Prompts salen hacia el proveedor habilitado. |
| [OmniRoute](https://github.com/cheaper-inference/omniroute) | Gateway compatible OpenAI con enrutamiento, fallback y caché. | Candidato, no instalado; se solapa con FreeLLMAPI. Requiere Node moderno o Docker según su guía. |
| [Headroom](https://github.com/headroomlabs-ai/headroom) | Librería/proxy/MCP para comprimir resultados de herramientas y recuperar contexto. | Candidato, no instalado; Python 3.11+. Revisar cuidadosamente el destino de solicitudes y la configuración del endpoint antes de pasar claves. |
| [MemPalace](https://github.com/MemPalace/mempalace) | Memoria local de conversaciones literales con búsqueda. | Candidato, no instalado. Retener conversaciones completas es sensible; limitar explícitamente qué fuentes puede ingerir. |

## Cómo elegir sin duplicar capas

- Si solo se necesita experimentar con proveedores, comparar FreeLLMAPI y OmniRoute y elegir uno; no ambos por defecto.
- Si el problema es el tamaño del contexto, evaluar Headroom en una sesión de prueba sin secretos ni datos privados.
- Si se requiere memoria literal de conversaciones, evaluar MemPalace en una bóveda aislada, nunca apuntarlo indiscriminadamente a historiales de cuenta o al cerebro.
- No configurar un MCP ni compartir claves hasta revisar permisos, proveedor y retención. Ninguno reemplaza Semgrep o Gitleaks.

## Relacionado

- [Catálogo MCP](../mcp.md)
- [Guía de análisis de repositorios](../analisis-repositorios.md)
- [Registro de skills y MCP](../../05-registro/detalle-skills.md)
