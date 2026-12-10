# Cerebro IA

Fuente central de reglas, modos, proyectos, skills y conectores para Codex.

## Uso inicial

1. Abrí `C:\Users\NAHUEL\Documents\cerebro IA` como proyecto en Codex.
2. Codex leerá `AGENTS.md` para saber qué contexto abrir.
3. Pedí una tarea indicando si corresponde a `juan`, `pp` u otro proyecto.
4. El cerebro consultará las rutas registradas en `02-conexiones/proyectos.md`.

## Secciones

- `00-core/`: reglas e índice breves.
- `01-modos/`: contexto por tema, cargado solo cuando aplica.
- `02-conexiones/`: rutas a carpetas de trabajo existentes.
- `03-catalogo/`: inventario portable de skills, MCP y repositorios.
- `04-plantillas/`: plantillas para documentar nuevos proyectos y herramientas.
- `05-registro/`: resumen general de cambios y enlaces a sus detalles por área.
- `06-puentes/`: guías cortas que unen dos o más temas relacionados.

## Ahorro de contexto

No cargues todos los modos ni leas carpetas completas por defecto. Abrí solo el índice, el modo relacionado y los archivos señalados para la tarea.

Después de cada cambio, registrá una línea en el resumen general y el detalle en el registro del área. Consultá `05-registro/README.md`.

Cuando dos temas se relacionen, enlazalos desde ambos archivos con enlaces Markdown relativos. Para combinarlos en una tarea, usá un puente temático en `06-puentes/`.

## Privacidad

El repositorio debería ser privado mientras contenga información personal. Nunca guardes claves, tokens, contraseñas, credenciales ni datos financieros sensibles aquí.
