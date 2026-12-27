# Outlook Inbox Management (Agent Skill)

A disciplined, auditable mailbox management method for office workers using **Outlook on the web** alongside an AI agent with browser access. It turns a chaotic inbox into a structured task system without sending mail on your behalf, hiding urgent asks, or destroying your read/unread state.

---

## Who This Is For

- Office workers, coordinators, managers, and operations staff who run their day out of Outlook on the web and handle high volumes of mixed internal, cross-departmental, and vendor correspondence.
- Anyone adopting an AI assistant with browser access who wants reliable, repeatable mailbox triage rather than ad-hoc summarisation.

---

## The Three Problems It Solves

1. **The inbox as a leaking task list.** When actionable requests, waiting items, announcements, and newsletters sit in one undifferentiated list, critical asks get buried under noise—or filed into topic folders before anyone acts on them.
2. **Sent mail is invisible to inbox triage.** Most email rules only look at incoming messages. Once you reply and hand the ball to someone else, the original thread stays stuck in your Inbox or Action folder, making your backlog look larger than it is and obscuring who owes you a response.
3. **Automation destroys read/unread state.** Simply opening a thread in a web client to inspect it flips unread messages to read. Without strict state preservation and verification, an automated pass silently erases the owner's visual cues for what they have not yet seen.

---

## Mechanism Map

```text
                       +--------------------------+
                       |  Global Pass Lock        |
                       |  (serialises all passes) |
                       +------------+-------------+
                                    |
                                    v
                       +--------------------------+
                       |  Pass Start Gates        |
                       |  1. Drain pending restore|
                       |  2. Snapshot read states |
                       |  3. Manual-move check    |
                       +------------+-------------+
                                    |
          +-------------------------+-------------------------+
          |                         |                         |
          v                         v                         v
+-------------------+     +-------------------+     +-------------------+
|  Five-Way Triage  |     | Sent-Mail Mirror  |     |  Pending Sweeps   |
|  (Inbox -> latest |     | (Sent Items RO -> |     |  - Reply received |
|   message only)   |     |  move to Pending  |     |  - Superseded     |
|  + ACTION GATE    |     |  + daily task     |     |  - 15-day ageing  |
+---------+---------+     |    write-back)    |     +---------+---------+
          |               +---------+---------+               |
          +-------------------------+-------------------------+
                                    |
                                    v
                  +-----------------------------------+
                  |  One Matter, One Live Home        |
                  |  (same-pass sibling reconciliation|
                  |   across live folders)            |
                  +-----------------+-----------------+
                                    |
                                    v
             +----------------------+----------------------+
             |  Three Live Folders Inside Inbox            |
             |  - Action Required (needs owner; no ageing) |
             |  - Pending         (waiting; 15-day ageing) |
             |  - Completed       (>=1-day dwell -> topic) |
             +----------------------+----------------------+
                                    |
                                    v
                       +--------------------------+
                       |  Restore Gate (Hard)     |
                       |  Restore flipped threads |
                       |  Verify BY ID            |
                       |  -> RESTORE: PASS /      |
                       |     RESTORE: INCOMPLETE  |
                       +------------+-------------+
                                    |
                                    v
                       +--------------------------+
                       |  Report + Audit Logs     |
                       |  (run log + mail log +   |
                       |   FYI log + folder counts|
                       |   tripwire)              |
                       +--------------------------+
```

---

## Setup Overview

1. **Create the core folders** in Outlook on the web:
   - Inside **Inbox**: `Action Required`, `Pending`, `Completed`.
   - At mailbox level (or under your chosen archive root): `Vendors`, plus your own topic folders (for example `Training`, `Engagement`, `HR`, `Finance`).
2. **Create a small fixed set of Outlook categories (labels)** matching your workflow (for example `Announcement`, `Approval`, `Confirmed Draft`, `Logistics`, `Payment`, `Red`, `Reference`, `Void`).
3. **Copy and customise the rules template**:
   - Copy `rules/CATEGORISATION-RULES.template.md` to `rules/CATEGORISATION-RULES.md`.
   - Fill in your folder taxonomy, label definitions, sender directory, thresholds, and any workflow-specific sent-mail exceptions.
4. **Install the skill**:
   - Place `SKILL.md` (alongside your customised `rules/CATEGORISATION-RULES.md` and `docs/mechanisms.md`) where your browser-capable agent loads skills.
5. **Configure pass schedules** using the reference cadence below, ensuring all scheduled runs share a single global pass lock and persistent logs (run log, mail log, FYI log, and pending-restore ledger).

---

## Reference Pass Cadence

| Pass | Frequency | Scope |
| --- | --- | --- |
| **Hourly light pass** | Hourly (working hours) | New-mail five-way triage, Sent Items check (read-only), Pending reply sweep, and same-pass sibling reconciliation on touched matters. |
| **Daily clean-up** | Once daily | Completed dwell filing (`>= 1` day) into topic folders, label hygiene, and full read-state restore gate verification. |
| **Weekday sent scan** | Weekdays (daily) | Match progress-bearing sent mail against open task records (`completes` / `waiting` / `progress` write-back; never guess on ambiguous matches). |
| **Weekly full review** | Once weekly | Deep review of `Pending` and `Action Required`, 15-day `Pending` ageing into `Completed`, and consistency backstop across live folders. |
| **Monthly stale report** | Once monthly | Report `Action Required` items open for `> 90` days for the owner's explicit decision (`Action Required` is never auto-aged). |

> **Session resilience:** Passes are serialised by a global lock. If a pass finds the browser or Outlook session unavailable, it exits silently—surfacing at most one brief "session expired" notice per day.

---

## Safety Guarantees

- **Drafts only—never sends.** The agent never sends, replies to, or forwards email during management passes. It may prepare drafts only; the owner always sends.
- **Strictly bounded deletion.** Nothing is deleted except three explicitly defined classes:
  1. Spam or pure system noise.
  2. Content-free out-of-office (OOO) replies.
  3. Verified calendar invitation responses after consolidation into the owner's event/task record.
- **Unsure stays visible.** Any conversation whose classification, matter identity, or task match is uncertain stays in the Inbox (or untouched) and is flagged for the owner.
- **Read-state protection.** Every pass snapshots read/unread states before opening threads, restores any changed state, verifies **by conversation ID**, and emits `RESTORE: PASS` or `RESTORE: INCOMPLETE`.
- **Full audit trail.** Every pass records a run-log line, a per-conversation mail-log entry for every touched item, an FYI log entry for silently completed FYIs, and end-of-pass folder counts as a manual-move tripwire.

---

## Package Contents

- `README.md` — System overview, mechanism map, setup, cadence, and safety guarantees (this file).
- `SKILL.md` — The agent skill specification and behavioural rules.
- `rules/CATEGORISATION-RULES.template.md` — Customisable template for folders, labels, sender directory, thresholds, and exceptions.
- `docs/mechanisms.md` — Deep-dive rationale and failure-mode analysis for each core mechanism.

---

## Licence

Suggested licence: **MIT** (confirm and add a `LICENSE` file before public release).
