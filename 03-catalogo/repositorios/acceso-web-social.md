# Acceso a web y plataformas sociales

## Agent Reach

- **Repositorio:** [Panniantong/Agent-Reach](https://github.com/Panniantong/Agent-Reach), licencia MIT según su página.
- **Qué hace:** CLI y adaptadores para que un agente lea/busque web, X/Twitter, Reddit, YouTube, GitHub, Bilibili, Xiaohongshu y otras plataformas; combina backends y conectores, no todos disponibles sin configuración.
- **Autenticación:** algunos canales usan sesión existente de navegador o cookies exportadas. Las cookies de sesión son credenciales bearer: quien las obtenga puede actuar con la sesión.
- **Riesgo a considerar:** sus instrucciones oficiales recomiendan cuentas secundarias para servicios que requieren cookies por riesgo de exposición y bloqueo de cuenta. Un issue de auditoría reportó extracción y persistencia amplia de cookies con `configure --from-browser`; verificar el arreglo y archivos destino en la versión elegida antes de autorizar cualquier importación.
- **Políticas y fiabilidad:** scraping puede estar limitado por términos del servicio, bloqueos y cambios de API; el propio README muestra canales con configuración manual y mecanismos sujetos a disponibilidad. Evitar scraping autenticado masivo.
- **Estado local:** evaluado documentalmente; no instalado ni conectado a cuentas.
- **Decisión:** candidato solo si hace falta leer una plataforma concreta. Añadir una integración a la vez, preferir contenido público y evitar compartir el perfil principal del navegador.
- **Fuentes:** [README](https://github.com/Panniantong/Agent-Reach), [instalación y advertencias](https://github.com/Panniantong/Agent-Reach/blob/main/docs/install.md), [reporte de cookies](https://github.com/Panniantong/Agent-Reach/issues/446).

## Relacionado

- [YouTube y conocimiento](youtube-y-conocimiento.md)
- [Modelos, contexto y memoria](modelos-y-memoria.md)
- [Catálogo MCP](../mcp.md)
- [Registro de herramientas](../../05-registro/detalle-skills.md)
