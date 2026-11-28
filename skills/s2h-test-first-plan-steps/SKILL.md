---
name: s2h-test-first-plan-steps
description: Only use when explicitly invoked
# description: >-
#   Use when decomposing a behavioral implementation plan into independently
#   executable test-driven steps.
user-invocable: false
disable-model-invocation: true
---
# Test-First Plan Steps

Split every behavioral unit into ordered steps:

1. **Primary tests:** define the external behavior, write focused failing
   tests, and prove they fail for the intended reason.
2. **Implementation:** read the test-step context, implement the minimum
   behavior, and make the primary tests pass.

The implementation step may add supplementary tests only for discovered edge
cases or regressions. It must not replace assertion values in, or silently
rewrite, the primary tests.

Each step records requirements, dependencies, interfaces, files, acceptance
criteria, validation commands, expected state, exclusions, and commit
expectations using `s2h-step-context-format`. Mark purely mechanical or
infrastructure work `non-behavioral` with a reason when a failing test is not
meaningful.

## Primary-test step contents

For every primary-test step, the context file's Interfaces section MUST contain a
"Pinned expected values" list: the literal constants, dict shapes, record
shapes, named errors, and counts pinned by that step's requirements.
Its Acceptance Criteria MUST operationalize that list with two criteria:
- Pin traceability: every bullet in Pinned expected values traces to a cited
  assertion line (file and line number) of the written test file, with literal
  equality of each pinned constant, dict, named error, and count against its
  asserted counterpart.
- Self-consistency: no two tests assert contradictory outcomes on inputs of
  the same shape.

This list is the grading reference for both sides of a step pair: primary-test
rounds fix test assertions against it, and implementation rounds grade
production behavior against it; neither side may take the other as its
reference.

## Related skills

- `s2h-step-context-format`
