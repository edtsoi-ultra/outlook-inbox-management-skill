---
name: outlook-inbox-management
description: Disciplined, auditable Outlook on the web mailbox management skill. Runs lock-serialised passes covering five-way triage, ACTION GATE, Pending lifecycle, Sent Items mirroring, one-matter-one-live-home reconciliation, manual-move reconciliation, and strict read/unread state restoration.
---

# Outlook Inbox Management

## When to Use This Skill

Use this skill whenever running a scheduled or on-demand mailbox management pass against **Outlook on the web** via browser access:

- **Hourly light pass**: new-mail triage, read-only Sent Items check, Pending reply sweep, and sibling reconciliation on touched matters.
- **Daily clean-up**: Completed dwell filing into topic folders, label hygiene, and restore-gate verification.
- **Weekday sent scan**: matching progress-bearing sent mail against open task records.
- **Weekly full review**: deep review of `Pending` and `Action Required`, plus 15-day `Pending` ageing.
- **Monthly stale review**: listing `Action Required` items older than 90 days for the owner's decision.

Load the adopter's customised `rules/CATEGORISATION-RULES.md` (created from `rules/CATEGORISATION-RULES.template.md`) before making any filing or labelling decision.

---

## Pass Workflow Map

Every pass follows this fixed sequence:

```text
1. LOCK         Acquire global pass lock (serialise all passes; exit if session unavailable)
2. START GATES  a) Drain pending-restore ledger from any prior INCOMPLETE pass
                b) Record cutoff timestamp and snapshot read/unread state before opening
                c) Check end-of-pass folder-count tripwire -> manual-move reconciliation
3. TRIAGE       Judge each Inbox conversation on its LATEST message only (five-way triage + ACTION GATE)
4. SWEEPS       a) Sent-mail mirror (Sent Items, read-only)
                b) Pending reply sweep & superseded-copy cleanup
                c) Same-pass sibling reconciliation (one matter, one live home)
                d) Scheduled clean-up (Completed dwell filing / 15-day Pending ageing / daily sent scan)
5. RESTORE GATE Restore every touched conversation whose read state changed; verify BY ID
                Emit RESTORE: PASS or RESTORE: INCOMPLETE (unrestorable -> pending-restore ledger)
6. REPORT       Summarise actions, flagged doubts, sibling rulings, stale items, and restore token
7. LOG          Append run-log line, per-conversation mail-log entries, FYI log entries, and folder counts
                Release global pass lock
```

If the browser or Outlook session is unavailable, release the lock and end silently. Surface at most **one** short "session expired" notice per day.

---

## Core Model

Run the mailbox as a **task system**, not a pile of mail. Maintain three live folders inside the Inbox:

- **`Action Required`** — requires the owner personally to reply, decide, approve, or forward.
- **`Pending`** — waiting on someone else to reply or act.
- **`Completed`** — done pile; onward filing to topic folders happens from here after the dwell period.

Judge every conversation on its **latest message only**.

---

## Behavioural Rules by Theme

### 1. Triage & the ACTION GATE

- **ACTION GATE (checked before any filing):** Ask of every conversation: *does the latest message require the owner personally to do something?* If yes, move it to `Action Required` and keep it visible until acted on. Never bury an actionable item in a topic folder, however obvious its topic is.
- **Five-way triage:** Every Inbox conversation receives exactly one outcome per pass:
  1. **Needs the owner** (reply / decide / approve / forward) → move to `Action Required`.
  2. **FYI only** (nothing to do, not waiting on anyone) → move silently to `Completed` and record it in the **FYI log** (surfaced in morning/evening digests so nothing disappears unseen).
  3. **No handling required**:
     - (a) Vendor or promotional mail relevant to the owner's work → move to `Vendors`.
     - (b) Spam or pure system noise → **DELETE**.
     - (c) Other valueless broadcasts → move to **Archive**, unlabelled.
  4. **Waiting on someone else** → move to `Pending`.
  5. **Unsure** → leave in the **Inbox** and flag in the report. Never guess a conversation into a folder.
- **Hard guardrail:** Money, hard deadlines, senior senders (e.g. your manager or executive leadership), and audit items are **never** classified as FYI or noise.
- **Labels (Outlook categories):** Use only the adopter's fixed label set (defined in `CATEGORISATION-RULES.md`). Apply a label **only** when it genuinely fits; never force the nearest label.
  - `Void` is strictly for internal items that were previously live and are now dead (e.g. an approved request later voided, or an application rejected and not resubmitted)—never for external promotions or spam.
  - `Red` requires a named urgency fact (a concrete deadline, financial consequence, or operational impact).
- **Same subject ≠ same matter:** Two conversations sharing a sender or subject may represent different matters. Message age is never a ground for filing. If you cannot be certain which matter a conversation belongs to, leave it in the Inbox and flag the doubt.
- **Out-of-office (OOO) replies:**
  - Content-free OOO → **DELETE** immediately, in any folder.
  - Content-bearing OOO (return date, alternate contact, or a substantive answer) → keep and handle on its content.
- **Recall reports:** Never file blind. Identify which message was recalled and for whom:
  - (a) A revised version followed → ignore the recall.
  - (b) It withdrew an invitation with no replacement → treat the person as declined/removed and inform the owner.
  - (c) Cannot tell → flag in the report; never guess.
- **Invitation responses (optional module):** Consolidate accept/decline/tentative replies into the owner's event or task record (totals; declined names plus brief reason; do not record accepted/tentative names — by design: acceptances need no follow-up, and the calendar stays the roster of record, so the mail log remains an action log, not an attendance register), then **DELETE** the original response email—the record, not the mailbox, is the tracker. Never delete unmatched or unverifiable responses; leave them in place and name them in the report.

---

### 2. Pending Honesty & Lifecycle

- **Entry:** A conversation enters `Pending` when the owner has acted/sent and awaits a reply, or when the next step plainly belongs to another party.
- **Reply sweep (every regular pass):** When the awaited party replies, the **original** conversation closes to `Completed` (the wait has ended). If the reply itself raises a new ask for the owner, triage the reply on its own merits (e.g. `Action Required`) while the original still closes.
- **Superseded copies:** When two conversations for the same matter sit in `Pending` and the older one's ask is fully covered by the newer one, move the older conversation to `Completed`. Keep both only when each carries a distinct, unsolved task. Always name the pair and the ruling in the pass report.
- **Ageing:**
  - `Pending` items with no movement for **15 days** age into `Completed` during the weekly review, then follow normal dwell and onward topic filing.
  - `Action Required` is **never** auto-aged. Produce a monthly stale list (`> 90` days) for the owner's explicit decision.
- **Dwell rule:** A conversation must sit in `Completed` for **at least 1 day** before onward filing to a topic folder. When folder dwell time cannot be inspected, use the latest message's age as the test.

---

### 3. Sent-Mail Mirror (Outbound Half)

- **Every pass (read-only on Sent Items):** Inspect Sent Items without ever moving, editing, or deleting any sent message.
  - A sent email that plainly asks the recipient to reply, confirm, approve, or review marks that conversation as waiting on the other party: if the conversation currently sits in `Inbox` or `Action Required`, move **all** of its messages to `Pending`.
  - FYI sends and announcements trigger no move.
- **Daily sent scan (weekdays):** Match progress-bearing sent mail against the owner's open task records and write back one of three effects:
  - **`completes`** — sending the email *was* the task → mark record **Done**.
  - **`waiting`** — sent for approval, review, or comment → mark record **Waiting**.
  - **`progress`** — advances the work without completing it → mark record **In Progress**.
  - **Guardrails:** Task status never moves backwards; never write back on a guess—report ambiguous matches for the owner's call.
- **Workflow exceptions:** Check `CATEGORISATION-RULES.md` for declared recurring-cycle exceptions (e.g. a monthly submission where "sent to the reviewer" means **Completed** in the owner's workflow rather than `Waiting`).

---

### 4. Read-State Preservation (Hard Gate)

Automation must never destroy the owner's read/unread cues.

- **Serialisation:** Acquire the global pass lock before touching the mailbox.
- **Start-of-pass drain & snapshot:**
  1. Drain the **pending-restore ledger** first (any items left unrestored by a previous pass).
  2. Record a pass cutoff timestamp and snapshot the read/unread state of every conversation the pass will touch (keyed by **conversation ID**, falling back to `folder + sender + subject + time` only when ID is unavailable).
  3. Maintain a per-pass **touched ledger**.
- **Metadata-first working:** For sweeps and checks, inspect list-view metadata first and open a conversation only when its body is genuinely needed—every open flips read state and creates restore work. Full reading is still mandatory before moving any conversation.
- **End-of-pass restore & verification:**
  1. Restore every touched conversation whose read/unread state changed during the pass.
  2. **Verify BY ID** (folder unread counts are advisory only and never proof).
  3. Emit the standard gate token in the pass report:
     - **`RESTORE: PASS`** — all touched conversations verified at their original state.
     - **`RESTORE: INCOMPLETE`** — one or more items could not be restored/verified; write them to the pending-restore ledger for the next pass to drain first, and always surface `RESTORE: INCOMPLETE` to the owner.

---

### 5. Reconciliation

- **One matter, one live home (same-pass sibling reconciliation):**
  - Classification is **per-matter**, not per-email. A matter has exactly **one** live home at a time, determined by the latest message across **all** its conversations.
  - Whenever a pass moves any conversation belonging to a matter, reconcile sibling copies in the other live folders (`Inbox`, `Action Required`, `Pending`) in the **same pass**:
    - Superseded siblings → move to `Completed`.
    - A sibling carrying a distinct, still-open ask → keep in its live folder and name both conversations plus the ruling in the report.
  - Stage progression is not completion: only the superseded stage's copy closes, while the matter's active item stays visible.
  - Never merge matters on sender or subject alone; when in doubt, leave both untouched and flag.
- **Manual-move reconciliation:**
  - Record end-of-pass folder counts as a tripwire (cheap; every pass).
  - The reconciliation scan itself is conditional: at the start of the next pass, compare the counts with what the passes logged, and only when they diverge, scan the head of `Completed` for items no pass logged (manual moves by the owner).
  - Log them in the mail log as "handled by the owner" with no further action—**unless** the **ACTION GATE** bites (an unanswered ask, a hard deadline, or a senior sender asking), in which case move the item to `Action Required` and flag it in the pass report.

---

### 6. Safety Contract & Reporting

- **Never send or reply:** Drafts only; the owner always sends.
- **Bounded deletion only:** Spam/noise, content-free OOO, and verified invitation responses only.
- **Audit logging:** Every pass ends with:
  1. One **run-log line** (timestamp, pass type, counts, restore token).
  2. One **mail-log entry** per touched conversation (action taken, source/target folder, rationale).
  3. **FYI log entries** for silently completed FYIs (for digest surfacing).
  4. Updated **end-of-pass folder counts** for the manual-move tripwire.
- **Pass report:** Keep reports concise and structured: moves made, superseded-pair and sibling rulings, flagged doubts/ambiguous task matches, manual-move overrides (if any), and the mandatory `RESTORE: PASS` or `RESTORE: INCOMPLETE` token.
