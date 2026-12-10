# Instalar skills y migrar de cuenta

## Fuente central

Este repositorio conserva el inventario, enlaces, archivos propios y pasos de instalación. No guardar contraseñas, tokens ni claves de ninguna cuenta.

## Cuando se use otra cuenta o IA

1. Clonar o abrir el repositorio `cerebro IA` desde la cuenta o equipo nuevo.
2. Leer `03-catalogo/skills.md`, `03-catalogo/mcp.md` y `03-catalogo/repositorios.md`.
3. Instalar las skills propias desde `.agents/skills/` usando el método admitido por la IA de destino.
4. Comprobar las skills de plugins o del sistema por separado; no asumir que se migran desde la cuenta anterior.
5. Revisar qué conectores MCP son compatibles y qué permisos requieren.
6. Reautorizar la cuenta directamente en la aplicación; nunca copiar credenciales desde el repositorio.
7. Confirmar qué quedó instalado y anotar el estado y la fecha aquí.
8. Registrar cambios en skills o conectores en el resumen general y el detalle de skills/MCP.

## CLI `skills` de Vercel Labs

El CLI [`vercel-labs/skills`](https://github.com/vercel-labs/skills) administra skills en distintos agentes compatibles. Node.js 22.20.0 o superior según el README revisado; el equipo inspeccionado tiene Node 24.21.0.

Uso sugerido cuando se seleccione una skill:

```powershell
npx skills add <repositorio> --skill <nombre> --agent codex
```

Para un proyecto, ejecutarlo desde la carpeta del proyecto para registrar la selección en `skills-lock.json`. Ese lock permite restaurar skills del proyecto con `npx skills install`. El alcance global usa un lock separado; conservar el inventario de este cerebro y comprobar la restauración global por agente. No instalar todas las skills de una colección por defecto.

## Skill de conversión MarkItDown

`markdown-converter` de `intellectronica/agent-skills` se recomienda para conversiones bajo demanda en PP/Office. No está instalada. MarkItDown indica Python 3.10–3.14 en el README revisado; el Python detectado en el equipo fue 3.15.2, fuera de ese rango. Si se instala, usar un entorno aislado con una versión compatible, no el Python predeterminado.

El servidor opcional `markitdown-mcp` está evaluado y no instalado. Requiere revisar permisos y limitar el acceso local; para conversiones puntuales no es necesario configurar MCP.

## Plugin Obsidian para Codex

Instalado y habilitado en esta cuenta el 2026-12-09, versión 1.2.3. En otra cuenta de Codex, agregar el marketplace y volver a instalarlo:

```powershell
codex plugin marketplace add obsidianmd/obsidian-skills
codex plugin add obsidian@obsidian-skills
codex plugin list --marketplace obsidian-skills
```

El último comando debe mostrar `installed, enabled`. Consultá el [mapa de las siete skills](obsidian-skills.md) para saber cuándo usar cada una y sus requisitos.

## Adaptadores por plataforma

Agregar instrucciones separadas cuando se confirme cada plataforma (por ejemplo Codex, Gemini CLI o Claude Code). Las IA web pueden tener límites distintos y quizá no lean carpetas locales ni acepten las mismas skills.

## Estado actual

- Cerebro: archivos Markdown listos para Codex.
- Skills propias portables en `.agents/skills/`: todavía ninguna.
- Skill encontrada en Juan: `token-saver`, local a ese proyecto.
- Skills de la instalación actual de Codex: 26 globales y 6 del sistema; inventariadas en `03-catalogo/skills.md`.
- `npx skills`: evaluado y recomendado como administrador de skills cuando se empiece a compartir skills; aún no instalado como CLI.
- `markdown-converter`: recomendada para conversión puntual; aún no instalada.
- MCP: todavía no configurado; MarkItDown MCP fue evaluado, pero no instalado; el plugin Obsidian no trae un servidor MCP.

## Relacionado

- [Catálogo de skills](skills.md)
- [Mapa de skills de Codex](skills-codex.md)
- [Catálogo MCP](mcp.md)
- [Catálogo de repositorios](repositorios.md)
- [Resumen general de cambios](../05-registro/resumen-general.md)
