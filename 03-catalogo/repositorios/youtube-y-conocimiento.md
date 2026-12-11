# YouTube y conocimiento

Ambos proyectos pueden ayudar con cursos, pero producen resultados distintos. No hacen falta los dos para cada video.

Para búsqueda/lectura de YouTube y otras plataformas mediante CLI, ver también [Agent Reach](acceso-web-social.md), con las precauciones de cuentas y cookies.

| Proyecto | Uso | Estado y precauciones |
|---|---|---|
| [LLM Wikid](https://github.com/shannhk/llm-wikid) | Flujo de conocimiento tipo wiki/Obsidian que ingiere fuentes, puede obtener transcripciones con `yt-dlp`, crea notas enlazadas y mantiene procedencia. | Candidato, no instalado. Revisar scripts e instrucciones de escritura; usar una bóveda aislada y revisar cambios antes de importarlos al cerebro. No se confirmó licencia en el listado consultado. |
| [Fabric](https://github.com/danielmiessler/fabric) | CLI de patrones/prompts para procesar texto y transcripciones de YouTube hacia resúmenes/notas. | MIT; candidato, no instalado. Envía contenido al modelo configurado; revisar proveedor y privacidad. Es procesador, no una wiki persistente. |

## Flujo recomendado

Guardar la URL, título, autor y fecha de consulta junto con notas/resumen y referencias temporales. Respetar derechos de autor y términos de la plataforma; no publicar ni importar transcripciones completas al cerebro. Si se prueba LLM Wikid, que la salida vaya primero a una bóveda temporal y se revise antes de enlazarla con el conocimiento estable.

## Relacionado

- [Ecosistema Obsidian](../obsidian-ecosistema.md)
- [Catálogo de skills](../skills.md)
- [Registro](../../05-registro/detalle-skills.md)
