---
name: famou-artifact-generator
description: "Use when defining, creating, repairing, validating, debugging, or solving a Famou task; preparing `problem.md`, `evaluator.py`, `init.py`, or `prompt.md`; fixing Famou artifacts; running Famou deep solving; or handling optimization, search, scheduling, routing, combinatorial, or ML tasks that may use Famou."
metadata:
  author: famou-group
  version: "10.0"
---

# Famou Workflow Router

Route user tasks to the correct workflow.

## Responsibilities

1. Identify task type from user description
2. Select exactly one workflow file in `references/`
3. Delegate execution to that workflow
4. Do not embed step details — those belong in workflows and components

## Routing Rules

**Priority order:**

1. **User choice**: If the user explicitly names a workflow, use it
2. **Automatic routing**: Otherwise, match by task characteristics:

## Workflow Selection

| Workflow | When to Use |
|----------|-------------|
| `general` | Generic optimization, search, planning, scheduling, or ML tasks — all other cases |

## Execution Flow

1. **Route**: Determine workflow based on routing rules
2. **Delegate**: Read the selected file in `references/` and follow its instructions
3. **Exit**: After delegation, router's job is complete

If uncertain, default to `general` workflow and note assumptions.
