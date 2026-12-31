---
theme: default
version: 1.0
tags: [pip, python, package-managers, cli, reference]
plugins: [com.thoughtasylum.callout]
---

# pip Command Reference

Everyday commands for Python packages.

- **Manifest:** `requirements.txt` or `pyproject.toml`
- **Lockfile:** none by default; pin versions in `requirements.txt`

## Install & remove

| Command                           | Does                               |
| :-------------------------------- | :--------------------------------- |
| `pip install PKG`                 | Install a package                  |
| `pip install --user PKG`          | Install for your user account      |
| `pip install -r requirements.txt` | Install everything in the file     |
| `pip install --group dev`         | Install a dependency group (25.1+) |
| `pip uninstall PKG`               | Remove a package                   |

`--group` reads `[dependency-groups]` in `pyproject.toml`. For command-line apps, `pipx install PKG` keeps each one isolated.

## Update

| Command               | Does                   |
| :-------------------- | :--------------------- |
| `pip list --outdated` | List outdated packages |
| `pip install -U PKG`  | Update one package     |

{callout type="note"}
`pip` has no "update everything" command. Upgrade packages one by one, or use a tool such as `Poetry` or `uv`.
{/callout}

## Find & inspect

| Command                  | Does                              |
| :----------------------- | :-------------------------------- |
| `pip list`               | List installed packages           |
| `pip show PKG`           | Show info on an installed package |
| `pip index versions PKG` | List versions available on PyPI   |

`pip search` no longer works with *PyPI*. Search at [pypi.org](https://pypi.org) instead.

## Project

| Command                         | Does                         |
| :------------------------------ | :--------------------------- |
| `python -m venv .venv`          | Create a virtual environment |
| `source .venv/bin/activate`     | Activate it (macOS/Linux)    |
| `pip freeze > requirements.txt` | Pin what is installed        |

`pip` has no project scaffolding or script runner. `uv init` and `poetry new` create projects; `tox`, `nox` and `invoke` run tasks.
