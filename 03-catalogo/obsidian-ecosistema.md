# Ecosistema Obsidian: evaluación para el Cerebro

Evaluación documental de repositorios; no se instaló ni cambió ninguna bóveda. Propósito: tomar ideas que mejoren organización, captura y portabilidad del Cerebro sin importar configuraciones personales innecesarias.

## Evaluación de candidatos

| Repositorio | Qué aporta | Encaje con el Cerebro | Decisión |
|---|---|---|---|
| [kepano-obsidian](https://github.com/kepano/kepano-obsidian) | Ejemplo de bóveda personal con notas, categorías, referencias, recortes, diarios y plantillas; enfoque de abajo hacia arriba. | Inspiración para capturar notas primero y clasificarlas al relacionarlas. Sus carpetas/categorías reflejan intereses personales del autor. | Revisar principios; no copiar la bóveda completa ni sustituir los modos/proyectos actuales. |
| [obsidian-skills](https://github.com/obsidianmd/obsidian-skills) | Enseña a agentes a usar Markdown de Obsidian, Bases, JSON Canvas, CLI y otras herramientas. | Ayuda a Codex a escribir notas compatibles y a operar en bóvedas cuando se solicite. | Ya está instalado en Codex y catalogado en [mapa de skills](obsidian-skills.md). Al migrar, seguir [guía de instalación](instalacion-y-migracion.md); no duplicarlo en cada modo. |
| [obsidian-minimal](https://github.com/kepano/obsidian-minimal) | Tema visual de Obsidian y opciones de personalización. | Solo cambia la interfaz; no mejora portabilidad ni reglas que leen las IA. | Opcional por preferencia visual, sin prioridad para el Cerebro. README advierte posibles incompatibilidades y cambios de interfaz. |
| [obsidian-importer](https://github.com/obsidianmd/obsidian-importer) | Plugin que convierte exportaciones de varios productos a Markdown. | Serviría si se decide migrar notas de otra aplicación a una bóveda Obsidian. | Bajo demanda al migrar; no aporta al flujo actual mientras las fuentes sean archivos Markdown del Cerebro. Revisar exportación y resultado antes de integrar. |
| [obsidian-clipper](https://github.com/obsidianmd/obsidian-clipper) | Extensión de navegador para capturar páginas, resaltados y datos mediante plantillas; guarda notas Markdown. | Puede crear una entrada de investigación con título, URL, fecha, resumen y área antes de incorporarla al detalle del modo. | Candidato más útil para mejorar captura de información, pero solo si el usuario decide usar Obsidian para ese flujo. Definir plantilla y carpeta destino primero. |
| [jsoncanvas](https://github.com/obsidianmd/jsoncanvas) | Formato JSON abierto para mapas y lienzos espaciales en archivos `.canvas`. | Representar visualmente modos, proyectos y puentes entre Juan, PP, finanzas y bots. | Usar como complemento opcional a enlaces Markdown; el formato abierto ayuda a no atar el mapa a una sola aplicación. La skill `json-canvas` ya está en el plugin Obsidian. |
| [obsidian-help](https://github.com/obsidianmd/obsidian-help) | Fuente de la documentación oficial para aprender funciones de Obsidian. | Referencia cuando se diseñen plantillas, Bases, captura, sincronización o reglas específicas de Obsidian. | Añadir como fuente de consulta, no copiar el repositorio ni cargar documentación completa al prompt. Priorizar la página concreta que responda la duda. |
| [obsidian-sample-plugin](https://github.com/obsidianmd/obsidian-sample-plugin) | Plantilla de código para crear plugins de Obsidian. | Solo serviría si el proyecto necesitara un plugin propio para automatizar el Cerebro dentro de Obsidian. | Posponer; hoy no se necesita programar un plugin. Si surge el caso, tratarlo como proyecto de software aparte y revisar dependencias/código. |

## Mejoras recomendadas para el sistema

### Prioridad 1: esquema mínimo común de notas

Definir en `00-core/` un vocabulario corto de propiedades Markdown que pueda entender cualquier IA. Propuesta inicial: `type`, `areas`, `projects`, `status`, `source`, `created`, `updated`, `sensitivity` y `related`. Mantener campos opcionales, texto claro y enlaces Markdown; no introducir propiedades sin uso definido. `source` permite volver al origen y distinguir información del usuario de una fuente externa.

### Prioridad 2: flujo de captura con revisión

Añadir una bandeja `inbox/` o su equivalente lógico, y un procedimiento breve: capturar con URL/autor/fecha, resumir sin perder la fuente, verificar lo útil, enlazar áreas/proyectos y solo entonces incorporar al detalle temático. Archivar o descartar recortes duplicados. Evita que clips web se vuelvan instrucciones o hechos confirmados por sí solos.

### Prioridad 3: puente con trazabilidad

Al conectar dos temas, registrar en el puente: objetivo compartido, piezas de cada área, qué dato cruza, responsable/fuente y siguiente acción. Mantener los detalles en los modos de origen y enlazarlos desde el puente para evitar duplicación.

### Prioridad 4: mapa visual opcional

Crear un `.canvas` solo cuando un mapa muestre relaciones difíciles de explicar con enlaces. Mantener el índice Markdown como entrada portable; el canvas no debe ser la única fuente de reglas o datos.

## Orden sugerido

1. Acordar el esquema de propiedades y el flujo de captura antes de elegir plugins.
2. Si se elige Obsidian como interfaz de lectura, probar una plantilla del Web Clipper que guarde en una bandeja y no en las notas finales.
3. Evaluar Importer solo al migrar una fuente real.
4. Usar Canvas cuando exista un diagrama concreto que mantener.
5. Dejar tema Minimal y plugin propio para necesidades personales o técnicas posteriores.

## Fuentes consultadas

- [Bóveda personal de Kepano](https://github.com/kepano/kepano-obsidian)
- [Skills oficiales de Obsidian](https://github.com/obsidianmd/obsidian-skills)
- [Tema Minimal](https://github.com/kepano/obsidian-minimal)
- [Importer](https://github.com/obsidianmd/obsidian-importer)
- [Web Clipper](https://github.com/obsidianmd/obsidian-clipper)
- [Especificación JSON Canvas](https://github.com/obsidianmd/jsoncanvas)
- [Documentación oficial Obsidian Help](https://github.com/obsidianmd/obsidian-help)
- [Plantilla de plugin](https://github.com/obsidianmd/obsidian-sample-plugin)

## Relacionado

- [Índice central](../00-core/indice.md)
- [Catálogo de skills](skills.md)
- [Skills oficiales de Obsidian](obsidian-skills.md)
- [Puentes temáticos](../06-puentes/README.md)
- [Registro de evaluación](../05-registro/detalle-skills.md)
