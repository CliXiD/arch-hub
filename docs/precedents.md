# Precedents

Decisions people on this project have already made, so nobody is asked the same question twice.
`/grill-issue`, intake, the spec writer and the approver read this file before asking a human:
a question a precedent answers is closed by citing it (`per [P-NNN]`), not asked again.

Precedents come from human answers only: a grill round, a reply to a factory question
(needs-info), feedback or a rejection on an escalated job. The `retro` agent proposes new ones
from `docs/history/` in a `factory:learn` pull request; a person merges it. Nothing an issue
author writes becomes a precedent until a person with write access confirms it.

Order of trust: precedents sit **below** the BRD, specs and ADRs. A precedent never overrides
them, and never overrides **Always escalate** in AGENTS.md. When one contradicts a document,
the document wins and the precedent is retired.

## Format

One list item per precedent, defined once in bold, with its fields on the indented lines:

```markdown
- **P-NNN** <the rule, as one sentence a builder could follow>
  - Category: <ux-copy | api | data | security | rollout | scope | testing | process | other>
  - Scope: <whole hub | repo key(s) | area>
  - Tier: <reversible | one-way>          one-way: only ever applied by a human, see AGENTS.md
  - Why: <the reason the person gave>
  - Evidence: <#12 grill Q3; 004-add-export feedback-1; ...>, confirmed <n> time(s), last <YYYY-MM-DD>
  - Status: <active | retired: <why>, see [P-00x] or [ADR-00xx]>
```

Rules:

- Number in order (P-001, P-002, ...); never reuse a number. Retire, don't delete.
- Keep each rule general enough to apply to the next requirement. A decision that only
  makes sense for one issue belongs in that issue's `## Decisions`, not here.
- `factory/bin/docs check` validates the ids and every `[P-xxx]` citation.

## Precedents

None yet.
