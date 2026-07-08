# Workflow — General

Use this workflow for generic optimization, search, planning, scheduling, combinatorial, or ML tasks.

## Composition

1. If the user has existing artifacts and asks to fix, validate, repair, submit, or debug them, read `components/artifact-repair.md`
2. Otherwise, read `components/default-problem-definition.md`
3. After explicit user confirmation on `problem.md`, read `components/adapter.md`
4. After explicit user confirmation on Step 3 artifacts, read `components/solving.md`

## Artifact Flow

```text
user description / data
  -> components/default-problem-definition.md
  -> problem.md
  -> components/adapter.md
  -> evaluator_reference.md
  -> cloud-generated evaluator.py locked core when available
  -> local adapter completion + init.py + prompt.md
  -> components/solving.md
  -> best solution + score
```

Existing-artifact repair flow:

```text
existing problem.md / evaluator.py / init.py / prompt.md / config.yaml / logs
  -> components/artifact-repair.md
  -> minimally repaired artifacts OR semantic_repair_request
```

## Workflow Rules

- This workflow owns only sequencing and handoff.
- Domain-specific step instructions belong in components, not here.
- Do not expose public-cloud or hybrid-cloud product modes to the user as workflow choices. Ask about data/artifact constraints instead.
- If `evaluator.py` contains `CLOUD_LOCKED_BEGIN/END`, treat the locked block as cloud-owned and route fixes through artifact repair rules.
