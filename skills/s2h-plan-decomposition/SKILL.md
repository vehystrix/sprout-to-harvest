---
name: s2h-plan-decomposition
description: >-
  Decompose implementation plans into independently implementable
  chunks with documented steps and delegated documentation loops.
user-invocable: true
disable-model-invocation: true
argument-hint: <plan-text-or-path> [<output-dir>]
---

Use this skill to turn an approved implementation plan into a run of
decomposed, chunk-level work items. The `s2h-PlanDecomposer` owns the whole
decomposition phase for one run: it consumes or derives the requirements
inventory, writes `chunk-index.json`, runs each chunk's `s2h-ChunkWriter` and
`s2h-ChunkVerifier` loop, and delegates the `s2h-WholePlanVerifier` pass.
When your own step-context validation fails, follow only Targeted repair delegation below.

## Requirements inventory

The inventory is always its own file, shaped by `s2h-requirements-format`:
one entry per requirement with an `id`, a short `name`, and a verbatim plan
`excerpt`. The `s2h-PlanDecomposer` consumes it or derives it:

- Delegated mode - consume: the `s2h-PlanAuditor` has already written
  `.agent-work/<run-id>/requirements.json` itself on a `DONE` audit,
  recorded in its handoff as `details.requirements_path`. Read it; never re-derive.
- User mode, or any run where auditing is absent or skipped - derive: extract
  every material requirement from the plan (explicit and implied), split
  cross-cutting ones per `s2h-requirements-format` so each final ID fits one
  chunk, and write `<output-dir>/.work/requirements.json`
  with `source: plan-decomposer`. In delegated mode a derived inventory goes
  to `.agent-work/<run-id>/requirements.json` with the same source.

Coverage is a real check, not an assertion. When you write the chunk index,
verify that every inventory requirement appears in exactly one chunk's
`requirements_assigned` list and each assigned ID resolves into the file. The
`s2h-WholePlanVerifier` repeats this check independently against the full plan.

## Chunking rules

Chunk the plan into independently implementable units of work:

- A `behavioral` chunk modifies application source code only; its required
  behavior is expressible as a failing test. It carries exactly two steps - a
  `primary-test` step immediately before its dependent `implementation` step,
  with the test named in the implementation's `dependencies`.
- Every non-application-code change (build wiring, configuration, scaffolding)
  and every documentation change belongs to a `non-behavioral` chunk; it carries
  exactly one step of type `non-behavioral`. Only application code can be
  tested, so no other kind of change may be classified `behavioral`; split any
  cross-cutting requirement per `s2h-requirements-format` so each final ID fits
  one chunk's kind.
- Every step belongs to exactly one chunk; every inventory requirement is
  assigned to exactly one chunk.
- Contracts never live in the index. They live verbatim only in each chunk's
  step files per `s2h-step-context-format`, sourced from the inventory excerpts.

`chunk-index.json`, shaped by `s2h-chunk-index-format`, is the machine state: one
entry per chunk with its `requirements_assigned` IDs, `doc_status`, step list,
and model blocks for all four roles. The `s2h-PlanDecomposer` initializes every
`doc_status` to `pending` when it writes the index and persists status changes
as the loops run.

## Per-chunk loop

For each chunk in dependency order:

1. Persist `doc_status: running`.
2. Delegate to an `s2h-ChunkWriter` with only file paths - the plan, `chunk-index.json`,
   and `requirements.json`, from which the chunk's contract resolves; on
   repair rounds include the prior findings - using the persisted
   loop model assignments.
3. On a writer `DONE` or `INCOMPLETE`, delegate to an `s2h-ChunkVerifier` with the
   same template minus findings; on a writer `BLOCKED`, record the blocker and
   move on to the next chunk.
4. On an `INCOMPLETE` verdict, persist `doc_status: verification-failed`,
   re-delegate the writer with the named findings, and repeat while this loop
   instance has repair attempts left - at most `L` after its first attempt, where
   `L` is the run's configured retry limit passed by the orchestrator; counters
   are fresh for every new loop instance.
5. Only on a `DONE` verdict, persist `doc_status: completed`.
6. Before completing the chunk, run the validation script for `s2h-step-context-format`
   on every one of this chunk's step files in a single invocation so the shared-
   `chunk_id` contract check spans them; on any finding, execute Targeted repair
   delegation below internally as fresh loop instances under the same `L`
   allowance, re-running the validator until clean. If findings remain after that
   allowance is exhausted, return `BLOCKED` naming each failing file and finding
   per Blocked conditions.

A loop instance that exhausts its allowance is not retried again; its blocker
becomes one of the blocked conditions below.
A delegated handoff that deviates in any way from the exact `s2h-handoff` schema is
classified per `s2h-deviation-classification`.

## Model assignments

Resolve each loop role (`chunk-writer`, `chunk-verifier`) at delegation time per
`s2h-model-routing-adapter`. In delegated mode read the frozen run copies and the
probe status from `run.json` (`model_routing.preflight.status`); in user mode resolve
each model file per that skill's model source resolution and apply its static
tool-surface check. Select each portable ID by evaluating the role's policy
`required_capabilities` and `minimum_tier`: use the chunk's persisted recommendation
when it satisfies them, else the role's policy default; resolve the host mapping and
apply the fallback and config-failure order per the adapter's catalog lookup and
fallback rules. When the status is `routing-unavailable`, every delegation
follows the adapter's run-level routing-unavailable handling.
Persist each assignment into the index with its timestamp and `source: decomposer`;
a null recommendation stays explicit in `model_recommendations` even when an
assignment is persisted.
The decomposer SHOULD consult `models[].selection_advice` as advice when forming
`model_recommendations`; it does not override `required_capabilities`, `minimum_tier`,
or a policy `default`.
For non-behavioral chunks whose step is documentation editing, derive the
`implementer` and `verifier` model recommendations from the policy's
`doc-writer` and `doc-verifier` roles: their `required_capabilities`,
`minimum_tier`, and defaults.

## Whole-plan pass

When every chunk has `doc_status: completed`, delegate to a `s2h-WholePlanVerifier`
with only file paths - the plan, `requirements.json`, and
`chunk-index.json`. It re-checks coverage against the full plan text and
boundary fidelity across chunks, reading each chunk's Contracts from its step files.
It also verifies pinned expected values are mutually consistent across chunks.
Route each finding to the actor that owns the artifact the defect lives in: a
finding that requires changing `requirements_assigned` or chunk boundaries is a
decomposition-gap; any other finding is a boundary-mismatch.

- A decomposition-gap is repaired directly by you - rewrite the affected chunks'
  `requirements_assigned`, and the inventory too when the gap reveals a derivation
  miss, then rerun those chunks' writer and verifier loops as fresh loop instances
  under the same `L` allowance, persisting `doc_status: verification-failed` per
  affected chunk.
- A boundary-mismatch is repaired by re-delegating the affected chunk writer(s) with
  the findings; each repair starts a fresh loop instance with the same `L` allowance,
  and rerun that chunk's verifier before completing it again.
- Whole-plan verifications total at most `L + 1` per run - one initial pass plus up
  to `L` re-verifications after repair rounds. A finding on the `(L+2)`nd pass
  returns `BLOCKED`.
- An infrastructure failure (unreadable files, missing handoff) escalates: the
  phase returns `BLOCKED`.

## Targeted repair delegation

When your own step-context validation fails - the validator names each failing
step file with its findings - do not redo decomposition, inventory, chunking,
or any unaffected chunk. Only:

1. For each affected chunk named by the findings, persist `doc_status: running`
   and re-delegate that chunk's writer loop with the delegation's finding lines
   included as its prior-finding lines; each repair is a fresh loop instance
   under the same `L` allowance.
2. On writer `DONE` or `INCOMPLETE`, delegate that chunk's verifier per the
   Per-chunk loop section; on `INCOMPLETE`, repeat while that loop instance has
   repair attempts left and persist `doc_status: verification-failed`.
3. When every affected chunk is back to `doc_status: completed`, delegate the
   `s2h-WholePlanVerifier` once with only file paths, routing its findings per
   Whole-plan pass including its `L + 1` cap.

Completion in repair mode matches Completion above: `DONE` when every chunk has
`doc_status: completed` and the whole-plan pass returns `DONE`; the BLOCKED
conditions are unchanged.

## Delegation prompt templates

Every delegation from the `s2h-PlanDecomposer` MUST be the verbatim block below
for that role, with placeholders filled and nothing else added. The line labels
(`Role:`, `Task ID and attempt:`, `Paths:`, `Constraint:`), the bullet markers,
and each Constraint sentence are sent exactly as written; only placeholder values
are substituted at delegation time. Every Paths entry MUST be a concrete file
path. Never inline plan text, contract excerpts, inventory entries, model
recommendations, or prior narratives beyond the named finding lines below; each
agent saves its complete handoff per `s2h-handoff` under `<work-root>/reports/` and
returns only a summary naming `status` and that path.
Placeholders: `<plan-path>` is the plan file path; `<work-root>` is the run
directory in delegated mode and `<output-dir>/.work/` in user mode;
`<chunk-id>` names the chunk; `<n>` is the 1-based attempt number of the loop
instance.
After any compaction or resume, MUST re-read this skill before delegating again;
patterns remembered from earlier in the session do not supersede the verbatim
templates above.

**s2h-ChunkWriter** (one delegation per attempt)

```text
Role: s2h-ChunkWriter
Task ID and attempt: <chunk-id>, attempt <n>
Paths:
  - Work root: <work-root>
  - Plan: <plan-path>
  - Chunk index: <work-root>/chunk-index.json
  - Requirements: <work-root>/requirements.json
Prior findings (repair rounds only, one per line):
  - <finding-id>: <requirement ref> - <one-line description>
Constraint:
  - file-modifying; write or update only this chunk's step files
  - never commit .agent-work files
  - MUST read the `AGENTS.md` at the repository root, plus any `AGENTS.md` in a
    subdirectory of that repo containing the files your work targets; if none exist,
    proceed without one; apply everything that is relevant to your work
```

**s2h-ChunkVerifier** (one delegation per attempt)

```text
Role: s2h-ChunkVerifier
Task ID and attempt: <chunk-id>, attempt <n>
Paths:
  - Work root: <work-root>
  - Plan: <plan-path>
  - Chunk index: <work-root>/chunk-index.json
  - Requirements: <work-root>/requirements.json
Constraint:
  - read-only
  - MUST read the `AGENTS.md` at the repository root, plus any `AGENTS.md` in a
    subdirectory of that repo containing the files your work targets; if none exist,
    proceed without one; apply everything that is relevant to your work
```

**s2h-WholePlanVerifier** (one delegation per pass)

```text
Role: s2h-WholePlanVerifier
Task ID and attempt: whole-plan, attempt <n>
Paths:
  - Work root: <work-root>
  - Plan: <plan-path>
  - Chunk index: <work-root>/chunk-index.json
  - Requirements: <work-root>/requirements.json
Constraint:
  - read-only
```

## User-mode run directory

In user mode the `s2h-PlanDecomposer` writes directly into `<output-dir>/.work/`:
`requirements.json` when it derived one, `chunk-index.json`, and one
context file plus status file per step under `.work/steps/`. Delegation roles in
user mode are limited to `chunk-writer`, `chunk-verifier`, `whole-plan-verifier`,
and `plan-decomposer`.

## Blocked conditions

Return `BLOCKED` when:

- The plan yields no derivable material requirements, or is unparseable enough
  that an inventory cannot be built;
- A loop instance is blocked past its allowance - writer `BLOCKED`, verifier
  `BLOCKED`, or repeated `INCOMPLETE`;
- Whole-plan findings reveal a contract-level defect that re-delegation within
  the per-loop allowances cannot fix, including findings on the `(L+2)`nd pass.
- Step files fail the internal step-context validation past that chunk's `L`
  allowance;

Every other failure mode is repairable inside the loops above; do not escalate it.

## Completion

The `s2h-PlanDecomposer` returns `DONE` when every chunk has `doc_status: completed`
and the whole-plan pass returns `DONE`. The final handoff includes the
`chunk-index.json` path, the `requirements.json` path, and the `doc_status` of every chunk.

**IMPORTANT:** each chunk MUST be delegated to a `s2h-ChunkWriter` and `s2h-ChunkVerifier` loop,
and the whole plan MUST be delegated to a `s2h-WholePlanVerifier`, for the run to be considered
complete.
The chunk contents are not written or verified by the `s2h-PlanDecomposer` itself, and the whole
plan is not verified by it either. All of this MUST be done by delegation, and the
`s2h-PlanDecomposer` only orchestrates the process.

## Related skills

- `s2h-compaction-recovery`: MUST invoke at session start and re-read after every compaction.
