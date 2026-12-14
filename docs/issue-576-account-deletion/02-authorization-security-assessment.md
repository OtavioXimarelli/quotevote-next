# Stage A — Deliverable 2: Authorization/Security Assessment

**Issue:** [#576 Document and Validate a Verified Account Deletion Runbook](https://github.com/QuoteVote/quotevote-next/issues/576) — Stage A workstream deliverable 2
**Sub-issue:** [#818 Assess Account Deletion Authorization and Security](https://github.com/QuoteVote/quotevote-next/issues/818) (Stage A split, November 2026)
**Branch:** `issue-818-authorization-security` (forked from `issue-576-account-deletion-audit`; merged with `main` 2026-12-04 at `496d1043`)
**Source baseline:** `upstream/main` 2026-12-10 at `4eeaf06f`, including #876 and #877
**Date:** 2026-11-24 (revised 2026-12-10 after the #818 review)
**Status:** Stage A documentation (no production mutation)

**Scope note (PO, 2026-11-24):** this document is the D2 technical review. It specifies what exists (verified, with citations), what is missing, and proposed requirements for Stage B. Stage A is documentation only; Stage B implementation (Steps 1-3 of the checklist) has now begun in the same branch, with the remaining items still proposed.

**Revalidation note (2026-12-04):** the original assessment was verified against the pre-#835 baseline. Security-relevant merges closed several findings: **#835** (disabled-account enforcement and staff controls), **#845** (current-password checks and password-fingerprint invalidation), **#834** (Solid API-surface removal), and **#858** (email-address redaction in logs). Resolved findings remain struck rather than deleted, preserving the correction trail.

**Review reconciliation (2026-12-10):** this revision addresses all eight #818 review points and the follow-up review. It distinguishes actual password presentation from token renewal, replaces timestamp-only token invalidation with an atomic design, separates deletion from moderation disablement, assesses email verification, ledger reliability, D7 evidence permissions, and data access/portability. It also corrects the admin-ownership overstatement, attributes the reset race guard to #823/#828, accounts for #876/#877, and records the December 7 decision to defer Solid until v2.1. This is **source-code review only**: no production database was inspected and no synthetic deletion-flow tests were executed (in-branch unit tests cover the implemented Steps 1-3 gates). Production data, deployment configuration, legacy `SolidConnection` records, and real email-provider behavior remain unverified.

---

## Table of Contents

1. [Verified Current-State Architecture](#verified-current-state-architecture)
2. [D2 Requirement-by-Requirement Assessment](#d2-requirement-by-requirement-assessment)
3. [Security Findings](#security-findings)
4. [What Exists to Build On](#what-exists-to-build-on)
5. [Proposed D2 Technical Requirements (PROPOSED)](#proposed-d2-technical-requirements-proposed)
6. [Review Details: Tokens, Revocation, Email and Completion](#review-details-tokens-revocation-email-and-completion)
7. [D7 Restricted-Evidence Authorization Assessment](#d7-restricted-evidence-authorization-assessment)
8. [Data Access and Portability Assessment](#data-access-and-portability-assessment)
9. [Manual and Exceptional Paths](#manual-and-exceptional-paths)
10. [Follow-up Issue Candidates](#follow-up-issue-candidates)
11. [Evidence Index](#evidence-index)

---

## Verified Current-State Architecture

### 1.1 Authentication — stateless JWT, no session store

- **Login** (`app/data/utils/authentication.ts`): signs an **access token JWT, 15-minute TTL** (`authentication.ts:258-295`) with payload `{email, username, userId, admin}` (`:288-293`), plus a **refresh token, 7-day TTL** (`:375-402`).
- **REST routes:** `POST /auth/register`, `/auth/login`, `/auth/refresh` (`app/server.ts:76-79`). Tokens are returned as JSON bodies. **No cookies are ever set.**
- **Refresh is not fresh authentication.** It verifies the refresh JWT, re-checks user existence, `accountStatus`, and the password fingerprint, then issues a new access token (`authentication.ts:421-467`). It never asks for or compares the member's password. Access-token age and refresh-token age therefore cannot prove recent credential presentation.
- **Actual credential presentation precedent:** `confirmCurrentPassword` compares a supplied current password with the stored bcrypt hash and is rate-limited 10/hour (`userResolver.ts:159-189`). Email/password changes call it at `userResolver.ts:868-880`.
- **Per-request auth (GraphQL context):** Bearer token verified for signature/expiry, then the user is hydrated from MongoDB (`context.ts:39-69,115-153`). `verifyToken` rejects invite, reset, and refresh token types (`authentication.ts:481-501`). Disabled users are treated as signed out (`context.ts:124-126`).
- **WebSocket subscriptions:** `onSubscribe` checks auth, disabled status, and Terms (`subscriptions.ts:51-137`). Room authorization is enforced separately by `assertRoomSubscriptionAccess` for message and typing subscriptions (`subscriptionResolver.ts:37-50,123-128,182-187`). `watchSession` rechecks account status every 60 seconds (`wsSession.ts:25,65-77`).
- **Public-operation gate:** parse-based `requireAuth` allowlist (`requireAuth.ts:15-40,108-146`). A mutation-side `requireAuthMiddleware` exists (`:157-176`) but is not wired into `server.ts`.
- **Secrets:** `JWT_SECRET`; a development fallback exists and production startup must assert a real secret (`authentication.ts:16-27`).

**Revocation verdict (qualified):** there is no token blacklist, token version, or session table. For a **new HTTP request**, disabled-account hydration prevents authenticated use immediately. Refresh rejects a disabled account. WebSocket closure is normally within 60 seconds, **but only when the account lookup succeeds**: `watchSession` logs a lookup error and leaves the connection open (`wsSession.ts:65-76`). Already-running HTTP resolvers and subscription work are not cancelled by a later status change. User-record removal stops future hydration, but likewise does not abort work already in flight.

### 1.2 Authorization — ownership checks with bounded admin overrides

- Standard guard: `requireUserId(context)` throws `UNAUTHENTICATED` (`messageWrites.ts:25-34`).
- `deletePost` permits the author or a staff-authorized removal (`postsResolver.ts:517-558`). Admins may remove any post; moderators only posts reported by someone else whose author is not staff; staff removals write `content_removed` rows.
- **Admin override is broad, not universal.** `requireRole` lets admins pass role checks (`requireRole.ts:23-27`), but exceptions remain: admins changing another user through `updateUser` may only toggle `contributorBadge` (`userResolver.ts:734-768`), `updateUserAvatar` requires actor = target (`:974-981`), and public post-chat `deleteMessage` is **author-only with no admin branch** (`chatResolver.ts:430-455`).
- Spoofed-author rejection exists: `addPost` derives authorship from authenticated context rather than trusting a client author ID.

### 1.3 Email transport and verification lifecycle

- Sender: `app/data/utils/send-grid-mail.ts` (`@sendgrid/mail`), configured by `SENDGRID_API_KEY` / `SENDGRID_SENDER_EMAIL`.
- Active send sites include access-request confirmation, admin invite decisions, member invites, investor contact, and password reset. Password reset uses a 1-hour, reset-only JWT with a password fingerprint (`authentication.ts:106-178`; `userResolver.ts:595-661`). Member invite links are bound to a pending invite ID and matching email (`memberInvite.ts:20-34`; `authentication.ts:39-68`), and are not returned by production resolvers.
- **(#858 / #854, verified)** recipient addresses are redacted from SendGrid logs and provider errors (`send-grid-mail.ts:95-125,225-267`). Historical log entries and provider-side retention are separate, unverified retention questions.
- **`emailVerified` does not establish current-address ownership.** Prisma and Mongoose default it to `false` (`prisma/schema/user.prisma:24-26`; `app/data/models/User.ts:25`). Instance-created admins are explicitly set `true` (`instanceSetup.ts:58-67`). Step 3 (implemented): `completeSignup` now sets `emailVerified: true` (`userInviteResolver.ts:926-928`) and `updateUser` clears it on email change (`userResolver.ts:888`). Legacy/changed addresses still require a verification challenge; no bulk-verify was performed.
- Conclusion: neither `emailVerified === true` nor a successful password check proves ownership of the **current** address for legacy, invited, or subsequently changed accounts. Production flag distribution is unverified and must not be inferred from the schema.

### 1.4 Rate limiting — MongoDB-backed, restart-surviving

- `rateLimiter.ts` uses an atomic `findAndModify` upsert per `${userId}:${action}` key with TTL expiry. It is cross-instance/restart-safe but **fails open on database error** (`rateLimiter.ts:86-115`).
- Existing limits cover messages, invites, contact/access requests, password reset, votes, tags, current-password checks, and avatar saves. Password reset applies its per-IP limit only when Express trusts the platform proxy (`userResolver.ts:607-627`).
- The contact/access-request trust-proxy defect tracked as **#892** was resolved by **#911** (the guarded pattern now applies); it is not carried as #818 implementation work. Deletion issuance must use the guarded pattern and decide explicitly whether its security-sensitive limiter fails closed.

### 1.5 CSRF / CORS

- No CSRF middleware. Classic CSRF is largely moot for Bearer-header authentication because browsers do not attach the token automatically. CORS is single-origin with credentials (`server.ts:60-65`).
- Email links are different: mail scanners and previews can issue GET requests automatically. A GET that merely opens a confirmation page must therefore **not** authorize deletion or consume the token. Final authorization requires an explicit user action through a non-GET endpoint.

### 1.6 Staff gating — three-role system

- Roles are DB-loaded `User` flags: `isAdmin`, `isModerator`, `isInviteApprover`. `requireRole`/`hasRole` never trusts token role claims; admins pass role checks (`requireRole.ts:11-45`).
- Admin-only: `users`, `setUserRoles`, `staffActions`, `updateFeaturedSlot`. Moderator-or-admin: `getUserReports` (`userResolver.ts:395-448`), `getBotReportedUsers` (`:450-478`), scoped post removal, `disableUser`/`enableUser` (`:1306-1372`). Invite-approver-or-admin: invite-request queues and decisions.
- There is no separate D7 evidence-qualification permission, restricted-evidence store, lawful-exception approval flow, or evidence-access audit API. A general moderator role is a possible Stage B prerequisite, not proof that D7 exists.

### 1.7 `accountStatus` enforcement and deletion-state boundary

- Baseline (pre-Step 1/2): Prisma allowed `active`, `disabled`, `suspended`, and `pending` (`prisma/schema/enums.prisma:3-8`); Mongoose listed only `active`/`disabled` (`app/data/models/User.ts:33-37`); runtime checks special-cased `disabled` (`authentication.ts:272-279,435-453`; `context.ts:124-126`; `subscriptions.ts:95-125`). Post-Step 1/2: the enum now also includes `deletion_in_progress` in both Prisma and Mongoose (`enums.prisma:8`; `User.ts:35`), and ordinary-session checks treat every present non-active status as unusable (`authentication.ts:284-289`; `context.ts:126-127`; `subscriptions.ts:105-111`).
- Step 1/2 (implemented): `disableUser` and `enableUser` now use conditional writes keyed on `accountStatus` so neither can overwrite or reverse `deletion_in_progress`; `enableUser` reactivates only a `disabled` account (`userResolver.ts:1306-1395`). The read-then-write race is closed by making the status part of the write predicate.
- **Required boundary (PROPOSED):** add a distinct internal `deletion_in_progress` state. Ordinary authenticated access must treat every status other than `active` as unusable; limited-purpose invite completion remains a separate non-session flow. `enableUser` must use a conditional `disabled → active` write and refuse deletion states; `disableUser` must refuse or conditionally handle deletion states without overwriting them. No moderator mutation may cancel or reopen a deletion job.

### 1.7a Terms-acceptance gate

- During material Terms reacceptance, a signed-in member who has not accepted may call only `termsStatus`/`acceptTerms` (`termsAcceptance.ts:18-20,39-77`; `context.ts:141-143`; `subscriptions.ts:107-113`). `TERMS_REACCEPTANCE` is currently dormant.
- This is a useful narrow-allowlist precedent, but its current two-operation list would block privacy rights. Data access, portability, erasure/deletion, cancellation, rights-request status, and manual support must remain available without accepting revised Terms. Accepting new Terms must never be a condition for exercising those rights.

### 1.8 Audit logging and D8 reliability

- `StaffAction` is an append-only, admin-readable audit model (`staffActions.ts:15-36`; `staffResolver.ts:94-120`; `prisma/schema/user.prisma:97-110`). It records staff roles, invite decisions, disable/enable, and content removal.
- Its writer deliberately **does not fail the associated mutation** when audit insertion fails (`staffActions.ts:1-9,23-35`). That availability choice is acceptable for the existing staff log only because the mutation has already succeeded; it does **not** meet D8's verified-completion requirement.
- No member-facing per-deletion job ledger exists. The deletion ledger must be fail-closed for state transitions, persist attempts and verification evidence, and make completion depend on verified outcomes. Receipt sending is a separate retryable operation after completion, not a completion condition.

### 1.9 OAuth / Solid

- No social sign-in exists. The Solid GraphQL surface was removed by #834 and the runtime/model were removed in #908; no Solid resolver or model is reachable. Legacy `SolidConnection` database records may remain and are part of the Deliverable 1 production-data inventory and lawful retention review; their presence or absence is unverified here.
- Per the **December 7 product decision**, Solid integration is deferred until v2.1. There is no v2.0 live Pod association to disconnect.

### 1.10 Post-chat changes after the original assessment

- **#876:** public post-chat responses no longer expose other members' `readBy`/`readByDetailed`; direct-message receipts remain member-only. Read records are still stored to calculate the reader's own unread state (`chatResolver.ts:130-143,234,479-568`). They remain deletion-inventory and access-request data even though public visibility was removed.
- **#877:** deleting a public post-chat message now publishes its author-tombstoned form with `mutation_type: 'DELETED'` so open chats update live (`chatResolver.ts:430-455`). Direct messages remain non-deletable. This improves D4 behavior but is not an account-deletion workflow.

---

## D2 Requirement-by-Requirement Assessment

| D2 requirement | Verified current state | Missing / proposed behavior |
|---|---|---|
| Fresh authentication via supported sign-in method | Password login and `confirmCurrentPassword` compare the actual password; refresh only validates a token and DB state (`authentication.ts:421-467`; `userResolver.ts:159-189`) | ❌ Require the current password directly in deletion issuance and resend mutations. Do not infer freshness from access/refresh `iat` or token age |
| Consequence disclosure + explicit confirmation | No deletion flow | ❌ Settings disclosure, explicit confirmation, and pre-deletion contribution-management path |
| Single-use, account/action-bound email link, 30-min TTL | Reset and invite links provide limited-purpose precedents (`authentication.ts:39-178`) | ❌ New deletion token type plus server-side job/token record; atomic single-use redemption; never accepted as an application session |
| Server-trusted target ID | Context hydration and ownership patterns exist | ❌ Issuance target = `context.userId`; redemption target = server-side job/user bound to token. No client-selected target ID |
| Resend invalidates earlier links | Invite rows and reset fingerprints show DB-recheck patterns | ❌ Rotate a unique token generation/hash atomically. A timestamp alone is insufficient |
| Resend requires fresh authentication | Current-password helper exists | ❌ Repeat actual password presentation and rate limiting on every resend |
| Cancellation until valid link is used | No deletion job/state | ❌ Atomic cancellation only while `requested`/`email_pending`; cancellation and redemption must compete for one state transition |
| Verified current email | Invite completion proves control at signup only; `emailVerified` lifecycle is incomplete | ❌ Verify current address before deletion; reverify after every change; legacy accounts need a verification/backfill path |
| Access revocation on valid link | Disabled status blocks new HTTP auth and refresh; WS normally rechecks ≤60 s, but lookup failure leaves sockets open and in-flight work continues | ❌ Separate irreversible deletion status, auth-wide non-active denial, active socket close/fail-closed behavior, and fencing/draining of running work |
| Post-completion receipt | SendGrid exists; no receipt flow | ❌ Send only after D8 completion; retry delivery independently without reversing or blocking verified completion |
| Deletion rate limits | Shared limiter exists but fails open on DB errors | ❌ Per-account/email and guarded-IP limits; security-sensitive failure policy and monitoring explicit |
| Auditability / verified completion | `StaffAction` is append-only but best-effort | ❌ Reliable deletion ledger, per-step verification, final sweep, restricted access, and fail-closed transitions |
| Restricted D7 evidence | Reports and staff roles exist; no evidence-hold workflow | ❌ Incident-scoped storage, reviewer authorization, qualification/lawful-exception records, access audit, expiry verification |
| Data access / portable copy | Ordinary app queries exist; no rights-request/export/download flow found | ❌ Identity verification, representative review, third-party redaction, secure delivery, Terms-independent rights lane |
| OAuth-specific behavior | No live social/Pod API; Solid deferred to v2.1 | ⚠️ Inventory legacy `SolidConnection` rows; no unsupported disconnect claim |
| CSRF / replay protection | Bearer auth avoids classic cookie CSRF | ❌ Scanner-safe GET, explicit non-GET redemption, token secrecy, TTL, atomic single use |

---

## Security Findings

| # | Finding | Evidence | Impact on deletion workflow |
|---|---|---|---|
| S1 | ~~`accountStatus` not enforced in GraphQL context~~ **RESOLVED for `disabled` by #835.** New HTTP requests treat disabled users as signed out | `context.ts:124-126` | Useful precedent only; deletion needs a distinct status and non-active allowlist across all auth paths |
| S2 | Access tokens have no independent mid-life revocation; already-running work is not cancelled | `authentication.ts:481-501`; repo-wide absence of session store | Block first, then fence/drain before destructive operations; never claim instantaneous cancellation of running work |
| S3 | ~~No write path sets `disabled`~~ **RESOLVED by #835, but unsafe as deletion state** | `userResolver.ts:1315-1418` | `enableUser` now reactivates only a `disabled` account (conditional write); deletion requires its own non-reversible state |
| S4 | ~~Password change does not invalidate refresh tokens~~ **RESOLVED by #845** | `authentication.ts:392-412,449-453` | Credential rotation complements, but does not replace, deletion-state enforcement |
| S5 | ~~Admin override bypasses every ownership check~~ **CORRECTED:** broad role override, with author/self-only exceptions | `userResolver.ts:734-768,974-981`; `chatResolver.ts:430-455` | Self-service deletion must still ignore admin as a target-selection override |
| S6 | ~~No audit infrastructure~~ **PARTIALLY RESOLVED:** `StaffAction` exists but is best-effort | `staffActions.ts:1-9,23-35` | D8 needs a reliable verification ledger, not this fire-and-forget write policy |
| S7 | Rate limiter fails open on DB error | `rateLimiter.ts:107-115` | Deletion issuance needs an explicit fail-closed or approved degraded-mode policy |
| S8 | Development JWT fallback secret | `authentication.ts:16-27` | Production deployment check remains required |
| S9 | ~~Live Solid resolver surface~~ **MOOT for v2.0** (runtime/model removed in #908) | legacy `SolidConnection` records only | Deferred to v2.1; legacy rows remain an inventory item |
| S10 | ~~WS has no session guard~~ **RESOLVED WITH QUALIFICATION:** guard exists but leaves sockets open when status lookup fails | `wsSession.ts:65-76`; `subscriptions.ts:95-125` | Current guarantee is not absolute; close on deletion and define fail-closed/reconciliation behavior |
| S11 | ~~Contact/access-request IP-limit defect~~ **RESOLVED by #911** | `userInviteResolver.ts:529,571` (now uses `visitorIp`) | IP limits now apply via the trust-proxy guard; only the guarded pattern is relevant here |
| S12 | `emailVerified` partially maintained (Step 3): invite completion sets it true; email change clears it; legacy/changed addresses still need a verification challenge | `userInviteResolver.ts:926-928`; `userResolver.ts:888` | Current-address verification is a deletion prerequisite and legacy-account gap |
| S13 | No consolidated data-access or portable-copy rights flow | repo-wide resolver/frontend search; Solid API removed | Requires a separate secure rights-request design, not membership “access requests” |

---

## What Exists to Build On

- **P1 — Limited-purpose email links:** password reset verifies type, expiry, and a password fingerprint (`authentication.ts:106-178`). Its atomic password-hash compare-and-swap race guard originated in **#823**, with the race test corrected in **#828** (`userResolver.ts:699-712`), not #845.
- **P2 — Atomic invitation claim:** `completeSignup` conditionally changes a pending, unexpired invite to accepted; only one concurrent request can win (`userInviteResolver.ts:891-913`). This is the closer model for deletion redemption.
- **P3 — DB-backed rate limiting:** shared restart-safe counters and a GraphQL error wrapper exist, with the fail-open caveat above.
- **P4 — Server-derived identity:** context hydration and Terms records demonstrate server-trusted user IDs and server constants.
- **P5 — Refresh DB re-check:** user existence, status, and password fingerprint are checked before access renewal (`authentication.ts:421-467`).
- **P6 — Roles and audit read models:** `requireRole` and admin-only `staffActions` provide authorization precedents, not D7/D8 completion.
- **P7 — Disabled-account enforcement:** useful transport precedent, qualified by WebSocket lookup failures and in-flight work.
- **P8 — Actual password gate:** `confirmCurrentPassword` is the correct D2 freshness primitive when called during the deletion request itself.
- **P9 — Append-only schema precedent:** `StaffAction` demonstrates event shape and restricted read access; its best-effort reliability must not be copied.
- **P10 — Narrow-allowlist enforcement:** Terms gating demonstrates transport-wide operation restrictions; the privacy-rights allowlist must be broader and independent of consent.

---

## Proposed D2 Technical Requirements (PROPOSED)

All items below are **design proposals for Stage B**, not implemented behavior.

1. **Fresh authentication at the action:** `requestAccountDeletion` and every resend require `currentPassword` and invoke the same bcrypt comparison/rate-limit pattern as `confirmCurrentPassword`. Successful refresh, login timestamp, access-token `iat`, and recent token renewal do not count.
2. **Server-side deletion job and token record:** create one job bound to `userId`, current verified email, state, generation, expiry, and disclosure version. Generate a cryptographically random token ID/secret; store only a keyed hash or equivalent verifier. A 30-minute JWT may carry `type: 'account_deletion'`, `jobId`, `userId`, `generation`, and `jti`, but the DB record decides currency and single use.
3. **No timestamp-only invalidation:** JWT `iat` has seconds precision and cannot by itself serialize same-second resends, cancellation, or redemption. Resend atomically increments `generation` and replaces the stored token hash while state is `email_pending`. Old generations and hashes fail.
4. **Scanner-safe, atomic redemption:** opening the email link performs no mutation. An explicit non-GET confirmation redeems it. One conditional transaction/compare-and-swap checks `jobId`, `userId`, `type`, `generation`, token hash, `expiresAt > now`, and `state = email_pending`, then marks the token used and enters `deletion_in_progress`. Exactly one concurrent redemption wins; cancellation and resend use the same state/generation predicate.
5. **Deletion tokens are not sessions:** `verifyToken` must explicitly reject `account_deletion`, alongside invite/reset/refresh types. Deletion redemption uses its own verifier and never issues access/refresh tokens. Tests must try the deletion token against HTTP GraphQL, WebSocket connection params, `/auth/refresh`, password reset, invite signup, and ordinary data-export download paths.
6. **Irreversible account state:** introduce `deletion_in_progress`, rejected for ordinary authenticated access because only `active` is usable; limited-purpose invite completion remains separate. `enableUser` conditionally changes only `disabled` to `active`; staff mutations cannot overwrite or cancel deletion. A terminal tombstone/deleted state follows the O3 schema decision.
7. **Revocation plus execution fencing:** at redemption, close the member's sockets and block new requests. Change the session guard or add a deletion-specific revocation mechanism so repeated lookup failures cannot leave indefinite access. Before destructive steps, fence new writes with job/status generation checks and drain or bound already-running operations; completion verifies that no pre-redemption operation can still commit.
8. **Rate limits and secrecy:** apply per-account/email and trust-proxy-guarded IP limits, generic errors, no token in GraphQL responses/logs/analytics/referrers, and explicit degraded-mode behavior. Send only to the currently verified address.
9. **Verified-email lifecycle:** set verification after invite completion, clear it immediately when email changes, verify the new address before using it for deletion, and provide a legacy/current-address verification flow. Do not bulk-mark legacy accounts verified without evidence.
10. **Reliable D8 ledger:** persist job creation, disclosure, issuance, resend, cancellation, redemption, every operation attempt, verification query/result, retained-evidence outcome, and final sweep. A ledger failure prevents the associated state transition. `completed` requires verified active-system and retained-record outcomes only.
11. **Independent receipt delivery:** after `completed`, send the receipt to the former verified address using minimized, separately justified processing. Delivery failure sets `receipt_status = delivery_failed` with independent retry/alert; it never changes deletion back to incomplete and never triggers data restoration.
12. **D7 restricted evidence:** isolate only incident-specific material while ordinary deletion continues. Require designated reviewer permission, specific justification, qualification timestamps, lawful-exception scope/termination approval, least-privilege access, and append-only access/use audits. Unqualified/unreviewed evidence expires after the preliminary window.
13. **Data rights without revised-Terms consent:** provide access, portability, erasure/deletion, cancellation, request-status, and manual-support paths outside the Terms acceptance requirement. Use fresh identity verification, representative review, third-party redaction, and expiring secure delivery.
14. **No admin target override:** the self-service flow always targets the authenticated member; any future staff-initiated legal/moderation workflow is separately authorized and audited.
15. **Solid boundary:** no v2.0 disconnect step. Preserve the legacy `SolidConnection` production-data check for Deliverable 1 and revisit integration only under the v2.1 decision.

---

## Review Details: Tokens, Revocation, Email and Completion

### 6.1 Concurrent token outcomes

The proposed state predicates must make the following outcomes deterministic:

| Race / event | Required outcome |
|---|---|
| Two identical redemption requests concurrently | One transition succeeds; the other returns the same invalid/already-used result without running deletion twice |
| Redemption vs cancellation | Whichever conditional transition commits first wins; cancellation after redemption is impossible |
| Redemption vs resend | Resend cannot rotate a token after redemption; old token cannot redeem after resend |
| Two resends in the same second | Distinct generations/hashes; only the latest committed generation is valid |
| Mail scanner opens link, then member confirms | Scanner consumes nothing; explicit confirmation can still redeem once |
| Expired, wrong-account, wrong-action, altered, or replayed token | Rejected before account status or deletion data changes |
| Database/ledger failure during redemption | No partial “token used but account active” or “account blocked without ledger” state |

### 6.2 Revocation guarantee boundary

The current disabled-account guarantee is **new-request enforcement**, not a distributed stop-the-world guarantee. Stage B must test: a resolver already past hydration, a long-running export, a subscription event already queued, a socket whose account lookup repeatedly fails, and a deploy/restart between redemption and cleanup. The design must bound or fence each path before claiming that partial failures leave the account inaccessible.

### 6.3 Legacy and changed email addresses

- **New invited accounts:** invite completion demonstrates control of that address at that time; Stage B should persist that evidence as current-address verification.
- **Legacy accounts:** `emailVerified` may be false, stale, or absent. Require a fresh email challenge before deletion; optionally record a verified-at/verified-address fingerprint after success. Production counts and historical provenance remain unknown.
- **Email change:** immediately mark the new address unverified, send a challenge to the new address, and prevent deletion/data-export delivery until it succeeds. Current-password confirmation protects the change but does not verify ownership of the new inbox.
- **Post-completion receipt:** preserve only the minimum receipt destination needed for D8, separately from the live account email field and subject to retention/legal review.

### 6.4 Ledger and receipt independence

`StaffAction` proves an append-only record shape but explicitly tolerates missing audit rows. D8 cannot: if a deletion operation or verification cannot be recorded reliably, the job remains pending/failed and cannot complete. Conversely, once every required outcome is verified, a SendGrid outage must not make the deletion itself incomplete. Model `deletion_status = completed` and `receipt_status = pending|sent|failed` as separate facts.

---

## D7 Restricted-Evidence Authorization Assessment

Detailed retention calculations and legal analysis remain in Deliverables 3/4. This section covers only authorization and security.

| Concern | Verified current behavior | Missing Stage B behavior (PROPOSED) |
|---|---|---|
| Report creation | Authenticated `reportUser` derives reporter from context and creates a pending report (`userResolver.ts:1216-1304`) | Incident-to-evidence binding and minimal-context capture; no full-account copy |
| Report reading | `getUserReports` requires moderator/admin and returns reporter, reason, description, severity, notes (`userResolver.ts:395-448`) | Separate restricted-evidence read permission; invite approvers and ordinary members denied; field-level reporter confidentiality where justified |
| Qualifying an investigative hold | No hold model, qualification mutation, or reviewer record | Designated moderator/admin permission, credible safety or serious/material ToS justification, reviewer ID/time, and “preliminary, not misconduct” semantics |
| Preliminary expiry | Report `status` exists; no preliminary evidence store or expiry worker | Automatic purge of unqualified/unreviewed isolated copies after the two-business-day screening period, absent separately documented lawful grounds; verified purge event |
| Lawful exceptions | No exception model or approval path | Narrow legal basis/obligation reference, scope, authorized reviewer, separate termination rule, and no automatic extension from a report alone |
| Evidence storage | `UserReport`/`BotReport` live in ordinary collections; no isolated evidence store (`prisma/schema/social.prisma:77-116`) | Separate encrypted/restricted storage, minimum necessary item/context, no unrelated profile/votes/DMs, no public/general GraphQL exposure |
| Access/use audit | `StaffAction` is admin-readable and best-effort; no per-view evidence audit | Reliable append-only read/export/qualify/extend/purge audit with actor, time, incident, purpose, and restricted audit access |
| Ordinary deletion during screening | No deletion workflow | Isolate incident evidence in parallel; never pause unrelated account/data deletion for a report hold |
| Late reports / restored data | No D7 late-report or restore-replay implementation | Late report cannot restart the old clock or create a persistent copy without separate lawful approval; restored deletion/hold outcomes replay before ordinary access |

**Authorization rule:** general staff roles are a starting point, but D7 requires purpose-bound permissions and audited actions. An admin's broad role override must not make restricted evidence publicly queryable, bypass expiry, or permit an undocumented indefinite hold.

---

## Data Access and Portability Assessment

“Access requests” in `userInviteResolver.ts` are **membership invitations**, not privacy/data-subject access requests. Ordinary GraphQL queries expose application data, but repo-wide inspection found no consolidated member data-access request, portable-copy generation, representative rights workflow, secure export download, or rights-request audit trail. The Solid portable-state library was removed in #908 and is not a live rights mechanism; legacy records (if any) are deferred to v2.1.

| Requirement | Current state | Required conditional design |
|---|---|---|
| Member identity verification | Password/current-password and email-link primitives exist; no rights flow | Fresh password verification proportional to export sensitivity; current-email challenge for delivery; no reliance on token age alone |
| Server-trusted scope | Context identity is available | Request and export jobs bind to context user ID; no arbitrary `userId` export argument |
| Authorized representatives | No rights workflow | Human verification of representative authority and member identity where required; minimized proof, restricted storage, access audit, and no automated client-supplied “on behalf of” identity |
| Other members' information | Ordinary visibility rules vary by content type | Per-category access matrix and legal review; exclude/redact other members' profile IDs, reporter identities, private correspondence not lawfully disclosable, confidential moderation material, and unrelated content |
| Portable-copy contents | No export schema/job | Versioned structured export covering the member's eligible profile, authored content, relationships, votes/history, and applicable metadata; exclude password hashes, tokens, secrets, internal role/audit data, and other members' protected data |
| Secure generation and delivery | SendGrid email exists; no download flow | Generate in an isolated job, encrypt/protect at rest, short-lived single-use account-bound download authorization, no public URL or email attachment, expiry/deletion verification, and access audit |
| Rights during Terms reacceptance | Only `termsStatus`/`acceptTerms` survive the dormant gate | Add privacy-rights operations and manual support to a transport-independent allowlist; never require revised-Terms acceptance to request access, portability, or erasure |
| Erasure/access interaction | Neither flow exists | Define consistent identity/job records, prevent an export from resurrecting deleted data, redact surviving “Deleted member” attribution, and handle valid exceptions independently |
| Verification and evidence | No export tests or production validation | Synthetic tests for identity, representative denial, third-party redaction, token replay/expiry, download authorization, Terms gate, deletion overlap, and export-file purge; production behavior remains unverified |

---

## Manual and Exceptional Paths

- **Legally authorized representatives:** human review verifies authority and applies the same policy scope. Proof is minimized, separately restricted, and audited. Automation never trusts a client-supplied representative identity. Representative access to a portable copy requires a separate disclosure decision, not merely authority to request deletion.
- **Manual identity verification / recovery:** if the member cannot receive email, use verified email recovery or a documented manual identity-verification procedure. A valid erasure/access request needs an appropriate alternative path; no unverified support assertion is sufficient.
- **Rights requests under revised Terms:** access, portability, deletion, cancellation, status, and support remain available through the privacy-rights lane without revised-Terms acceptance.
- **OAuth-specific behavior:** none for v2.0 social sign-in. Solid is deferred to v2.1; only legacy-data inventory applies.

---

## Follow-up Issue Candidates

Filed separately after Stage A review (not implemented by #818):

- **F1/F2:** ~~Disabled-account enforcement and staff disable/enable~~ **RESOLVED by #835**, with the deletion-state and WebSocket qualifications above.
- **F3:** Reliable D8 deletion/verification ledger; `StaffAction` is a schema precedent only.
- **F4:** ~~Basic WebSocket session guard~~ **RESOLVED by #835/#793**; remaining deletion follow-up is fail-closed/reconciled socket revocation and in-flight operation fencing.
- **F5:** Deletion request/resend with direct current-password presentation, current-email verification, scanner-safe link, atomic generation/single-use record, and SendGrid delivery.
- **F6:** ~~Live Solid disconnect~~ **obsolete for v2.0**; retain only the legacy `SolidConnection` inventory check.
- **F7:** Dedicated `deletion_in_progress` state, non-active auth allowlist, conditional staff transitions, and partial-failure access fencing.
- **F8:** Current-email verification lifecycle for invite completion, email change, and legacy accounts.
- **F9:** D7 restricted-evidence storage, qualification/lawful-exception authorization, access/use audit, and verified expiry.
- **F10:** Data-access/portable-copy request, redaction, representative review, secure delivery, and Terms-independent privacy-rights lane.

**Externally tracked:** #892 was resolved by #911 (trust-proxy guard now applies contact/access-request IP limits). #851–#855 own the earlier general privacy findings; #876 resolved public post-chat read-receipt exposure and #877 resolved live deleted-message updates. No duplicate implementation issue is proposed here.

---

## Evidence Index

Source references revalidated against `upstream/main` `4eeaf06f` on 2026-12-10. These are source-code claims, not production-database or deployment verification.

| Concern | Location |
|---|---|
| Login/access-token issuance | `app/data/utils/authentication.ts:258-325` |
| Refresh without password presentation | `authentication.ts:375-467` |
| Token verification/type rejection | `authentication.ts:481-501` |
| Password-reset token and #823/#828 race guard | `authentication.ts:106-178`; `userResolver.ts:664-713` |
| Invite binding and atomic claim | `app/data/utils/memberInvite.ts:20-34`; `userInviteResolver.ts:866-935` |
| Current-password gate | `userResolver.ts:159-189,868-880` |
| Context hydration and disabled handling | `app/context.ts:39-69,115-153` |
| WS gates and account-status callback | `app/subscriptions.ts:51-137` |
| WS lookup-failure behavior | `app/data/utils/wsSession.ts:65-77` |
| Ownership/admin exceptions | `userResolver.ts:734-768,974-981`; `chatResolver.ts:430-455` |
| `disableUser`/`enableUser` | `userResolver.ts:1315-1418` |
| AccountStatus enum mismatch | `prisma/schema/enums.prisma:3-8`; `app/data/models/User.ts:33-37` |
| Email verification defaults/setup | `prisma/schema/user.prisma:24-26`; `app/data/models/User.ts:25`; `app/setup/instanceSetup.ts:58-67` |
| Step 3: invite completion sets emailVerified:true | `userInviteResolver.ts:926-928` |
| updateUser clears emailVerified on email change | `userResolver.ts:888` |
| Staff audit model and best-effort writer | `app/data/utils/staffActions.ts:1-36`; `prisma/schema/user.prisma:97-110` |
| Admin-only staff-action reads | `app/data/resolvers/staffResolver.ts:94-120` |
| Report create/read authorization | `userResolver.ts:395-448,1216-1304` |
| Report storage | `prisma/schema/social.prisma:77-116` |
| Roles | `app/data/utils/requireRole.ts:11-45` |
| Terms gate | `app/data/utils/termsAcceptance.ts:18-20,39-77`; `context.ts:141-143`; `subscriptions.ts:107-113` |
| Reset rate limits / trust-proxy guard | `userResolver.ts:595-661`; `rateLimiter.ts:86-115` |
| Post-chat read-record filtering (#876) | `chatResolver.ts:130-143,234,479-568` |
| Live author-tombstone delete event (#877) | `chatResolver.ts:430-455` |
| SendGrid log redaction | `app/data/utils/send-grid-mail.ts:95-125,225-267` |
| Solid (removed in #908; legacy records only) | legacy `SolidConnection` records; December 7 decision recorded in #818 review |
| Data access/portability absence | repo-wide search of backend resolvers/schema and frontend; no rights/export/download flow found |
