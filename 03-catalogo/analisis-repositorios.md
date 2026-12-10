# Herramientas para revisar repositorios

Usar esta prioridad al analizar repositorios que el usuario quiera inspeccionar por código riesgoso o secretos:

1. **Semgrep** busca patrones de código sospechosos y vulnerabilidades. Se instaló con `uv tool install --python 3.14 semgrep`; en este Windows, Control de aplicaciones bloquea el binario interno (`WinError 4551`), así que está instalado pero no operativo. Reintentar cuando se resuelva la política local o desde un entorno compatible.
2. **Gitleaks** busca secretos en archivos e historial Git. Se instaló con WinGet como `Gitleaks.Gitleaks` v8.30.1; comando `gitleaks`. Abrir una terminal nueva para actualizar `PATH` si no reconoce el comando.

Al revisar un repositorio, ejecutar los escáneres localmente sobre la copia de trabajo y no ejecutar sus scripts. Ejemplos desde la raíz:

```powershell
semgrep scan --config auto .
gitleaks dir .
gitleaks git .
```

`semgrep/semgrep-rules` contiene reglas comunitarias. Semgrep suele obtener reglas con `--config auto`, por lo que no es necesario clonar ese repositorio para cada análisis. Revisar cada hallazgo en contexto: puede haber falsos positivos y un resultado sin hallazgos no certifica que el repositorio sea inocuo. `--config auto` puede consultar el registro remoto; no usarlo si se requiere un análisis sin red.

FreeLLMAPI está evaluado en la ficha de [modelos y memoria](repositorios/modelos-y-memoria.md), pero no forma parte de esta prioridad: enruta solicitudes de IA y no inspecciona el código.

## Orígenes

- [Semgrep](https://github.com/semgrep/semgrep) — LGPL-2.1.
- [Semgrep Rules](https://github.com/semgrep/semgrep-rules) — consultar su licencia antes de redistribuir las reglas.
- [Gitleaks](https://github.com/gitleaks/gitleaks) — MIT.

## Relacionado

- [Índice de contexto](../00-core/indice.md)
- [Modo general](../01-modos/general.md)
- [Catálogo de repositorios](repositorios.md)
- [Catálogo de skills y MCP](skills.md)
- [Registro de herramientas](../05-registro/detalle-skills.md)
