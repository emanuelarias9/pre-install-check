# pre-install-check

Skill para Claude Code que revisa un repositorio de GitHub **sin instalarlo** (skill, plugin, servidor MCP, CLI, librería o app) y te dice:

- **Qué hace**, en pocas frases.
- **Requisitos**: qué programas o versiones te faltan en tu equipo (mínimo y máximo).
- **Seguridad**: hooks, scripts de instalación, red, acceso a secretos, código ofuscado, Unicode invisible, inyección de prompt, dependencias sin fijar.
- **Utilidad**: si encaja con el proyecto en el que estás trabajando.

Al final te pregunta si quieres instalarlo global (todos los proyectos) o local (solo este proyecto). No instala nada sin tu respuesta.

## Instalación

### Como plugin (recomendado)

```
claude plugin marketplace add emanuelarias9/pre-install-check
claude plugin install pre-install-check@pre-install-check
```

Para actualizar después:

```
claude plugin marketplace update pre-install-check
```

### Como skill suelta

Copia la carpeta `skills/pre-install-check` a:

- `~/.claude/skills/pre-install-check/` para usarla en todos tus proyectos, o
- `<tu-proyecto>/.claude/skills/pre-install-check/` para usarla solo en ese proyecto.

## Uso

Pásale a Claude el link de un repo y pregunta, por ejemplo:

- "revisa este repo: https://github.com/owner/repo"
- "¿instalo esta skill? https://github.com/owner/repo"
- `/pre-install-check https://github.com/owner/repo`

Funciona mejor en Windows con PowerShell (es donde se probó) y con `git` instalado.

## Licencia

[MIT](LICENSE)
