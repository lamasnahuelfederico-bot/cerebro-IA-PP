# Registro detallado de finanzas

Este archivo guarda la información financiera y sus cambios con contexto suficiente para que una IA no tenga que reconstruirlos de conversaciones anteriores.

## Cómo agregar información

Para cada dato o decisión que el usuario quiera conservar, registrá lo que aplique:

- Fecha en que se registró y fuente o persona que lo confirmó.
- Período al que corresponde y moneda.
- Valores confirmados, con unidades.
- Supuestos o valores estimados, claramente marcados.
- Fórmula o pasos de cálculo.
- Decisión tomada y contexto necesario para entenderla.
- Cambios respecto del dato anterior y motivo.

No inventes valores faltantes. Si el dato puede haber quedado viejo, marcá la fecha y pedí confirmación antes de reutilizarlo. No guardes credenciales, números completos de cuenta, tarjetas ni extractos que no sean necesarios.

## Historial

### 2026-12-08 — Se crea el registro

- **Cambio:** se establece este archivo como ubicación del detalle financiero del cerebro.
- **Motivo:** conservar contexto detallado y permitir un resumen corto enlazado desde el registro general.
- **Datos personales financieros agregados:** ninguno.
- **Estado:** estructura creada; pendiente de que el usuario aporte información que quiera guardar.

### 2026-12-10 — Se agregan tres proyectos de agentes e investigación financiera

- **Motivo:** el usuario compartió tres repositorios de agentes/simulación y pidió pasarlos al área de Finanzas.
- **Proyectos:** [TradingAgents](https://github.com/tauricresearch/tradingagents), [FinRobot](https://github.com/AI4Finance-Foundation/FinRobot) y [Financial Market Simulation](https://github.com/CharlesChan1996/Financial-market-simulation-using-ai-agent). Se agregaron a la ficha de finanzas y trading.
- **Hallazgos:** TradingAgents en su README vigente presenta una CLI de investigación con agentes especializados y diferentes opciones de modelo; usar fuentes de datos adicionales puede requerir API/credenciales. FinRobot contiene generaciones/versiones distintas (educativa, web y desktop); las instalaciones requieren dependencias y acceso a modelos/datos. El simulador de CharlesChan es un prototipo de dos commits; el README indica que agentes técnico/fundamental son placeholders y que faltan pruebas.
- **Límites:** se clasifican como investigación y simulación, no como recomendación de inversión ni sistema habilitado para operar. Ninguno fue instalado ni ejecutado; no se configuraron proveedores, API keys, feeds ni brokers.
- **Ubicación:** [ficha Finanzas y trading](../03-catalogo/repositorios/finanzas-y-trading.md) e [índice](../03-catalogo/repositorios.md).
- **Verificación:** lectura documental de los README públicos al 2026-12-10; no se descargó código ni se ejecutaron simulaciones.

## Relacionado

- [Modo finanzas](../01-modos/finanzas.md)
- [Puente finanzas + bots](../06-puentes/finanzas-bots.md)
- [Resumen general](resumen-general.md)
