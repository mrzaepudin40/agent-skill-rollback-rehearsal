# Example — The migration with the "easy rollback"

An agent is asked to migrate a small shop's order database: split the
`customer_name` column into `first_name` / `last_name`, backfill 84,000
rows, and drop the original column. The agent's first plan ends with
the classic sentence: *"If anything goes wrong, we can just restore
from backup."*

The skill is applied before execution. Here is the rollback card it
produces.

## 🎯 Restore point

| Field | Value |
| --- | --- |
| Artifact | `orders-2026-12-23T0855.dump` (full database dump, 412 MB) |
| Location | Object storage bucket `shop-backups`, versioning on |
| Coverage | All tables. **Not covered:** product images (separate bucket, untouched by this change), order-confirmation emails |
| Freshness | Taken 5 minutes before the planned migration |
| Owner | Shop owner; agent has restore permission on a scratch instance only |

## 🚫 Non-rollbackable effects

- Confirmation emails for orders placed during the migration window
  cannot be unsent; if names render wrong, customers see it.
- Any order written after the dump and before a rollback would be
  discarded by the restore unless replayed from the payment log.

## 🧪 Rehearsal result

The dump was restored into a scratch instance using the documented
procedure. Surprises found — in rehearsal, where they belong:

1. The documented restore command used a flag removed in the current
   tool version; it failed immediately. Fixed command recorded.
2. The first restore "completed" but the `orders` table was empty —
   the dump had been taken with a schema-only option by an old cron
   job. The row-count check caught it; a fresh full dump was taken
   and re-rehearsed.
3. Verified after the second restore: `orders` = 84,213 rows, a known
   order `#10482` readable with correct totals, app boots against the
   scratch instance and serves the order list.

## ⏱️ Cost of going back

- **Restore duration:** 11 minutes end-to-end (decision → verified),
  measured in rehearsal.
- **Data-loss window:** orders placed between dump and rollback;
  replayable from the payment log, ~15 minutes of manual reconciliation
  per hour of window.
- **Point of no return:** dropping `customer_name`. Before the drop,
  rollback is a column swap; after it, rollback is a full restore.
  The plan is therefore split: migrate + backfill, observe, drop the
  column in a separate step the next day.

## 🚨 Trigger

- **Signals:** order-list page errors, backfill mismatch count > 0,
  checkout success rate.
- **Threshold:** any backfill mismatch, or checkout success below 98%
  over a 10-minute window.
- **Decider:** the agent is pre-authorized to roll back on trigger
  without waiting for approval; the owner is notified immediately.
- **Told:** owner before start, on trigger, and after verification.

## ✅ Verdict

**Stage it.** Rehearsal proved the restore works (after fixing two
real defects the "just restore" plan would have discovered during an
incident), but the column drop converts a cheap undo into an
11-minute restore with a data-loss window. Migrate and backfill today
with the original column intact; drop it tomorrow after a clean
observation window, keeping the dump until the owner accepts.

## What the rehearsal bought

Without it, the first real rollback attempt would have hit a removed
flag, then restored an empty `orders` table from a schema-only dump —
during an incident, with customers watching. The rehearsal cost
25 minutes on a quiet morning. That is the entire trade this skill
makes: pay the surprise price early, while it is cheap.
