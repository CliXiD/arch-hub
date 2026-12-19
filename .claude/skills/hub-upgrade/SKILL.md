---
name: hub-upgrade
description: Finish upgrading this hub to a newer grill-me-factory template. Reads the upgrade report in factory/drafts/, merges the template's new sections into the hub-owned AGENTS.md and README.md with the user, resolves <file>.upgrade-new conflicts, checks what was replaced, settles new Factory notes (such as Decision tiers), and verifies the hub. Use when the user types /hub-upgrade, just ran grill-factory upgrade or factory/bin/upgrade, or asks to update the hub to the latest template.
---

# Finish a hub upgrade

`grill-factory upgrade` (or `factory/bin/upgrade`) already did the mechanical part: it replaced
or merged the files the template owns, added missing files, filled missing keys in
`factory/config.json` and `.claude/settings.json`, and wrote a report to
`factory/drafts/upgrade-<date>.md`. What's left needs judgement: the hub's own prose, and any
file both sides changed. Speak the hub's Language (AGENTS.md → Factory notes).

If there is no report, run `factory/bin/upgrade --dry-run` and show the plan; when it has
changes, ask the user to run `factory/bin/upgrade` (or do it when they say so), then start here.

## 1. Read

- The newest `factory/drafts/upgrade-*.md`.
- `git status` and `git diff --stat`: the upgrade is uncommitted, so git shows exactly what it
  did and can undo any of it.
- The template's own versions of the hub-owned files: `grill-factory where` prints the template
  folder (`<it>/AGENTS.md`, `<it>/README.md`; `Architecture E2E` and `architecture-e2e` are placeholders).

## 2. Hub-owned prose (the report's Review list)

For `AGENTS.md` and `README.md`, the report lists template sections and Factory notes the hub
lacks. For each one:

- Show the template's text and where it would go (the same place as in the template).
- Adapt it to this hub: its name, repos, language, anything `/hub-onboard` already filled.
  Never replace or reword the hub's existing sections; only add.
- New Factory notes that need the team's answer (for example **Decision tiers**): ask in one
  grill round, with a recommended answer each (the template's default, adjusted to what the
  hub's High risk and Always escalate lists say). **Team preferences (learned)** starts as
  `None yet.`
- Apply the edits after the user agrees with the round.

## 3. Conflicts (`<file>.upgrade-new`)

Both the hub and the template changed these. For each: `diff -u <file> <file>.upgrade-new`,
explain both changes in a line each, and propose one merged file that keeps the hub's intent
and the template's fix. Write it when the user agrees, then delete the `.upgrade-new` file.
If the hub's change is something every hub would want, say so: it belongs upstream in the
template repo too.

## 4. Replaced files

Files under **Replaced** differed from the template in a hub created before install records,
so the upgrade couldn't tell a local edit from an old template version. For each one with a
real diff (`git diff -- <file>`), check whether the removed lines were the hub's own (a project
rule, a tweak to an agent). If so, propose putting them back where they now belong: project
rules in AGENTS.md (Factory notes, Cross-repo rules), agent behaviour in
`factory/lessons/<agent>.md`, not in the template-owned file, so the next upgrade keeps them.
Restore a file with `git checkout -- <file>` only if the user wants their version as it was.

## 5. Verify

```bash
factory/bin/docs check
factory/bin/copilot-sync --check
factory/bin/setup            # creates labels the new version uses (needs gh); --checks re-runs repo checks
factory/bin/job queue        # the queue still reads (no jobs are changed by an upgrade)
```

Fix what the upgrade caused; report anything else without fixing it.

## 6. Finish

Summarise: version from → to (the report's first lines), what was merged by hand, what the
user decided, what still waits (labels, a factory console restart: `factory/bin/console
--continue`). Suggest the commit, don't make it:
`git add -A && git commit -m "Upgrade hub to grill-me-factory <version>"`. Delete the report
from `factory/drafts/` once committed (it's gitignored anyway).

## Never

- Touch `repos/`, `.worktrees/`, `factory/jobs/`, `docs/` content (BRD, specs, ADRs, sources,
  history, precedents), `factory/checks/<key>.sh`, `factory/repos.json` or `factory/hub.json`.
- Commit, push or create labels without the user saying so (setup creates labels: ask first).
