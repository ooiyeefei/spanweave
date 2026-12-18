# agentic-coding-workflow-os Development Guidelines

## Project Structure

```text
spanweave/   # CLI + library (Python package)
tests/       # unit tests
```

## Commands

```bash
uv sync
uv run pytest -q
uv run ruff check .
uv run pyright spanweave/
```

## Code Style

Python 3.11+. Standard conventions; ruff + pyright in strict mode govern the bar.

<!-- MANUAL ADDITIONS START -->

## Auto-load context on session start

Before responding to any substantive question about this project, load prior
context from `.spanweave/memory/`. Each record type has its own subdir — load all
of them, and the matching `shared/` copy a teammate promoted:

- `.spanweave/memory/decisions/` and `.spanweave/memory/shared/decisions/` — choices made and the reasoning behind them.
- `.spanweave/memory/findings/` and `.spanweave/memory/shared/findings/` — non-obvious facts discovered about the code.
- `.spanweave/memory/reflections/` and `.spanweave/memory/shared/reflections/` — post-hoc lessons about what worked or didn't.
- `.spanweave/memory/rejected_alternatives/` and `.spanweave/memory/shared/rejected_alternatives/` — options ruled out, with the reason.

These are captured by `spanweave extract-latest` and survive across tools and
sessions. If another agent (Claude Code, Codex, Cursor) worked on this repo
before you, their decisions are recorded here — build on them instead of
re-deriving them.

## Capture decisions on session end

Codex has no native session-end hook, so before ending your session run:

```bash
spanweave extract-latest --repo .
```

This stages this session's decisions into `.spanweave/memory/pending/` for
review with `spanweave review`. (Claude Code does this automatically via a Stop
hook.)

<!-- MANUAL ADDITIONS END -->
