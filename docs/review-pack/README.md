# Review Pack

## Project pitch

CodeRightAgent is a small local coding agent for repository-focused code reading, editing, and controlled command execution.

## Architecture map

See `docs/architecture/agent-harness-v1-overview.md` for the runtime, tool, memory, and reporting layout.

## Benchmark evidence

Benchmark tasks live under `benchmarks/`, with deterministic evaluator coverage and report generation in the package.

## Sample run artifact list

- `.CodeRightAgent/runs/<run_id>/task_state.json`
- `.CodeRightAgent/runs/<run_id>/trace.jsonl`
- `.CodeRightAgent/runs/<run_id>/report.json`
