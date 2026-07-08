# Component — Adapter

**Input**: `problem.md`  
**Output**: `evaluator.py`, `init.py`, `prompt.md`; optionally `evaluator_reference.md` when locked-core generation is used

**Goal**: Produce runnable Famou artifacts, centered on a correct evaluator that can reliably score and distinguish feasible solutions of different quality, then verify it with two candidate solutions and keep the better valid one as `init.py`.

This component is the single source of truth for implementation requirements.

Use `problem.md` as the core dependency for task definition, data understanding, constraints, scoring basis, and initial solution direction. If some implementation detail is not explicitly written, make a reasonable assumption and keep it consistent with `problem.md`.

Before implementation, check whether `evaluator.py` already exists and contains `CLOUD_LOCKED_BEGIN/END`.

- If present: treat the locked block as cloud-owned. Do not modify it. Complete or repair only local adapter code and the surrounding fixed `evaluate(...)` interface.
- If absent and locked-core generation is available: create `evaluator_reference.md`, receive the generated locked core in `evaluator.py`, then complete the local adapter.
- If absent and locked-core generation is not available: generate a complete local evaluator using the rules below. If real data values must stay local, mark this as a local fallback.

Implement in this order:

1. `evaluator_reference.md` when locked-core generation is needed or available
2. `evaluator.py`
3. `init.py`
4. `prompt.md`
5. validate and fix until passing
6. move other non-important intermediate results into `build/`
7. check once more after cleanup; if there is an error, fix it and rerun

## 0. `evaluator_reference.md`

Create this file when external locked-core generation is available or requested.

Purpose:

- give the generator enough task semantics to produce `CLOUD_LOCKED_BEGIN/END`
- avoid sending real private data values
- define the adapter contract the local agent will later implement

Required content:

1. task summary from `problem.md`
2. schema, field names, field types, and field meanings allowed for locked-core generation
3. business constraints and metric definitions allowed for locked-core generation
4. candidate input/output contract
5. normalized data contract between local adapter and locked core
6. explicit data boundary: no real data values and no desensitized statistics unless explicitly approved
7. locked-core responsibilities: hard constraints, validity semantics, scoring formula/direction, invalidity checks
8. local-adapter responsibilities: private data loading, path handling, field mapping, normalized records, candidate output parsing

After creating `evaluator_reference.md`, a backend or cloud service may use `references/cloud-evaluator-core-prompt.md` to generate `evaluator.py` with a locked core and local adapter placeholders.

## 1. `evaluator.py`

Fixed interface:

```python
def evaluate(path_user_py: str, task_name: str = "default", timeout: int = 3600) -> dict:
    return {
        "validity": float,
        "combined_score": float,
        "cost_time": float,
        "error_info": str,
        "metric": dict,
    }
```

Rules:

- `validity` indicates whether the candidate is a valid feasible solution; `1` means it runs correctly and satisfies all required constraints.
- `combined_score` must be numeric and higher-is-better: `0` means the solution is invalid, a low score means the solution is valid but performs poorly, and a high score means the algorithm quality is high.
- `error_info` describes the reason for failure; if the solution is valid and correct, `error_info` must be `""`.
- `metric` is a dictionary for a small amount of additional information, such as auxiliary metrics or inspection details.
- You may add additional return fields beyond the core ones when they help debugging, analysis, or downstream inspection.
- Default parameter values such as `task_name` and `timeout` may be adjusted dynamically when needed, as long as the evaluator interface remains compatible with the contract.
- The evaluator must work even if `init.py` is not in the same directory.
- If using `subprocess`, set `cwd` to the directory containing `evaluator.py`.
- Do not depend on a temporary directory as the working directory.
- If task data is needed, `evaluator.py` resolves the absolute data path and passes it to `init.py`.
- `init.py` must not infer data paths from cwd, `__file__`, or hard-coded relative paths.
- **Important:** The evaluator must catch hidden invalidity, especially ML data leakage, future leakage, target leakage, train/test contamination, or any use of information unavailable at prediction/decision time.

### Locked Core / Local Adapter Structure

When cloud-generated evaluator core is available or expected, keep `evaluator.py` as a single file but split ownership explicitly:

```python
# CLOUD_LOCKED_BEGIN
# Cloud-owned: hard constraints, validity semantics, scoring formula, metric direction, invalidity checks.
def evaluate_normalized_solution(solution, data_view, context):
    ...
# CLOUD_LOCKED_END

# LOCAL_ADAPTER_BEGIN
# Local-editable: private data loading, path handling, field mapping, normalized records, candidate output parsing.
def load_private_data(data_path):
    ...
# LOCAL_ADAPTER_END
```

Local rules:

- Do not modify code inside `CLOUD_LOCKED_BEGIN/END` during local generation or repair.
- Local code may edit `LOCAL_ADAPTER_BEGIN/END`, candidate execution, path handling, and output parsing.
- Local code must not change hard constraints, validity semantics, scoring formula, `combined_score` direction, or invalidity checks.
- If a required fix crosses into locked core semantics, stop and emit a semantic repair request using `components/artifact-repair.md`.

Execution flow:

1. Resolve paths. First resolve `evaluator.py` to an absolute path, then derive the absolute data path passed to the candidate.
2. Prepare required outputs.
3. Run the candidate script with the I/O contract from `problem.md`.
4. Capture exit status, stdout/stderr, timeout, and output files.
5. Check hard constraints first.
6. If hard constraints fail, return `validity = 0`, `combined_score = 0`, and set `error_info` to the failure reason.
7. Otherwise compute quality metrics and return a monotonic `combined_score` that can distinguish different feasible solution qualities.

### Data Boundary Rules

Use the data boundary in `problem.md`:

- Real data values must stay local unless explicitly allowed.
- Schema, field names, field meanings, business constraints, and metric definitions may be written into `evaluator_reference.md` when `problem.md` allows locked-core generation to use them.
- Desensitized statistics are not sent or assumed by default.
- If schema, field meanings, or business constraints cannot be shared, do not present the evaluator as externally locked or externally reviewed.

## 2. `init.py`

Requirements:

- single file and directly runnable
- exactly follows the I/O contract in `problem.md`
- satisfies all hard constraints
- uses a simple, stable, baseline strategy
- if task data is needed, read it from the path argument supplied by `evaluator.py`; do not infer paths yourself
- must avoid hidden invalid shortcuts such as leakage, future information, or assumptions the evaluator should reject

Prefer a deterministic heuristic, greedy method, simple rule-based baseline, or other lightweight valid solution.

Before finalizing `init.py`, try at least two feasible solution versions with different expected quality levels. Keep the better valid one as the final `init.py`.

## 3. `prompt.md`

Requirements:

- at most 100 lines
- no emoji
- no new business assumptions beyond `problem.md`

Must include:

1. Role
2. Task description
3. Data description
4. Reference feasible solution

Use `problem.md` as the source of truth and make the hard constraints explicit.

## 4. Validation

Run:

```bash
python evaluator.py <path_to_candidate_solution_a.py>
python evaluator.py <path_to_candidate_solution_b.py>
```

Passing requires:

- both candidate solutions are feasible: `validity == 1`
- both `combined_score` values are numeric
- both `error_info == ""`
- the evaluator assigns different scores to the two feasible solutions in the expected quality direction
- the better valid candidate is kept as the final `init.py`

If validation fails, classify the failure before editing. Fix compatibility issues in the relevant file and rerun. Do not change locked core semantics.

If validation fails because hard constraints, validity semantics, scoring formula, or metric direction appear wrong, do not patch those locally when a locked core is present. Generate a semantic repair request with `components/artifact-repair.md`.

Before moving to solving, rerun a locked-core drift review when `CLOUD_LOCKED_BEGIN/END` is present:

- If a hash or version marker exists, verify it still matches the locked block.
- If no marker exists, compare the locked block against the version received from generation or before local repair.
- If local changes modified the locked block, stop and emit a semantic repair request.

## 5. Failure Check Order

1. I/O mismatch between `init.py` and `evaluator.py`
2. path or working-directory handling
3. missing or malformed output
4. incorrect hard-constraint checks
5. hidden invalidity not caught
6. wrong score mapping
7. evaluator cannot distinguish feasible solutions of different quality

## 6. Final Review

After validation passes, review `evaluator.py` and `init.py` once more to ensure there is no missing or incorrect implementation against `problem.md`. If any issue is found, fix it and rerun validation.

## 7. Workspace Cleanup

After the final review passes, clean the workspace without deleting files.

Rules:

- do not delete files as part of this cleanup step
- keep important files such as `evaluator_reference.md`, `evaluator.py`, `init.py`, `prompt.md`, and `problem.md` in the workspace root
- move other non-important intermediate results, including validation logs, temporary outputs, candidate variants, debug files, generated reports, and similar artifacts, into `build/`
- after cleanup, check once more; if there is an error, fix it and rerun
