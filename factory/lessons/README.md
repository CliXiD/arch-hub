# Lessons

What this hub's factory has learned about doing its own job: one file per agent, read by that
agent after the hub's documents and before the code. The agents in `.claude/agents/` stay
generic (they come from the template); everything specific to this project's people and code
lives here, in `docs/precedents.md`, and in AGENTS.md's Factory notes.

```
factory/lessons/intake.md            what to accept, how to scope, which questions were unnecessary
factory/lessons/spec-writer.md       contract and acceptance-criteria habits reviewers keep asking for
factory/lessons/builder.md           mistakes the gate and reviewers caught more than once
factory/lessons/reviewer-<r>.md      what this team cares about, and what it doesn't
factory/lessons/approver.md          escalations people found unnecessary, and ones that were missed
factory/lessons/grill.md             questions /grill-issue keeps asking that precedents now answer
```

Each lesson is one list item:

```markdown
- <the rule, imperative, one line>. Why: <the failure it prevents>. Evidence: <job ids>. Since <YYYY-MM-DD>.
```

Rules for the files (the `retro` agent follows them; so should people editing by hand):

- **Written only through a `factory:learn` pull request** that a person merges
  (`/factory retro`), or by hand. Agents never edit these files during a job.
- **Evidence or it goes.** Every lesson names the jobs it came from. A lesson needs two jobs,
  or one human statement (feedback, rejection, review comment by a person).
- **Short.** At most 30 lessons per file. When a file is full, merge or retire the weakest.
  Retire a lesson that no job in the last 20 has needed.
- **Ratchet.** A lesson may make an agent stricter on its own evidence. A lesson that makes an
  agent looser (escalate less, accept more, skip a review) needs a person to say so in
  the pull request, and never loosens anything under AGENTS.md's Always escalate.
- **Below the documents.** A lesson never overrides the BRD, specs, ADRs or AGENTS.md. If it
  would, it is a document change: raise it as one.
- `factory/bin/docs check` validates every citation in these files.
