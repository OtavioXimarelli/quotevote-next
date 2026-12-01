# Stage A — Deliverable 3: Conditional Deletion State Machine / Runbook

**Issue:** [#576 Document and Validate a Verified Account Deletion Runbook](https://github.com/QuoteVote/quotevote-next/issues/576)
**Branch:** `issue-576-account-deletion-audit`
**Date:** 2026-11-24
**Status:** Complete — Stage A design (no production mutation)

**Constraints:**
- This is a **design document**. It contains **no executable production commands**.
- Every step is marked: ✅ implemented · 🔧 manual (operator procedure) · 📐 proposed (Stage B implementation).
- D8 governs fulfillment: "complete" requires verification of every required active-system operation. A button click, closed session, soft-delete flag, or request-accepted event is **insufficient**.
- D1 governs lifecycle: member-facing states are **active** or **permanently deleted**; deletion is irreversible; there is no self-service recovery period.

---

## Table of Contents

1. [Member-Visible Lifecycle (D1)](#member-visible-lifecycle-d1)
2. [State Machine](#state-machine)
3. [Runbook Steps](#runbook-steps)
4. [Access-Revocation Ordering](#access-revocation-ordering)
5. [Per-Domain Operation Ledger](#per-domain-operation-ledger)
6. [Partial-Deletion Failure Design](#partial-deletion-failure-design)
7. [Moderation-Retention Timing (D7)](#moderation-retention-timing-d7)
8. [Cancellation Semantics](#cancellation-semantics)
9. [Completion Evidence (D8)](#completion-evidence-d8)
10. [Preflight Checks](#preflight-checks)
11. [Implementation Status Summary](#implementation-status-summary)
12. [Open Decisions Feeding Stage B](#open-decisions-feeding-stage-b)

---

## Member-Visible Lifecycle (D1)

| State | Member-visible behavior |
|---|---|
| `active` | Normal account. Deletion entry point lives in settings. |
| `deletion in progress` (internal) | Account is signed out and blocked from sign-in; the member sees only the completion email. **Not** a member-facing "hibernation" state — D1 forbids it. |
| `permanently deleted` | No sign-in. Old profile URLs resolve to "Deleted member." Username reserved. Receipt email has been delivered. |

The member never sees intermediate job states; they see: request accepted → (email) → done or cancelled.

---

## State Machine

```
                    cancel                          cancel
   ┌──────────┐  allowed    ┌──────────────┐  allowed   ┌─────────────┐
   │ requested │──────────▶│ email_pending │──────────▶│  cancelled  │ (terminal)
   └────┬─────┘             └──────┬───────┘            └─────────────┘
        │ link issued               │ link redeemed (irreversible begins)
        ▼                           ▼
        └───────────────┐  ┌────────────┐   no pending reports
                        │  │  verified   │────────────────┐
                        │  └─────┬──────┘                 │
                        │        │ pending incident-      │
                        │        │ specific reports exist │
                        │        ▼                        │
                        │  ┌────────────┐ screening done  │
                        │  │    hold    │────────────────┤
                        │  └─────┬──────┘                │
                        │        └───────────┬───────────┘
                        │                      ▼
                        │              ┌──────────────┐
                        │              │  in_progress  │◀──── resume ──┐
                        │              └──────┬───────┘                │
                        │                     │ all steps verified      │
                        │                     ▼                         │
                        │              ┌──────────────┐         ┌─────────────┐
                        │              │  completed   │         │   failed    │──▶ operator
                        │              └──────────────┘         └─────────────┘    alert
                        └── link expires unused ──▶ job expires (restart with fresh auth)
```

| State | Entry condition | Exit conditions | Cancellable |
|---|---|---|---|
| `requested` | Fresh auth + consequence disclosure accepted (📐) | Link issued → `email_pending`; cancel | ✅ |
| `email_pending` | Link sent, 30-min TTL (📐) | Link redeemed → `verified`; expiry/cancel | ✅ |
| `verified` | Link redeemed; access revocation begins (📐) | Report scan: none → `in_progress`; pending reports → `hold` | ❌ (irreversible) |
| `hold` | Pending incident-specific reports (📐) | Screening complete (≤2 business days) → `in_progress` | ❌ |
| `in_progress` | Per-domain ledger running (📐) | All steps verified → `completed`; step failure → `failed` | ❌ |
| `completed` | Verification sweep passed; receipt sent (📐) | Terminal | — |
| `failed` | Step failure after retries (📐) | Operator resume → `in_progress` | ❌ |
| `cancelled` | Member cancel in `requested`/`email_pending` | Terminal; nothing changed | — |

---

## Runbook Steps

### Step 0 — Preflight checks 🔧/📐

Before any job is accepted (all 📐 except where noted):

1. Session is authenticated; target account resolved **only** from `context.userId` (never client-supplied) — matches existing spoofed-author rejection precedent (`postsResolver.ts:323-328`).
2. Account is `active` (not already in a deletion job — verified today by absence of any job store; S3/F2 make `disabled` unusable as a job marker).
3. Pending-report scan (🔧 today: manual, since `UserReport` has no runtime write path — verified 2026-11-24; 📐 once D7 restores it).
4. Solid Pod association noted for later disconnect (📐).
5. Rate-limit counters consulted (deletion issuance limits are 📐).

### Step 1 — Fresh authentication + consequence disclosure 📐

- Re-verify credentials within a short window (PROPOSED ≤15 min, matching access-token TTL; see Deliverable 2 §Proposed-1).
- Present disclosure: what is removed (profile, social graph, credentials), what survives ("Deleted member" contributions, aggregate votes, retained-evidence exceptions, backup expiry), irreversibility, no recovery period (D1).
- Explicit confirmation recorded in the job record.

### Step 2 — Email verification link 📐

- Single-use, account/action-bound JWT, 30-minute TTL, sent via SendGrid to the verified address — mirroring the existing password-reset pattern (1-hour single-use token with fingerprint, `authentication.ts:105-134`; rate limits at `userResolver.ts:482-501`).
- Issuance writes a `deletionLinkIssuedAt` marker; earlier links are invalidated (`iat` < marker → rejected).
- Resend requires fresh authentication (Step 1 repeats).
- Delivery failure: job stays in `email_pending` with retry/backoff; member may restart; **no data has changed**.

### Step 3 — Link redemption + access revocation 📐 (ordering rationale below)

On valid redemption — the point of irreversibility:

1. Set `accountStatus: 'disabled'` (requires F2 write path) **and** enforce it in context hydration (requires F1) — refresh tokens die immediately via the existing DB re-check (`authentication.ts:459-477`); access tokens die ≤15 min.
2. Disconnect WebSocket subscriptions (F4).
3. Create the **deletion job ledger record** (F3) — the audit trail D8 requires.
4. Sign the member out everywhere; sign-in attempts now fail (login enforces `disabled`, `authentication.ts:331-338` ✅).

### Step 4 — Moderation screening hold (conditional) 📐/🔧

- If the pre-verified pending-report scan found incident-specific reports: run the 2-business-day preliminary hold (timing design in [Moderation-Retention Timing](#moderation-retention-timing-d7)).
- Screening is a 🔧 human procedure today (no workflow exists); 📐 in Stage B.
- If no pending reports: skip directly to Step 5 with no added delay.

### Step 5 — Per-domain operations 📐

Executed from the checkpoint ledger; each operation is **state-achieving and idempotent** (see [Partial-Deletion Failure Design](#partial-deletion-failure-design) and the [Per-Domain Operation Ledger](#per-domain-operation-ledger)).

### Step 6 — Verification sweep 📐

- Re-run every ledger verification query as a final pass; all invariants must hold simultaneously.
- Cross-store checks: contributions display "Deleted member" (D3); aggregate vote totals unchanged (D3); DM rooms read-only (D5); post chats of deleted posts read-only (D4); username reserved; no query path returns the deleted identity (D9).

### Step 7 — Receipt email 📐

- SendGrid receipt explaining what was removed, what remains and why (surviving contributions, moderation-evidence exception, backup expiry), per D8.
- Content assembled **from the ledger**, not from static copy — only verified outcomes appear (essay principle).

### Step 8 — Terminal state 📐

- User record: hard delete (with `username` moved to the reservation table, D9) or replace with a minimal tombstone record — **open decision O3**.
- Job ledger retained as completion evidence, then handled per the retention schedule.

---

## Access-Revocation Ordering

Verified session findings (Deliverable 2) force a specific ordering:

1. **Why revoke before cleanup:** there is no revocation mechanism (S2); a half-deleted account must never remain usable. Blocking hydration first (F1 + `disabled`) guarantees the account is inert while per-domain operations run for however long they take — including a multi-day moderation hold.
2. **Why the user record is removed last:** context hydration requires the user row to exist (`context.ts:38-67`) — deletion is the only immediate session killer, but doing it first would break FK-dependent cleanup queries and leave relations dangling mid-flight. Blocking first, deleting last, keeps every step resumable.
3. **What dies when:** refresh tokens die at redemption (existing DB re-check ✅); access tokens die ≤15 min (F1); WS subscriptions at redemption (F4); password becomes irrelevant at user-record removal (Step 8).

---

## Per-Domain Operation Ledger

Each row: what the operation achieves, its idempotency semantics (safe to re-run), and its verification query. All operations are 📐 unless marked. Legacy models (⚠️, verified 2026-11-24) need the founder's prerequisite decision (O4) before inclusion.

| # | Domain | Operation (state-achieving) | Idempotency | Verification |
|---|---|---|---|---|
| 1 | Credentials/sessions | `accountStatus: disabled` + hydration enforcement + WS disconnect | updateMany-style; re-run no-op | sign-in fails; context returns null for old tokens |
| 2 | User profile | Clear PII fields (email, name, bio, location, website, companyName, avatar) — exact form is open decision O3 | re-run no-op | no PII fields set on remaining record/tombstone |
| 3 | Social graph — BuddyRelationship | Remove all rows where requester or recipient = user; cancel pending | `deleteMany` by OR — re-run no-op | count = 0 |
| 4 | Social graph — UserBlock | Remove all rows either side | `deleteMany` | count = 0 |
| 5 | Social graph — Roster ⚠️ | Remove user's rows (or prerequisite backfill — O4) | `deleteMany` | count = 0; UI `getRoster` shows no stale entries |
| 6 | Social graph — denormalized | Remove user from other users' `followingIds`/`followerIds`/`blockedUserIds` | pull-from-array; re-run no-op | no occurrence in users collection |
| 7 | Public contributions — Post | Attribution → "Deleted member" (D3); **aggregate counts untouched** (D3: unwithdrawn votes remain in totals) | updateMany where `userId` and not yet converted | no query path returns original identity |
| 8 | Public contributions — Comment, Quote | Attribution → "Deleted member" | same | same |
| 9 | Votes | Sever voter-to-account attribution (D3: no reconstructable voting history; no stable pseudonym) | updateMany/deleteMany per D3 decision | vote-history APIs return nothing attributable |
| 10 | Message (chat) | Attribution → "Deleted member" (D5: recipient retains history) | updateMany | messages render as "Deleted member" |
| 11 | MessageRoom | DM rooms become read-only (D5); remove user from `userIds`; sanitize `lastSeenMessages` | flag + array pull; re-run no-op | sends rejected in both mutation and subscription paths |
| 12 | Message receipts | Remove user from `readBy`/`readByDetailed`/`deliveredTo` | array pull | no occurrence |
| 13 | MessageRoom read-only (post-chat, D4) | Rooms of posts this user deleted become read-only | flag | sends rejected |
| 14 | Notifications | Delete or disassociate rows for and by the user | deleteMany/updateMany | no rows reference the identity |
| 15 | Activity | Delete or disassociate rows | deleteMany/updateMany | no rows reference the identity |
| 16 | Presence / Typing | Hard-delete rows | deleteMany (typing cleanup precedent exists on room exit, `chatResolver.ts:286`) | count = 0 |
| 17 | UserReputation ⚠️ | Delete stored rows **and** retire on-the-fly `User.reputation` calculation — or keep (founder decision O5) | deleteMany | no stored row; profile shows no score (if retired) |
| 18 | TermsAcceptance | Retain-disassociated or delete — legal decision O1 | per decision | per decision; documented in receipt |
| 19 | VoteLog ⚠️ | Delete with account (recommended) or retain-disassociated — legal decision O2 | deleteMany | count = 0 (if deletion chosen) |
| 20 | UserInvite | Disassociate `invitedById`; handle pending invites | updateMany | no live invite references the identity |
| 21 | Moderation — BotReport | Incident-specific hold screening (D7) applies; non-held rows disassociated/deleted | per D7 | per D7 ledger |
| 22 | Moderation — UserReport ⚠️ | Model has no runtime write path (verified); D7 implementation must restore it first (follow-up issue) | per D7 | per D7 ledger |
| 23 | Solid Pod associations | Disconnect/expire OIDC associations | deleteMany/expiry | no active association |
| 24 | UserRecord / identifiers (D9) | Username moved to reservation table; email released for new-ID registration; old profile URLs → "Deleted member" (never rebind) | insert-once reservation | username registration rejected; profile URL renders tombstone |
| 25 | Legacy DirectMessage ⚠️ | Out of runtime scope; confirm empty production collection, then schema-drop | n/a (dead model) | collection empty or dropped |

Prisma-relation constraint (📋, for Stage B schema design): required FKs on Post/Comment/Quote/Vote/Message/etc. mean "Deleted member" attribution requires either a **sentinel "Deleted member" account** or making relations nullable — an explicit schema decision, not a runtime-only change.

---

## Partial-Deletion Failure Design

The PO asked specifically how we handle partial deletion failures. Design:

### Invariants (never violated)

1. **Forward-only after redemption.** No step can un-delete; no step can cancel (D1).
2. **The account is inert throughout.** Access revocation (Step 3) happens before any data operation; a half-deleted account is never usable (S1/S2 make this ordering mandatory).
3. **Steps are state-achieving, not action-performing.** Every operation is expressed as "make invariant X true" (e.g., `deleteMany`, `updateMany(where: not-yet-done)`), so re-running after a crash **converges instead of duplicating** — there is no "restart from scratch" and no partial double-application.
4. **No step depends on unverified output of a previous step** without the ledger recording it first.

### Checkpoint ledger (📐 — new infrastructure; none exists today, S6)

One `DeletionJob` record per attempt: `jobId`, `userId`, state, `requestedAt`, `linkIssuedAt`, `redeemedAt`, plus one entry per ledger row above: `{step, status: pending|running|done|failed, attempts, lastError, verifiedAt}`.

Execution loop (📐):

1. Take the next `pending` step (respecting dependencies, e.g., moderation hold before destructive steps).
2. Mark `running`; execute the state-achieving operation.
3. Run the step's **verification query**; only a passing check marks `done`.
4. Failure → `failed` with `lastError`; retry with exponential backoff (PROPOSED: 5 attempts).
5. Exhausted retries → job state `failed`; **operator alert fires** (🔧 today: manual monitoring; 📐 alerting in Stage B).

### Failure modes and recovery

| Failure | Detection | Response | Member impact |
|---|---|---|---|
| Email delivery failure (Step 2) | SendGrid error | Job stays `email_pending`; backoff retry; member may re-request with fresh auth | No data changed; can restart |
| Link expired unused | TTL at redemption | Job expires; nothing ran; restart requires fresh auth | None |
| Transient DB error mid-step | Operation throws | Step `failed` → backoff retry; **resume from checkpoint**, not restart | None visible (account already inert) |
| Crash / deploy between steps | Job reloaded | Ledger-driven resume: next `pending`/`failed` step; all prior `done` steps skipped | None visible |
| Verification mismatch (operation "succeeded" but invariant false) | Verification query fails | Step retried; if persistent → job `failed` + operator review — **never blindly marked done** (D8: verified completion only) | Account inert; completion email delayed |
| Moderation hold screening misses its window | Hold expiry timer | Conservative default: incident-specific evidence auto-isolated with 30-day purge timer; deletion proceeds (founder to confirm) | Completion delayed by ≤2 business days in the worst case |
| Ledger store unavailable | Write fails | Job cannot transition — operations halt (fail-closed for the ledger, even though the rate limiter fails open) | Account inert; job resumes when store returns |

### Why this satisfies D8

"Complete requires verification of every required active-system operation" (D8) maps directly: completion (`completed` state) is **defined** as "every ledger row is `done` with a passing verification query, and the final sweep re-passes all invariants." The receipt email is generated from the ledger. No click, flag, or accepted-request event ever counts as completion.

### Operator runbook (🔧 manual until Stage B)

On a `failed` job alert: (1) read the ledger — locate `failed` steps and `lastError`; (2) classify transient vs. data-integrity; (3) transient → trigger resume; integrity → investigate manually, correct, then resume; (4) all steps `done` → trigger verification sweep and completion. Every operator action is itself appended to the ledger.

---

## Moderation-Retention Timing (D7)

The PO asked specifically about the timing of the moderation-retention windows. Two distinct windows must not be conflated:

- **Window A — preliminary screening hold (max 2 business days):** the time moderation gets to screen incident-specific evidence **before** irreversible destruction runs.
- **Window B — investigative retention (max 30 days):** how long qualifying evidence may be kept **after** the account is deleted.

### Anchor options — ✅ SETTLED BY THE ESSAY (cross-checked 2026-11-25)

The earlier draft of this document recommended A2 (link redemption) + B1 (evidence isolation) with an isolate-all failsafe. A paragraph-level cross-check against the founder's approved essay (*What the Room Remembers*, Appendix A) shows the policy is already decided, and that recommendation is **withdrawn as inconsistent with the approved decisions**:

| Window | Anchor — per the essay | Detail |
|---|---|---|
| A (preliminary hold, max 2 business days) | **Verified account deletion** | Expires 11:59 p.m. Pacific on the **second business day following verified account deletion; the deletion date itself is not counted**. Monday–Friday, excluding observed U.S. federal holidays, `America/Los_Angeles`. **Unqualified holds expire** — a submitted report earns the preliminary look and nothing more. |
| B (investigative retention, max 30 calendar days) | **Verified deletion** | "Maximum 30 calendar days from verified deletion, **inclusive of the preliminary period**." Earlier erasure when no legitimate purpose remains; automatic deletion of the default copy at expiration. |

### Approved design (per the essay; no founder confirmation pending)

1. **Screening trigger:** the incident evidence is set aside automatically while deletion proceeds; the hold is incident-scoped and never preserves the full account. Accounts **without** pending reports skip the hold entirely: no added delay.
2. **Screening outcome:** evidence qualifies (credible safety concern, or credible and serious suspected ToS violation; minor violations alone do not qualify) → a designated reviewer records identity, timestamp, and specific justification; the record is a preliminary finding establishing no misconduct. Evidence does not qualify or goes unreviewed → **the exceptional copy expires on schedule**; deletion proceeds.
3. **Window B:** isolated evidence self-purges at day 30 from verified deletion (preliminary days counted inside), with a verified purge event in the ledger. Extensions only as documented lawful exceptions (D7), requiring human sign-off (🔧).
4. **Open engineering item (essay Appendix B, "Retention-clock boundary"):** define the treatment of qualifying evidence **between deletion authorization and verified completion** — retry/failure states, audit timestamps, and the approved expiry boundaries — without letting processing failures create an indefinite hold or defeat the investigation safeguards. This document owns that definition (see Step 4 and the failure-mode table below).

### Edge cases

- **Cancellation before redemption:** hold never started; nothing isolated; nothing destroyed (job `cancelled`).
- **Reports filed after departure (D7 allows them):** accepted against the "Deleted member" tombstone. They can draw only on evidence isolated under Window B — otherwise the report is recorded with the limitation noted. This is a **documented limitation**, per the essay's no-blanket-claims principle.
- **Late DM reports:** same rule — DMs are retained by recipients (D5), so reports against a deleted member's DMs can proceed only via isolated evidence or recipient-side cooperation; never via the deleted account's records.
- **Business-day math edge:** verified deletion at 16:59 vs 17:01 Pacific on a Friday before a federal-holiday Monday — the screening window is computed in `America/Los_Angeles` with the holiday calendar and the deletion date itself is not counted; test fixtures (Deliverable 5) must include exactly this case.
- **Restored backups (D7/backup interplay):** deletion must be replayed against restored backups before restored data becomes available to ordinary application use — blocked on the backup questionnaire (Deliverable 1, infra).

---

## Cancellation Semantics

- Allowed **only** in `requested` and `email_pending` (D2: "until a valid link is used, the member may cancel").
- Cancellation in `email_pending` also invalidates the outstanding link (the marker is cleared/overwritten).
- Cancellation changes nothing else — no data operation has run. The job ledger records the cancellation as an auditable event.
- After redemption: no cancellation, no recovery, no reactivation (D1). This is stated at disclosure time (Step 1) so the member decides with full information.

---

## Completion Evidence (D8)

A deletion is **complete** iff:

1. Every ledger row is `done` with a passing verification query (per-step verification + final sweep).
2. The receipt email was dispatched (delivery status recorded).
3. The username reservation exists; the old profile URL renders "Deleted member."
4. The ledger itself is preserved as the completion record.

The receipt states: what was removed; what remains and why (surviving "Deleted member" contributions with aggregate votes; any isolated evidence and its purge date; TermsAcceptance/VoteLog outcome per legal decision; that backup copies expire on the infra retention schedule — per the founder's backup answer, not a universal instantaneous erasure claim). Essay principle: live-system verified completion is **separate** from later restricted backup/processor expiration, and the receipt says so.

---

## Preflight Checks

Before a job may be accepted: authenticated session (target from context only); account `active` and not in an existing job; issuance rate limits pass; pending-report scan executable (🔧 manual until D7 restored); Solid association enumerable; SendGrid reachable.

---

## Implementation Status Summary

| Step | Status |
|---|---|
| 0 Preflight | 🔧 partial (rate limiter ✅ exists; report scan 🔧 manual; job store 📐) |
| 1 Fresh auth + disclosure | 📐 (nothing exists) |
| 2 Email link | 📐 (pattern precedent ✅: password reset) |
| 3 Access revocation | 📐 (login enforcement ✅; context enforcement ❌ F1; `disabled` write path ❌ F2; WS disconnect ❌ F4) |
| 4 Moderation hold | 🔧 manual today; `UserReport` write path ❌ (must be restored); 📐 Stage B |
| 5 Per-domain operations | 📐 (individual content deletes ✅ exist but are per-item, not bulk) |
| 6 Verification sweep | 📐 (no audit infrastructure ❌ F3) |
| 7 Receipt email | 📐 (SendGrid ✅) |
| 8 Terminal state | 📐 (username reservation ❌; tombstone design open) |

---

## Open Decisions Feeding Stage B

| # | Decision | Owner | Blocking |
|---|---|---|---|
| O1 | TermsAcceptance: retain-disassociated vs. delete (Art. 6(1)(c) confirmed?) | Legal | Ledger rows 18; receipt copy |
| O2 | VoteLog: delete (recommended) vs. retain-disassociated | Legal | Ledger row 19 |
| O3 | User record: hard delete vs. minimal tombstone; "Deleted member" sentinel vs. nullable relations | Founder + Stage B schema design | Ledger rows 2, 7–10, 24 |
| O4 | Roster: backfill prerequisite vs. retire-after-UI-weaning; legacy production data check | Founder | Ledger row 5 |
| O5 | UserReputation/`conductScore`: delete + retire calculation vs. keep | Founder | Ledger row 17 |
| O6 | ~~D7 anchors~~ ✅ settled by essay (2026-11-25): verified-deletion anchors, unqualified holds expire; remainder = retention-clock boundary between authorization and verified completion (engineering, this doc) | — | Step 4 timing |
| O7 | Backup schedules and deletion-replay policy | Founder/infra | Receipt copy; Deliverable 4 |
