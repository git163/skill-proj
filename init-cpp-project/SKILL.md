---
name: init-cpp-project
description: |
  Use when initializing a new C++ project from scratch (C++17, modern, `src/include/` layout, `RelWithDebInfo` builds that keep debug info). Creates `docs/`, `src/`, `src/include/` (with `.gitkeep`), `tests/`, writes `CLAUDE.md` (with the modern C++17/20/23 expert role + naming standards), top-level `CMakeLists.txt` + `tests/CMakeLists.txt` (GoogleTest via FetchContent, no system dep), `src/main.cpp` + `tests/TestSmoke.cpp` placeholders, `.gitignore`, `.claude/settings.json` (cmake/ctest/git/gdb/clang permissions), `README.md` (full startup doc), `.vscode/launch.json` + `tasks.json` + `extensions.json` (F5 debug out of the box), and `docs/plan-template.md` in one shot. ALWAYS use this skill when the user says "init C++ project", "set up a C++ codebase", "create a C++ skeleton", "新建 C++ 项目", "初始化 C++ 项目" — even if they don't explicitly say "initialization". For mixed C++/Python projects, pair with `init-py-project`. For existing projects, prefer making the change directly.
---

# Init C++ Project

One-shot project initialization for a C++17 codebase. Use this skill the first time a new C++ project is being set up. After it runs, the project's `CLAUDE.md` carries the modern C++ expert role and naming standards, so the same conventions apply to every future agent reading the project.

> **Persona note**: The modern C++17/20/23 expert role is written into the project's `CLAUDE.md` (project-level), not into this skill. That way every future agent — not just the one running init — inherits the same role.

## When to use

- User types `/init-cpp-project` or says "initialize / set up / bootstrap a new C++ project"
- User asks about the standard C++ layout, `CMakeLists.txt`, or `src/include/` convention
- User wants to bring an existing C++ folder up to the team's conventions (single, explicit invocation)

## When NOT to use

- Python or pure-Python projects — use `init-py-project` instead
- Mixed C++/Python projects — run `init-cpp-project` first, then `init-py-project`
- Adding a single file or feature to an existing project — make the change directly
- Refactoring an existing project — that's a different workflow
- Re-running inside a project that already has `CLAUDE.md` (confirm with the user first)

## Workflow

Run these steps in order.

### Step 1 — Create standard directories

```
src/                   # .cpp
src/include/           # .h (Google C++ Style)
tests/                 # unit tests (organized by module, e.g. tests/<module_name>/)
docs/                  # design docs and plans
```

Use lowercase English names — never CamelCase, never Chinese characters in paths.

For any directory that would otherwise be empty (e.g., `src/include/`, which has no headers yet), drop a `.gitkeep` file inside it so the directory is tracked by git. Use [references/src-include-gitkeep.txt](references/src-include-gitkeep.txt) as the content for `src/include/.gitkeep` (replace `<project_name>` with the actual name).

### Step 2 — Write `CLAUDE.md`

It must include the 12 project rules from the team's spec, then a "C++ 规范" section that includes both the **modern C++17/20/23 expert role** and the **naming standards** (so every future agent reading the project inherits the role and the rules). The exact text to write lives in [references/CLAUDE-template.md](references/CLAUDE-template.md). Read that file, then write `CLAUDE.md` at the project root, replacing the placeholders.

### Step 3 — Write `src/main.cpp`

Placeholder entry point so the project links out of the box. Read [references/src-main-cpp-template.txt](references/src-main-cpp-template.txt), replace `<project_name>` with the actual name, and write to `src/main.cpp`.

### Step 4 — Write `CMakeLists.txt`

`cmake_minimum_required(VERSION 3.20)`, `set(CMAKE_CXX_STANDARD 17)`, default build type `RelWithDebInfo` (so debug info is preserved in all builds), and `add_compile_options(-g)`. Read [references/CMakeLists-template.txt](references/CMakeLists-template.txt) for the exact contents. The template includes a comment about the `file(GLOB_RECURSE)` anti-pattern — leave the warning in.

### Step 5 — Write `tests/CMakeLists.txt`

This is the file that lets `enable_testing()` + `add_subdirectory(tests)` actually work. Without it, the top-level `cmake -S . -B build` fails. Use GoogleTest via `FetchContent` (no system-level gtest install required). Read [references/tests-CMakeLists-template.txt](references/tests-CMakeLists-template.txt) for the exact contents and write to `tests/CMakeLists.txt`.

### Step 5.5 — Drop a smoke test

`tests/CMakeLists.txt` does `file(GLOB_RECURSE Test*.cpp)` then `add_executable(unit_tests ${TEST_SOURCES})` — with an empty `tests/` dir, the GLOB returns nothing and `add_executable` fails. To make the project build out of the box, also write a one-line smoke test: read [references/tests-test-smoke-cpp-template.txt](references/tests-test-smoke-cpp-template.txt) and write it to `tests/TestSmoke.cpp`. The user can delete it once they add real tests.

### Step 6 — Write `.gitignore`

Cross-platform (mac + linux). Include C++ artifacts:

```gitignore
# OS
.DS_Store
Thumbs.db

# Editors
.vscode/
.idea/
*.swp
*~

# Build
build/
build-*/
out/
*.o
*.obj
*.a
*.so
*.dylib
*.exe
CMakeCache.txt
CMakeFiles/
cmake_install.cmake
Makefile

# Coverage
*.gcov
*.gcda
*.gcno
coverage/
*.info
```

### Step 7 — Write `.claude/settings.json`

Allow the most common read-only and build operations so the user doesn't get spammed with permission prompts:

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
      "Bash(cmake -S . -B build*)",
      "Bash(cmake --build build*)",
      "Bash(ctest --test-dir build*)",
      "Bash(git status *)",
      "Bash(git diff *)",
      "Bash(git log *)",
      "Bash(git branch *)",
      "Bash(git remote -v *)",
      "Bash(git fetch *)",
      "Bash(git pull *)",
      "Bash(gdb *)",
      "Bash(lldb *)",
      "Bash(clang-format *)",
      "Bash(clang-tidy *)",
      "Bash(clang++ *)",
      "Bash(cppcheck *)",
      "Bash(code .)"
    ]
  }
}
```

### Step 8 — Write `README.md`

A real startup document (not a placeholder). It should cover Requirements, Build, Run, Test, Debug, Project layout, and Conventions — so a new contributor (or future-you) can clone and run in 5 minutes. Replace `<project_name>` with the actual name. The full template:

```markdown
# <project_name>

<one-line description>

## Requirements

- CMake ≥ 3.20
- C++17-capable compiler (GCC ≥ 7, Clang ≥ 5, MSVC ≥ 19.14)
- Optional but recommended: GDB or LLDB for debugging; VSCode + the recommended extensions for the best experience.

## Build

```bash
cmake -S . -B build
cmake --build build -j
```

Default build type is `RelWithDebInfo` — optimized but keeps debug info, so crashes still produce usable stack traces. For a true release build:

```bash
cmake -S . -B build-release -DCMAKE_BUILD_TYPE=Release
cmake --build build-release -j
```

## Run

```bash
./build/<project_name>
```

## Test

```bash
ctest --test-dir build --output-on-failure
```

Test files live under `tests/` with the `Test*.cpp` naming pattern — `tests/CMakeLists.txt` auto-discovers them via `gtest_discover_tests`, so adding a new test is just `tests/TestMyModule.cpp`.

## Debug

Open the folder in VSCode (`code .`). The project ships launch configurations (`.vscode/launch.json`):

- **(gdb) Launch <project_name>** / **(lldb) Launch <project_name>** — build + debug the main binary. Pick gdb on Linux, lldb on macOS.
- **(gdb) Run unit_tests** / **(lldb) Run unit_tests** — build + debug the test binary directly. Set breakpoints in any `Test*.cpp` and hit F5.

The pre-launch task is `cmake build`, so the binary is always up-to-date when you start a debug session.

If you don't use VSCode, attach from the command line:

```bash
gdb --args ./build/<project_name>     # Linux
lldb ./build/<project_name>           # macOS
```

## Project layout

- `docs/` — design docs and plans (use `docs/plan-template.md`)
- `src/` — implementation (`.cpp`)
- `src/include/` — public headers (Google C++ style)
- `tests/` — GTest unit tests (`Test*.cpp`)

## Conventions

See `CLAUDE.md` at the project root.
```

### Step 9 — Drop the plan template in `docs/`

Copy `references/plan-template.md` to `docs/plan-template.md` so the user has a starter.

### Step 10 — Add VSCode support

Open the project in VSCode and it should "just work". Write three files in `.vscode/`:

- `launch.json` — copy [references/vscode-cpp-launch-json.txt](references/vscode-cpp-launch-json.txt), replace `<project_name>` with the actual name. Provides 4 launch configurations: gdb/lldb for main and for unit_tests.
- `tasks.json` — copy [references/vscode-cpp-tasks-json.txt](references/vscode-cpp-tasks-json.txt) as-is. Defines `cmake configure`, `cmake build`, `ctest` — the first is the default build task, the third is the default test task. Referenced by `launch.json` as `preLaunchTask`.
- `extensions.json` — copy [references/vscode-cpp-extensions-json.txt](references/vscode-cpp-extensions-json.txt) as-is. Recommends C++ tools (cpptools, cmake-tools, twxs.cmake, cmake-format) so VSCode suggests them on first open.

### Step 11 — Verify and report

List the files and directories that were created so the user can confirm. Don't run `git init`, don't commit, don't install dependencies — the user owns those decisions.

## Bundled resources

These live alongside this skill and are loaded on demand:

- [references/CLAUDE-template.md](references/CLAUDE-template.md) — exact text to write into the new project's `CLAUDE.md` (includes C++ role + naming)
- [references/CMakeLists-template.txt](references/CMakeLists-template.txt) — top-level C++ build stub
- [references/src-main-cpp-template.txt](references/src-main-cpp-template.txt) — `src/main.cpp` placeholder entry
- [references/src-include-gitkeep.txt](references/src-include-gitkeep.txt) — `src/include/.gitkeep` so the empty dir is tracked
- [references/tests-CMakeLists-template.txt](references/tests-CMakeLists-template.txt) — `tests/CMakeLists.txt` with GoogleTest via FetchContent
- [references/tests-test-smoke-cpp-template.txt](references/tests-test-smoke-cpp-template.txt) — `tests/TestSmoke.cpp` so the project builds with 0 user tests
- [references/vscode-cpp-launch-json.txt](references/vscode-cpp-launch-json.txt) — `.vscode/launch.json` (gdb/lldb for main + unit_tests)
- [references/vscode-cpp-tasks-json.txt](references/vscode-cpp-tasks-json.txt) — `.vscode/tasks.json` (cmake configure/build/ctest)
- [references/vscode-cpp-extensions-json.txt](references/vscode-cpp-extensions-json.txt) — `.vscode/extensions.json` (cpptools, cmake-tools)
- [references/plan-template.md](references/plan-template.md) — for future plans in `docs/`
- [references/review-checklist.md](references/review-checklist.md) — 12-rule code review checklist

For deeper C++ standards (the full C++ Core Guidelines, testing patterns, sanitizers, fuzzing), the project should rely on the existing `cpp-coding-standards` and `cpp-testing` skills.
