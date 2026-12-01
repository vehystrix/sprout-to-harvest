# AGENTS.md

## Layout

- `agents/*.agent.md` - 15 role definitions; each delegated-role agent carries its
  full protocol contract in its body; the orchestrator is a thin wrapper.
- `skills/<name>/SKILL.md` - feature contract directories; every entry MUST
  contain a SKILL.md. Manifests reference `skills/` as a discovery directory,
  so removing an item auto-excludes it (no manifest edit needed).
- `templates/` - model routing/catalog policy JSON templates. NOT skills:
  infrastructure artifacts copied into target repos; no SKILL.md there means
  it is not a valid skill.
- `package.json`, `plugin.json` - manifests referencing `agents/` and `skills/`; the
  Pi manifest also declares `pi.subagents` so the pi-subagents extension registers each
  role file as an agent type.

Eight user-facing entry points; the rest set `user-invocable: false`. See the
README Layout section for the list.

## Core Architecture

Two-layer contract:
- A skill defines base capabilities plus a complexity note.
- An agent augments with structured model_recommendations (rationale,
  independent verification recommendation, guardrails).
- Capabilities/complexity live ONLY in the skill; catalog-driven
  recommendations exist ONLY in the agent. An agent NEVER redefines parallel
  content.
- Delegated-role protocol contracts live in the agent file body, always present
  in context on every invocation; `skills/` holds only shared format, script,
  and reference contracts plus user-facing feature capabilities invoked by name.

Skill and agent bodies carry ONLY agent-actionable content - protocol,
guardrails, constraints. Design rationale and maintenance notes NEVER go
there: they reload into context on every invocation and cost context
with no actionability.

## Style & Conformance

- RFC 2119 keywords (MUST, SHALL) in agent/skill files.
- Line length target < 100 chars; up to ~8 over is acceptable (target, not a
  hard limit).
- ASCII-only: no curly quotes, no em/en dashes.
