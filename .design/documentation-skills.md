# Feature: Documentation Skills (tech-write and doc-review)

## Summary

Two Claude Code skills for maintaining project documentation. `tech-write` generates
documentation into `docs/` by exploring the codebase structure, explaining files and
modules, and highlighting non-obvious code. `doc-review` audits existing documentation
for correctness, coverage gaps, and staleness using both git history and content analysis,
and can optionally invoke `tech-write` to fix what it finds.

## Requirements

- REQ-1: `tech-write` with no arguments documents the entire project into `docs/`, creating
  the directory if absent; an optional path or filename argument scopes output to that
  target (e.g. `/tech-write src/auth/` or `/tech-write src/auth/session.rs`).
- REQ-2: `tech-write` produces one markdown file per documented unit (project overview,
  per-directory index, per-file detail), following the naming convention
  `docs/<relative-path>.md`, so docs mirror the source tree.
- REQ-3: `tech-write` highlights tricky code — functions or blocks with high nesting depth,
  unusual patterns, or non-obvious side effects — with dedicated "Notable complexity" callout
  sections in the generated markdown.
- REQ-4: `doc-review` performs content-based staleness detection: it scans doc files for
  references to file paths, function names, and type names that no longer exist in the
  codebase (via `Grep` and `Glob`), and flags each broken reference.
- REQ-5: `doc-review` performs git-based staleness detection: for each doc file in `docs/`,
  it finds the corresponding source file and compares their last-modified commits; if source
  is newer than its doc, the doc is flagged as potentially stale.
- REQ-6: `doc-review` identifies undocumented source files (files with no corresponding
  entry in `docs/`) and reports them as coverage gaps.
- REQ-7: `doc-review` accepts a `--fix` flag that invokes `/tech-write` on each flagged
  file; without `--fix` it reports findings only and suggests the commands to run.
- REQ-8: Both skills follow the frontmatter pattern used in `.claude/commands/` files:
  `allowed-tools` and `description` in YAML frontmatter, a `## Context` section with
  `!`shell`` dynamic context, and a numbered `## Your task` section.
- REQ-9: Both skill files are committed to the git repository at
  `.claude/commands/tech-write.md` and `.claude/commands/doc-review.md` so they are
  version-controlled and available to all contributors.
- REQ-10: `README.md` is updated with an "Installation" section describing how to make the
  skills available in a project (copying or symlinking the files into `.claude/commands/`),
  and a "Usage" section with the invocation syntax and argument reference for both skills.

## Acceptance Criteria

- [ ] AC-1: Running `/tech-write` with no arguments in a project with 3+ source files
  produces at least one file in `docs/` for each top-level directory containing source.
- [ ] AC-2: Running `/tech-write src/auth/session.rs` writes exactly
  `docs/src/auth/session.rs.md` and no other files.
- [ ] AC-3: Any generated doc file for a source file containing a function with nesting
  depth ≥ 3 or a closure/callback chain includes a "Notable complexity" section.
- [ ] AC-4: Running `/doc-review` against a `docs/` directory that contains a reference to
  a deleted function produces a `[BROKEN REF]` finding for that function.
- [ ] AC-5: Running `/doc-review` in a repo where a source file was committed more recently
  than its corresponding doc produces a `[STALE]` finding for that doc file.
- [ ] AC-6: Running `/doc-review` in a project with an undocumented source file produces a
  `[UNDOCUMENTED]` finding for that file.
- [ ] AC-7: Running `/doc-review --fix` invokes `tech-write` on each flagged file and
  updates the report to show `[FIXED]` for each repaired finding.
- [ ] AC-8: Both skill files pass the `allowed-tools` + `description` frontmatter check
  (readable by the Claude Code harness without shell errors on load).
- [ ] AC-9: `git log --oneline .claude/commands/tech-write.md .claude/commands/doc-review.md`
  returns at least one commit for each file, confirming both are tracked in version control.
- [ ] AC-10: `README.md` contains an "Installation" section and a "Usage" section; the Usage
  section includes at minimum the invocation examples `/tech-write`, `/tech-write <path>`,
  `/doc-review`, and `/doc-review --fix`.

## Architecture

Both skills are markdown files in `.claude/commands/`, following the exact structure of
existing skills like `.claude/commands/maintain.md` and `.claude/commands/review.md`.

**`.claude/commands/tech-write.md`**

Frontmatter grants: `Read, Grep, Glob, Write, Bash(git *), Bash(ls *), Bash(mkdir *)`.
The `Write` permission is required since this skill creates documentation files — the only
skill in the set that writes to non-`.design/` paths.

Context section gathers:
- `!`git rev-parse --show-toplevel`` — repo root
- `!`git branch --show-current`` — branch
- `!`crosslink session status`` — active issue
- `!`find docs -name '*.md' 2>/dev/null | head -20`` — existing doc index (avoids
  glob-expansion failure on zsh when `docs/` is absent, same fix applied to `design.md`)

Task phases:
1. **Parse arguments**: detect `--file <path>` / bare path argument; default to full project.
2. **Explore scope**: use `Glob` to enumerate source files in scope; use `Read` to read each;
   use `Grep` to find function/type definitions and detect complexity signals (nesting, closures).
3. **Write docs**: for each source unit, write `docs/<relative-path>.md` with sections:
   Purpose, Key exports/functions, Notable complexity (if any), Dependencies.
4. **Print summary**: list files written.

**`.claude/commands/doc-review.md`**

Frontmatter grants: `Read, Grep, Glob, Bash(git *), Bash(ls *)`. No `Write` — the reviewer
itself never modifies files; it delegates to `tech-write` via the `--fix` pathway.

Context section gathers:
- `!`git rev-parse --show-toplevel``
- `!`git branch --show-current``
- `!`find docs -name '*.md' 2>/dev/null | head -30``

Task phases:
1. **Parse arguments**: detect `--fix` flag; detect optional path scope.
2. **Content correctness check**: for each doc in scope, extract identifiers (file paths,
   function names, type names) referenced in the doc using `Grep`; verify each exists via
   `Glob`/`Grep` in the current source tree; flag `[BROKEN REF]` for any missing.
3. **Git staleness check**: for each doc, run
   `git log -1 --format=%ct -- <doc-path>` and
   `git log -1 --format=%ct -- <source-path>`;
   if source commit timestamp > doc commit timestamp, flag `[STALE]`.
4. **Coverage check**: enumerate all source files; for each without a corresponding
   `docs/<path>.md`, flag `[UNDOCUMENTED]`.
5. **Output report**: structured findings list (see format below).
6. **Fix pathway**: if `--fix`, for each flagged file suggest or invoke `/tech-write <path>`.

**Report format** (mirrors `maintain.md`'s report section):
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

## Open Questions

### Q1: Identifier extraction heuristics

**Decision**: Extract identifiers from fenced code blocks (``` ```lang ... ``` ```) and
inline backtick spans (`` `identifier` ``). Prose references without backtick markup are
not checked. This balances recall (catches identifiers in example snippets and inline
references) against false-positive noise from ordinary English words.

## Out of Scope

- Generating API reference docs from language-specific doc comments (e.g. rustdoc, JSDoc,
  godoc) — the writer reads source directly rather than invoking language toolchains.
- Automatic commit of the skill files themselves — the implementer runs `/commit` after
  verifying the files are correct.
- Automatic commit or PR creation after writing docs — user runs `/commit` separately.
- Recursive invocation of `doc-review` from within `tech-write` — they are independent skills.
- Support for doc formats other than markdown.
- Any modification of source files — both skills are read-only with respect to source.
