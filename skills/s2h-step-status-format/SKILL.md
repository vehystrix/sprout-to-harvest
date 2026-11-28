---
name: s2h-step-status-format
description: Only use when explicitly invoked
# description: "Defines the JSON schema for per-step durable execution status."
user-invocable: false
disable-model-invocation: true
---
# Step Status Format

Use this skill when the orchestrator creates `steps/<step-id>-status.json`.

## Schema

```json
{
  "schema": "s2h-step-status/v1",
  "run_id": "run-001",
  "step_id": "step-001-implementation",
  "phase": "implementation",
  "status": "running",
  "attempt": 1,
  "test_repair_attempts": 0,
  "assigned_agent": "s2h-StepImplementer",
  "repository": {
    "branch": "implementation/run-001",
    "last_commit": "abc1234",
    "worktree": "CHANGED"
  },
  "changed_files": [],
  "validation": [],
  "model_assignment": "<complete caller-owned fields per s2h-handoff>",
  "attempt_history": [
    {
      "attempt": 0,
      "assignment": {
        "portable_id": "coding-standard",
        "requested": "coding-standard",
        "resolved": "Code Model (copilot)",
        "source": "decomposer",
        "fallback": null,
        "applied": true,
        "evidence": "adapter-confirmed",
        "runtime_model": "Code Model (copilot)",
        "warning": null
      },
      "outcome": "done",
      "escalation": {
        "triggered": false,
        "prior_model": null,
        "new_model": null,
        "policy_rule": null
      }
    }
  ],
  "timestamps": {
    "started": "2026-09-13T12:05:00Z",
    "updated": "2026-09-13T12:05:00Z"
  },
  "blockers": [],
  "resume_from": null
}
```

The machine-readable form is defined by `references/schema.json` and validated by
`scripts/validate.py`. The schema is the authoritative specification, the script enforces
the schema but never defines it. Before persisting an artifact of this format: MUST read
the schema, author against it, and run `scripts/validate.py <file>`. The file MUST pass
validation before it may be persisted. Both files are located relative to this skill's
location.

Allowed statuses are `pending`, `running`, `completed`,
`verification-failed`, `interrupted`, `blocked`,
and `abandoned`.
`completed` is legal only after a verifier returns `DONE`.

`attempt_history` is append-only, in chronological order; each entry records
the attempt number, the prior assignment snapshot, the documented outcome,
and any escalation metadata: `triggered`, `prior_model`, `new_model`, and `policy_rule`.

## Rules

Write this file atomically before and after each delegated call.
Preserve attempt counts and evidence across retries. Test-repair rounds
increment `test_repair_attempts`, never `attempt`; preserve both counts the way
you preserve the implementation count.
`changed_files` contains repository-relative paths.
`validation` contains exact commands, results, and evidence. A
`blocked` status must provide `resume_from`. The step
status must never silently replace a prior assignment with a new
model when a retry is a preservation move; any policy-authorized
escalation must be explicit and persisted under
`attempt_history[].escalation`.
