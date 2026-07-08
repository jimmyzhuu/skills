# Component — Artifact Repair

**Input**: Existing `problem.md`, `evaluator.py`, `init.py`, `prompt.md`, `config.yaml`, validation logs, or user-reported errors
**Output**: Minimally repaired artifacts, or a semantic repair request for external review

Use this component when the user already has Famou artifacts and asks to fix, validate, repair, submit, or debug them. Do not default to regenerating artifacts.

## 1. Diagnose Before Editing

Read the relevant artifacts and logs first:

1. `problem.md`
2. `evaluator.py`
3. `init.py`
4. `prompt.md`
5. `config.yaml`
6. validation output, stack traces, or `famou-ctl test` output

Identify whether the issue is compatibility repair or semantic repair. If `CLOUD_LOCKED_BEGIN/END` is present, record the locked block or its hash before editing.

## 2. Compatibility Repair — Allowed

You may make minimal local changes for:

- local absolute paths that should become portable paths
- `cwd`, temporary directory, and output directory handling
- field-name mapping and schema adaptation inside `LOCAL_ADAPTER_BEGIN/END`
- data loading format fixes
- candidate I/O contract alignment
- `evaluate(...)` return shape fixes
- timeout, exception handling, and readable `error_info`
- lightweight missing-dependency compatibility handling
- config path references to `init.py`, `evaluator.py`, or `prompt.md`

If `evaluator.py` contains `CLOUD_LOCKED_BEGIN/END`, do not edit inside that block.

## 3. Semantic Repair — Forbidden Locally

Do not locally modify:

- hard constraints
- validity semantics
- scoring formula
- `combined_score` direction or monotonic meaning
- metric definitions that affect optimization behavior
- leakage, cheating, infeasibility, duplicate-use, capacity, or boundary checks
- any rule that changes whether an invalid solution becomes valid

If the failure requires one of these changes, stop editing and generate a semantic repair request.

## 4. Locked Core Handling

When `CLOUD_LOCKED_BEGIN/END` is present:

1. Treat the locked block as cloud-owned.
2. Only edit `LOCAL_ADAPTER_BEGIN/END` or code outside the locked block.
3. If the local adapter cannot satisfy the locked core contract, generate a semantic repair request.
4. If the locked core appears wrong, do not patch it locally.
5. After local edits, verify the locked block has not drifted. If a hash marker exists, it must still match.
6. If locked-core drift is detected, stop and generate a semantic repair request.

## 5. Semantic Repair Request

When semantic repair is required, output a JSON object with this shape:

```json
{
  "request_type": "semantic_repair",
  "artifact": "evaluator.py",
  "issue_type": "hard_constraint_or_scoring_semantics",
  "problem_id": "",
  "experiment_id": "",
  "core_version": "",
  "locked_block_hash": "",
  "local_diagnosis": "",
  "evidence": [],
  "proposed_change_summary": "",
  "requires_external_regeneration": true
}
```

Rules:

- Do not include real private data values in `evidence`.
- Include concrete failure symptoms, stack traces, missing field names, or contract mismatches when safe.
- Include `locked_block_hash` or a note that no marker was available.
- Use empty strings for IDs that are not available in the workspace.
- Set `requires_external_regeneration` to `true` unless project documentation says otherwise.

## 6. Validation After Repair

After compatibility repair, rerun the narrowest relevant validation:

```bash
python evaluator.py init.py
```

If using a Famou config:

```bash
famou-ctl test --config ./config.yaml --timeout 300
```

If validation still fails:

1. Reclassify the new failure.
2. Continue only if it remains compatibility repair.
3. Stop and emit semantic repair request if it crosses into evaluator semantics.
