# Stage A — Deliverable 2: Authorization/Security Assessment

**Issue:** [#576 Document and Validate a Verified Account Deletion Runbook](https://github.com/QuoteVote/quotevote-next/issues/576) — Stage A workstream deliverable 2
**Sub-issue:** [#818 Assess Account Deletion Authorization and Security](https://github.com/QuoteVote/quotevote-next/issues/818) (Stage A split, November 2026)
**Branch:** `issue-818-authorization-security` (forked from `issue-576-account-deletion-audit`; **merged with current `main` 2026-12-04** at `496d1043`)
**Date:** 2026-11-24 (revised 2026-12-04 — revalidated against current `main` per the process rule adopted after the #817 review)
**Status:** Stage A documentation (no production mutation)

**Scope note (PO, 2026-11-24):** this document is the D2 technical review. It specifies what exists (verified, with citations), what is missing, and proposed requirements for Stage B. It does not implement anything; implementation issues are filed separately after Stage A review.

**Revalidation note (2026-12-04):** the original assessment was verified against the pre-#835 baseline. Current `main` has since landed security-relevant changes that close several of its findings — notably **#835** (disabled-account enforcement in context + subscriptions, `disableUser`/`enableUser`, `StaffAction` audit rows), **#845** (current-password requirement for email/password changes, password-fingerprint invalidation), **#834** (Solid surface removal), and **#858** (email-address redaction in logs). Every affected claim below is marked **(revalidated 2026-12-04)** with the post-merge verdict; resolved findings are struck rather than deleted, so the correction trail stays honest.

---

## Table of Contents

1. [Verified Current-State Architecture](#verified-current-state-architecture)
2. [D2 Requirement-by-Requirement Assessment](#d2-requirement-by-requirement-assessment)
3. [Security Findings](#security-findings)
4. [What Exists to Build On](#what-exists-to-build-on)
5. [Proposed D2 Technical Requirements (PROPOSED)](#proposed-d2-technical-requirements-proposed)
6. [Manual and Exceptional Paths](#manual-and-exceptional-paths)
7. [Follow-up Issue Candidates](#follow-up-issue-candidates)
8. [Evidence Index](#evidence-index)

---

## Verified Current-State Architecture

### 1.1 Authentication — stateless JWT, no session store

- **Login** (`app/data/utils/authentication.ts`): signs an **access token JWT, 15-minute TTL** (`authentication.ts:262,462`) with payload `{email, username, userId, admin}` (`:288-293,455-460`), plus a **refresh token, 7-day TTL** (`authentication.ts:401`).
- **REST routes:** `POST /auth/register`, `/auth/login`, `/auth/refresh` (`app/server.ts:79-81`). Tokens are returned as JSON bodies. **No cookies are ever set.**
- **Refresh** verifies the refresh JWT type and **re-checks the DB** — rejects missing users, `accountStatus === 'disabled'`, and stale password fingerprints (`authentication.ts:446-453`).
- **Per-request auth (GraphQL context)** (`app/context.ts`): Bearer token from `req.headers.authorization` (`context.ts:112`), verified for signature and expiry (`authentication.ts:490-500`, rejecting invite/reset/refresh token types), then the user is hydrated from the DB (`context.ts:46-63`) — with role flags and `accountStatus` selected (`:49-63`) and disabled users nulled (`:124-126`).
- **WebSocket subscriptions:** token from `connectionParams.authToken/authorization/token` (`context.ts:81-98`). ~~WS context does not enforce auth itself~~ — enforcement moved to `onSubscribe` (`subscriptions.ts:51-137`: auth, disabled refusal, terms gate) plus a live session guard (`wsSession.ts`).
- **Public-operation gate:** parse-based `requireAuth` allowlist (`app/data/utils/requireAuth.ts:15-40` public list — **revalidated 2026-12-04: identical 24 operations, no additions/removals**, `:108-146` check, enforced in `createHttpContext`). A mutation-side `requireAuthMiddleware` exists (`requireAuth.ts:157-176`) but is **still not wired into `server.ts`**.
- **Secrets:** `JWT_SECRET` env var; dev fallback `'dev_jwt_secret_fallback_do_not_use_in_prod'`; throws only in production if missing (`authentication.ts:16-27`).

**Revocation verdict: sessions are stateless — but the deletion-relevant kill switches now exist** (revalidated 2026-12-04). No revocation list, no token blacklist, no token version, no session table. Updates to the original verdict:
- ~~`loadUserFromToken` only selects `accountStatus` and never checks it — a disabled account's unexpired access token remains fully usable for up to 15 minutes~~ **FIXED by #835:** context hydration nulls disabled users outright (`context.ts:124-126` — "a disabled account counts as signed out straight away"); subscriptions refuse them at subscribe and recheck every 60 s (`subscriptions.ts:97-104`, `wsSession.ts:25,65-77`).
- ~~Password change does not invalidate outstanding tokens~~ **FIXED for the refresh path by #845:** refresh tokens embed a password fingerprint (`authentication.ts:392-402`); a new password ends sign-ins made before it (`:449-453` via `isRefreshTokenCurrent`). Residual nuance: already-issued **access** tokens remain valid until their ≤15-minute expiry (stateless, nothing revokes them mid-life) — bounded in practice because account disable is now enforced immediately.
- The only *permanent* session killer remains user-record deletion (context hydration returns null for a missing user, `context.ts:46-63`).

### 1.2 Authorization — ownership checks with admin override

- Standard guard: `requireUserId(context)` throws `UNAUTHENTICATED` (`app/data/resolvers/utils/messageWrites.ts:25-32`).
- Ownership pattern (representative): `deletePost` — `requireUserId` + `isAdmin` bypass (`postsResolver.ts:517-541`). **(revalidated 2026-12-04)** the non-author removal path is now **moderator-scoped and audited** (`mayRemoveOthersPost`, `postsResolver.ts:47-61`): admins may remove any post; moderators only posts reported by someone else whose author is not staff; each removal writes a `content_removed` `StaffAction` row (`:549-558`). Same ownership shape in `deleteMessage` (room-membership via `assertCanWrite`), `deleteQuote`.
- Spoofed-author rejection exists: `addPost` ignores client-supplied author identity.
- **Admin override (`context.user.admin === true`) bypasses every ownership check** — confirmed still true by design; moderators gained only the scoped path above.

### 1.3 Email — SendGrid, fully wired (revalidated 2026-12-04)

- Sender: `app/data/utils/send-grid-mail.ts` (`@sendgrid/mail`); config `SENDGRID_API_KEY` / `SENDGRID_SENDER_EMAIL`.
- Templates (`SENDGRID_TEMPLATE_IDS`, `send-grid-mail.ts:8-14`): invite-request confirmation, invite approve/decline, password reset. **Member invite emails moved to in-code HTML** (`memberInviteEmail.ts` — "built here rather than as a SendGrid dashboard template"); the invite link is never logged or returned (`userInviteResolver.ts:447-448,489-498`).
- Active send sites: access-request confirmation (template, `userInviteResolver.ts:653-656`), admin approve/decline (templates, `:737-740,770-773`), member invites (in-code, `:489-498`), investor contact (plain text, `:542-551`), and `sendPasswordResetEmail` (`userResolver.ts:645-649`) — a **magic-link email with a 1-hour, single-use JWT reset token carrying a password fingerprint** (`authentication.ts:110-138`), verified with `timingSafeEqual` (`:171-178`).
- **(#858 / #854, verified)** logging no longer records recipient addresses: `redactEmailAddresses` (`send-grid-mail.ts:95-99`) + template-name logging (`:101-116`) + redacted provider errors (`:118-125`), applied at `:225-267`. The old "recipient emails reach the logs" finding is resolved on current `main`; pre-existing entries age out with log retention.

### 1.4 Rate limiting — MongoDB-backed, restart-surviving (revalidated 2026-12-04)

- Implementation: `app/data/utils/rateLimiter.ts` — atomic `findAndModify` upsert per `${userId}:${action}` key, TTL index for auto-expiry, cross-instance and restart-safe. **Fails open on DB error** (`:107-115`). `resetRateLimit` is exported but never called.
- Enforced limits (current): `sendMessage` 10/min (`chatResolver.ts:59,299-307`); `sendUserInvite` 10/hour (`userInviteResolver.ts:67,468`); contact form 1/hour email + 5/hour IP (`:71-72,528-540`); `requestUserAccess` 3/hour email + 30/hour IP (`:78-79,568-581`); password-reset email 3/hour + 10/hour IP, **trust-proxy guarded** (`userResolver.ts:141-142,608-627`); **new since the original pass:** `addVote` 30/min (`voteResolver.ts:16,345`), `createTag` 10/hour (`tagResolver.ts:34,205`), `confirmCurrentPassword` 10/hour (`userResolver.ts:159-160,177-183`), `updateUserAvatar` 30/hour (`:146,993-999`).
- GraphQL wrapper converts limiter errors to `TOO_MANY_REQUESTS`.

### 1.5 CSRF / CORS

- **No CSRF middleware**. Classic CSRF is **largely moot** because auth is Bearer-header, not cookie-based. CORS is single-origin with credentials (`app/server.ts:60-65`). No `helmet`. (revalidated 2026-12-04 — unchanged.)

### 1.6 Staff gating — three-role system (revalidated 2026-12-04)

- ~~No moderator/role system~~ **superseded:** roles are **User flags** — `isAdmin`, `isModerator`, `isInviteApprover` — selected at hydration (`context.ts:49-63`) and enforced via `requireRole`/`hasRole` (`requireRole.ts:11-27`), always from the DB-loaded user, never token claims; **admin passes every role check**.
- Admin-only: `users` (`userResolver.ts:445`), `setUserRoles` (`staffResolver.ts:154`), `staffActions` (`:101`), `updateFeaturedSlot` (`postsResolver.ts:630`).
- Moderator-or-admin: `getUserReports` (`userResolver.ts:359`), `getBotReportedUsers` (`:414`), `Post.reportedBy` visibility (`postsResolver.ts:222`), the scoped remove-others-post path (`:47-61`), `disableUser`/`enableUser` (`:1340,1372` — with staff-protection guards and `StaffAction` audit rows).
- inviteApprover-or-admin: `userInviteRequests` (`userInviteResolver.ts:320`), `sendUserInviteApproval` (`:675`).
- `updateUser` still restricts non-admins to their own profile and admins to toggling only `contributorBadge` on others (`userResolver.ts:746-753`); `updateUserAvatar` requires actor == target (`:975-981`). Staff identity (`isModerator`/`isInviteApprover`) is visible only to self and admins (`staffResolver.ts:79-92,255-259`).

### 1.7 accountStatus enforcement map (revalidated 2026-12-04)

Enforced at: login (403 `accountDisabled`, `authentication.ts:273-279`), refresh (`:446-448`), **GraphQL context — immediate** (`context.ts:124-126` nulls disabled users; no residual window on HTTP), **subscriptions — refused at subscribe and rechecked every 60 s** (`subscriptions.ts:97-104`, `wsSession.ts:25,65-77`), invite-token verification, `completeSignup`, password-reset verify + email, public user/search filtering.

~~Not enforced in GraphQL context — a disabled user keeps full mutation access for the remainder of the access token's ≤15-minute life~~ **FIXED by #835.**

~~No write path sets `accountStatus: 'disabled'`~~ **FIXED by #835:** `Mutation.disableUser`/`enableUser` exist (`userResolver.ts:1254-1321` era code, writers at `:1340,1372`), moderator-gated, with admin/staff protection guards (`refuseStaffTargetForModerator`) and `user_disabled`/`user_enabled` `StaffAction` audit rows. This is the moderation-suspension control D1 describes — separate from member-initiated deletion, which still has no state at all.

### 1.7a Terms-acceptance gate (new since the original pass, #836/#723)

When a material Terms reacceptance is active (`TERMS_REACCEPTANCE`, currently `null` — dormant), a signed-in member who has not accepted may call only `termsStatus`/`acceptTerms`, enforced on both transports (`termsAcceptance.ts:19,65-77`; `context.ts:143`; `subscriptions.ts:108-113`). D2 relevance: it demonstrates the exact "restrict a signed-in-but-unauthorized member to a narrow allowlist" enforcement primitive the deletion-confirmation step needs.

### 1.8 Audit logging (revalidated 2026-12-04)

- ~~No audit model, no append-only event store, no admin-action trail~~ **superseded:** `StaffAction` is an append-only, admin-readable audit model (`staffActions.ts:15-36`; kinds at `types/common.ts:56-64`) currently written for `role_granted`/`role_revoked`, `invite_approved`/`invite_declined`/`invite_reset`, `user_disabled`/`user_enabled`, and `content_removed` (`staffResolver.ts:235-243`; `userInviteResolver.ts:751,767,814`; `userResolver.ts:1340,1372`; `postsResolver.ts:549-558`). Write failure never fails the mutation (`staffActions.ts:23-35`).
- Still absent: a **member-facing per-job ledger** for the deletion sequence — D8's "verified completion of every operation" remains new infrastructure; `StaffAction` is the precedent to build it on.
- Winston file logging unchanged (console + `error.log`/`combined.log`).

### 1.9 OAuth (revalidated 2026-12-04)

- **No social sign-in.** The **Solid Pod GraphQL surface was removed by #834** — no resolvers, no SDL, nothing reachable from the API. `app/solid/` library code (OIDC discovery/authorization, client, sync, schemas) persists as **dead code**; the `SolidConnection` Mongoose model remains exported but unreferenced by any resolver.
- Deletion implication: the "member's supported sign-in method" is **email + password only**. ~~Disconnect any Solid Pod association at deletion time~~ — no live association surface exists; the residual items are (a) removing the dead `app/solid/` code and (b) checking for legacy `SolidConnection` records in the database during the inventory sweep (any such rows are covered by the "legacy production data" question to founder/infra).

---

## D2 Requirement-by-Requirement Assessment

| D2 requirement | Current state (revalidated 2026-12-04) | Gap | Build on |
|---|---|---|---|
| Fresh authentication via supported sign-in method | Access tokens last 15 min; no re-auth concept exists. **New precedent (#845):** `confirmCurrentPassword` requires the stored credential before email/password changes, rate-limited 10/hour (`userResolver.ts:159-183,869-881`) | ❌ No "recent credential presentation" check tied to a link-issuance flow | 15-min token TTL + the new current-password gate give two natural freshness bounds (PROPOSED: require credential re-verification within N minutes of link issuance) |
| Consequence disclosure + explicit confirmation | Nothing exists | ❌ | Frontend settings page (PROPOSED) |
| Single-use, account/action-bound email link, 30-min TTL | **Precedent exists**: password-reset link — 1-hour single-use JWT with password fingerprint, `timingSafeEqual` currency check, rate-limited (`authentication.ts:110-138,171-178`; `userResolver.ts:608-649`); **#845 added a single-use race guard** (conditional `updateMany` on the stored hash, `userResolver.ts:705-712`) | ❌ No deletion link exists | Mirror the reset-token pattern with a new token type, 30-min TTL, deletion-action binding (PROPOSED) |
| Server resolves target account from trusted context, never client-selected ID | Ownership checks compare resource owner to `context.userId`; `addPost` rejects spoofed authors; social mutations take client-supplied counterpart IDs by design (requester is always the actor) | ❌ Deletion must resolve the target from context only | `context.userId` hydration (PROPOSED: deletion target = context identity only) |
| Issuing another link invalidates earlier links | No mechanism | ❌ | DB-recheck pattern (refresh flow) — PROPOSED: `deletionLinkIssuedAt` marker on user; tokens with earlier `iat` rejected |
| Resending requires fresh authentication | No mechanism | ❌ | PROPOSED: same fresh-auth gate as initial issuance |
| Cancellation until valid link is used | No deletion state exists at all | ❌ | Deliverable 3 state machine: `requested`/`email_pending` cancellable, `verified` irreversible |
| Session revocation on valid link | **The revocation primitive now exists (#835):** setting `accountStatus: 'disabled'` kills HTTP access immediately (`context.ts:124-126`) and WS within ≤60 s (`wsSession.ts`); password rotation kills refresh tokens (#845) | ❌ No deletion flow invokes it; no *deleted-account* state exists (D1) | The disable-and-revoke ordering proposed below is now directly implementable — the enforcement half is done |
| Post-completion receipt email | SendGrid fully wired (recipient addresses no longer logged, #858); deletion receipt doesn't exist | ❌ | SendGrid templates + receipt content from the verification ledger (PROPOSED) |
| Rate limiting on deletion endpoints | DB-backed limiter proven on messages, invites, votes (30/min), tags, contact, reset — all restart-safe | ✅ pattern exists; no deletion limits configured | Add issuance limits (PROPOSED: mirror password-reset 3/hour per email + 10/hour per IP, trust-proxy guarded) |
| Auditability of the deletion sequence | **Precedent exists:** append-only `StaffAction` audit model with admin-only read (`staffActions.ts:15-36`) | ❌ No per-deletion member-facing ledger | Deliverable 3 checkpoint ledger (PROPOSED — new infrastructure on the StaffAction precedent) |
| OAuth-specific behavior | No social OAuth; **Solid GraphQL surface removed (#834)** — `app/solid/` persists as dead code | ⚠️ residual: dead-code removal + legacy `SolidConnection` data check (founder/infra inventory question) | Nothing to disconnect in the live system; note in the D8 receipt only if legacy data is confirmed |
| CSRF/token replay protection | No CSRF middleware; Bearer-header auth makes classic CSRF largely moot | ✅ documented, no middleware needed for link flows (links are email-borne, single-use, action-bound) | Document in Stage B review; keep single-use + short TTL as the replay defense |

---

## Security Findings

| # | Finding | Evidence | Impact on deletion workflow |
|---|---|---|---|
| S1 | ~~`accountStatus` not enforced in GraphQL context — disabled accounts retain full mutation access for up to 15 minutes~~ **RESOLVED by #835 (2026-12-04):** disabled users are treated as signed out immediately on HTTP and refused/rechecked (≤60 s) on subscriptions | `context.ts:124-126`; `subscriptions.ts:97-104`; `wsSession.ts:25,65-77` | The state machine's "revoke access" step can now rely on `disabled` — no residual window to design around |
| S2 | **Access tokens remain stateless and unrevocable mid-life** — no blacklist, no token version; (nuance: account disable now nulls them immediately, and password rotation ends refresh tokens) | repo-wide; `package.json` (no session lib) | Still true for the ≤15-min window unless disable is set first; the runbook's block-first ordering covers it |
| S3 | ~~No write path sets `accountStatus: 'disabled'`~~ **RESOLVED by #835:** `disableUser`/`enableUser` exist, moderator-gated, staff-protected, `StaffAction`-audited | `userResolver.ts:1254-1321` era; audit rows `:1340,1372` | The moderation-suspension control D1 describes exists; member-initiated deletion still has no state |
| S4 | ~~Password change does not invalidate outstanding tokens~~ **RESOLVED for the refresh path by #845** (password fingerprint ends prior sign-ins); access tokens expire within 15 min regardless | `authentication.ts:392-402,449-453` | Credential rotation is now a partial session-killer; deletion still needs the disable step for immediacy |
| S5 | **Admin override bypasses every ownership check** — confirmed by design; moderators gained only a scoped, audited removal path (`mayRemoveOthersPost`) | `requireRole.ts:26`; `postsResolver.ts:47-61,549-558` | Member-initiated deletion must never accept an admin override; admin-initiated removal (if ever built) needs its own authorization path |
| S6 | ~~No audit-log infrastructure~~ **PARTIALLY RESOLVED:** `StaffAction` append-only audit exists for staff actions; a **member-facing per-deletion ledger is still absent** | `staffActions.ts:15-36`; kinds `types/common.ts:56-64` | D8's "verified completion of every operation" requires new ledger infrastructure — now with a proven precedent to build on |
| S7 | **Rate limiter fails open on DB error** | `rateLimiter.ts:107-115` | Acceptable for chat; deletion issuance should consider fail-closed or alerting |
| S8 | **Dev JWT fallback secret** | `authentication.ts:16-27` | Production must assert `JWT_SECRET`; worth a deploy check in Stage D |
| S9 | ~~Solid resolver auth checks throw plain `Error`~~ **MOOT (2026-12-04):** the Solid GraphQL surface was removed by #834; `app/solid/` persists as dead code — candidate for removal (with a legacy-`SolidConnection` data check) | repo-wide grep; `app/data/models/index.ts:4` | No live OAuth surface to secure or disconnect |
| S10 | ~~WS context does not enforce auth itself~~ **RESOLVED:** every subscription passes `onSubscribe` (auth, disabled refusal, terms gate, room access) plus a live session guard that closes with 4403 | `subscriptions.ts:51-137`; `subscriptionResolver.ts:37-51`; `wsSession.ts:56-77` | Deleted/disabled members lose live subscriptions within ≤60 s; renewed sign-ins reconnect cleanly |
| S11 | **Per-IP rate-limit key without trust-proxy guard** on the contact form and access requests | `userInviteResolver.ts:527-534,568-575` | Pattern to avoid in deletion-flow IP limits (follow the guarded pattern at `userResolver.ts:615-618`) |

---

## What Exists to Build On

- **P1 — Single-use email-link precedent:** the password-reset flow already implements secret, single-use, action-bound, TTL-limited JWT links with per-email + per-IP rate limits, a `timingSafeEqual` currency check, and — new since #845 — a single-use **race guard** (conditional `updateMany` on the stored hash) at redemption (`authentication.ts:110-178`; `userResolver.ts:608-649,705-712`). The D2 deletion link is a variant, not a new invention.
- **P2 — DB-backed rate limiting** proven cross-instance and restart-safe (`rateLimiter.ts`), with a GraphQL error wrapper already in place — now demonstrated on seven call sites including votes and tags, not just messages/invites.
- **P3 — Server-derived record precedent:** TermsAcceptance demonstrates the "server constants only, identity from auth context" pattern; #836's reacceptance flow extends it with an upsert and own-status exposure.
- **P4 — Context hydration requires the user row to exist** (`context.ts:46-63`) — user-record removal is a hard session stop.
- **P5 — Refresh re-checks `accountStatus`, user existence, and the password fingerprint** (`authentication.ts:446-453`) — the 7-day refresh path is killable immediately, including by credential rotation.
- **P6 — Role system + admin-only queries exist** for gating any future admin-facing verification tooling (`requireRole.ts`; three roles, admin passes all).
- **P7 — Disabled-account revocation primitive (new, #835):** setting `disabled` kills HTTP access immediately and WS within ≤60 s, with moderator-gated write paths and audit rows — the D2 "revoke account access" step is enforceable today.
- **P8 — Fresh-credential gate (new, #845):** `confirmCurrentPassword` requires the stored credential before sensitive changes, rate-limited 10/hour (`userResolver.ts:159-183,869-881`) — the natural building block for D2's "fresh authentication" requirement.
- **P9 — Append-only audit precedent (new, #835):** `StaffAction` proves the ledger pattern (append-only writer, admin-only read, never blocks the mutation) — the model for the D8 verification ledger.
- **P10 — Narrow-allowlist enforcement (new, #836):** the dormant terms gate shows exactly how to confine a signed-in member to two operations on both transports (`termsAcceptance.ts:19,65-77`) — reusable if the deletion flow needs a "confirm-only mode."

---

## Proposed D2 Technical Requirements (PROPOSED)

All items below are **design proposals for Stage B**, not implemented behavior.

1. **Fresh authentication:** deletion-link issuance requires a successful credential presentation (login) within a short window (PROPOSED: ≤15 minutes, matching the access-token TTL) from the authenticated session requesting deletion. Target account is resolved exclusively from `context.userId`.
2. **Deletion link:** JWT, new token type (e.g. `account_deletion`), bound to `userId` + issuance timestamp, **30-minute TTL**, single-use, rejected by `verifyToken` for all other flows (mirroring `invite_signup` type rejection, `authentication.ts:514-524`).
3. **Resend invalidation:** `deletionLinkIssuedAt` stored on the user at issuance; link redemption rejects tokens with `iat` earlier than the stored marker; resend requires fresh authentication and rewrites the marker.
4. **Cancellation:** allowed in `requested`/`email_pending` (see Deliverable 3); impossible after link redemption — the member-facing contract states this at disclosure time.
5. **Session revocation ordering (revalidated 2026-12-04):** on link redemption — set `accountStatus: 'disabled'`; **the enforcement half is already built** (context nulls disabled users immediately, subscriptions ≤60 s; ~~follow-up issue F1~~ resolved by #835); refresh tokens die immediately via the existing DB re-check; the user record itself is removed only at final completion. Remaining Stage B work is the deletion flow that invokes this, plus the D1 *deleted* state distinction.
6. **Rate limits:** link issuance 3/hour per email + 10/hour per IP (trust-proxy guarded — avoid the S11 pattern), reusing `rateLimiter.ts`.
7. **Audit ledger:** a per-job checkpoint record of every deletion operation with status, attempts, and verification results (specified in Deliverable 3; new infrastructure on the `StaffAction` precedent — S6).
8. ~~**Solid disconnect:** remove/expire Solid Pod OAuth associations~~ **obsolete (#834):** no live Solid surface exists; replace with a one-time check for legacy `SolidConnection` rows in the founder/infra data inventory.
9. **Token secrecy:** links transmitted only via SendGrid to the verified address on file; never returned in GraphQL responses; redemption logs to the audit ledger, not to member-visible surfaces. (#858 guarantees the email path no longer writes recipient addresses to logs.)
10. **No admin override:** the self-service mutation ignores `context.user.admin` for target resolution; any future admin-initiated removal is a separate, separately-authorized workflow.

---

## Manual and Exceptional Paths

- **Legally authorized representatives (essay principle):** requests on behalf of a member require **human review and verification of authority** — a manual procedure (PROPOSED): operator verifies documentation, then triggers the same runbook with a manually-created job record; the automation never accepts a client-supplied "on behalf of" identity. Proof retained is minimized and stored separately from member data.
- **Manual identity verification / recovery:** if the member cannot receive the email (lost access), the request cannot proceed through the automated flow; it becomes a manual support case with human verification — documented as a manual step, not automated (essay principle: distinguish a member-facing default from a valid legal request).
- **OAuth-specific behavior:** none required for social sign-in (none exists). ~~Solid Pod disconnection is handled as a per-domain operation~~ — the Solid surface was removed (#834); only the legacy-data check remains.

---

## Follow-up Issue Candidates

Filed separately after Stage A review (not part of #576). Status revalidated 2026-12-04:

- **F1:** ~~Enforce `accountStatus` in GraphQL context hydration~~ **RESOLVED by #835** (immediate on HTTP, ≤60 s on subscriptions)
- **F2:** ~~Add an admin mutation to set `accountStatus: 'disabled'`~~ **RESOLVED by #835** (`disableUser`/`enableUser`, moderator-gated, audited)
- **F3:** D8 audit/verification ledger infrastructure — **partially unblocked**: `StaffAction` is a proven append-only precedent; the per-deletion member-facing ledger is still to be built (prerequisite for the runbook)
- **F4:** ~~Terminate WebSocket subscriptions on account disable/delete~~ **RESOLVED by #835/#793** (`wsSession` closes with 4403; renewed sign-ins reconnect)
- **F5:** Deletion-link issuance with SendGrid (Stage B; mirrors the password-reset pattern, now including the #845 single-use race guard)
- **F6:** ~~Solid Pod association disconnect step~~ **obsolete (#834)** — replaced by: remove the dead `app/solid/` library code, and check for legacy `SolidConnection` rows in the founder/infra data inventory

*(Scope discipline: general hardening items with no deletion relevance — e.g., the trust-proxy guard on contact-form IP limits (S11) — are noted in the findings table as patterns to avoid in the deletion flow, but not filed from this issue.)*

**Not re-filed (tracked by the owner under #851–#855):** getRoster email exposure, public read receipts, presence/Invisible last-seen, recipient emails in logs (fixed by #858), bookmark visibility (approved private, #855).

---

## Evidence Index

Revalidated against current `main` (2026-12-04, post-#834/#835/#836/#845/#858 and later merges).

| Concern | Location |
|---|---|
| Login/token issuance (15-min access, payload) | `app/data/utils/authentication.ts:262-293` |
| Refresh (7-day) + DB re-check + password fingerprint | `authentication.ts:376-462` (`fingerprint :392-402`, check `:449-453`) |
| Token verification/types (rejects invite/reset/refresh) | `authentication.ts:490-500` |
| Password-reset single-use token + race guard | `authentication.ts:110-178`; `userResolver.ts:608-649,705-712` |
| Context hydration (disabled → null; role flags; terms gate) | `app/context.ts:49-63,124-126,143` |
| WS context + subscribe gates | `context.ts:81-98`; `app/subscriptions.ts:51-137` |
| Session guard (expiry timer, 60-s status recheck, 4403) | `app/data/utils/wsSession.ts:19-25,56-77` |
| Public-op allowlist (unchanged) + unwired middleware | `app/data/utils/requireAuth.ts:15-40,108-146,157-176` |
| Ownership + admin override + scoped moderator removal | `app/data/resolvers/postsResolver.ts:47-61,517-558` |
| Room-membership check | `app/data/resolvers/utils/messageWrites.ts:53-60` |
| Roles (`requireRole`/`hasRole`; admin passes all) | `app/data/utils/requireRole.ts:11-27` |
| Staff audit model + writer | `app/data/utils/staffActions.ts:15-36`; `prisma/schema/user.prisma:98-110` |
| `disableUser`/`enableUser` | `app/data/resolvers/userResolver.ts:1254-1321` era; audit rows `:1340,1372` |
| Current-password gate (#845) | `userResolver.ts:159-183,869-881` |
| SendGrid templates + #858 log redaction | `app/data/utils/send-grid-mail.ts:8-14,95-125,225-267` |
| Member invite email (in-code, link never returned) | `app/data/utils/memberInviteEmail.ts`; `userInviteResolver.ts:447-448,489-498` |
| Reset email + limits (trust-proxy guarded) | `userResolver.ts:608-649` |
| Rate limiter core (fails open) | `app/data/utils/rateLimiter.ts:86-115` |
| Enforced limits | `chatResolver.ts:59,299-307`; `userInviteResolver.ts:67,71-72,78-79`; `voteResolver.ts:16,345`; `tagResolver.ts:34,205`; `userResolver.ts:141-146` |
| CORS (single-origin, credentials) | `app/server.ts:60-65` |
| Terms gate (dormant allowlist) | `app/data/utils/termsAcceptance.ts:19,65-77`; `termsPolicy.ts:47-55` |
| JWT secret fallback | `authentication.ts:16-27` |
| Solid (removed surface; dead library code) | repo-wide grep; `app/solid/`; `app/data/models/index.ts:4` |
