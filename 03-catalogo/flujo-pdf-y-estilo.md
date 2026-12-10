# Flujo Office: PDF a Markdown y perfil de redacción

Guía para otro chat cuando el usuario comparta PDFs y textos propios. El objetivo puede ser doble: facilitar lectura/análisis de los documentos y, si lo pide, inferir un perfil de voz a partir de trabajos que el usuario confirme como propios. No confundir aprender el contenido con imitar el estilo.

## 1. Convertir PDFs a Markdown

1. Conservar el PDF original sin editar. Trabajar con una copia y un archivo `.md` por documento, con el nombre de origen reconocible.
2. Preferir conversión local. [MarkItDown](https://github.com/microsoft/markitdown) convierte PDF, DOCX y otros formatos a Markdown estructurado; la CLI documentada permite `markitdown archivo.pdf -o archivo.md`.
3. MarkItDown requiere Python 3.10–3.14 según su README actual. El inventario local previamente consultado indicaba Python 3.15.2, fuera de ese rango; si se necesita, usar un entorno aislado con una versión compatible y revisar la instalación al momento de usarla. El paquete básico puede convertir PDFs localmente; no activar OCR con modelos ni servicios cloud sin autorización explícita.
4. Revisar el Markdown resultante: páginas o secciones que faltan, orden de columnas, tablas, notas al pie, caracteres extraños y fórmulas. Markdown facilita el análisis, pero no conserva necesariamente el diseño visual exacto.
5. Si el PDF es escaneado o contiene páginas como imágenes, el texto puede faltar sin OCR. Detectarlo y confirmar si el usuario quiere OCR local o un servicio externo antes de enviar contenido a un proveedor.
6. Para citas, cifras o conclusiones importantes, verificar contra el PDF original y anotar número de página. No tratar una extracción incompleta como fuente fiel.

## 2. Leer y organizar los documentos

- Primero inventariar los archivos: nombre, tipo, idioma, número de páginas si se conoce, calidad de extracción y tema general.
- Leer por documento y crear un resumen de estudio separado del texto extraído. Mantener la URL/autor/título o nombre del archivo como procedencia.
- Distinguir citas literales, hechos del documento, interpretaciones y preguntas abiertas.
- No guardar PDFs, texto completo ni información laboral sensible en el Cerebro por defecto. Mantenerlos en el chat/espacio indicado por el usuario, y pedir destino antes de guardar copias permanentes.

## 3. Crear un perfil de voz con textos propios

1. Confirmar cuáles archivos son textos escritos por el usuario. Excluir material de terceros, plantillas, transcripciones y fragmentos citados; las coautorías sirven solo si se identifica qué partes son del usuario.
2. Elegir 3–5 muestras representativas de un mismo tipo de texto. Si hay géneros distintos (informe, correo, trabajo práctico), hacer perfiles separados en vez de promediar voces diferentes.
3. Describir señales observables: longitud usual de oraciones y párrafos, vocabulario, nivel técnico, giros propios del español rioplatense, conectores, uso de ejemplos, estructura de inicio/desarrollo/cierre y formato.
4. Crear `VOICE.md` como borrador y acompañarlo con ejemplos breves de rasgos detectados; no inventar rasgos ni reproducir errores puntuales como regla.
5. Validar el perfil con el usuario usando una muestra nueva o un breve antes/después. Ajustarlo según su corrección.
6. No convertirlo en instrucción global ni conservarlo fuera del trabajo sin permiso; puede contener datos derivados de documentos personales.

## 4. Uso opcional de Humanizer

[Humanizer](https://github.com/blader/humanizer) es una skill MIT orientada a reducir patrones comunes de prosa generada por IA y declara compatibilidad con Codex. No crea por sí sola un perfil de la voz del usuario y el proyecto aclara que no está diseñado para evadir detectores de IA. Flujo sugerido: primero redactar con el perfil de voz; después, solo si se desea, usar Humanizer como una revisión opcional y comparar para que no borre el registro personal, el tono o datos exactos.

## Evaluación de steipete/agent-scripts

[Agent Scripts](https://github.com/steipete/agent-scripts) reúne instrucciones, skills y herramientas para los espacios de trabajo de su autor; la página informa licencia MIT. En su README consultado no se encontró un analizador de voz ni una skill que genere `STYLE.md`/`VOICE.md`. Se registra como referencia general de organización de skills, no como el analizador de estilo descrito.

## Estado de herramientas

- MarkItDown: evaluado, no instalado según el registro actual; MCP también revisado y no instalado. Para una conversión puntual no hace falta conectar MCP si se dispone de CLI o herramienta de PDF.
- Humanizer: candidato no instalado.
- Perfil de voz: método de análisis asistido, no repositorio ni skill instalada.
- Agent Scripts: consultado; analizador de voz no verificado.

## Texto para iniciar el otro chat

> Voy a compartir varios PDF para que los leas y me ayudes a estudiarlos. Conservá cada archivo original, extraé el texto a Markdown por separado y avisame qué páginas tienen tablas, imágenes o posible OCR incompleto. Después resumí cada documento con referencias a página. Algunos textos también son míos: solo los que marque como propios usalos para crear un borrador `VOICE.md` sobre mi estilo de escritura en español rioplatense. No guardes los archivos ni el perfil fuera de este chat sin preguntarme.

## Enlaces

- [Modo trabajo/Office](../01-modos/trabajo-office.md)
- [Repositorio Office/documentos](repositorios/office-y-documentos.md)
- [Catálogo de skills](skills.md)
- [Catálogo MCP](mcp.md)
- [Registro de PP](../05-registro/detalle-pp.md)

## Fuentes

- [MarkItDown README: formatos, instalación, OCR y seguridad](https://github.com/microsoft/markitdown)
- [Humanizer](https://github.com/blader/humanizer)
- [Agent Scripts README](https://github.com/steipete/agent-scripts)
