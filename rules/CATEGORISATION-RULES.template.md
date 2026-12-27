# Categorisation Rules (Template)

Copy this file to `CATEGORISATION-RULES.md` and customise every bracketed section for your own mailbox. Your agent loads this file at the start of each pass.

---

## 1. Folder Taxonomy

### Live Folders (Fixed — Keep Inside `Inbox`)

```text
Inbox/
├── Action Required/   # Needs you personally (reply, decide, approve, forward). Never auto-aged.
├── Pending/           # Waiting on someone else. Ages to Completed after 15 days of inactivity.
└── Completed/         # Done pile. Sits >= 1 day (dwell rule) before onward topic filing.
```

### Non-Handling Folders

```text
Vendors/               # Relevant vendor updates and promotional mail worth keeping out of Inbox
Archive/               # Valueless broadcasts (unlabelled)
Deleted Items/         # Spam, pure system noise, content-free OOO, verified invitation responses
```

### Topic Folders (Customise for Your Role)

Onward filing from `Completed/` happens only after the dwell period. Replace these example departments with your own top-level topics:

```text
Topics/
├── Training/          # Workshops, course logistics, participant queries
├── Engagement/        # Internal events, surveys, staff communications
├── HR/                # Policies, onboarding, leave, performance cycles
├── Finance/           # Budgets, invoices, procurement, reimbursements
└── Operations/        # Facilities, IT, vendor contracts, routine administration
```

---

## 2. Labels (Outlook Categories)

Apply a label **only** when it genuinely fits. Never force the nearest label.

| Label | Meaning / Trigger Rule | Notes & Guardrails |
| --- | --- | --- |
| `Announcement` | Broad internal updates or policy notices | Do not apply to external spam. |
| `Approval` | Items requiring or recording formal sign-off | Check ACTION GATE if sign-off is owed by you. |
| `Confirmed Draft` | Agreed text or plan ready for execution/sending | — |
| `Logistics` | Scheduling, venues, equipment, attendee coordination | — |
| `Payment` | Invoices, billing, reimbursements, budget transfers | Never classify as FYI or noise. |
| `Red` | Urgent item with a named urgency fact | **Mandatory:** cite concrete deadline, amount/impact, or consequence. |
| `Reference` | Long-lived guidance, specs, or records worth retrieving later | — |
| `Void` | Previously live internal item that is now dead | E.g. approved then voided; rejected and not resubmitted. **Never** use for external promos or spam. |

*(Add, rename, or remove labels above to match the Outlook categories configured in your mailbox.)*

---

## 3. Sender Directory

Use this table to help the agent recognise senior stakeholders, key internal contacts, and recurring vendors without guessing. **Leave blank rows as examples and populate with your own contacts locally (do not commit personal directories to public repositories).**

| Name / Group | Email or Domain | Role / Department | Default Topic Folder | Special Handling / Notes |
| --- | --- | --- | --- | --- |
| Your Manager | `manager@example.com` | Management | *(by matter)* | Senior sender — **never** FYI or noise; always check ACTION GATE. |
| Alex (Example Colleague) | `alex@example.com` | HR | `Topics/HR` | Primary contact for onboarding requests. |
| Finance Shared Mailbox | `finance@example.com` | Finance | `Topics/Finance` | Money/audit guardrail applies; never auto-FYI. |
| Example Vendor | `@vendor.example.com` | External Vendor | `Vendors` | Promotional mail → `Vendors`; active contract/quote threads → triage normally. |

---

## 4. Thresholds & Cadence Parameters

Adjust defaults only if your workflow genuinely requires different timings:

| Parameter | Default | Description |
| --- | --- | --- |
| `COMPLETED_DWELL_DAYS` | `1` | Minimum days a conversation sits in `Completed` before onward topic filing. |
| `PENDING_AGEING_DAYS` | `15` | Days with no movement in `Pending` before weekly ageing moves it to `Completed`. |
| `ACTION_STALE_REPORT_DAYS` | `90` | Days in `Action Required` before appearing on the monthly stale report (never auto-aged). |
| `SESSION_EXPIRED_MAX_PER_DAY` | `1` | Maximum "session expired" notices surfaced per day when browser access is unavailable. |
| `INVITATION_MODULE_ENABLED` | `false` | Set `true` to consolidate calendar responses into your tracker and delete verified originals. |

---

## 5. Hard Guardrails (Do Not Relax)

- **ACTION GATE always wins:** If the latest message needs you personally, it goes to `Action Required` regardless of topic or sender.
- **Protected classes:** Money, hard deadlines, senior senders, and audit items are **never** classified as FYI or noise.
- **Unsure stays in Inbox:** Never guess a folder, a matter merge, or a task-record write-back.
- **Same subject ≠ same matter:** Never merge or close sibling threads on sender or subject alone.

---

## 6. Sent-Mail Workflow Exceptions (Optional)

By default, sending an email that asks a recipient to review or approve something moves the conversation to `Pending` and marks the matching task record **Waiting**.

Some recurring workflows treat "sent to the reviewer" as **Completed** for the owner (for example, submitting a monthly report or recurring payroll/training summary where your responsibility ends upon submission unless the reviewer raises an issue). Declare those exceptions explicitly here:

| Exception Name | Matching Pattern (Subject / Recipient / Topic) | Normal Sent-Scan Effect | Override Effect | Notes |
| --- | --- | --- | --- | --- |
| Monthly Department Report *(example)* | Sent to `manager@example.com` with subject containing `Monthly Report` | `waiting` | `completes` (Done) | Owner's monthly cycle ends on submission; any follow-up from the reviewer is triaged as a new ask. |
| *(Add your own recurring cycle)* | `...` | `waiting` | `completes` | `...` |
