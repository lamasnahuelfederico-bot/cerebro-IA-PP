# Finanzas y trading

Separar flujos institucionales de investigación de futuros. El registro de un repositorio no es recomendación de inversión ni validación de estrategia.

## Servicios financieros institucionales

### Anthropic Financial Services

- [Repositorio](https://github.com/anthropics/financial-services): skills, agentes y conectores para modelado, research, banca, PE y operaciones.
- **Compatibilidad:** enfocado en Claude Cowork/Managed Agents, no plugin nativo de Codex.
- **Acceso:** conectores de proveedores pueden requerir cuenta, suscripción o claves.
- **Límites:** el repositorio excluye asesoría financiera/legal/fiscal/contable y ejecución de operaciones.
- **Licencia/estado:** Apache-2.0; evaluado, no instalado ni copiado como skills.

## Agentes de investigación financiera

| Proyecto | Función | Requisitos y límites |
|---|---|---|
| [TradingAgents](https://github.com/tauricresearch/tradingagents) | Aplicación CLI de investigación financiera con agente principal y especialistas en equity research, macro, cuantitativo y riesgo; el repositorio incluye skills de investigación y trazabilidad de fuentes. | Apache-2.0. La versión actual solicita un proveedor/modelo; Tauric y proveedores externos requieren credenciales, y proveedores autoalojados requieren una URL/modelo. No es una orden automática ni recomendación de inversión. No instalado. |
| [FinRobot](https://github.com/AI4Finance-Foundation/FinRobot) | Plataforma financiera multiagente con líneas distintas para análisis de equity, reportes y flujos educativos; la versión actual separa cómputo determinista y narración de LLM. | La versión Desktop más reciente requiere cuenta/API de modelo y datos externos; su binario publicado es para macOS Apple Silicon, mientras el uso desde fuente tiene otras rutas y dependencias. No ingresar claves ni datos privados en una instalación sin revisar flujo de datos. No instalado. |
| [Financial Market Simulation using AI Agent](https://github.com/CharlesChan1996/Financial-market-simulation-using-ai-agent) | Simulador Python de mercado con agentes y resultados de portafolio para experimentación. | Prototipo pequeño: el README describe al agente aleatorio como funcional y los agentes técnico/fundamental como placeholders; indica que faltan pruebas. No usar para inferir desempeño real ni instalar como sistema de trading. Estado no instalado. |

Estos tres repositorios son para investigación/simulación. Mantener los datos de mercado fechados y con fuente; evaluar por separado resultados de simulación, backtests e hipótesis antes de tomar decisiones.

## Investigación cuantitativa y futuros

| Proyecto | Aporte declarado | Madurez y límites |
|---|---|---|
| [Smart Money Concepts](https://github.com/joshyattridge/smart-money-concepts) | Indicadores ICT/SMC como FVG, OB, BOS/CHoCH y liquidez sobre datos OHLC. | MIT; librería de indicadores, no prueba que exista ventaja de trading. |
| [NAS ORB Backtester](https://github.com/dws-data/nas-orb-backtester) | Backtesting de apertura/ORB para futuros NQ. El enlace recibido era un índice temático; esta es la ficha directa. | Pocos commits/estrellas al revisar; tratar como prototipo temprano. No se confirmó licencia en la ficha consultada. |
| [QuantFutures Engine](https://github.com/jahanzaib-codes/QuantFutures-Engine) | Declara order flow/CVD, VWAP y gestión de órdenes CME/IBKR. | Repositorio pequeño; no conectar una cuenta real ni ejecutar órdenes. Verificar licencia y código antes de experimentar. |
| [QuantConnect Lean](https://github.com/QuantConnect/Lean) | Motor establecido de investigación y backtesting C#/Python. | Apache-2.0; investigar en entorno simulado. Integraciones de broker/datos no significan que deban habilitarse. |

## Regla de uso

Mantener datos y resultados en sandbox. Verificar licencias, calidad de datos, comisiones, deslizamiento, sesgos de supervivencia y look-ahead antes de interpretar un backtest. Sin conexión a broker ni órdenes en vivo por defecto. Para trabajo dentro de un proyecto financiero, leer el [modo finanzas](../../01-modos/finanzas.md) y sus reglas locales; no editar proyectos conectados salvo pedido expreso.

## Relacionado

- [Modo finanzas](../../01-modos/finanzas.md)
- [Puente finanzas + bots](../../06-puentes/finanzas-bots.md)
- [Registro de skills y MCP](../../05-registro/detalle-skills.md)
