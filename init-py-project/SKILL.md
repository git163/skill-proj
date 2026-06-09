---
name: init-py-project
description: |
  Use when initializing a new Python project from scratch (Python 3.9+, setuptools, pytest, ruff). Creates `docs/`, the package under `src/` (with `__init__.py` setting `__version__` so `pip install -e` works), `tests/`, writes `CLAUDE.md` (with the senior Python image-processing expert role + PEP 8 standards), `pyproject.toml`, `.gitignore`, `.claude/settings.json`, `README.md` (full startup doc), `.vscode/launch.json` + `settings.json` + `extensions.json` (F5 debug out of the box), and `docs/plan-template.md` in one shot. ALWAYS use this skill when the user says "init Python project", "set up a Python codebase", "create a Python skeleton", "新建 Python 项目", "初始化 Python 项目" — even if they don't explicitly say "initialization". For mixed C++/Python projects, pair with `init-cpp-project`. For existing projects, prefer making the change directly.
---

# Init Python Project

One-shot project initialization for a Python 3.9+ codebase. Use this skill the first time a new Python project is being set up. After it runs, the project's `CLAUDE.md` carries the senior Python expert role and PEP 8 standards, so the same conventions apply to every future agent reading the project.

> **Persona note**: The senior Python expert role is written into the project's `CLAUDE.md` (project-level), not into this skill. That way every future agent — not just the one running init — inherits the same role.

## When to use

- User types `/init-py-project` or says "initialize / set up / bootstrap a new Python project"
- User asks about the standard Python layout, `pyproject.toml`, or pytest setup
- User wants to bring an existing Python folder up to the team's conventions (single, explicit invocation)

## When NOT to use

- C++ or pure-C++ projects — use `init-cpp-project` instead
- Mixed C++/Python projects — run `init-cpp-project` first, then `init-py-project`
- Adding a single file or feature to an existing project — make the change directly
- Refactoring an existing project — that's a different workflow
- Re-running inside a project that already has `CLAUDE.md` (confirm with the user first)

## Workflow

Run these steps in order.

### Step 1 — Create standard directories

```
src/<project_name>/    # the actual package
src/                   # package root (parent of <project_name>/)
tests/                 # unit tests (organized by module, e.g. tests/<module_name>/)
docs/                  # design docs and plans
```

Use lowercase English names — never CamelCase, never Chinese characters in paths.

The package directory `src/<project_name>/` MUST exist before `pip install -e ".[dev]"` works — setuptools needs to find an `__init__.py` somewhere under `src/`. Drop a `.gitkeep` into `src/<project_name>/` and write the `__init__.py` in the next step.

### Step 2 — Write `CLAUDE.md`

It must include the 12 project rules from the team's spec, then a "Python 规范" section that includes both the **senior Python expert role** (image-processing focus, but the section is removable) and the **PEP 8 naming standards** (so every future agent reading the project inherits the role and the rules). The exact text to write lives in [references/CLAUDE-template.md](references/CLAUDE-template.md). Read that file, then write `CLAUDE.md` at the project root, replacing the placeholders.

### Step 3 — Write `pyproject.toml`

setuptools build backend, `requires-python = ">=3.9"`, dev deps `pytest` / `pytest-cov` / `ruff`. Read [references/pyproject-template.toml](references/pyproject-template.toml) for the exact contents. Note: the author **email** is intentionally omitted in the template — modern setuptools (≥82) routes `email` through `email-validator`'s deliverability check, which rejects common defaults like `example.com` (Null MX) and breaks `pip install`. If you want a real email, add it manually after the project is set up.

### Step 3.5 — Write the package's `__init__.py`

Without this, `pip install -e ".[dev]"` fails with "Directory cannot be installed in editable mode". Create `src/<project_name>/__init__.py` from [references/src-init-py-template.txt](references/src-init-py-template.txt) (replace `<project_name>` with the actual name). It just sets `__version__`. The user can add public API here later.

### Step 4 — Write `.gitignore`

Cross-platform (mac + linux). Include Python artifacts:

```gitignore
# OS
.DS_Store
Thumbs.db

# Editors
.vscode/
.idea/
*.swp
*~

# Python
__pycache__/
*.py[cod]
*.egg-info/
.venv/
venv/
.pytest_cache/
.mypy_cache/
.ruff_cache/
dist/
build/

# Coverage
*.gcov
*.info
coverage/
```

### Step 5 — Write `.claude/settings.json`

Allow the most common read-only and Python operations so the user doesn't get spammed with permission prompts:

```json
{
  "permissions": {
    "allow": [
      "Bash(ls *)",
      "Bash(cat *)",
      "Bash(find *)",
      "Bash(tree *)",
      "Bash(grep *)",
      "Bash(mkdir *)",
      "Bash(touch *)",
      "Bash(python -m pytest *)",
      "Bash(python -m pip install *)",
      "Bash(ruff check *)",
      "Bash(ruff format *)",
      "Bash(code .)"
    ]
  }
}
```

### Step 6 — Write `README.md`

A real startup document (not a placeholder). It should cover Requirements, Setup, Run, Test, Lint, Debug, Project layout, and Conventions — so a new contributor (or future-you) can clone and run in 5 minutes. Replace `<project_name>` with the actual name. The full template:

```markdown
# <project_name>

<one-line description>

## Requirements

- Python ≥ 3.9
- `venv` (built into Python 3.3+)
- Optional but recommended: VSCode + the recommended extensions for the best experience.

## Setup

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install --upgrade pip setuptools wheel
pip install -e ".[dev]"
```

This installs the package in editable mode along with dev dependencies (pytest, pytest-cov, ruff).

## Run

```bash
python -m <project_name>
# or
python -c "import <project_name>; print(<project_name>.__version__)"
```

## Test

```bash
pytest
```

Test files go under `tests/<module_name>/test_<...>.py` — pytest auto-discovers them via the `testpaths` setting in `pyproject.toml`.

## Lint / format

```bash
ruff check .        # lint
ruff format .       # format
```

## Debug

Open the folder in VSCode (`code .`). The project ships launch configurations (`.vscode/launch.json`):

- **Python: Current File** — debug the file currently open in the editor.
- **Python: Module <project_name>** — debug the package as a module (entry point).
- **Python: pytest** — debug all tests.
- **Python: pytest current file** — debug the test file currently open.

`settings.json` points VSCode at `.venv/bin/python`, so IntelliSense, breakpoints, and the test explorer all use the correct interpreter. Ruff is set as the default formatter, with format-on-save enabled.

If you don't use VSCode, attach from the command line:

```bash
python -m pdb -m <project_name>
# or
pytest --pdb                  # drops into pdb on first failure
```

## Project layout

- `docs/` — design docs and plans (use `docs/plan-template.md`)
- `src/<project_name>/` — package source
- `tests/` — pytest tests, organized by module

## Conventions

See `CLAUDE.md` at the project root.
```

### Step 7 — Drop the plan template in `docs/`

Copy `references/plan-template.md` to `docs/plan-template.md` so the user has a starter.

### Step 8 — Add VSCode support

Open the project in VSCode and it should "just work". Write three files in `.vscode/`:

- `launch.json` — copy [references/vscode-py-launch-json.txt](references/vscode-py-launch-json.txt), replace `<project_name>` with the actual name. Provides 4 launch configurations: current file, package module, all pytest, current pytest file.
- `settings.json` — copy [references/vscode-py-settings-json.txt](references/vscode-py-settings-json.txt) as-is. Points Python at `.venv/bin/python`, enables pytest, sets ruff as the default formatter with format-on-save.
- `extensions.json` — copy [references/vscode-py-extensions-json.txt](references/vscode-py-extensions-json.txt) as-is. Recommends ms-python.python, ms-python.debugpy, charliermarsh.ruff.

### Step 9 — Verify and report

List the files and directories that were created so the user can confirm. Don't run `git init`, don't commit, don't install dependencies — the user owns those decisions.

## Bundled resources

These live alongside this skill and are loaded on demand:

- [references/CLAUDE-template.md](references/CLAUDE-template.md) — exact text to write into the new project's `CLAUDE.md` (includes Python role + PEP 8)
- [references/pyproject-template.toml](references/pyproject-template.toml) — Python project metadata + dev deps
- [references/src-init-py-template.txt](references/src-init-py-template.txt) — `src/<pkg>/__init__.py` (sets `__version__`) so `pip install -e` works
- [references/vscode-py-launch-json.txt](references/vscode-py-launch-json.txt) — `.vscode/launch.json` (4 debug configs)
- [references/vscode-py-settings-json.txt](references/vscode-py-settings-json.txt) — `.vscode/settings.json` (.venv + ruff)
- [references/vscode-py-extensions-json.txt](references/vscode-py-extensions-json.txt) — `.vscode/extensions.json` (python, debugpy, ruff)
- [references/plan-template.md](references/plan-template.md) — for future plans in `docs/`
- [references/python-standards.md](references/python-standards.md) — Python coding rules (loaded when writing Python)
- [references/review-checklist.md](references/review-checklist.md) — 12-rule code review checklist
