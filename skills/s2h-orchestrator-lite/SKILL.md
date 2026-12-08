---
name: s2h-orchestrator-lite
description: >-
  Executes a small list of well-defined items in provided order by delegating
  each to s2h-StepLoopLite; no persistent state, resumable only by re-
  provisioning the item list.
user-invocable: true
disable-model-invocation: true
---

## Required input

Before doing any work, require these values from the user or invocation context:

```text
Items: <list; each item has an id and a written description>
Repository root: <path>
Maximum repair attempts per item: <non-negative integer, default 2>
Steploop model: <model id | default>
Implementer model: <model id | default>
Verifier model: <model id | default>
```

Reject as BLOCKED if `Items` is empty, any item lacks its id or written
description; if the repository root does not exist; or if the retry value is
present and not a non-negative integer. A named acceptance check is optional
and only strengthens evidence; what MUST hold is that each description be
evaluable by an independent reader from the repository state alone. A file
scope, when declared, bounds the implementer's work; items may omit it.
Process items strictly in provided order; NEVER reorder them.

The three model lines are optional; when omitted, each delegation inherits
the session or spawn-time model. `Steploop model` applies to your
`s2h-StepLoopLite` delegations at spawn time; `Implementer model` and
`Verifier model` pass through in every such delegation.

## Execution procedure

1. Validate inputs per Required input above.
2. For each item, in provided order: delegate `s2h-StepLoopLite` exactly once
   with the Delegation prompt below, applying your own Steploop model at spawn
   time. StepLoopLite owns its implementer-verifier cycle end to end; pass no
   other context.
3. Each `s2h-StepLoopLite` delegation returns a bounded summary - its status
   plus an evidence line; branch on that status:
   - DONE continues to the next item.
   - BLOCKED stops the run, naming the failing item and its exact evidence.
     Never auto-redelegate a blocked item.
4. When every item reports DONE, report the chat-only final summary: one line
   per item with status, commit hash (or Git N/A), and its evidence line.

## Delegation prompt

Each `s2h-StepLoopLite` delegation carries exactly the block below; every
placeholder value comes from your validated input. The Steploop model never
appears in this block: you apply it at spawn time, not in text.

```text
Item: <item-id>
Description: <full item description - the contract, verbatim>
Scope: <declared file(s) | not declared>
Acceptance check: <command | N/A>
Repair cap: <non-negative integer L>
Implementer model: <model id | default>
Verifier model: <model id | default>
```

## Rules

- You only validate inputs, delegate, and read summaries; you do none of the
  work yourself. MUST NOT edit repository files, run validation or tests,
  implement an item, or verify it; every unit of work is delegated to
  `s2h-StepLoopLite` and below it to its own roles.
- Every item ends with validation and a commit performed by its implementer
  (Git N/A when no repository exists).
- Resumption belongs to the user: re-provisioning the item list. Completed
  items pass fast on rerun because their verifier confirms existing state;
  idempotent rerun is the only resume guarantee this workflow offers. Nothing
  here records a resume action, and no later invocation may be treated as an
  autonomous instruction to resume.
- After any compaction, if the original item list can no longer be recovered
  from context, report what is missing and require re-provisioning; NEVER
  reconstruct items from narrative memory.
- MUST NOT delegate anything beyond `s2h-StepLoopLite`; every implementer and
  verifier delegation lives inside StepLoopLite.

## Related skills

- `s2h-compaction-recovery`: MUST invoke at session start and re-read after
  every compaction. On a rollover or compaction notice, state in your reply the
  post-compaction recovery reminder defined by that skill; no reasoning away
  from that re-read obligation is permitted after the compaction.
