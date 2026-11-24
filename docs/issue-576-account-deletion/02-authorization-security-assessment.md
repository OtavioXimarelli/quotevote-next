# Stage A — Deliverable 2: Authorization/Security Assessment

**Issue:** [#576 Document and Validate a Verified Account Deletion Runbook](https://github.com/QuoteVote/quotevote-next/issues/576)
**Branch:** `issue-576-account-deletion-audit`
**Date:** 2026-11-24
**Status:** Complete — Stage A documentation (no production mutation)

**Scope note (PO, 2026-11-24):** this document is the D2 technical review. It specifies what exists (verified, with citations), what is missing, and proposed requirements for Stage B. It does not implement anything; implementation issues are filed separately after Stage A review.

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

- **Login** (`app/data/utils/authentication.ts`): signs an **access token JWT, 15-minute TTL** (`authentication.ts:308,354`) with payload `{email, username, userId, admin}` (`:347-352`; `JWTPayload` at `app/types/express.ts:244-251`), plus a **refresh token, 7-day TTL** (`authentication.ts:436-443`).
- **REST routes:** `POST /auth/register`, `/auth/login`, `/auth/refresh` (`app/server.ts:79-81`). Tokens are returned as JSON bodies (`authentication.ts:362-381`). **No cookies are ever set** (the only "cookie" reference is an unused `cookieSecret`, `app/types/environment.ts:125,294`).
- **Refresh** verifies the refresh JWT type and **re-checks the DB** — rejects missing users and `accountStatus === 'disabled'` (`authentication.ts:459-477`).
- **Per-request auth (GraphQL context)** (`app/context.ts`): Bearer token from `req.headers.authorization` (`context.ts:112`), verified for signature and expiry (`authentication.ts:505-554`, rejecting invite/reset/refresh token types), then the user is hydrated from the DB (`context.ts:38-67`).
- **WebSocket subscriptions:** token from `connectionParams.authToken/authorization/token` (`context.ts:75-77`); same hydration; WS context does not enforce auth itself.
- **Public-operation gate:** parse-based `requireAuth` allowlist (`app/data/utils/requireAuth.ts:15-40` public list, `:108-146` check, enforced in `createHttpContext`). A mutation-side `requireAuthMiddleware` exists (`requireAuth.ts:157-176`) but is **not wired into `server.ts`**.
- **Secrets:** `JWT_SECRET` env var; dev fallback `'dev_jwt_secret_fallback_do_not_use_in_prod'`; throws only in production if missing (`authentication.ts:16-29`).

**Revocation verdict: sessions are stateless.** No revocation list, no token blacklist, no token version, no session table. Two nuances:
- `loadUserFromToken` (`context.ts:38-67`) hits the DB every request, but **only selects `accountStatus` and never checks it** — a disabled account's unexpired access token remains fully usable for up to 15 minutes.
- **Password change does not invalidate outstanding tokens** (only password-reset tokens carry a fingerprint, `authentication.ts:108-117`). The only immediate session killer is user-record deletion (context hydration returns null for a missing user, `context.ts:46-63`).

### 1.2 Authorization — ownership checks with admin override

- Standard guard: `requireUserId(context)` throws `UNAUTHENTICATED` (`app/data/resolvers/utils/messageWrites.ts:25-32`).
- Ownership pattern (representative): `deletePost` — `requireUserId` (`postsResolver.ts:401`), `isAdmin = context.user?.admin === true` (`:402`), `existing.userId !== userId && !isAdmin` → `FORBIDDEN` (`:416-420`). Same shape in `deleteMessage` (`chatResolver.ts:314-329`, plus room-membership check via `loadWritableMessage`/`assertCanWrite`, `messageWrites.ts:53-60`), `deleteQuote` (`quoteResolver.ts:113-148`).
- Spoofed-author rejection exists: `addPost` ignores client-supplied author identity (`postsResolver.ts:323-328`).
- **Admin override (`context.user.admin === true`) bypasses every ownership check.**

### 1.3 Email — SendGrid, fully wired

- Sender: `app/data/utils/send-grid-mail.ts:121-235` (`@sendgrid/mail`); config `SENDGRID_API_KEY` / `SENDGRID_SENDER_EMAIL` (`app/types/environment.ts:334-339`). SMTP config types exist but no SMTP send path.
- Templates: invite-request confirmation, invite approve/decline, password reset (`send-grid-mail.ts:8-13`).
- Active send sites: `sendUserInvite` (`userInviteResolver.ts:217-235`), `requestUserAccess` (`:392-405`), admin invite approval with a 24-hour JWT signup link (`:456-467`), decline (`:489-499`), investor contact (`:270-274`), and `sendPasswordResetEmail` (`userResolver.ts:503-534`) — a **magic-link email with a 1-hour, single-use JWT reset token carrying a password fingerprint** (`authentication.ts:105-134`).

### 1.4 Rate limiting — MongoDB-backed, restart-surviving

- Implementation: `app/data/utils/rateLimiter.ts:68-125` — atomic `findAndModify` upsert per `${userId}:${action}` key, TTL index for auto-expiry, cross-instance and restart-safe (documented `:11-16`). **Fails open on DB error** (`:107-115`). `resetRateLimit` (`:133-145`) is exported but never called.
- Enforced: `sendMessage` 10/min (`chatResolver.ts:54-55,268-274`); `sendUserInvite` 10/hour (`userInviteResolver.ts:46-47,198`); contact form 1/hour per email + 5/hour per IP (`:49-50,250-263` — per-IP key lacks the trust-proxy guard used elsewhere); password-reset email 3/hour per email + 10/hour per IP with trust-proxy guard (`userResolver.ts:90-93,482-501`).
- GraphQL wrapper converts limiter errors to `TOO_MANY_REQUESTS` (`userResolver.ts:106-121`).

### 1.5 CSRF / CORS

- **No CSRF middleware** (no `csurf`; the only "state" token is the Solid OIDC authorization-code state, `app/solid/oidc/authorization.ts:44`). Classic CSRF is **largely moot** because auth is Bearer-header, not cookie-based. CORS is single-origin with credentials (`app/server.ts:62-67`). No `helmet`.

### 1.6 Admin/moderator gating

- `isAdmin` Prisma field → `admin` on context user (`userPrismaMapper.ts:138`; selected at `authentication.ts:319`; type guard `app/types/express.ts:341-343`).
- Admin-only: `userInviteRequests` (`userInviteResolver.ts:117-120`), invite approve/decline (`:415-418`), `getUserReports` (`userResolver.ts:265-269`), bot-reported users (`:329+`). `updateUser` restricts non-admins to their own profile and admins to toggling only `contributorBadge` on others (`userResolver.ts:613-630`).
- **No moderator/role system** (`isModerator` exists in the mapper, `userPrismaMapper.ts:140`, but no resolver gates on it).

### 1.7 accountStatus enforcement map (verified)

Enforced at: login (403 `accountDisabled`, `authentication.ts:331-338`), refresh (`:475-477`), invite-token verification (`userInviteResolver.ts:163-165`), `completeSignup` (`:558-562`), password-reset verify + email (`userResolver.ts:456,511,571-577`), public user/search filtering (`userResolver.ts:53-54,178,208`).

**Not enforced in GraphQL context** (`context.ts:38-67`): the field is selected (`:56`) but never compared — a disabled user keeps full mutation access for the remainder of the access token's ≤15-minute life.

**No write path sets `accountStatus: 'disabled'`** — only registration/invite flows write the field (`userInviteResolver.ts:597` sets `'active'`). There is no admin mutation to disable an account.

### 1.8 Audit logging

- None beyond winston file logs (`app/data/utils/logger.ts:36-89`; console + `error.log`/`combined.log`). No audit model, no append-only event store, no admin-action trail. "Audit" matches in code are migration QA tooling.
- GraphQL operation logging helpers exist (`logger.ts:112-135`) but resolvers log sparsely.

### 1.9 OAuth

- **No social sign-in.** The only OAuth code is the **Solid Pod integration** (backend as OAuth client to a user-chosen Pod issuer): authorization-code flow with CSRF state token (`app/solid/oidc/authorization.ts:6,44`), discovery (`discovery.ts`), resolvers (`app/data/resolvers/solidResolvers.ts:11-12`), env `SOLID_CLIENT_ID`/`SOLID_REDIRECT_URI_BASE`. Solid resolver auth checks are informal — plain `Error`, not `GraphQLError` (`solidResolvers.ts:29-31`).
- Deletion implication: the "member's supported sign-in method" is **email + password only**; a separate consideration is disconnecting any Solid Pod association at deletion time.

---

## D2 Requirement-by-Requirement Assessment

| D2 requirement | Current state (verified) | Gap | Build on |
|---|---|---|---|
| Fresh authentication via supported sign-in method | Access tokens last 15 min; no re-auth concept exists; password change doesn't invalidate tokens | ❌ No "recent credential presentation" check exists | Login path + 15-min token TTL give a natural freshness bound (PROPOSED: require credential re-verification within N minutes of link issuance) |
| Consequence disclosure + explicit confirmation | Nothing exists | ❌ | Frontend settings page (PROPOSED) |
| Single-use, account/action-bound email link, 30-min TTL | **Precedent exists**: password-reset link — 1-hour single-use JWT with password fingerprint, rate-limited (`authentication.ts:105-134`, `userResolver.ts:482-501`) | ❌ No deletion link exists | Mirror the reset-token pattern with a new token type, 30-min TTL, deletion-action binding (PROPOSED) |
| Server resolves target account from trusted context, never client-selected ID | Ownership checks compare resource owner to `context.userId`; `addPost` rejects spoofed authors (`postsResolver.ts:323-328`) | ❌ Some mutations accept client-supplied target IDs (e.g. `addBuddy(userId)`) — deletion must not | `context.userId` hydration (PROPOSED: deletion target = context identity only) |
| Issuing another link invalidates earlier links | No mechanism | ❌ | DB-recheck pattern (refresh flow) — PROPOSED: `deletionLinkIssuedAt` marker on user; tokens with earlier `iat` rejected |
| Resending requires fresh authentication | No mechanism | ❌ | PROPOSED: same fresh-auth gate as initial issuance |
| Cancellation until valid link is used | No deletion state exists at all | ❌ | Deliverable 3 state machine: `requested`/`email_pending` cancellable, `verified` irreversible |
| Session revocation on valid link | **No revocation mechanism exists** — stateless JWTs; only user-record deletion stops context hydration; disabled accounts keep ≤15-min mutation access; no write path even sets `disabled` | ❌ Largest single gap | Refresh flow already re-checks DB → disabling kills refresh immediately; PROPOSED: enforce `accountStatus` in context hydration (kills access ≤15 min) + block-first ordering in the state machine |
| Post-completion receipt email | SendGrid fully wired; deletion receipt doesn't exist | ❌ | SendGrid templates + receipt content from the verification ledger (PROPOSED) |
| Rate limiting on deletion endpoints | DB-backed limiter proven on messages/invites/reset | ✅ pattern exists; no deletion limits configured | Add issuance limits (PROPOSED: mirror password-reset 3/hour per email + 10/hour per IP) |
| Auditability of the deletion sequence | **No audit infrastructure** | ❌ | Deliverable 3 checkpoint ledger (PROPOSED — new infrastructure) |
| OAuth-specific behavior | No social OAuth; Solid Pod OIDC is a backend-as-client integration | ⚠️ Solid disconnect not covered by any deletion step | PROPOSED: disconnect Solid associations during per-domain operations |
| CSRF/token replay protection | No CSRF middleware; Bearer-header auth makes classic CSRF largely moot | ✅ documented, no middleware needed for link flows (links are email-borne, single-use, action-bound) | Document in Stage B review; keep single-use + short TTL as the replay defense |

---

## Security Findings

| # | Finding | Evidence | Impact on deletion workflow |
|---|---|---|---|
| S1 | **`accountStatus` not enforced in GraphQL context** — disabled accounts retain full mutation access for up to 15 minutes | `context.ts:38-67` (selects, never checks) | Any flow that "disables" the account first leaves a live window; the state machine must treat this explicitly |
| S2 | **No session revocation mechanism** — stateless JWTs, no blacklist/version | repo-wide; `package.json` (no session lib) | User-record deletion is the only immediate killer; access tokens die only by expiry |
| S3 | **No write path sets `accountStatus: 'disabled'`** | verification 2026-11-24 | There is no admin "disable" action to build a hold state on |
| S4 | **Password change does not invalidate outstanding tokens** | only reset tokens carry a fingerprint, `authentication.ts:108-117` | Credential rotation is not a session-killer either |
| S5 | **Admin override bypasses every ownership check** | `postsResolver.ts:402,416-420` and parallels | Member-initiated deletion must never accept an admin override; admin-initiated removal (if ever built) needs its own authorization path |
| S6 | **No audit-log infrastructure** — winston file logs only | `logger.ts:36-89` | D8's "verified completion of every operation" requires new ledger infrastructure |
| S7 | **Rate limiter fails open on DB error** | `rateLimiter.ts:107-115` | Acceptable for chat; deletion issuance should consider fail-closed or alerting |
| S8 | **Dev JWT fallback secret** | `authentication.ts:16-29` | Production must assert `JWT_SECRET`; worth a deploy check in Stage D |
| S9 | **Solid resolver auth checks throw plain `Error`**, not `GraphQLError` | `solidResolvers.ts:29-31` | Minor; fix opportunistically |
| S10 | **WS context does not enforce auth itself** | `context.ts:75-88` | Deletion should terminate live subscriptions; plan a disconnect event |
| S11 | **Per-IP rate-limit key without trust-proxy guard** on the contact form | `userInviteResolver.ts:250-263` | Pattern to avoid in deletion-flow IP limits (follow the guarded pattern at `userResolver.ts:482-501`) |

---

## What Exists to Build On

- **P1 — Single-use email-link precedent:** the password-reset flow already implements secret, single-use, action-bound, TTL-limited JWT links with per-email + per-IP rate limits and a DB re-check at redemption (`authentication.ts:105-134`, `userResolver.ts:482-534`). The D2 deletion link is a variant, not a new invention.
- **P2 — DB-backed rate limiting** proven cross-instance and restart-safe (`rateLimiter.ts:68-125`), with a GraphQL error wrapper already in place.
- **P3 — Server-derived record precedent:** TermsAcceptance demonstrates the "server constants only, identity from auth context" pattern (`authentication.ts:236-242`).
- **P4 — Context hydration requires the user row to exist** (`context.ts:38-67`) — user-record removal is a hard session stop.
- **P5 — Refresh re-checks `accountStatus` and user existence** (`authentication.ts:459-477`) — the 7-day refresh path is killable immediately.
- **P6 — Admin flag + admin-only queries exist** for gating any future admin-facing verification tooling.

---

## Proposed D2 Technical Requirements (PROPOSED)

All items below are **design proposals for Stage B**, not implemented behavior.

1. **Fresh authentication:** deletion-link issuance requires a successful credential presentation (login) within a short window (PROPOSED: ≤15 minutes, matching the access-token TTL) from the authenticated session requesting deletion. Target account is resolved exclusively from `context.userId`.
2. **Deletion link:** JWT, new token type (e.g. `account_deletion`), bound to `userId` + issuance timestamp, **30-minute TTL**, single-use, rejected by `verifyToken` for all other flows (mirroring `invite_signup` type rejection, `authentication.ts:514-524`).
3. **Resend invalidation:** `deletionLinkIssuedAt` stored on the user at issuance; link redemption rejects tokens with `iat` earlier than the stored marker; resend requires fresh authentication and rewrites the marker.
4. **Cancellation:** allowed in `requested`/`email_pending` (see Deliverable 3); impossible after link redemption — the member-facing contract states this at disclosure time.
5. **Session revocation ordering:** on link redemption — set `accountStatus: 'disabled'` **and** enforce it in context hydration (follow-up issue F1); refresh tokens die immediately via the existing DB re-check; access tokens die ≤15 min; WS subscriptions disconnected. The user record itself is removed only at final completion.
6. **Rate limits:** link issuance 3/hour per email + 10/hour per IP (trust-proxy guarded), reusing `rateLimiter.ts`.
7. **Audit ledger:** a per-job checkpoint record of every deletion operation with status, attempts, and verification results (specified in Deliverable 3; new infrastructure — S6).
8. **Solid disconnect:** remove/expire Solid Pod OAuth associations as a per-domain operation.
9. **Token secrecy:** links transmitted only via SendGrid to the verified address on file; never returned in GraphQL responses; redemption logs to the audit ledger, not to member-visible surfaces.
10. **No admin override:** the self-service mutation ignores `context.user.admin` for target resolution; any future admin-initiated removal is a separate, separately-authorized workflow.

---

## Manual and Exceptional Paths

- **Legally authorized representatives (essay principle):** requests on behalf of a member require **human review and verification of authority** — a manual procedure (PROPOSED): operator verifies documentation, then triggers the same runbook with a manually-created job record; the automation never accepts a client-supplied "on behalf of" identity. Proof retained is minimized and stored separately from member data.
- **Manual identity verification / recovery:** if the member cannot receive the email (lost access), the request cannot proceed through the automated flow; it becomes a manual support case with human verification — documented as a manual step, not automated (essay principle: distinguish a member-facing default from a valid legal request).
- **OAuth-specific behavior:** none required for social sign-in (none exists). Solid Pod disconnection is handled as a per-domain operation.

---

## Follow-up Issue Candidates

Filed separately after Stage A review (not part of #576):

- **F1:** Enforce `accountStatus` in GraphQL context hydration (fixes S1: ≤15-min residual access; also a general security fix)
- **F2:** Add an admin mutation to set `accountStatus: 'disabled'` (fixes S3 — no write path exists)
- **F3:** D8 audit/verification ledger infrastructure (fixes S6; prerequisite for the deletion runbook)
- **F4:** Terminate WebSocket subscriptions on account disable/delete (S10)
- **F5:** Deletion-link issuance with SendGrid (Stage B; mirrors password-reset pattern)
- **F6:** Solid Pod association disconnect step (Stage B per-domain operation)

---

## Evidence Index

| Concern | Location |
|---|---|
| Login/token issuance | `app/data/utils/authentication.ts:308-381` |
| Refresh + DB re-check | `authentication.ts:436-477` |
| Token verification/types | `authentication.ts:505-554` |
| Password-reset single-use token | `authentication.ts:105-134` |
| Context hydration (no status check) | `app/context.ts:38-67,112-137` |
| WS context | `context.ts:69-88` |
| Public-op allowlist | `app/data/utils/requireAuth.ts:15-40,108-146` |
| Ownership + admin override | `app/data/resolvers/postsResolver.ts:396-431` |
| Spoofed-author rejection | `postsResolver.ts:323-328` |
| Room-membership check | `app/data/resolvers/utils/messageWrites.ts:53-60` |
| SendGrid sender/templates | `app/data/utils/send-grid-mail.ts:8-13,121-235` |
| Invite emails | `app/data/resolvers/userInviteResolver.ts:217-235,392-405,456-467,489-499` |
| Reset email + limits | `app/data/resolvers/userResolver.ts:482-534` |
| Rate limiter core | `app/data/utils/rateLimiter.ts:27-41,48-51,68-125` |
| Message/invite limits | `chatResolver.ts:54-55,268-274`; `userInviteResolver.ts:46-50,198,250-263` |
| CORS | `app/server.ts:62-67` |
| Admin gating | `userInviteResolver.ts:117-120,415-418`; `userResolver.ts:265-269,613-630` |
| accountStatus enforcement sites | `authentication.ts:331-338,475-477`; `userInviteResolver.ts:163-165,558-562,597`; `userResolver.ts:456,511,571-577` |
| Solid OIDC | `app/solid/oidc/authorization.ts:6,44`; `app/solid/oidc/discovery.ts`; `app/data/resolvers/solidResolvers.ts:11-12,29-31` |
| Logger | `app/data/utils/logger.ts:36-89,112-135` |
| JWT secret fallback | `authentication.ts:16-29` |
