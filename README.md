# ⏪ Rollback Rehearsal

[![Agent Skill](https://img.shields.io/badge/Agent%20Skill-SKILL.md-blueviolet?style=flat-square)](SKILL.md)
[![Daily Drop #010](https://img.shields.io/badge/Daily%20Drop-%23010-orange?style=flat-square)](#daily-agent-skill-series)
[![Validator Passing](https://img.shields.io/badge/Validator-Passing-brightgreen?style=flat-square)](scripts/validate_skill.py)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow?style=flat-square)](LICENSE)
[![GitHub stars](https://img.shields.io/github/stars/mrzaepudin40/agent-skill-rollback-rehearsal?style=flat-square)](https://github.com/mrzaepudin40/agent-skill-rollback-rehearsal/stargazers)
[![Last commit](https://img.shields.io/github/last-commit/mrzaepudin40/agent-skill-rollback-rehearsal?style=flat-square)](https://github.com/mrzaepudin40/agent-skill-rollback-rehearsal/commits/main)

> **A backup you have never restored is a hope, not a plan.** Name the
> restore point, rehearse the way back on a copy, time it, define the
> trigger — then make the risky change.

Agents love the sentence "we can always revert". Revert to what,
exactly? Does the old version still read the new data? Has anyone ever
run that down-migration? This skill replaces hopeful rollback talk with
a rehearsed, timed, verified exit — produced *before* the migration,
deploy, bulk edit, or config flip, while everyone is still calm.

## ✨ What it gives you

- 🎯 **A named restore point** — artifact, location, coverage,
  freshness, owner; plus the side effects no restore can undo
- 🧪 **A real rehearsal** — restore onto a copy with the real
  procedure, then verify the restored state, not the restore log
- ⏱️ **Priced downtime** — restore duration, data-loss window, and the
  point of no return, named before you cross it
- 🚨 **A pre-agreed trigger** — observable signals, threshold +
  window, a named decider, so the call isn't made mid-panic
- 🔓 **An exit kept open** — the restore point survives until the
  observation window closes and the owner accepts the new state

## 🔄 Workflow

```mermaid
flowchart TD
    A[⚠️ Risky change proposed] --> B[🎯 Name the restore point]
    B --> C{Artifact exists?}
    C -->|No| D[🚫 Treat as one-way — say so]
    C -->|Yes| E[🧪 Rehearse restore on a copy]
    E --> F[🔍 Verify restored state]
    F --> G[⏱️ Time it + price data loss]
    G --> H[🚨 Define trigger + decider]
    H --> I{Cost tolerable?}
    I -->|No| J[✂️ Shrink, stage, or stop]
    I -->|Yes| K[🚀 Execute the change]
    K --> L{Trigger fires?}
    L -->|Yes| M[⏪ Roll back — rehearsed steps only]
    L -->|No| N[👀 Observe full window]
    M --> O[✅ Verify restored state]
    N --> P[🔓 Keep exit until owner accepts]
```

## 🚀 Quick start

1. Copy [`SKILL.md`](SKILL.md) into your agent's skills directory.
2. Trigger it before migrations, deploys, bulk edits, imports, or any
   action whose undo path starts with the word "just".
3. Require the rollback card in the agent's report *before* execution —
   no card, no change.

Validate the package locally:

```bash
python3 scripts/validate_skill.py
# OK: skill package is valid
```

## 📦 Output contract

Every risky change reports a rollback card before execution:

| Section | Contents |
| --- | --- |
| 🎯 Restore point | Artifact, location, coverage, freshness, owner |
| 🚫 Non-rollbackable effects | Side effects no restore can undo |
| 🧪 Rehearsal result | What was restored where, verification checks, surprises |
| ⏱️ Cost of going back | Restore duration, data-loss window, point of no return |
| 🚨 Trigger | Signals, threshold + window, who decides, who is told |
| ✅ Verdict | Proceed / shrink / stage / stop — and why |

See [`examples/example.md`](examples/example.md) for a complete worked
example: a schema migration whose "easy rollback" was not.

## ✅ Quality checklist

- [ ] Restore point is a named artifact, not the phrase "back up first"
- [ ] Non-rollbackable side effects listed separately
- [ ] Restore rehearsed on a copy with the real procedure
- [ ] Restored state verified by a check that would catch an empty restore
- [ ] Restore duration and data-loss window measured, not guessed
- [ ] Point of no return named before it is crossed
- [ ] Trigger has signals, threshold, window, and a named decider
- [ ] Restore point kept until the observation window closes
- [ ] Anything unrehearsed labelled **UNREHEARSED**, plainly

## 📚 Daily Agent Skill series

One original agent skill, published daily. This is **Daily Drop #010**.
Each drop is a self-contained `SKILL.md` package with a worked example
and a local validator — copy it, adapt it, ship it.

## 📄 License

[MIT](LICENSE) — free to copy, adapt, and redistribute.
