---
allowed-tools: Bash(git *), Bash(ls *), Bash(mkdir *), Read, Grep, Glob, Write
description: Generate project documentation into docs/ by exploring codebase structure and highlighting non-obvious code
---

## Context

- Project root: !`git rev-parse --show-toplevel`
- Current branch: !`git branch --show-current`
- Active session: !`crosslink session status`
- Existing docs: !`find docs -name '*.md' 2>/dev/null | head -20`

## Your task

Generate documentation for a project by exploring its codebase, explaining files and modules, and highlighting tricky or non-obvious code.

### 1. Parse arguments

The user may pass:
- A path argument: `/tech-write src/auth/` or `/tech-write src/auth/session.rs`
- No arguments: document the entire project

If a path is given, scope all work to that path. If no arguments are given, document the entire project.

### 2. Create docs directory

```bash
mkdir -p docs
```

### 3. Explore scope

Enumerate source files in scope using `Glob`. Exclude common non-source directories and files:
- `node_modules/`, `target/`, `dist/`, `build/`, `.git/`, `vendor/`, `__pycache__/`
- `*.lock`, `*.sum`, `*.min.js`, `*.min.css`
- Hidden directories and files (`.*/`)
- Documentation files already in `docs/`

For each source file:
1. **Read** the file content
2. **Identify key exports**: functions, types, structs, classes, constants — whatever is defined at module scope
3. **Detect complexity signals** using `Grep` and direct reading:
   - Functions with nesting depth >= 3 (nested if/match/for/while/loop blocks)
   - Closure chains or callback nesting
   - Unusual patterns: unsafe blocks, dynamic dispatch, metaprogramming, complex generics
   - Non-obvious side effects (file I/O, network calls, global state mutation hidden in helpers)

### 4. Write documentation

For each documented unit, write a markdown file following the naming convention `docs/<relative-path>.md`.

**Project overview** — write `docs/README.md` (only when documenting full project):
- Project purpose and structure
- Directory layout overview
- Key entry points

**Per-directory index** — write `docs/<dir>/README.md` for each directory containing source files:
- Directory purpose
- List of files with one-line descriptions
- Key patterns or conventions used in this directory

**Per-file detail** — write `docs/<relative-path>.md` for each source file:

Use this structure:

```markdown
# <filename>

## Purpose
Brief description of what this file does and its role in the project.

## Key exports

### `<function/type/class name>`
- **Type**: function | struct | class | trait | interface | constant
- **Signature**: `<signature or type>`
- **Description**: What it does, when to use it

(repeat for each significant export)

## Notable complexity

> **<function or block name>** (line ~N)
> <explanation of what makes this code tricky: deep nesting, non-obvious control flow,
> subtle side effects, unusual patterns>

(include this section ONLY if complexity signals were detected — omit entirely if the file is straightforward)

## Dependencies
- `<import/use path>` — what it provides
```

### 5. Print summary

After writing all files, print:

```
Tech-write complete
===================

Files written:
  docs/README.md
  docs/src/auth/session.rs.md
  docs/src/auth/README.md
  ...

Total: N documentation files written
```

## Constraints

- Do NOT modify any source code files. You only write to `docs/`.
- Do NOT create empty or stub documentation files — every file must contain meaningful content derived from actually reading the source.
- Do NOT document files you haven't read. Read every source file before writing its documentation.
- The "Notable complexity" section must ONLY appear when genuine complexity signals are found. Do not fabricate complexity for simple code.
- If documenting a single file (`/tech-write path/to/file.ext`), write exactly `docs/path/to/file.ext.md` and no other files.
- If documenting a directory, write a `README.md` index for the directory plus per-file docs for each source file in it.
- Preserve the source tree structure in `docs/` — the doc tree mirrors the source tree.
