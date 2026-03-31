---
allowed-tools: Bash(git *), Bash(ls *), Read, Grep, Glob
description: Audit documentation for correctness, coverage gaps, and staleness — optionally fix with /tech-write
---

## Context

- Project root: !`git rev-parse --show-toplevel`
- Current branch: !`git branch --show-current`
- Existing docs: !`find docs -name '*.md' 2>/dev/null | head -30`

## Your task

Audit existing documentation in `docs/` for correctness, coverage gaps, and staleness. Report findings and optionally fix them.

### 1. Parse arguments

The user may pass:
- `--fix`: After reporting, invoke `/tech-write` on each flagged file to repair it
- An optional path scope: `/doc-review src/auth/` limits the audit to docs corresponding to that source path
- No arguments: audit all docs in `docs/`

If `docs/` does not exist or is empty, report that no documentation exists and suggest running `/tech-write` to generate it, then stop.

### 2. Content correctness check

For each doc file in scope:

1. **Extract references** from the doc content — look for:
   - File paths (patterns like `src/...`, `lib/...`, or any path-like references)
   - Function names (backtick-quoted identifiers like `` `validate_token` ``)
   - Type names (backtick-quoted identifiers like `` `SessionStore` ``)
   - Import paths or module references

2. **Verify each reference** exists in the current source tree:
   - For file paths: use `Glob` to check the file exists
   - For function/type names: use `Grep` to search the source tree for the definition
   - If a referenced identifier cannot be found anywhere in source, flag it as `[BROKEN REF]`

### 3. Git staleness check

For each doc file in `docs/`, determine the corresponding source file by reversing the naming convention (`docs/<path>.md` → `<path>`):

1. Run `git log -1 --format=%ct -- <doc-path>` to get the doc's last commit timestamp
2. Run `git log -1 --format=%ct -- <source-path>` to get the source's last commit timestamp
3. If the source commit timestamp is more recent than the doc commit timestamp, flag as `[STALE]`
4. If either file has never been committed (no git history), skip the staleness check for that pair

### 4. Coverage check

1. Enumerate all source files in the project using `Glob` (same exclusions as tech-write: `node_modules/`, `target/`, `dist/`, `.git/`, etc.)
2. For each source file, check whether a corresponding `docs/<relative-path>.md` exists
3. If no corresponding doc exists, flag as `[UNDOCUMENTED]`

### 5. Output report

Print the findings using this format:

```
Doc Review Report
=================

Correctness:   [OK | N broken refs]
Staleness:     [OK | N stale docs]
Coverage:      [OK | N undocumented files]

Findings:
  [BROKEN REF]    docs/src/auth.md → function `validate_token` not found in source
  [STALE]         docs/src/session.md — source changed 2026-03-28, doc last updated 2026-01-15
  [UNDOCUMENTED]  src/cache/lru.rs

Next steps:
  /tech-write src/auth/         # fix broken ref + stale
  /tech-write src/cache/lru.rs  # fix undocumented
  (or re-run with --fix to apply automatically)
```

If all checks pass:
```
Doc Review Report
=================

Correctness:   OK
Staleness:     OK
Coverage:      OK

All documentation is current and complete.
```

### 6. Fix pathway

If `--fix` was passed:

1. For each `[STALE]` or `[BROKEN REF]` finding, invoke `/tech-write <source-path>` on the corresponding source file to regenerate its documentation
2. For each `[UNDOCUMENTED]` finding, invoke `/tech-write <source-path>` to generate new documentation
3. After all fixes are applied, update the report: replace each finding's tag with `[FIXED]`
4. Print the updated report

If `--fix` was NOT passed, include the "Next steps" section showing the `/tech-write` commands the user can run manually.

## Constraints

- Do NOT modify any source code files. This skill is read-only with respect to source.
- Do NOT modify documentation files directly — all doc changes go through `/tech-write` via the `--fix` pathway.
- Do NOT flag files in `docs/` that have no corresponding source file (e.g. `docs/README.md` for a project overview) — these are valid standalone docs.
- Be conservative with `[BROKEN REF]` — only flag identifiers that are clearly intended to reference current source code, not general English words in backticks.
- Skip binary files, images, and non-markdown files in `docs/` during the content check.
