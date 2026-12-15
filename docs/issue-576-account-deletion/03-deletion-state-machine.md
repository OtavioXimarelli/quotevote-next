# Stage A — Deliverable 3: Conditional Deletion State Machine / Runbook

**Issue:** [#576 Document and Validate a Verified Account Deletion Runbook](https://github.com/QuoteVote/quotevote-next/issues/576)
**Sub-issue:** [#819 Document the Account Deletion Operator Runbook](https://github.com/QuoteVote/quotevote-next/issues/819)
**Date:** 2026-11-24 (revised 2026-12-14 during #818 review reconciliation)
**Source baseline:** `upstream/main` 2026-12-14 at `0ae2d2df`, plus this branch's explicitly marked prerequisite hardening
**Status:** Preliminary Stage A design; #819 review pending (no production mutation)

**Constraints:**
- This is a **design document**. It contains **no executable production commands**.
- Every step is marked: ✅ implemented · 🔧 manual (operator procedure) · 📐 proposed (Stage B implementation).
- D8 governs fulfillment: “complete” requires verification of every required active-system operation and appropriate retained-record outcome. A button click, closed session, soft-delete flag, or request-accepted event is **insufficient**.
- D1 governs lifecycle: member-facing states are **active** or **permanently deleted**; deletion is irreversible; there is no self-service recovery period.
- D7 evidence screening runs **in parallel** with ordinary deletion. An incident-specific evidence hold never pauses unrelated deletion work.
- Receipt delivery is independent of verified deletion completion.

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
| `deletion in progress` (internal) | Account is blocked from sign-in and ordinary use while the job runs. **Not** a voluntary pause or recovery state. |
| `permanently deleted` | No sign-in. Old profile URLs resolve to “Deleted member.” Username reserved. Receipt delivery is attempted afterward and may still be retrying if it failed. |

The member never manages intermediate job states; they see request accepted → email authorization → done or cancelled. A delivery failure does not make a verified deletion incomplete.

---

## State Machine

### Account/job track

```
requested ── link issued ──▶ email_pending ── explicit atomic redemption ──▶ verified
    │                            │                                      │
    │                            ├─ cancel/expiry ─▶ no data deletion   ▼
    └─ cancel ─▶ cancelled                         in_progress ──▶ completed
                                                      │  ▲               │
                                                      ▼  │ resume        ▼
                                                    failed ────────▶ operator
                                                                         alert

completed ── independent receipt job ──▶ receipt_pending ──▶ sent
                                             │
                                             └─▶ delivery_failed / retry

Mail-preview GET: no redemption, no token consumption, no data change.
```

| State | Entry condition | Exit conditions | Cancellable |
|---|---|---|---|
| `requested` | Actual current-password presentation + disclosure accepted (📐) | Link issued → `email_pending`; cancel | ✅ |
| `email_pending` | Current token generation stored; delivery pending or attempted (📐) | Atomic redemption → `verified`; expiry/cancel | ✅ |
| `verified` | Token consumed and `deletion_in_progress` committed atomically (📐) | Start per-domain work immediately → `in_progress` | ❌ |
| `in_progress` | Ledger-driven ordinary deletion and parallel evidence processing (📐) | All required outcomes verified → `completed`; failure → `failed` | ❌ |
| `failed` | Step/verification failure after retries (📐) | Operator resume → `in_progress`; never → `active` | ❌ |
| `completed` | Final sweep and retained-record outcomes verified (📐) | Terminal for deletion; independent receipt job starts | — |
| `cancelled` | Conditional cancellation before redemption (📐) | Terminal; token invalidated; nothing deleted | — |

### Parallel D7 evidence track

```
pending incident report
        │ isolate minimum incident evidence only
        ▼
evidence_screening ──────────────── ordinary account deletion continues
        │
        ├─ unqualified or unreviewed by preliminary deadline ─▶ purge_verified
        │
        └─ authorized, documented qualification ─▶ investigative_retention
                                                     │ early case close / day-30 cap
                                                     ▼
                                                purge_verified

Retention beyond day 30 requires a separately documented lawful exception,
narrow scope, authorized review, and its own termination rule.
```

---

## Runbook Steps

### Step 0 — Preflight checks 🔧/📐

Before any job is accepted (all 📐 except where noted):

1. Session is authenticated; target account resolved **only** from `context.userId` (never client-supplied).
2. Account is `active` and has no existing deletion job. Moderation `disabled` is not reused as a deletion marker.
3. Current email ownership is verified. This branch sets `emailVerified` after address-bound invite completion and clears it on email change, but the flag alone is insufficient for legacy/provenance-unknown accounts and addresses changed before that hardening; those still need a verification challenge (Deliverable 2 §1.3).
4. Pending-report scan is available. `reportUser` now has a runtime write path (`userResolver.ts:1225-1313` ✅); the D7 isolation/screening/purge workflow is still 📐.
5. Deletion issuance rate limits and fail-closed/degraded-mode policy are available.
6. Legacy `SolidConnection` records (if any) remain a Deliverable 1 production-data question. The Solid runtime/model were removed in #908, so no live disconnect preflight exists; Solid is deferred to v2.1.

### Step 1 — Fresh authentication + consequence disclosure 📐

- Require `currentPassword` in the deletion request and compare it with the stored hash using the `confirmCurrentPassword` pattern (`userResolver.ts:159-189`). Access-token renewal is not credential presentation.
- Present what is removed, what survives (“Deleted member” contributions, aggregate votes, recipient-held DMs, retained-evidence exceptions, backup expiry), irreversibility, and the absence of a recovery period.
- Record disclosure version and explicit confirmation in a reliably persisted job record before sending a link.
- Offer the member the opportunity to delete eligible contributions before closing the account (D2).

### Step 2 — Email authorization link 📐

- Send a single-use, account/action-bound token to the **currently verified** address, expiring after 30 minutes.
- Store a server-side job/token generation and only a keyed hash or equivalent verifier. JWT claims may include `account_deletion`, `jobId`, `userId`, `generation`, and `jti`; the DB record decides currency and redemption.
- Resend repeats Step 1 and atomically increments generation/replaces the token hash. Timestamp-only `iat` comparison is not sufficient.
- Opening the link is a read-only confirmation-page load. Email scanners, previews, and crawlers must not consume it or authorize deletion.
- Delivery failure leaves the job `email_pending` with retry/backoff; no data has changed.

### Step 3 — Explicit redemption + access revocation 📐

On the member's explicit non-GET confirmation:

1. In one atomic conditional transition, verify token type, job/user binding, generation, token hash, expiry, and `state = email_pending`; consume the token and set `accountStatus = deletion_in_progress`. Exactly one concurrent request wins.
2. Persist the redemption and state transition in the deletion ledger in the same atomic unit, failing closed. There must be no “token used but account active” or “account blocked without ledger” partial state.
3. Close existing WebSocket connections and reject new HTTP/refresh/subscription authentication because only `active` accounts are usable.
4. Fence new member writes with the deletion job/status generation and drain or bound already-running operations before destructive work.
5. `enableUser` cannot reverse this state: it conditionally permits only `disabled → active`. Staff mutations cannot cancel or overwrite deletion.

The deletion token uses only its own verifier. `verifyToken` explicitly rejects it for ordinary GraphQL/WebSocket sessions, and it never authorizes `/auth/refresh`, password reset, invite signup, or export downloads.

### Step 4 — Parallel moderation-evidence processing (conditional) 📐/🔧

- If pending incident-specific reports exist, isolate only the minimum eligible evidence while Step 5 proceeds immediately.
- Authorized screening, qualification, lawful-exception approval, evidence access, and purge events use the D7 controls in Deliverable 2.
- If evidence is unqualified or unreviewed by the preliminary deadline, purge the exceptional copy absent separately documented lawful grounds. Do not convert a report automatically into a 30-day hold.
- If there are no pending reports, no evidence track is created and no delay is added.

### Step 5 — Per-domain ordinary deletion 📐

Execute the checkpoint ledger below. Each operation is state-achieving and idempotent. D7 evidence isolation/retention is a parallel exception track, not a prerequisite for unrelated operations.

### Step 6 — Verification sweep 📐

- Re-run every ledger verification query as a final pass; all required invariants must hold simultaneously.
- Cross-store checks: contributions display “Deleted member” (D3); aggregate vote totals unchanged (D3); DM rooms read-only (D5); deleted-post chats read-only (D4); social edges removed (D6); username reserved; no query path reattaches the deleted identity (D9).
- Verify restricted-record outcomes: ordinary data removed, eligible evidence isolated with authorized expiry, unqualified evidence purged when due, and no indefinite undocumented hold.

### Step 7 — Terminal record + completed transition 📐

- User record: hard delete (with `username` moved to the reservation table, D9) or replace with a minimal tombstone — **open decision O3**.
- Preserve the job ledger as completion evidence, then handle it under the approved retention schedule.
- Transition to `completed` only after every required active-system operation and appropriate retained-record outcome passes verification. Receipt delivery is not part of this predicate.

### Step 8 — Independent completion receipt 📐

- Only after `completed`, start a separate `receipt_pending` job to the former verified address using minimized, justified post-deletion email processing.
- SendGrid content is assembled from verified ledger outcomes: what was removed, what remains and why, restricted-evidence expiry, and backup/processor limitations.
- Delivery success sets `receipt_status = sent`; failure sets/retains `delivery_failed` with retry/alert. Neither changes `deletion_status = completed` and neither restores data.

---

## Access-Revocation Ordering

Verified session findings force a specific ordering and a qualified guarantee:

1. **Revoke before cleanup:** a half-deleted account must not accept new work. `deletion_in_progress`, not moderation `disabled`, blocks future authentication while cleanup runs.
2. **Fence and drain before destructive steps:** current status hydration affects new requests only. An already-running resolver/export/subscription task is not cancelled by a later status write. Stage B must fence writes with job/status generation and drain or bound old work; otherwise “inert throughout” is not proven.
3. **Close sockets actively and reconcile failures:** the existing guard normally rechecks every 60 seconds but leaves a connection open when account lookup fails (`wsSession.ts:65-76`). Redemption must actively close the member's sockets and define fail-closed or equivalent revocation reconciliation so repeated lookup errors cannot leave indefinite access.
4. **Remove the user record last:** context hydration requires the user row (`context.ts:39-69`), but early removal would complicate dependent cleanup and verification. Blocking first and terminal record handling last keeps retries resumable.
5. **Do not overclaim current behavior:** existing `disabled` enforcement is a useful precedent, not proof that deletion revocation, in-flight fencing, or absolute WebSocket termination is implemented.

---

## Per-Domain Operation Ledger

Each row describes the desired state, safe retry semantics, and verification. All operations are 📐 unless marked. Legacy models (⚠️) need the relevant founder/inventory decision before inclusion.

| # | Domain | Operation (state-achieving) | Idempotency | Verification |
|---|---|---|---|---|
| 1 | Credentials/sessions | `deletion_in_progress` + non-active auth denial + active socket close + write fence/drain | conditional transition; re-run no-op | sign-in/refresh/context/WS denied; no pre-redemption write can commit |
| 2 | User profile | Clear PII fields (email, name, bio, location, website, companyName, avatar) — exact form O3 | re-run no-op | no PII fields remain except separately justified receipt/evidence records |
| 3 | BuddyRelationship | Remove incoming/outgoing rows; cancel pending | `deleteMany` by OR | count = 0 |
| 4 | UserBlock | Remove rows on either side | `deleteMany` | count = 0 |
| 5 | Roster ⚠️ | Remove user's rows or complete prerequisite backfill (O4) | `deleteMany` | count = 0; no stale UI/API result |
| 6 | Denormalized social graph | Remove user from `followingIds`/`followerIds`/`blockedUserIds` | array pull | no occurrence |
| 7 | Post | Attribution → “Deleted member”; aggregate counts untouched | conditional `updateMany` | no original identity; totals preserved |
| 8 | Comment, Quote | Attribution → “Deleted member” | same | same |
| 9 | Votes | Sever voter-to-account attribution without a stable deleted-voter pseudonym | per D3 schema decision | no reconstructable history; unwithdrawn totals preserved |
| 10 | Message | Attribution → “Deleted member”; recipient history retained | `updateMany` | messages render neutral attribution |
| 11 | MessageRoom | DM rooms read-only; remove departed participant access; sanitize `lastSeenMessages` | flag + array pull | sends rejected in mutation/subscription paths |
| 12 | Message receipts | Remove user from `readBy`/`readByDetailed`/`deliveredTo` as policy requires | array pull | no occurrence; #876 visibility change does not replace storage cleanup |
| 13 | Deleted-post chat | Rooms of posts this user deleted become read-only | flag | new engagement rejected; own old-message deletion/vote withdrawal still follows D4 |
| 14 | Notifications | Delete or disassociate rows for/by user | delete/update | no prohibited identity/content preview remains |
| 15 | Activity | Delete or disassociate rows | delete/update | no prohibited identity reference remains |
| 16 | Presence / Typing | Hard-delete rows | `deleteMany` | count = 0 |
| 17 | UserReputation ⚠️ | Delete stored rows and retire on-the-fly calculation, or retain per O5 | per decision | required score/record outcome verified |
| 18 | TermsAcceptance | Retain-disassociated or delete — legal decision O1 | per decision | outcome documented in receipt |
| 19 | VoteLog ⚠️ | Delete (recommended) or retain-disassociated — O2 | per decision | required outcome verified |
| 20 | UserInvite | Disassociate `invitedById`; handle pending invites | `updateMany` | no live invite references identity |
| 21 | BotReport | Apply incident-specific D7 screening; process non-held rows | per D7 | retained/purged outcome verified |
| 22 | UserReport | Runtime write path exists ✅; add incident binding, restricted isolation, qualification, and purge 📐 | per D7 | only eligible evidence retained; expiry/audit verified |
| 23 | Legacy SolidConnection ⚠️ | No live v2.0 disconnect; inventory any legacy rows and apply approved outcome | per inventory decision | production presence verified by authorized inventory; no unsupported absence claim |
| 24 | UserRecord / identifiers | Reserve username; release email only for fresh-verified new identity; old URLs inert | insert-once reservation | username rejected for reuse; no historic reattachment |
| 25 | Legacy DirectMessage ⚠️ | Confirm authorized production inventory, then apply approved schema/data outcome | n/a | empty/dropped/retained outcome explicitly verified |

Prisma-relation constraint (📋): required relations on Post/Comment/Quote/Vote/Message/etc. mean “Deleted member” attribution requires either a sentinel or nullable relations — an explicit O3 schema decision, not a runtime-only change.

---

## Partial-Deletion Failure Design

### Invariants

1. **Forward-only after redemption.** No step can un-delete, reactivate, or cancel.
2. **No new member work after redemption.** Status enforcement blocks new requests; fencing/draining addresses old work before destructive operations.
3. **State-achieving operations.** Re-running converges instead of duplicating effects; there is no blind restart from scratch.
4. **Reliable ledger dependency.** No operation or completion transition is treated as done without persisted verification evidence.
5. **Ordinary deletion continues during evidence screening.** Only the isolated incident copy follows the D7 exception track.

### Checkpoint ledger (📐 — new infrastructure)

One `DeletionJob` per attempt: `jobId`, `userId`, state, disclosure version, current-email verification evidence, token generation/hash metadata (never raw token), `requestedAt`, `expiresAt`, `redeemedAt`, plus per-operation `{step, status, attempts, lastError, verifiedAt, verificationEvidence}`. Receipt status is a separate record/field, never part of deletion completion.

Execution loop (📐):

1. Claim the next `pending` ordinary-deletion step while any D7 evidence track proceeds independently.
2. Mark `running`; execute the state-achieving operation under the job/status fence.
3. Run its verification query; only a passing persisted result marks `done`.
4. Failure → `failed` with sanitized `lastError`; retry with exponential backoff (PROPOSED: 5 attempts).
5. Exhausted retries → job `failed` plus operator alert; account remains inaccessible and no completion receipt is sent as a success receipt.

### Failure modes and recovery

| Failure | Detection | Required response | Member impact |
|---|---|---|---|
| Email delivery failure before redemption | SendGrid error | Stay `email_pending`; retry/backoff; resend needs fresh password and rotates generation | No data changed |
| Link expired / scanner opened link | TTL / read-only GET | Expire unused job or leave valid for explicit member redemption; no deletion on GET | No data changed |
| Redemption racing cancellation or resend | Conditional state/generation write count ≠ 1 | Only one legal transition wins; the loser performs no mutation. After redemption, neither cancellation nor resend can commit | Deterministic single outcome |
| Two resends race | Job/generation serialization or stale-generation rejection | Serialize accepted resends so each receives a distinct generation/hash; only the latest committed generation is valid. A stale request is rejected or retried with fresh auth | Earlier links invalid; no ambiguous current token |
| DB/ledger failure during redemption | Transaction/conditional write failure | Roll back/no commit; never leave token consumed with account active or account blocked without ledger | Still cancellable if redemption did not commit |
| Running operation predates redemption | Fence/generation check or drain timeout | Prevent late commit; alert if drain bound exceeded; do not proceed destructively until safe | Account blocked; cleanup delayed safely |
| WS status lookup repeatedly fails | Guard error/reconciliation check | Active close plus fail-closed or equivalent revocation reconciliation; do not claim ≤60 s termination | No indefinite socket access |
| Transient DB error mid-step | Operation throws | Retry from checkpoint; account remains `deletion_in_progress` | No recovery/reactivation |
| Crash/deploy between steps | Job reload | Ledger-driven resume; verified `done` steps skipped | Account remains blocked |
| Verification mismatch | Verification query fails | Retry/operator review; never mark done on mutation success alone | Completion withheld |
| Evidence unreviewed at deadline | Preliminary expiry timer | Purge unqualified isolated copy absent separate lawful grounds; ordinary deletion was never paused | No automatic 30-day hold |
| Ledger store unavailable | Write fails | Halt associated transition fail-closed; resume when store returns | No unverified progress |
| Receipt delivery fails after completion | Provider error/bounce | Independent retry/alert and `receipt_status = delivery_failed`; deletion remains `completed` | No data restoration or false incompletion |

### Why this satisfies D8

`completed` is defined as every required ordinary operation and appropriate retained-record outcome having a passing persisted verification, plus the final sweep. Receipt content comes only from that evidence. No click, token consumption, status flag, email dispatch, or accepted-request event counts as completion.

### Operator runbook (🔧 manual until Stage B)

On a `failed` alert: read the ledger; locate failed verification; classify transient vs integrity/evidence issue; resume transient work; investigate integrity issues without reactivating the account; rerun the final sweep; transition to `completed` only when every predicate passes. Operator actions themselves are appended reliably to the restricted audit record.

---

## Moderation-Retention Timing (D7)

Two windows must not be conflated:

- **Window A — preliminary screening (max 2 business days):** authorized review of only isolated incident evidence while ordinary deletion continues.
- **Window B — investigative retention (max 30 calendar days):** retention of only affirmatively qualified evidence, inclusive of the preliminary period.

### Settled anchors and expiry policy

The earlier redemption/isolation anchor and isolate-all failsafe were withdrawn as inconsistent with approved policy:

| Window | Approved anchor | Required behavior |
|---|---|---|
| A | **Verified account deletion** | Expires 11:59 p.m. Pacific on the second business day following verified deletion, excluding that date; Monday–Friday excluding observed U.S. federal holidays; `America/Los_Angeles`, DST-aware |
| B | **Verified account deletion** | Maximum 30 calendar days inclusive of preliminary period; earlier erasure when necessity ends; automatic verified purge at the cap |

1. **Isolation:** only the reported item and strictly necessary context are set aside; unrelated deletion continues immediately.
2. **Qualification:** only a designated reviewer may document a credible safety concern or credible serious/material ToS violation. Record reviewer identity, timestamp, and specific justification; this is not a misconduct finding.
3. **No qualification:** unqualified or unreviewed evidence expires after Window A absent separately documented lawful grounds. A report alone never earns Window B.
4. **Window B:** qualified evidence self-purges by day 30, with earlier purge when justified necessity ends and a verified ledger event.
5. **Lawful exception:** retention beyond the default cap needs separate documented lawful grounds, narrow scope, authorized review, and its own termination rule.

### Unresolved retention-clock boundary — approval required

The treatment of qualifying evidence **between email authorization and verified completion** remains unresolved. Retry/failure states, audit timestamps, exact expiry boundaries, and processor copies must not silently extend a hold or redefine the approved verified-deletion clock. This document does **not** select a new trigger. Alternatives require founder/legal approval before implementation; the open boundary remains explicit in O6.

### Edge cases

- **Cancellation before redemption:** no irreversible deletion or evidence hold starts.
- **Reports after departure:** late reports do not restart the old clock or automatically authorize a new persistent copy. Review lawfully surviving recipient correspondence or isolated evidence under separate authorization.
- **Late DM reports:** recipient-retained history may support a lawful review without restoring erased account data; confidential/reporter and third-party protections still apply.
- **Business-day math:** test Friday/holiday/DST boundaries in `America/Los_Angeles`; deletion date is not counted.
- **Restored backups:** completed deletion and valid evidence-expiry outcomes must be replayed before restored data becomes available to ordinary application use.

---

## Cancellation Semantics

- Allowed only in `requested` and `email_pending`, and only for the authenticated job owner resolved from context/the server-side job — never a client-selected target ID.
- Cancellation is a conditional state transition that invalidates the current token generation. Redemption and cancellation cannot both succeed.
- Cancellation performs no data deletion and records an auditable event.
- After redemption commits: no cancellation, recovery, `enableUser` reactivation, or staff overwrite (D1). This consequence is disclosed before issuance.

---

## Completion Evidence (D8)

A deletion is **complete** iff:

1. Every required ordinary ledger row is `done` with passing verification and the final sweep passes.
2. Every retained-record outcome is appropriate and verified: eligible evidence has authorized scope/expiry; unqualified evidence is purged when due; no undocumented indefinite hold exists.
3. Username reservation and inert historical references satisfy D9.
4. The reliable ledger preserves the completion evidence.

**Not a completion condition:** receipt dispatch or delivery. After completion, an independent receipt job states what was removed; surviving “Deleted member” contributions and aggregate votes; independent quotations; recipient-held DMs; lawful restricted evidence and purge timing; TermsAcceptance/VoteLog outcomes per legal decision; and backup/processor limitations without claiming universal instantaneous erasure.

---

## Preflight Checks

Before a job may be accepted: authenticated context identity; direct current-password presentation; account `active` with no deletion job; current email verified; disclosure recorded; issuance limits available; pending-report scan executable; reliable job/token/ledger storage available. Legacy `SolidConnection` inventory remains separate; SendGrid delivery is retried without treating the link as redeemed.

---

## Implementation Status Summary

| Step | Status |
|---|---|
| 0 Preflight | 📐 partial: report creation ✅; invite/email-change flag maintenance ✅; legacy/new-address challenge ❌; job/token store ❌; D7 evidence workflow ❌ |
| 1 Fresh auth + disclosure | 📐 current-password primitive ✅; deletion request/disclosure ❌ |
| 2 Email link | 📐 reset/invite precedents ✅; deletion generation/hash/scanner-safe flow ❌ |
| 3 Access revocation | 📐 non-active request gates, distinct deletion enum, and conditional staff writes ✅; redemption into the state ❌; active socket close ❌; fail-closed/reconciled lookup behavior ❌; in-flight fencing/draining ❌ |
| 4 Parallel evidence processing | 📐 report model/write path ✅; isolation, authorization, qualification, expiry, and audit ❌ |
| 5 Per-domain operations | 📐 individual content operations exist; account-wide idempotent workflow ❌ |
| 6 Verification sweep | 📐 reliable deletion ledger and final verification ❌ |
| 7 Terminal/completed | 📐 O3 schema decision and username reservation ❌; receipt independent of completion |
| 8 Receipt | 📐 SendGrid ✅; post-completion receipt job/status ❌ |

---

## Open Decisions Feeding Stage B

| # | Decision | Owner | Blocking |
|---|---|---|---|
| O1 | TermsAcceptance: retain-disassociated vs delete | Legal | Ledger row 18; receipt copy |
| O2 | VoteLog: delete (recommended) vs retain-disassociated | Legal | Ledger row 19 |
| O3 | User record/tombstone; “Deleted member” sentinel vs nullable relations | Founder + Stage B schema design | Rows 2, 7–10, 24 |
| O4 | Roster prerequisite and legacy production-data outcome | Founder | Row 5 |
| O5 | UserReputation/`conductScore` outcome | Founder | Row 17 |
| O6 | **Unresolved retention-clock boundary** between authorization and verified completion; anchors themselves are settled | Founder/legal + engineering proposal | Evidence expiry design; no silent trigger selection |
| O7 | Backup schedules, processor copies, and deletion-replay policy | Founder/infra | Receipt copy; Deliverable 4 |
| O8 | Receipt-destination minimization and retention after account erasure | Founder/legal + infra | Step 8; D8 post-deletion email processing |
