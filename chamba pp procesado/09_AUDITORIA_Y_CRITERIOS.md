# Auditoría de cobertura y referencia para la planilla

## Verificación de archivos y páginas

- El ZIP se extrajo a `chamba pp/` y se encontraron 7 PDF más 1 XLSX. Los originales se conservaron sin edición.
- Los PDF contienen 474 páginas en total.
- Se comparó cada Markdown de PDF con su cantidad esperada de páginas; los encabezados son secuenciales, sin huecos ni duplicados:
  - `1_ GII-GTOA-ET-MA-XX-003-5.pdf`: 11/11 páginas, secuencia completa=True.
  - `2_ GII-GTOA-GG-IN-XX-003-10.pdf`: 6/6 páginas, secuencia completa=True.
  - `3_ GII-GTOA-ET-MA-XX-008-1.pdf`: 351/351 páginas, secuencia completa=True.
  - `4_ GII-GTOA–ET-MA-XX-006-4.pdf`: 17/17 páginas, secuencia completa=True.
  - `5_ GII-GTOA-ET-MA-XX-007-4.pdf`: 7/7 páginas, secuencia completa=True.
  - `6_ M-SOFC-GII-SG-OA-001-00.pdf`: 45/45 páginas, secuencia completa=True.
  - `7_ GII-GTOA-PA-PI-XX-001-1 ETAPA 1 - PIR.pdf`: 37/37 páginas, secuencia completa=True.

- La página 24 del manual `M-SOFC-GII-SG-OA-001-00.pdf` tenía solo el encabezado en texto extraíble. Se cotejó contra el render de alta resolución y ahora el Markdown incluye el cuadro transcrito visualmente, sus notas y el render original.
- Se generaron 474 renders de página (uno por cada página de PDF) y se vinculó cada render desde la sección de página correspondiente en Markdown. Esto deja accesible también el contenido visual. Los renders son ayudas JPEG a 120 dpi; el PDF original conserva la fidelidad de origen.
- Esta comprobación garantiza que no falten páginas como secciones de texto. No certifica que cada detalle gráfico, sello, cota o fotografía de los 474 PDF haya quedado transcrito; para esos detalles sigue mandando el PDF original.

## Verificación del Excel fuente

- Pestañas: 19 en total, 19 visibles: 3 informativas, 15 tipologías PIR y 1 hoja de aclaraciones de ramales.
- Celdas no vacías leídas: 12422; celdas con dirección listadas en el Markdown: 12422.
- Fórmulas: 2184; fórmulas con valor calculado guardado en el archivo: 2184. La hoja Markdown conserva el texto de fórmula; el XLSX original conserva el comportamiento nativo.
- Imágenes incrustadas extraídas: 15; son logotipos repetidos de encabezado, no fotos de inspección.
- Validaciones estándar leídas por la biblioteca: 223; reglas de validación extendidas de Excel 2010+ detectadas directamente en el XLSX: 45 (no se representan todas en el Markdown). Reglas de formato condicional: 276.
- La biblioteca avisó que no admite por completo las extensiones x14 de validación. Por ese motivo la representación de texto no reemplaza al Excel para listas desplegables, formato condicional, celdas combinadas, tamaños, fórmulas/cálculos o presentación.
- Referencias rotas o errores encontrados: 1.
  - `AM!F7 list/formula #REF!`

### Inventario de cada pestaña

- CONTROL CAMBIOS: 81 celdas, 0 fórmulas, 4 combinaciones, 0 validaciones legibles, 0 imagen
- Contenido: 44 celdas, 0 fórmulas, 22 combinaciones, 0 validaciones legibles, 0 imagen
- Criterios de entrega: 2 celdas, 0 fórmulas, 2 combinaciones, 0 validaciones legibles, 0 imagen
- CÑ: 450 celdas, 70 fórmulas, 89 combinaciones, 17 validaciones legibles, 1 imagen
- CH: 634 celdas, 110 fórmulas, 107 combinaciones, 12 validaciones legibles, 1 imagen
- BV: 700 celdas, 122 fórmulas, 113 combinaciones, 13 validaciones legibles, 1 imagen
- BM: 634 celdas, 110 fórmulas, 105 combinaciones, 14 validaciones legibles, 1 imagen
- AM: 1178 celdas, 221 fórmulas, 165 combinaciones, 19 validaciones legibles, 1 imagen
- AH: 1140 celdas, 214 fórmulas, 167 combinaciones, 16 validaciones legibles, 1 imagen
- AD: 757 celdas, 133 fórmulas, 121 combinaciones, 18 validaciones legibles, 1 imagen
- PM: 1294 celdas, 245 fórmulas, 171 combinaciones, 19 validaciones legibles, 1 imagen
- PH : 1139 celdas, 213 fórmulas, 168 combinaciones, 16 validaciones legibles, 1 imagen
- TJ: 416 celdas, 66 fórmulas, 79 combinaciones, 8 validaciones legibles, 1 imagen
- TU: 307 celdas, 42 fórmulas, 72 combinaciones, 10 validaciones legibles, 1 imagen
- TF: 310 celdas, 42 fórmulas, 75 combinaciones, 12 validaciones legibles, 1 imagen
- VH divisible: 1140 celdas, 214 fórmulas, 169 combinaciones, 16 validaciones legibles, 1 imagen
- VM: 1294 celdas, 245 fórmulas, 172 combinaciones, 19 validaciones legibles, 1 imagen
- VU: 696 celdas, 123 fórmulas, 113 combinaciones, 14 validaciones legibles, 1 imagen
- Aclaracion Ramales : 206 celdas, 14 fórmulas, 1 combinaciones, 0 validaciones legibles, 0 imagen

## Reglas técnicas de los documentos fuente

- **Grado de Daño (GD):** escala entera 0–3. El Manual de Inspección dice que representa severidad/magnitud del deterioro, requiere evaluación técnica profesional y no se asigna mediante una regla automática aislada (PDF `GII-GTOA-ET-MA-XX-008`, pp. 13–14 y 21). El Anexo I tiene criterios distintos por tipología y componente (desde p. 40); no hay un umbral universal por tamaño de grieta.
- **Calificación de condición (CE):** escala 1–6: Satisfactoria, Adecuada, Deficiente, Seria, Alarmante, Crítico (mismo manual, p. 15). CE no es el GD. El resultado global de la OA es el CE más alto entre los componentes/sectores evaluados (pp. 15, 18 y 28).
- **Variables asociadas:** la metodología también contempla Importancia Operativa (IO: CO, ES, CR, IE; su definición la asigna GTOA) y Relevancia Estructural (RE: 1–4; asignada por GTOA), además del GD (pp. 14–15). No completar IO/RE con una estimación visual.
- **Criterios para asignar GD:** observar características del daño, magnitud/extensión aparente, evolución observable, afectación funcional visible y posible incidencia sobre el comportamiento del componente (p. 21); interpretar con ubicación, función y tipología del componente (p. 39). Un daño chico puede ser más relevante en un elemento principal o crítico; el tamaño por sí solo no define nivel (p. 39).
- **Fotos requeridas para trazabilidad:** identificar OA, componente/sector, ubicación aproximada, magnitud/extensión observable y contexto; complementar detalle con imagen general cuando sea posible y vincular por fecha/sector/daño (pp. 33–35).
- **Caños de hormigón:** el catálogo ubica fisuras leves/localizadas en GD 1, fisuras moderadas que ameritan seguimiento en GD 2 y pérdida de geometría original/inestabilidad en GD 3 (pp. 40–41). Estos criterios solo aplican a ese componente; para metal, plástico y otras tipologías el catálogo difiere (pp. 42–44 y capítulos posteriores).
- **Ovalamiento/deformación:** solo debe vincularse a la pérdida de geometría original si el tipo de componente y su criterio lo establecen; sin escala, medición, forma original o datos del componente, registrar como “aparente/no medible” y no inventar porcentaje ni GD.
- **PIR Etapa 1 y Etapa 2:** Etapa 1 es registro de campo y contiene observaciones/GD; Etapa 2 procesa y calcula CE según el manual (pp. 21 y 28). El XLSX adjunto es Etapa 2. Sus instrucciones embebidas piden eliminar pestañas de tipologías que no apliquen y conservar la estructura de origen; eso se trata como parte del contenido fuente.
- **Tipologías mixtas o sectorizadas:** pueden requerir más de una hoja/planilla; los componentes comunes deben conservar la misma descripción y GD, y la calificación global es la mayor entre las planillas (pp. 17–18).

## Preparación para las fotos que envíes

Por cada imagen, la futura carga debe conservar el nombre de archivo, vincular la OA y el componente/tipología, ubicar cada daño en forma separada si la imagen permite distinguirlo, describir evidencia observable y localizar la regla del catálogo por página. Si falta escala, material, ubicación o contexto, se marca como dato faltante/estimación visual; no se inventan medidas ni grados. Las observaciones visuales pueden dejarse separadas del GD oficial para que no parezcan una calificación técnica validada.

## Limitaciones que siguen abiertas

- La extensión x14 de Excel incluye 45 validaciones que no quedaron plenamente representadas en Markdown; usar el XLSX original como plantilla de trabajo.
- El XLSX original contiene al menos una lista desplegable con referencia `#REF!`; revisar esa celda antes de reutilizar su validación, sin corregirla silenciosamente.
- Los criterios completos por cada material y tipología están en el texto íntegro del manual (351 páginas) y en el PDF original; deben consultarse para cada foto según el componente real. No se fijó una escala nueva ni se normalizaron criterios por cuenta propia.
