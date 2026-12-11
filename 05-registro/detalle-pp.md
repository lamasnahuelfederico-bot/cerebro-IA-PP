# Registro detallado de PP

Usá este archivo para cambios de trabajo y proyectos de aplicaciones de oficina en `C:\Users\NAHUEL\Documents\pp`.

## Historial

### 2026-12-10 — Se publica el Cerebro IA en GitHub

- **Motivo:** pedido del usuario de subir el contenido de la carpeta actual al repositorio `cerebro-IA-PP`.
- **Cambio:** se inicializó Git en `C:\Users\NAHUEL\Documents\cerebro IA` y se subió el contenido completo (559 archivos, aproximadamente 118,42 MB) a la rama `main` de [lamasnahuelfederico-bot/cerebro-IA-PP](https://github.com/lamasnahuelfederico-bot/cerebro-IA-PP). El repositorio es privado. Se agregó el remoto `origin` y se usó el correo noreply de GitHub para respetar la privacidad del correo del autor.
- **Comprobaciones:** Gitleaks no detectó secretos en el escaneo de directorio. GitHub confirmó el archivo `README.md` y la rama remota quedó alineada con el commit `4de5a8a3e48240c5b2f87fcb8b76beb72368869d`; el árbol local quedó limpio.
- **Alcance:** se versionó la carpeta actual, incluidos sus documentos procesados y renders; no se modificó `C:\Users\NAHUEL\Documents\pp`.

### 2026-12-10 — Se prepara flujo de PDFs y perfil de redacción para Office

- **Motivo:** facilitar la lectura de varios PDFs en un chat posterior y permitir que el agente tome como referencia el estilo de textos del usuario.
- **Cambio:** se creó [flujo de PDF a Markdown y perfil de voz](../03-catalogo/flujo-pdf-y-estilo.md) y se enlazó desde el modo trabajo/Office, catálogo de skills y ficha Office/documentos.
- **Conversión:** MarkItDown soporta PDF/DOCX y su README indica que la salida está orientada a análisis, no a conversión visual fiel. Requiere Python 3.10–3.14; el inventario previo reportó Python local 3.15.2. Se indica usar entorno aislado si hace falta y no habilitar OCR/servicios cloud sin aprobación.
- **Estilo:** analizar 3–5 textos confirmados como propios, por género, y crear `VOICE.md` primero como borrador. No guardar documentos de trabajo ni perfiles personales en el Cerebro sin permiso.
- **Humanizer:** al registrar este flujo era candidato MIT; luego se instaló globalmente para Codex como revisión opcional. No es extractor de voz ni herramienta para evadir detectores.
- **Agent Scripts:** la revisión de su README encontró skills y scripts generales, pero no confirmó un analizador/generador de perfil de voz; se documentó esa diferencia.
- **Estado y verificación:** no se instalaron herramientas ni se procesaron documentos; se revisaron README públicos y enlaces locales del flujo.
- **Fuentes:** [MarkItDown](https://github.com/microsoft/markitdown), [Humanizer](https://github.com/blader/humanizer), [Agent Scripts](https://github.com/steipete/agent-scripts).

### 2026-12-08 — Se define el registro del área

- **Cambio:** se asigna este archivo para documentar proyectos y cambios futuros de `pp`.
- **Estado al crear el registro:** la carpeta estaba vacía; no se agregaron ni modificaron archivos allí.

### 2026-12-10 — Se incorpora LLM Council como referencia para revisar planillas

- **Motivo:** el usuario pidió tener presente este repositorio en Trabajo/Office para debatir y ganar precisión al elaborar planillas.
- **Fuente revisada:** [aiwithremy/claude-skills-llm-council](https://github.com/aiwithremy/claude-skills-llm-council) y su `SKILL.md`. El README declara soporte para Claude Code y Claude Cowork. El método original plantea cinco asesores, revisión cruzada anónima y síntesis de un chairman; el SKILL instruye además lanzar cinco subagentes revisores.
- **Adaptación:** se agregó al modo Trabajo/Office una revisión tipo council bajo demanda para planillas importantes: objetivo/usuarios, lógica y fórmulas, supuestos y casos borde, claridad/mantenimiento y viabilidad de uso; cerrar con acuerdos, desacuerdos, riesgos y correcciones prioritarias.
- **Compatibilidad y transparencia:** no se instaló la skill fuente como si fuera nativa de Codex. El procedimiento define cinco enfoques de análisis y no afirma que se ejecutaron cinco modelos o subagentes independientes. Si una tarea requiere delegación real, se debe especificar qué se ejecutó; no asumir independencia estadística.
- **Límites de revisión:** los puntos de vista no sustituyen el cálculo o la comprobación de fórmulas. Diferenciar fallos verificables de preferencias y validar fuentes, unidades, referencias, vacíos, duplicados y valores extremos.
- **Privacidad:** no guardar transcripciones automáticamente ni enviar datos de planillas a servicios externos. El modo Trabajo/Office conserva las reglas de ubicación y privacidad de PP.
- **Ubicación:** [modo Trabajo/Office](../01-modos/trabajo-office.md), [ficha Office/documentos](../03-catalogo/repositorios/office-y-documentos.md#llm-council), [catálogo de skills](../03-catalogo/skills.md) e [índice de repositorios](../03-catalogo/repositorios.md).
- **Verificación:** se revisaron README y `SKILL.md` públicos el 2026-12-10 y se comprobó el cambio documental con `git diff --check`; no se creó ni revisó una planilla en esta tarea.

## Relacionado

- [Conexión PP](../02-conexiones/proyectos.md#pp)
- [Modo trabajo y Office](../01-modos/trabajo-office.md)
- [Resumen general](resumen-general.md)
