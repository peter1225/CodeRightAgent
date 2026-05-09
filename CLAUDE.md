# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this project is

`CodeRightAgent` is a small local coding agent that runs in a terminal against the current repository. It is one Python package (`CodeRightAgent/`) plus a CLI entry point. The README is in Chinese; the source comments are also Chinese, but identifiers and prompts are English.

## Common commands

Dependencies are managed with `uv`. Python ≥ 3.10 is required.

```bash
uv sync                                 # install runtime + dev deps (pytest, ruff)
uv run CodeRightAgent                             # launch REPL in current repo
uv run CodeRightAgent --cwd /path/to/repo         # launch REPL pointed at another repo
uv run CodeRightAgent "one shot prompt"           # one-shot, no REPL
python -m CodeRightAgent                          # equivalent module entry

uv run pytest -q                        # full test suite
uv run pytest tests/test_CodeRightAgent.py -q     # single file
uv run pytest tests/test_CodeRightAgent.py::test_agent_runs_tool_then_final   # single test

uv run ruff check .                     # lint
```

Provider selection is via `--provider {ollama,openai,anthropic}` (default `openai`). The CLI reads `OPENAI_API_BASE`/`OPENAI_API_KEY`/`OPENAI_MODEL`, `ANTHROPIC_API_BASE`/`ANTHROPIC_API_KEY`/`ANTHROPIC_MODEL`, and falls back to `RIGHT_CODES_API_KEY` then `OPENAI_API_KEY` when an Anthropic key is missing. `--approval {ask,auto,never}` gates risky tools; `--resume <id|latest>` reopens a session.

Benchmark / experiment harness scripts (all under `scripts/`):

```bash
python scripts/run_provider_experiments.py --output-json artifacts/provider.json
python scripts/collect_resume_metrics.py --benchmark-artifact ... --runs-root .CodeRightAgent/runs --output-json ... --output-markdown ...
python scripts/run_large_scale_experiments.py --benchmark-artifact ... --runs-root .CodeRightAgent/runs --provider-output-json ... [more required outputs]
```

## High-level architecture

The agent is built around a single control loop class with explicit, narrow modules around it. Files are large (runtime.py is ~1350 lines, metrics.py ~80k chars) — read the relevant section, don't skim the whole file.

### Boot path: `cli.py` → `runtime.py`

`cli.build_arg_parser()` defines flags. `cli.build_agent(args)` is the assembly point that translates argv into a working `CodeRightAgent` instance: it builds the `WorkspaceContext` snapshot, creates a `SessionStore` rooted at `<repo>/.CodeRightAgent/sessions`, instantiates the right model client, and either calls `CodeRightAgent(...)` for a fresh session or `CodeRightAgent.from_session(...)` to resume. `cli.main()` then runs one-shot mode if a positional prompt was given, else enters a REPL that recognizes `/help`, `/memory`, `/session`, `/reset`, `/exit`.

### Core loop: `CodeRightAgent` in `CodeRightAgent/runtime.py`

`CodeRightAgent.ask(user_message)` is the per-request control loop:

1. `refresh_prefix()` rebuilds the prompt prefix only if the workspace fingerprint or tool signature changed.
2. `evaluate_resume_state()` invalidates stale file summaries and classifies the saved checkpoint as `full-valid` / `partial-stale` / `workspace-mismatch` / `schema-mismatch` / `no-checkpoint`.
3. `ContextManager.build()` (in `context_manager.py`) packs prefix + memory + relevant memory + history + current request into a budget; sections are floor-clamped and reduced in a fixed order when over budget.
4. The model client returns text; `runtime` parses exactly one `<tool>...</tool>` or `<final>...</final>` per step, validates args via `tools.validate_tool`, runs the tool, records to history, distills a tiny update into working memory, and writes a trace event.
5. On stop the run produces a checkpoint and a `report.json`.

`CodeRightAgent` is also re-exported as `MiniAgent` (legacy alias used in some tests).

### Tool layer: `CodeRightAgent/tools.py`

Tools are an explicit allowlist registered per `CodeRightAgent` instance: `list_files`, `read_file`, `search`, `run_shell`, `write_file`, `patch_file`, plus `delegate` (only added while `agent.depth < agent.max_depth`). `BASE_TOOL_SPECS` declares schema + risky bit + description; `_TOOL_RUNNERS` provides the implementations. `validate_tool` runs before execution. Two non-obvious invariants:

- `patch_file` requires `old_text` to occur **exactly once** — the tool refuses ambiguous or no-op edits by design.
- `agent.path(raw_path)` resolves every file path against `workspace.repo_root` and rejects anything that escapes via `..` or symlinks. Don't add file tools that bypass it.
- `tool_delegate` spawns a child `CodeRightAgent` with `approval_policy="never"`, `read_only=True`, and a smaller step budget. Treat delegation as bounded read-only investigation, not as arbitrary subprocessing.

### Workspace snapshot: `CodeRightAgent/workspace.py`

`WorkspaceContext.build(cwd)` reads a deliberately small slice of the repo (git facts + a whitelist of doc files: `AGENTS.md`, `README.md`, `pyproject.toml`, `package.json`). Its `fingerprint()` (sha256 of cwd, branch, status, recent commits, and project_docs) is what gates prefix rebuilds and resume validity. `IGNORED_PATH_NAMES` (e.g. `.git`, `.CodeRightAgent`, `__pycache__`, virtualenvs) is shared by `tools.py` for listing/search.

### Memory: `CodeRightAgent/memory.py`

Three layers, all stored inside `session["memory"]`:

- **Working memory** — `task_summary`, `recent_files` (cap 8), plus legacy fields `task` / `files` / `notes`.
- **Episodic notes** — short rolling notes (cap 12).
- **File summaries** — distilled summaries of recently read files (cap 6), invalidated when the file's freshness hash changes.
- **Durable memory** — promoted facts under topics `project-conventions`, `key-decisions`, `dependency-facts`, `user-preferences`. Promotion is triggered by intent regexes (English + Chinese: e.g. `Project convention:` / `项目约定：`) only when the user's request also signals durability ("remember", "记住", etc.). The Chinese-language patterns are load-bearing — don't strip them.

`LayeredMemory.render_memory_text()` is what gets injected into the prompt; only short snippets land there.

### Persistence split

Two stores, intentionally separate:

- `SessionStore` (`runtime.SessionStore`) writes `<repo>/.CodeRightAgent/sessions/<session_id>.json` — the resumable state: history, memory, checkpoints, runtime_identity, resume_state.
- `RunStore` (`CodeRightAgent/run_store.py`) writes per-`ask()` audit artifacts under `<repo>/.CodeRightAgent/runs/<run_id>/`: `task_state.json` (atomic writes), `trace.jsonl` (append-only events), `report.json`. Use `_write_json_atomic` for any new audit file — partial JSON has bitten us.

`TaskState` (`CodeRightAgent/task_state.py`) is the in-memory state machine for one `ask()` call; its constants (`STOP_REASON_*`, `STATUS_*`) are the canonical vocabulary used in traces and reports.

### Resume / checkpoints

A checkpoint records `current_goal`, `next_step`, `key_files` with per-file freshness, and a `runtime_identity` (model, approval policy, feature flags, workspace fingerprint, tool signature). On startup `evaluate_resume_state` compares saved identity against current and lists `runtime_identity_mismatch_fields`; mismatches don't block, they downgrade resume status. `CHECKPOINT_SCHEMA_VERSION = "phase1-v1"` — bump it whenever the checkpoint shape changes, otherwise old sessions silently load with stale fields.

### Model adapters: `CodeRightAgent/models.py`

`OllamaModelClient`, `OpenAICompatibleModelClient`, `AnthropicCompatibleModelClient`, and `FakeModelClient` (deterministic, used by tests and the benchmark harness). All implement `complete(prompt, max_new_tokens, **kwargs)` and expose `supports_prompt_cache` + `last_completion_metadata`. Only the OpenAI/Anthropic clients claim cache support; the runtime keys the cache off `prefix_state.hash`.

### Secrets

`CodeRightAgent.is_secret_env_name`, `redact_text`, and `redact_artifact` redact env values that match the configured `secret_env_names` set or the `SENSITIVE_ENV_NAME_MARKERS` heuristic (`API_KEY`, `TOKEN`, `SECRET`, `PASSWORD`). `shell_env()` only forwards `DEFAULT_SHELL_ENV_ALLOWLIST` to subprocesses — adding env passthrough should be a deliberate change, not a quick tweak. `--secret-env-name NAME` (repeatable) and the `CODERIGHTAGENT_SECRET_ENV_NAMES` env var (legacy: `MINI_CODING_AGENT_SECRET_ENV_NAMES`) extend the redaction set.

### Benchmarks & metrics

`benchmarks/coding_tasks.json` is the fixed-task harness consumed by `CodeRightAgent/evaluator.py` (`run_fixed_benchmark`). Each task points at a fixture under `tests/fixtures/`, declares `allowed_tools`, a `step_budget`, and a `verifier` shell command. `SCRIPTED_MODEL_OUTPUTS` in `evaluator.py` pairs task IDs with deterministic `FakeModelClient` outputs — when you add a benchmark task you must add its scripted outputs too.

`CodeRightAgent/metrics.py` aggregates benchmark + run artifacts into resume / memory / context / security / provider experiment reports. The scripts under `scripts/` are thin CLI wrappers around its public functions (`collect_resume_metrics`, `run_provider_experiments`, `render_*_markdown`).

## Conventions worth knowing

- The package name on PyPI / installable name is **`CodeRightAgent`**; the legacy class alias `MiniAgent = CodeRightAgent` and the `MINI_CODING_AGENT_*` env var still exist for backwards compat — keep both working.
- Local artifact directories `.CodeRightAgent/`, `tmp/`, `.worktrees/`, `artifacts/`, `readme_intro_locked/`, `docs/` are gitignored; benchmark and experiment scripts write into `artifacts/` by default.
- Source comments are Chinese and explain *why* things are shaped the way they are; preserve that voice when editing rather than translating to English.
- `MAX_TOOL_OUTPUT = 4000`, `MAX_HISTORY = 12000`, default `max_steps=6`, default `max_new_tokens=512`. These are the knobs that shape model behavior — change them deliberately, not casually.
