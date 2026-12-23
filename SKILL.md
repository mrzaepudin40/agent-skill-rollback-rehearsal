---
name: rollback-rehearsal
description: Prove the way back before making a risky change. Use before migrations, deploys, bulk edits, config flips, data imports, or any hard-to-reverse agent action — name the restore point, rehearse the rollback on a copy, time it, define the trigger that fires it, and only then proceed.
---

# Rollback Rehearsal

A backup you have never restored is a hope, not a plan. Agents are
especially good at producing hopeful plans: "we can always revert",
"the old version is still there", "just run the down-migration". Each of
those sentences hides a question nobody asked — revert to *what*,
exactly? Does the old version still read the new data? Has anyone ever
run that down-migration, and did it finish?

This skill makes the way back something you have *done once*, on a copy,
with a clock running, before you need it for real.

## When to use

- Database or schema migrations, bulk updates, mass renames, imports.
- Deploys, config flips, feature-flag changes, dependency upgrades.
- Rewriting files, registries, or state that other work depends on.
- Any action whose undo path is described with words like "just",
  "simply", or "we can always".

Skip it for changes that are cheap to redo from scratch and touch
nothing shared — a draft, a scratch file, a single new file. Rehearsal
has a cost; spend it where being wrong is expensive.

## 1. Name the restore point precisely

"Back up first" is not a restore point. A restore point is an artifact
you can point at:

| Field | Example |
| --- | --- |
| Artifact | `db-snapshot-2026-12-23T0900.dump`, git commit `a1b2c3d`, exported config file |
| Location | Where it physically lives, and who/what can read it |
| Coverage | What it includes — and, explicitly, what it does not |
| Freshness | When it was taken, relative to the change |
| Owner | Who is allowed to restore it, and with what permission |

Two traps live here. First, **partial coverage**: the database is
snapshotted but uploaded files, queue state, or external side effects
(emails sent, webhooks fired) are not — and those do not roll back at
all. List the non-rollbackable effects separately; they may be the real
risk. Second, **the restore point that the change itself destroys**: a
backup stored inside the thing being migrated, a branch that gets
force-pushed, a snapshot policy that expires mid-change.

If you cannot name the artifact, you do not have a rollback. Say so,
and treat the change as one-way.

## 2. Rehearse on a copy, never first on the real thing

Restore the artifact somewhere safe and prove the restored state works:

1. **Copy, don't touch production.** Restore into a scratch database,
   a cloned directory, a staging slot, a throwaway branch.
2. **Run the real restore procedure**, step for step, exactly as you
   would under pressure — same commands, same credentials class, same
   order. A rehearsal with shortcuts rehearses the shortcuts.
3. **Verify the restored state, not the restore log.** "Restore
   completed" is a claim. Open the thing: row counts, a known record,
   the app booting, the file parsing, the checksum matching. Pick at
   least one check that would fail if the restore were silently empty
   or stale.
4. **Write down every surprise.** Missing permission, undocumented
   manual step, a tool version mismatch — each one found in rehearsal
   is one that will not ambush you during the incident.

If a full rehearsal is genuinely impossible (no copy can be made, the
system is external), rehearse the largest part you can and label the
rest **UNREHEARSED** in the report. An honest partial rehearsal beats a
confident imaginary one.

## 3. Time it, and price the downtime

A rollback that takes four hours is a different decision from one that
takes four minutes. Measure:

- **Restore duration** — from "we decide to roll back" to "verified
  working again", including decision and permission time, not just the
  copy operation.
- **Data-loss window** — what legitimate work done after the restore
  point would be discarded by rolling back, and how it would be
  replayed or reconciled.
- **The point of no return** — the moment after which rollback stops
  being possible or stops being worth it (new data written in the new
  format, external parties notified, retention expired). Name it
  before you cross it, not after.

If restore time plus data-loss window exceeds what the owner can
tolerate, the change needs to be shrunk, staged, or rescheduled —
that is a finding, not a footnote.

## 4. Define the trigger before you need it

Decide, in advance and in writing, what fires the rollback:

- **Observable signals** — error rate, a failing smoke check, a count
  mismatch, a timeout — not "if it looks bad".
- **Threshold and window** — "more than X for Y minutes", so a single
  blip doesn't trigger a restore and a slow bleed doesn't get debated
  while it worsens.
- **Who decides** — a named person or a pre-authorized rule. If the
  agent may roll back on its own, that permission is granted *now*,
  calmly, not negotiated mid-incident.
- **Who is told** — before, during, and after, so nobody builds on
  state that is about to be rewound.

A trigger defined during the incident will be defined by whoever is
most frightened or most optimistic. Define it while everyone is bored.

## 5. Execute, verify, then keep the exit open

When the change goes ahead:

1. Re-confirm the restore point still exists and is still fresh
   immediately before starting — rehearsals age.
2. Make the change. Run the pre-agreed checks against the trigger
   signals for the full observation window.
3. If the trigger fires, roll back using the rehearsed procedure —
   no improvising a "better" path under pressure — then verify the
   restored state the same way you verified the rehearsal.
4. Keep the restore point until the observation window closes and the
   owner accepts the new state. Deleting the exit early to "clean up"
   converts a reversible change into a one-way one.
5. Report what actually happened: whether rollback was needed, how
   long verification took, and anything the rehearsal missed.

## Output format

Every risky change reports a rollback card *before* execution:

| Section | Contents |
| --- | --- |
| 🎯 Restore point | Artifact, location, coverage, freshness, owner |
| 🚫 Non-rollbackable effects | Side effects no restore can undo |
| 🧪 Rehearsal result | What was restored where, verification checks, surprises found |
| ⏱️ Cost of going back | Restore duration, data-loss window, point of no return |
| 🚨 Trigger | Signals, threshold + window, who decides, who is told |
| ✅ Verdict | Proceed / shrink / stage / stop — and why |

## Rules

- Never claim a rollback exists because a backup exists. Existence of
  the artifact and a rehearsed, verified restore are different claims.
- Never rehearse for the first time on the production target.
- Never let the change destroy its own restore point.
- Never cross the point of no return silently; crossing it is a
  decision the owner makes knowingly.
- Never delete the restore point before the observation window closes.
- If rehearsal is impossible, say **UNREHEARSED** plainly and let the
  owner price that risk — do not paper over it with confident wording.
