# pre-install-check

[Leer en español](#documentación-en-español)

## English

A Claude Code skill that reviews a GitHub repository **without installing it** (skill, plugin, MCP server, CLI, library or app) and tells you:

- **What it does**, in a few sentences.
- **Requirements**: which programs or versions your machine is missing (both minimum and maximum).
- **Security**: hooks, install scripts, network access, access to secrets, obfuscated code, invisible Unicode, prompt injection, unpinned dependencies.
- **Usefulness**: whether it fits the project you're working on.

At the end, it asks whether you want to install it globally (all projects) or locally (this project only). It doesn't install anything until you answer.

### Installation

#### As a plugin (recommended)

```
claude plugin marketplace add emanuelarias9/pre-install-check
claude plugin install pre-install-check@pre-install-check
```

To update later:

```
claude plugin marketplace update pre-install-check
```

#### As a standalone skill

Copy the `skills/pre-install-check` folder to:

- `~/.claude/skills/pre-install-check/` to use it in all your projects, or
- `<your-project>/.claude/skills/pre-install-check/` to use it only in that project.

### Usage

Give Claude a repo link and ask, for example:

- "review this repo: https://github.com/owner/repo"
- "should I install this skill? https://github.com/owner/repo"
- `/pre-install-check https://github.com/owner/repo`

It works best on Windows with PowerShell (where it was tested) and with `git` installed.

### License

[MIT](LICENSE)

---

[Read in English](#english)

## Documentación en español

Skill para Claude Code que revisa un repositorio de GitHub **sin instalarlo** (skill, plugin, servidor MCP, CLI, librería o app) y te dice:

- **Qué hace**, en pocas frases.
- **Requisitos**: qué programas o versiones te faltan en tu equipo (mínimo y máximo).
- **Seguridad**: hooks, scripts de instalación, red, acceso a secretos, código ofuscado, Unicode invisible, inyección de prompt, dependencias sin fijar.
- **Utilidad**: si encaja con el proyecto en el que estás trabajando.

Al final te pregunta si quieres instalarlo global (todos los proyectos) o local (solo este proyecto). No instala nada sin tu respuesta.

### Instalación

#### Como plugin (recomendado)

```
claude plugin marketplace add emanuelarias9/pre-install-check
claude plugin install pre-install-check@pre-install-check
```

Para actualizar después:

```
claude plugin marketplace update pre-install-check
```

#### Como skill suelta

Copia la carpeta `skills/pre-install-check` a:

- `~/.claude/skills/pre-install-check/` para usarla en todos tus proyectos, o
- `<tu-proyecto>/.claude/skills/pre-install-check/` para usarla solo en ese proyecto.

### Uso

Pásale a Claude el link de un repo y pregunta, por ejemplo:

- "revisa este repo: https://github.com/owner/repo"
- "¿instalo esta skill? https://github.com/owner/repo"
- `/pre-install-check https://github.com/owner/repo`

Funciona mejor en Windows con PowerShell (es donde se probó) y con `git` instalado.

### Licencia

[MIT](LICENSE)
