# Agent Harness v1

## Overview

CodeRightAgent uses a compact agent harness that combines prompt construction, task state tracking, tool execution, memory updates, and audit artifacts.

## Runtime loop

The runtime accepts a user request, builds prompt context from the workspace and memory, executes tool calls, and records outcomes into task state and run artifacts.

## Components

- `CodeRightAgent/runtime.py` orchestrates the control loop.
- `CodeRightAgent/tools.py` defines the tool registry and execution helpers.
- `CodeRightAgent/memory.py` manages layered and durable memory.
- `CodeRightAgent/run_store.py` persists reports, traces, and task state snapshots.

## Task state

Each request is represented by task state metadata that records lifecycle status, stop reason, tool activity, and final answer details.
