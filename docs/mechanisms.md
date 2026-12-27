# Core Mechanisms: Rationale and Failure Modes

This document explains the six non-obvious mechanisms in the Outlook Inbox Management skill—why each exists, what real-world failure it prevents, and how it operates in practice.

---

## 1. The ACTION GATE

### Why It Exists
Topic-based filing rules are seductive: when an email arrives about `Finance` or `Training`, a naive rule files it straight into `Topics/Finance` or `Topics/Training`. Once filed, an email that quietly asked you to approve a quote or confirm a date vanishes from view.

### Failure Prevented
**Premature burial of actionable requests** inside topic folders, where the owner assumes everything filed is already done.

### How It Works
Before any filing decision, the pass evaluates one binary question against the conversation's **latest message**:

> *Does this message require the owner personally to reply, decide, approve, or forward?*

- If **yes** → route to `Action Required` immediately. Topic clarity never overrides the ACTION GATE.
- The gate also runs during **manual-move reconciliation** (see Section 5) so an accidentally filed open request is rescued back to `Action Required`.
- Combined with the hard guardrail (money, hard deadlines, senior senders, and audit items are never FYI or noise), high-consequence requests cannot slip into `Completed` or `Archive`.

---

## 2. The Sent-Mail Mirror

### Why It Exists
Inbox-only automation sees half the conversation. In real office work, you often read an email in `Action Required`, send a reply asking a vendor or colleague to confirm details, and move on. Without inspecting `Sent Items`, the thread stays in `Action Required` forever, inflating your to-do count and hiding who owes you a response.

### Failure Prevented
**Stale action backlogs and out-of-sync task trackers** caused by ignoring outbound replies.

### How It Works
- **Regular passes (read-only on Sent Items):** The agent inspects `Sent Items` without ever moving, editing, or deleting sent messages. When a sent message plainly asks the recipient to reply, confirm, approve, or review, the agent locates the corresponding conversation in `Inbox` or `Action Required` and moves **all** of its messages to `Pending`. Pure FYI sends and announcements trigger no move.
- **Weekday sent scan (task write-back):** Once per weekday, progress-bearing sent mail is matched against open task records to update status with one of three effects:
  - `completes` — the send *was* the task → **Done**.
  - `waiting` — sent for approval, review, or comment → **Waiting**.
  - `progress` — advances the task without finishing it → **In Progress**.
  Status never moves backwards, and ambiguous matches are never guessed—they are reported for the owner's decision.
- **Workflow exceptions:** Adopters can declare recurring-cycle exceptions in `CATEGORISATION-RULES.md` (for example, a monthly report where sending to a reviewer counts as **Completed** rather than **Waiting**).

---

## 3. Read/Unread Preservation with By-ID Verification

### Why It Exists
In Outlook on the web, opening a conversation to read its contents marks unread messages as read. If an automated pass opens twenty threads to triage them and walks away, the owner returns to a mailbox where every unread indicator has been wiped out—making it impossible to tell what they have personally seen.

### Failure Prevented
**Silent destruction of the owner's read/unread state**, and false reassurance from folder-level unread counts (which can match by coincidence when one thread is marked read and a new email arrives).

### How It Works
1. **Global pass lock:** Serialises all passes so two runs cannot interleave opens and restores.
2. **Start-of-pass drain:** Any items left unrestored by an earlier run sit in a persistent **pending-restore ledger** and are drained first before new work begins.
3. **Pre-open snapshot:** Before opening any conversation, record a cutoff timestamp and snapshot its read/unread state keyed by **conversation ID** (falling back to `folder + sender + subject + time` only when an ID is unavailable).
4. **Metadata-first working:** For sweeps and checks, inspect list-view metadata first and open a conversation only when its body is genuinely required. (Full reading remains mandatory before any move.)
5. **By-ID verification gate:** At pass end, restore every touched conversation whose state changed and re-check each one **by ID**—never relying on folder counts as proof.
6. **Explicit gate token:** Every pass report ends with either:
   - `RESTORE: PASS` — every touched item verified restored.
   - `RESTORE: INCOMPLETE` — unrestorable items are written to the pending-restore ledger and the failure is always surfaced to the owner.

---

## 4. One Matter, One Live Home

### Why It Exists
Real work rarely stays in a single email thread. A vendor starts a new thread for an updated quote, a colleague forwards an approval request with a tweaked subject, or an automated notification arrives alongside a human reply. Per-email classification leaves duplicate copies of the same matter scattered across `Inbox`, `Action Required`, and `Pending`—creating phantom tasks and contradictory statuses.

### Failure Prevented
**Split-brain task tracking**, where an older stage of a matter lingers in `Pending` or `Action Required` after a newer thread has already moved the matter forward.

### How It Works
- **Per-matter classification:** A matter has **exactly one** live home at a time, governed by the **latest message across all of its conversations**.
- **Same-pass sibling reconciliation:** Whenever a pass moves any conversation of a matter, it immediately checks the other live folders (`Inbox`, `Action Required`, `Pending`) for sibling copies in the **same pass**:
  - **Superseded sibling** (its ask is fully covered by the newer conversation) → move to `Completed`.
  - **Distinct open ask** (the sibling carries a separate, still-unsolved task) → keep it live, and explicitly name the pair and the ruling in the pass report.
- **Stage progression is not completion:** Closing an older stage's thread to `Completed` does not mark the matter done; the active stage remains visible in its live folder.
- **Strict matching caution:** Same sender or same subject does **not** guarantee the same matter. Never merge matters on sender/subject alone—when in doubt, leave both conversations untouched and flag the ambiguity.

---

## 5. Manual-Move Reconciliation

### Why It Exists
Mailbox owners do not stop touching Outlook between automated passes. You may read a thread, handle it over chat or phone, and drag it into `Completed` yourself. Without reconciliation, the agent's mail log falls out of sync with reality—and worse, if you accidentally drag an email with an unanswered ask into `Completed`, nobody catches the mistake.

### Failure Prevented
**Audit-log drift** from untracked manual moves, and **accidental self-burial** of open action items.

### How It Works
1. **Folder-count tripwire:** At the end of every pass, record the folder counts of the live folders (cheap; always on).
2. **Head-of-Completed scan (conditional):** At the start of the next pass, compare the counts against what the passes logged. Only when they diverge does the scan run: scan the head of `Completed` for conversations that no automated pass logged.
3. **Digest vs. rescue:**
   - Normal manual moves are digested into the mail log as *"handled by the owner"* with no further action.
   - If the **ACTION GATE** bites (an unanswered ask, a hard deadline, or a senior sender asking), the item is moved back to `Action Required` and explicitly flagged in that pass's report so the owner can confirm whether it was genuinely resolved offline.

---

## 6. The Dwell Rule

### Why It Exists
Filing a completed conversation straight into a deep topic folder the moment it finishes makes short-term retrieval painful: you often need to re-check a confirmation, attachment, or wording within 24 hours of closing a thread, or notice that a pass misclassified an FYI.

### Failure Prevented
**Immediate disappearance of recently closed mail** and premature topic filing before the owner has a chance to glance at recent completions or digests.

### How It Works
- Every completed conversation lands in `Completed` first—never directly into a topic folder.
- A conversation must remain in `Completed` for **at least 1 day** before the daily clean-up pass files it onward to its topic folder.
- When the exact folder dwell timestamp cannot be observed in the web UI, the pass uses the **latest message's age** (`>= 1` day) as the conservative test.
- Combined with the FYI log (surfaced in morning/evening digests), the dwell rule gives the owner a predictable 24-hour buffer to spot anything that needs attention before it settles into long-term topic storage.
