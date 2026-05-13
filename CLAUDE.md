# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What This Is

A harness framework for orchestrating multi-step Claude Code sessions. It breaks a project into **phases**, each containing numbered **steps**, and runs them sequentially via `scripts/execute.py` — which calls `claude -p` for each step, injects guardrails, accumulates context, and self-corrects on failure.

## Commands

```bash
# Run a phase (executes all pending steps sequentially)
python3 scripts/execute.py <phase-dir>
python3 scripts/execute.py <phase-dir> --push   # push branch when done

# Run tests
pytest scripts/test_execute.py
pytest scripts/test_execute.py::TestClassName::test_method_name  # single test
```

No build or lint commands — this is a pure Python project.

## Architecture

### Core: `scripts/execute.py`

`StepExecutor` is the main class. `run()` orchestrates:

1. `_checkout_branch()` — creates/switches to `feat-{phase-name}`
2. `_load_guardrails()` — reads `CLAUDE.md` + all `docs/*.md` to inject into every step prompt
3. `_execute_all_steps()` — loops over pending steps, calling `_execute_single_step()` for each
4. `_finalize()` — marks phase complete, optionally pushes

**Step execution loop** (`_execute_single_step`):
- Builds a prompt: guardrails + completed-step summaries + the `stepN.md` file content
- Calls `claude -p --dangerously-skip-permissions --output-format json`
- Reads `phases/{phase-dir}/index.json` to check the step's updated status
- On `completed`: commits and moves on
- On `blocked`: exits 2 immediately (needs human intervention)
- On `error`/`pending` (no update): retries up to `MAX_RETRIES=3`, passing the previous error back in the next prompt
- Saves raw Claude output to `phases/{phase-dir}/stepN-output.json`

**Two-phase commits**: code changes go in a `feat({phase}): step {N} — {name}` commit; metadata (index.json updates, output files) go in a separate `chore({phase}): step {N} output` commit.

### Phase File Structure (generated at runtime)

```
phases/
├── index.json                    # top-level status of all phases
└── {phase-dir}/
    ├── index.json                # per-phase step manifest
    ├── step0.md                  # step prompt files (written by /harness)
    ├── step1.md
    ├── step0-output.json         # raw Claude output (written by execute.py)
    └── step1-output.json
```

**`phases/{phase}/index.json` step lifecycle:**

| status | set by | also writes |
|--------|--------|-------------|
| `pending` | initial / retry reset | — |
| `completed` | Claude session | `summary` (one-line artifact description) |
| `error` | Claude session / execute.py after retries | `error_message` |
| `blocked` | Claude session | `blocked_reason` |

`summary` from completed steps is accumulated and passed as context to subsequent steps.

### Template Documents (`docs/`)

`PRD.md`, `ARCHITECTURE.md`, `ADR.md`, `UI_GUIDE.md` are fill-in-the-blank templates for target projects. `execute.py` automatically loads all `docs/*.md` files as guardrails injected into every step prompt.

### Slash Commands (`.claude/commands/`)

- `/harness` — full workflow: read docs → discuss → design steps → create phase files → run
- `/review` — checklist review against ARCHITECTURE.md, ADR.md, CLAUDE.md CRITICAL rules

### Hooks (`.claude/settings.json`)

- **Stop hook**: runs `npm run lint && npm run build && npm run test` after every Claude turn (for target projects that have npm)
- **PreToolUse/Bash hook**: blocks `rm -rf`, `git push --force`, `git reset --hard`, `DROP TABLE`

## Error Recovery

- **error**: edit `phases/{phase}/index.json`, reset the step's `status` to `"pending"`, delete `error_message`, rerun execute.py
- **blocked**: resolve the `blocked_reason` (e.g. set an API key), reset `status` to `"pending"`, delete `blocked_reason`, rerun
