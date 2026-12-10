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
- **Humanizer:** agregado al catálogo de skills como candidato MIT no instalado; útil como pasada opcional, no como extractor de voz ni como evasión de detectores.
- **Agent Scripts:** la revisión de su README encontró skills y scripts generales, pero no confirmó un analizador/generador de perfil de voz; se documentó esa diferencia.
- **Estado y verificación:** no se instalaron herramientas ni se procesaron documentos; se revisaron README públicos y enlaces locales del flujo.
- **Fuentes:** [MarkItDown](https://github.com/microsoft/markitdown), [Humanizer](https://github.com/blader/humanizer), [Agent Scripts](https://github.com/steipete/agent-scripts).

### 2026-12-08 — Se define el registro del área

- **Cambio:** se asigna este archivo para documentar proyectos y cambios futuros de `pp`.
- **Estado al crear el registro:** la carpeta estaba vacía; no se agregaron ni modificaron archivos allí.

## Relacionado

- [Conexión PP](../02-conexiones/proyectos.md#pp)
- [Modo trabajo y Office](../01-modos/trabajo-office.md)
- [Resumen general](resumen-general.md)
