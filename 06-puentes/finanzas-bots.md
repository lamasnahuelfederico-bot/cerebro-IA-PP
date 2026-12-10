# Puente: finanzas + bots

Usá este puente cuando la tarea mezcle una pregunta financiera con un bot o una automatización; por ejemplo, costos operativos, presupuesto, resultados o planificación económica de un bot.

## Contexto que se combina

- [Modo finanzas](../01-modos/finanzas.md): moneda, período, fuentes, cifras confirmadas, supuestos y cálculos.
- [Modo bots y VPN](../01-modos/bots-vpn.md): comportamiento técnico confirmado, límites, estado real o simulado y requisitos.
- [Conexión a Juan](../02-conexiones/proyectos.md#juan): abrir solo si la tarea trata el proyecto de esa carpeta; seguir el `AGENTS.md` local y la skill `token-saver` cuando corresponda.

## Procedimiento

1. Definí qué decisión o resultado debe relacionar finanzas con el bot.
2. Reuní por separado los hechos financieros y los hechos técnicos; anotá fuente y fecha.
3. Relacioná ambos grupos solo donde haya una conexión demostrable. Marcá lo que falte o sea estimado.
4. Respondé con una síntesis del vínculo, el detalle necesario y el próximo paso.
5. Si se guarda información, actualizá el [resumen general](../05-registro/resumen-general.md), el [detalle financiero](../05-registro/detalle-finanzas.md) y, si cambió el proyecto técnico, el [detalle de Juan](../05-registro/detalle-juan.md).

## Límites

- No asumas que una cifra del bot es una ganancia real; confirmá si es simulada, histórica o real.
- No mezcles monedas o períodos sin convertirlos y explicar la conversión.
- No cambies el código del bot por una consulta de análisis; modificá solo si el usuario lo pide.
- Si la relación entre ambos temas no está clara, indicá qué dato falta.

## Relacionado

- [Índice de puentes](README.md)
- [Catálogo de skills](../03-catalogo/skills.md)
