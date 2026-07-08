# Reference — Cloud Evaluator Core Prompt

Use this prompt template for cloud-side generation of a locked evaluator core from `evaluator_reference.md` when private data values must stay local, but schema, field names, field meanings, business constraints, and metric definitions may be sent to the cloud.

This reference is for Famou cloud/backend integration. It is not a user-facing workflow.

## Prompt Template

```text
You are generating the evaluator.py file for a Famou evolutionary task.

Use `evaluator_reference.md` as the primary input. It should be derived from problem.md and contain only information allowed for cloud generation.

You may use:
- problem.md
- evaluator_reference.md
- schema, table/file names, field names, field types
- field meanings and business terms
- hard constraints
- scoring objective and metric definitions
- candidate input/output contract

You must not use or invent:
- real private data values
- sample rows that look like real customer data
- local absolute paths
- environment-specific credentials
- assumptions not stated in problem.md or the provided schema/constraints

Generate a single Python file named evaluator.py. It must expose this fixed interface:

def evaluate(path_user_py: str, task_name: str = "default", timeout: int = 3600) -> dict:
    return {
        "validity": float,
        "combined_score": float,
        "cost_time": float,
        "error_info": str,
        "metric": dict,
    }

The file must be split into a cloud-locked core and a local adapter:

# CLOUD_LOCKED_BEGIN core_version=<version> core_hash=<hash>
# Cloud-generated code. Local agents must not change hard constraints,
# validity semantics, scoring formula, metric direction, or invalidity checks.
...
# CLOUD_LOCKED_END

# LOCAL_ADAPTER_BEGIN
# Local-agent editable code. It may read private data, resolve paths,
# map local fields, normalize records, and parse candidate outputs.
...
# LOCAL_ADAPTER_END

Inside CLOUD_LOCKED_BEGIN/END:
- Implement hard constraints first.
- Implement validity semantics.
- Implement higher-is-better combined_score.
- Return combined_score = 0 when validity = 0.
- Include error_info for invalid candidates.
- Include a compact metric dict for debugging.
- Include checks for hidden invalidity relevant to the task, such as leakage,
  target leakage, future leakage, train/test contamination, infeasible schedules,
  capacity violations, missing required assignments, duplicate usage, or other
  task-specific invalid shortcuts.
- The locked core may use real field names and business terms.
- The locked core must consume normalized structures produced by the adapter,
  such as data_view, solution, and context.
- The locked core must not read private files directly.

Inside LOCAL_ADAPTER_BEGIN/END:
- Provide placeholder implementations for local data loading and normalization.
- Document exactly what fields, types, units, and shapes the adapter must return.
- Read private data only from paths supplied to evaluate or derived from evaluator.py.
- Do not hard-code absolute local paths.
- Keep candidate subprocess execution compatible with the problem.md I/O contract.
- Set subprocess cwd to the directory containing evaluator.py if subprocess is used.
- Capture exit status, stdout/stderr, timeout, and output files.

Also include:
- An adapter contract comment that names every required normalized field.
- A candidate output contract comment.
- Locked-core metadata: core_version, core_hash, evaluator_reference_hash, and problem_hash when available.
- Two synthetic validation cases that contain no real private data values.
- No emoji.
- No markdown fences in the generated evaluator.py.

Use evaluator_reference.md as the cloud-generation contract and problem.md as the source of truth. If required information is missing, add clear local-completion comments in the adapter section instead of inventing business rules.
```

## Expected Output Shape

Cloud generation should produce a complete `evaluator.py` skeleton that local skills can finish without modifying the locked core:

```python
from __future__ import annotations

import json
import subprocess
import sys
import time
from pathlib import Path
from typing import Any

# CLOUD_LOCKED_BEGIN

def evaluate_normalized_solution(solution: dict[str, Any], data_view: dict[str, Any], context: dict[str, Any]) -> dict:
    ...

# CLOUD_LOCKED_END

# LOCAL_ADAPTER_BEGIN

def load_private_data(data_path: Path) -> dict[str, Any]:
    ...

def run_candidate(path_user_py: Path, data_path: Path, timeout: int) -> dict[str, Any]:
    ...

# LOCAL_ADAPTER_END

def evaluate(path_user_py: str, task_name: str = "default", timeout: int = 3600) -> dict:
    ...
```

## Cloud Generation Checklist

- The evaluator remains a single file named `evaluator.py`.
- The fixed `evaluate(...)` interface is present.
- `CLOUD_LOCKED_BEGIN` and `CLOUD_LOCKED_END` are present exactly once, with core metadata when available.
- `LOCAL_ADAPTER_BEGIN` and `LOCAL_ADAPTER_END` are present exactly once.
- The implementation follows `evaluator_reference.md`.
- The locked core contains no private data values or local absolute paths.
- The locked core contains hard constraints, validity semantics, scoring formula, and invalidity checks.
- The local adapter section names all data fields the local agent must provide.
- Invalid candidates return `validity = 0`, `combined_score = 0`, and non-empty `error_info`.
- Valid candidates return `validity = 1`, numeric higher-is-better `combined_score`, and empty `error_info`.
- Synthetic validation cases do not expose real data values.
