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

## Escaneo de skills y paquetes de agentes

[NVIDIA SkillSpector](https://github.com/NVIDIA/SkillSpector) cubre un caso diferente: inspecciona archivos y paquetes de skills (`SKILL.md`, carpetas, repositorios o ZIP) buscando prompt injection, exfiltración, herramientas peligrosas y riesgos de cadena de suministro. Se suma a Semgrep/Gitleaks cuando la unidad a revisar es una skill; no reemplaza esos escáneres para repositorios completos.

- **Estado local:** candidato prioritario para evaluar antes de instalar skills de terceros; aún no instalado ni ejecutado.
- **Resultado:** útil como señal adicional, no certificado de seguridad; su documentación reconoce falsos positivos y dependencia del modelo para el análisis semántico.
- **Privacidad:** el análisis LLM está activado por defecto y envía archivos elegibles al proveedor configurado. `--no-llm` deja el contenido en análisis estático local; la búsqueda OSV envía nombres/versiones de dependencias salvo que se configure una base local.
- **Compatibilidad:** el repo recomienda Python 3.13 para CLI; en Windows con políticas de control de aplicaciones puede bloquear extensiones nativas como YARA, por lo que conviene primero revisar Docker/WSL y política local. No elevar privilegios ni eludir controles.
- **Fuentes:** [README e instalación](https://github.com/NVIDIA/SkillSpector), [documentación NVIDIA](https://docs.nvidia.com/skills/scanning-agent-skills).

## Orígenes

- [Semgrep](https://github.com/semgrep/semgrep) — LGPL-2.1.
- [Semgrep Rules](https://github.com/semgrep/semgrep-rules) — consultar su licencia antes de redistribuir las reglas.
- [Gitleaks](https://github.com/gitleaks/gitleaks) — MIT.
- [NVIDIA SkillSpector](https://github.com/NVIDIA/SkillSpector) — Apache-2.0.

## Relacionado

- [Índice de contexto](../00-core/indice.md)
- [Modo general](../01-modos/general.md)
- [Catálogo de repositorios](repositorios.md)
- [Catálogo de skills y MCP](skills.md)
- [Registro de herramientas](../05-registro/detalle-skills.md)
