# Harness²: mejora controlada de agentes

**Ubicación transversal:** esta ficha se enlaza desde todas las áreas para encontrar el método común sin duplicar reglas ni mezclar sus contenidos. Es una referencia de investigación, no una herramienta instalada ni un permiso para reescribir el Cerebro.

## Qué hace

[Google Research Harness²](https://github.com/google-research/harness2) es un framework experimental para refinar el sistema alrededor del modelo: prompt, guardrails, memoria, guía de herramientas, subagentes, skills, scripts y plugins. Propone cambios, observa ejecuciones y compone una versión refinada; luego conserva harnesses adoptados y lecciones con evidencia para tareas posteriores.

El repositorio informa mejoras en tres benchmarks profesionales para ciertas configuraciones probadas; esos resultados son del proyecto y no garantizan mejoras para nuestros modos, modelos o datos. No es un aprendizaje general automático sobre todas las conversaciones ni se conecta por sí solo a las áreas del Cerebro.

## Cómo se aplica a las áreas

Todas las áreas pueden usar el mismo ciclo, con contextos y criterios separados:

1. Identificar una tarea repetida donde haya un resultado observable.
2. Probar una propuesta en copia aislada del modo, skill o instrucciones del área.
3. Comparar con el comportamiento base usando criterios fijos y ejemplos representativos.
4. Guardar propuesta, evidencia, limitaciones y área en un registro de experimentos.
5. Solo después de revisión, incorporar un cambio pequeño al área correspondiente y registrar el cambio.

Los resultados de Juan, finanzas, Office, seguridad y aprendizaje no se combinan automáticamente. Una mejora local a un dominio no debe cambiar las reglas de otras áreas sin validación específica.

## Límites y seguridad

- El repo declara Apache-2.0 y advierte que no es un producto oficialmente soportado por Google.
- El README exige Linux y Python 3.12; Python package también soporta 3.13. Según el benchmark, hacen falta además Node.js 20+, `uv`, Google Cloud CLI, y Docker o Pandoc/Poppler.
- La demo local usa editores deterministas y ejecución Python; no requiere credenciales de modelo. Los benchmarks con modelos sí pueden generar costos de API y descargas de datasets.
- La documentación dice que el ejecutor Codex corre con el sandbox desactivado. La red del ejecutor no queda restringida por defecto y puede acceder a rúbricas/datos de benchmarks. Hay que poner límites de red a nivel de host antes de evaluar.
- No instalar ni lanzar benchmarks conectados a proyectos, archivos privados, claves de proveedores, brokers o datos reales. Mantener `.env`, tokens y artefactos fuera del Cerebro y de Git.
- No aceptar cambios automáticos a `AGENTS.md`, modos, puentes, catálogos o skills. Producir diff/propuesta, guardar resultados en un directorio de prueba y exigir revisión antes de incorporar.

## Estado de esta cuenta

- **Clasificación:** framework de investigación y optimización de agentes, transversal.
- **Estado:** evaluado a nivel de README y documentación de instalación/experimentos; no clonado, instalado ni ejecutado.
- **Siguiente paso seguro si se decide probar:** crear un entorno Linux aislado, primero reproducir la demo local sin credenciales y sin acceso de escritura al Cerebro. Evaluar el sandbox y las restricciones de red antes de usar el ejecutor Codex o modelos externos.

## Enlaces por área

- [Modo general](../01-modos/general.md)
- [Bots y VPN](../01-modos/bots-vpn.md)
- [Finanzas](../01-modos/finanzas.md)
- [Trabajo y Office](../01-modos/trabajo-office.md)
- [Índice del Cerebro](../00-core/indice.md)
- [Otros enfoques de evolución de agentes, memoria y prompts](evolucion-agentes.md)

## Fuentes

- [Repositorio y README](https://github.com/google-research/harness2)
- [Configuración e instalación](https://github.com/google-research/harness2/blob/main/docs/SETUP.md)
- [Guía de experimentos y red](https://github.com/google-research/harness2/blob/main/docs/EXPERIMENTS.md)
