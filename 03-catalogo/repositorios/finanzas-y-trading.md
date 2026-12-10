# Finanzas y trading

Separar flujos institucionales de investigación de futuros. El registro de un repositorio no es recomendación de inversión ni validación de estrategia.

## Servicios financieros institucionales

### Anthropic Financial Services

- [Repositorio](https://github.com/anthropics/financial-services): skills, agentes y conectores para modelado, research, banca, PE y operaciones.
- **Compatibilidad:** enfocado en Claude Cowork/Managed Agents, no plugin nativo de Codex.
- **Acceso:** conectores de proveedores pueden requerir cuenta, suscripción o claves.
- **Límites:** el repositorio excluye asesoría financiera/legal/fiscal/contable y ejecución de operaciones.
- **Licencia/estado:** Apache-2.0; evaluado, no instalado ni copiado como skills.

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
