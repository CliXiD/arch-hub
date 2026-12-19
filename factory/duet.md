# Driving the factory from Claude Duet

Claude Duet is Anthropic's proactive agent: it runs in the cloud, messages you when something needs
you, and can message a Claude Code session that is open with **Remote Control**. Here Duet is your
**messenger to the factory console**: a Claude Code session on the hub, left open on the factory
machine, that runs `/factory` for you. You talk to Duet (phone, web, voice); Duet relays your
request to the console, approves nothing on its own, and brings the console's answer back.

> **สรุป (TH)** — เปิด `factory/bin/console` ทิ้งไว้บนเครื่องที่รัน factory (Claude Code + Remote Control
> ชื่อ session `<slug>-factory`) แล้วบอก Duet ให้ส่งคำสั่งที่ขึ้นต้นด้วย `factory:` ไปที่ session นั้น เช่น
> `factory: run`, `factory: status`, `factory: answer #12 ...`, `factory: feedback #13 ...`, `factory: grill <ไอเดีย>`
> Duet จะขออนุมัติก่อนส่งทุกครั้ง แล้วอ่านคำตอบสุดท้ายของ session กลับมาสรุปให้
> ข่าวที่ factory ต้องแจ้งเราเอง (งานเสร็จ, มีคำถามใหม่) มาทาง issue `factory:inbox` + อีเมลของ GitHub
> เพราะ session ส่งข้อความหา Duet ก่อนไม่ได้

## How it fits

```
you ──► Claude Duet ──(card: Allow once)──► "<slug>-factory" console session ──► /factory ... ──► agents, scripts
   ◄── Duet relays the console's last message ◄── session stops working ◄──┘
                                                                        └──► job inbox --post ──► factory:inbox issue
   ◄── GitHub email / app notification (news the console can't push to Duet) ◄──────────────────────┘
```

- **Requests flow through Duet.** Duet sends your words to the console as your message; the
  console acts on them with the factory skill, under the console's own permission mode.
- **Answers come back when the console stops.** Duet is told when the session finishes a message
  and reads its last reply, so every console reply to a `factory:` request ends with a short,
  self-contained answer (see the factory skill, "From the console").
- **News the factory starts goes through GitHub.** A session can't message Duet first. When a long
  run finishes or a new question appears, the console updates the `factory:inbox` issue; you hear
  about it from GitHub (app push or email). Duet's morning routine also asks the console for status.

## On the factory machine

1. `factory/bin/setup` (creates the `factory:inbox`, `factory:grilling` and `factory:learn` labels).
2. In claude.ai settings, allow Claude to work with your Claude Code sessions
   (web: Settings → General → Change Claude's access; Mac app: Settings → Connections →
   Other Claude apps). Team plans: an owner may have to allow it.
3. Start the console and leave it running:

   ```bash
   factory/bin/console            # claude remote-control --name <slug>-factory --spawn same-dir --permission-mode auto
   factory/bin/console --continue # reattach after the terminal closed (within ~4 hours)
   ```

   Keep the machine awake. Sleep takes the session offline; closing the terminal or restarting
   ends it. Duet can't answer permission prompts: a prompt waits until you approve it in the
   Claude app (Remote Control shows the session there). `auto` keeps those rare; use
   `--mode default` if you'd rather approve every tool call yourself.
4. Optional: let the console drain the queue without being asked by sending it, once,
   `/loop 30m /factory run`. Every run ends by refreshing the inbox issue.

## In Claude Duet

Tell Duet the following once, in a chat (Duet keeps standing instructions under Settings → Rules).
Replace `<slug>` and `<project>`.

**Rule: the factory console**

```text
My software factory for <project> runs in my Claude Code session named "<slug>-factory".
When I ask about the factory (run it, what's waiting, answer or give feedback on an issue,
reject a job, design a requirement, what it learned), send that session one message that
starts with "factory:" followed by my request in my own words, keeping issue numbers exactly
as I said them. Only ever message the session named "<slug>-factory" for the factory; if it
isn't online, tell me instead of picking another session. Wait for the session to finish, then
give me its answer. Never add instructions of your own, never choose an option for me, and
never approve anything for me. If the session asks me a question, ask me and send my answer
back the same way.
```

**Routine: morning brief (weekdays)**

```text
Every weekday morning, send "<slug>-factory": "factory: status". Put its answer in my morning
brief under "Factory": what is running, what waits on me (each with the recommended answer),
and what merged since yesterday. Skip the section if nothing changed.
```

**Routine: learning (Fridays)**

```text
On Friday afternoons send "<slug>-factory": "factory: what did you learn this week?" and tell
me if a factory:learn pull request needs my review, with its "Needs your decision" items.
```

### What to say to Duet

| You say (to Duet) | Duet sends the console | The console does |
|---|---|---|
| "run the factory" | `factory: run` | `/factory run`, then replies with what started; results go to the inbox |
| "what does the factory need from me?" | `factory: status` | `job queue` + `job inbox`: each waiting item with its question and recommended answer |
| "for #12, yes to both" | `factory: answer #12 yes to both` | comments the answer on the issue and resumes intake |
| "#13: keep the old endpoint" | `factory: feedback #13 keep the old endpoint` | `job feedback`, next build round |
| "drop #13, not needed" | `factory: reject #13 not needed` | `job reject` |
| "let's design a CSV export" | `factory: grill a CSV export for orders` | `/grill-issue`: each round comes back to you through Duet |
| "merge #14" | `factory: merge #14` | only what the factory skill allows: a merge needs the issue named and `auto_merge` on |

Duet's message arrives as your own message, after you approved it on the card, so the console treats
it as you. The factory's guardrails still apply to it like to anything you type: merges, promotions
and releases only when the message names the issue or release, and nothing that the scripts refuse.

## When Duet isn't available

The same answers work on GitHub: reply on a `factory:needs-info` issue, or comment `/feedback ...` or
`/reject ...` on a `factory:needs-human` one (the GitHub app, the web, or a reply to the notification
email). The next `/factory run` picks them up. `/grill-issue --async` grills on an issue instead of
in a session.

## What to expect

- Duet asks before each message to the console ("Allow once"). Keep it that way until you trust
  the setup; Duet's own rules decide whether you can skip the card.
- Duet reads the console's **last** message. A `factory: run` returns as soon as the jobs start;
  how they end reaches you through the inbox issue, not Duet.
- Everything about Duet ↔ Claude Code here comes from Anthropic's launch material and early user
  reports (December 2026), not from a documented API. If messages stop arriving, check that
  Remote Control is still on for `<slug>-factory` and that Duet may work with Claude Code sessions.
