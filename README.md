# claude-dispatch

**Keep Opus sharp. Route the rest.**

A Claude Code skill for Claude Max users. Opus is your deep reasoning engine — don't waste it on file lookups. dispatch routes tasks automatically so Opus stays focused on work that actually needs it.

---

## The problem

> *"I burned 20% of my weekly limit in 12 hours."*
> — Claude Max user on Opus 4.6

You're paying $200/month for Opus-level reasoning. But ~70% of a Claude Code session is lookup work — find files, read output, run commands. Opus is doing all of it. By the time you need deep analysis, it's already degraded.

**Anthropic confirmed it:** reads-per-edit dropped from 6.6 → 2.0 after the March 2026 effort change. Your Opus is running on a shorter leash than you paid for — and lookup tasks make it worse.

---

## How dispatch fixes it

Sonnet acts as the **commander**. It reads each task and routes to the right worker.

| Task | Worker | Why |
|------|--------|-----|
| Find files, run commands, read output | **Haiku** | Fast. No reasoning needed. |
| Deep analysis, logic validation, security review | **Opus** | This is what you paid for. |
| Mixed: lookup then analyze | **Haiku → Opus** | Parallel where possible. |
| Simple 1–2 step tasks | **Sonnet directly** | No overhead. |

Opus fires only when it matters. It stays sharp.

---

## Live feedback

Pair with **[cyberxuan-XBX/claude-code-statusline](https://github.com/cyberxuan-XBX/claude-code-statusline)** to see which model ran each task:

```
◆ Sonnet 4.6 │ ██░░░░░░░░ 28% 200k │ $0.66 ↓80% │ 20m39s
```

dispatch routes the task. statusline shows you the model that fired.

---

## What about misrouting?

Sonnet's routing judgment is not perfect. If it sends a complex task to Haiku, you'll see a weaker result — and you'll know, because the output won't hold up.

**Three safeguards:**

1. **Explicit override** — prefix your task with `opus:` or `haiku:` to force the model
   ```
   /dispatch opus: review this auth logic for timing attack vulnerabilities
   /dispatch haiku: list all files modified in the last 24 hours
   ```

2. **Sonnet shows its plan first** — before any worker runs, Sonnet outputs the routing decision:
   ```
   Task: find all TODO comments and summarize them
   Type: lookup
   Worker: Haiku
   ACK to run, or tell me to route differently.
   ```
   Reply `ACK` or `go` to confirm. Or just say what you want instead: `"use Opus for this one"`.

3. **Cost of a misroute** — if Haiku produces a weak result on a complex task, you re-run with Opus. One extra call. The alternative is running everything on Opus and degrading it from the start.

---

## Installation

```bash
cp dispatch.md ~/.claude/skills/dispatch.md
```

Then in Claude Code:
```
/dispatch analyze the auth module for security issues
/dispatch find all TODO comments and summarize them
/dispatch opus: deep review this PR for logical errors
```

---

## License

MIT
