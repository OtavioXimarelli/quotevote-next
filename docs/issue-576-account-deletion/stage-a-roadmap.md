# Stage A: Documentation and Audit Roadmap

**Issue:** [#576 Document and Validate a Verified Account Deletion Runbook](https://github.com/QuoteVote/quotevote-next/issues/576)  
**Branch:** `issue-576-account-deletion-audit`  
**Purpose:** Inspect, document, and design — without production mutation  
**Exit Gate:** All deliverables reviewed (does not authorize production deletion)

---

## 📋 Deliverable 1: Evidence-Linked Data Inventory

- [x] Map all Prisma models with user references
- [x] Document current deletion behavior per model
- [x] Identify existing soft-delete flags and mutations
- [x] Map denormalized arrays (followingIds, userIds, readBy)
- [x] Document legacy models (DirectMessage, Roster)
- [x] Create policy mapping matrix (D1–D9 per model)
- [x] Identify critical gaps blocking Stage B
- [x] Document dependencies and cross-references
- [x] List open questions for founder/legal
- [x] Write executive summary for PO review
- [x] Write technical deep-dive for implementation reference

**Issue Requirements:**
- ✅ Evidence-linked data inventory of every direct/indirect account reference
- ✅ For each: owner, identifier/reference, provenance, visibility, dependencies, current code behavior, required policy outcome, retention basis, unknowns
- ✅ Exclude real PII/secrets from public issue

**Essay Principles:**
- ✅ "Don't promise what the house cannot deliver" — inventory shows current capabilities
- ✅ "Distinguish live-system completion from backup/processor expiration" — note backup/processor unknowns

**Status:** ✅ Revised — PO review corrections applied (2026-11-24); ✅ upgraded for **#817** (2026-11-30); ✅ **revalidated against current `main` and accepted — #817 closed as completed (2026-12-01)**. The 2026-11-30 "Vote has no write path" correction was itself corrected by the revalidation (voting is implemented, `voteResolver.ts`); final counts 25 user-referencing models of 28, 20 runtime-active, 5 legacy. Security/privacy findings routed by the reviewer to #851–#855. See the verification logs (2026-11-24, 2026-11-30, 2026-12-01) in `01-data-inventory.md`.

**PO-review rework checklist (2026-11-24):**
- [x] Correct model count in executive summary: 22 → **24 of 27** user-referencing models
- [x] Add evidence labels throughout: ✅ verified runtime (file:line) / 📋 schema-only / ⚠️ legacy-dead
- [x] Remove quotation-notification and dedicated removal-request items from gap lists (intentionally out of policy; voluntary removal via DMs stays)
- [x] Add TermsAcceptance retention analysis — retained fields (`userId`, `termsVersion`, SHA-256 `termsHash`, `acceptedAt`, `source`; no IP/UA), purpose (proof of which terms version accepted), Art. 6(1)(c) contractual-record candidacy; see `docs/backend/terms-acceptance.md`
- [x] Add VoteLog retention analysis — verified: never written by the current backend, no GraphQL exposure, no frontend usage; legacy token-economy audit log; the "financial record" claim is weak
- [x] Add UserReputation/`conductScore` analysis — verified: never written by the current backend (tests/scripts only); stored legacy rows read raw, or computed on the fly and **not saved**; `conductScore` (baseline 300/500, vote-ratio + content-count adjustments, 40% weight) exposed on profile queries; `getUserReputation` query declared with **no resolver**
- [x] Reclassify Roster: ⚠️ read-only legacy — GraphQL-exposed (`getRoster`, `User.rosters`, `Tag.rosters`) and read by 4 frontend components; zero runtime writes; idempotent `roster:backfill` to BuddyRelationship/UserBlock exists and never mutates rosters
- [x] Reclassify DirectMessage: ⚠️ dead model — schema + Prisma relation only; no Mongoose model, no GraphQL type, no resolver, no frontend usage (`ChatList.tsx`'s `isDirectMessage` is an unrelated local helper)
- [x] Document backup situation: the original no-tooling finding was superseded by #870/#902/#919 (encrypted backup/restore scripts, pruning and a scheduled-job image); deployed schedule, effective retention, operational restore evidence and deletion replay remain founder/infra questions, not inferred answers

---

## 📋 Deliverable 2: Authorization/Security Assessment

- [x] Map existing authentication patterns (requireAuth, requireUserId)
- [x] Document current authorization checks per mutation
- [x] Identify missing fresh-login checks for account deletion
- [x] Assess server-trusted target ID resolution (never client-selected)
- [x] Document email verification link requirements (30-min TTL, single-use)
- [x] Assess token generation and storage patterns
- [x] Document token invalidation on resend
- [x] Assess session revocation mechanisms
- [x] Identify CSRF protection patterns
- [x] Assess rate limiting patterns (existing sendMessage limit)
- [x] Document audit logging capabilities
- [x] Assess OAuth-specific behavior (if applicable)
- [x] Document manual identity verification procedures
- [x] Assess legally authorized representative workflows
- [x] Identify privilege gating for admin/moderator actions
- [x] Document restricted evidence storage requirements
- [x] Assess data export/erasure access paths
- [x] Identify security gaps for D2 workflow
- [x] Write security assessment document → `02-authorization-security-assessment.md`

**Investigation complete (2026-11-24) — verified facts feeding the write-up:**
- Stateless JWT auth: 15-min access tokens, 7-day refresh tokens; no session store, no revocation list, no token version — D2 "session revocation" has no existing mechanism
- GraphQL context hydration selects `accountStatus` but **never checks it** — a disabled account retains full mutation access ≤15 min (new follow-up issue candidate)
- No write path anywhere sets `accountStatus: 'disabled'` — the field is enforcement-read but not admin-writable
- Refresh path does re-check the DB (disabled/missing user rejected) — killing refresh is immediate
- SendGrid fully wired (invites, investor contact, password reset); password-reset flow (1-hour single-use JWT + password fingerprint, rate-limited 3/hour per email) is the precedent for the D2 30-min single-use deletion link
- MongoDB-backed rate limiter (atomic upserts, TTL index, restart- and cross-instance-safe, fail-open) already enforced on messages (10/min), invites (10/hour), contact form, password reset — proven pattern for a deletion-mutation limit
- No CSRF middleware — largely moot: auth is Bearer-header, not cookie; CORS single-origin with credentials
- Authorization pattern: `requireUserId` + ownership compare + admin override (`context.user.admin === true` bypasses every ownership check)
- No audit-log infrastructure beyond winston file logs — D8's verification ledger must be new (proposed, not existing)
- Only Solid Pod OIDC exists (backend as OAuth client); no social sign-in; Solid resolver auth checks are informal (plain `Error`, not `GraphQLError`)

**Issue Requirements:**
- [x] Authorization/security assessment deliverable
- [x] D2: "Require fresh authentication through the member's supported sign-in method"
- [x] D2: "Single-use, account/action-bound email confirmation link... expires after 30 minutes"
- [x] D2: "The server resolves the target account from trusted authentication/authorization context, never a client-selected user ID"
- [x] D2: "Issuing another link invalidates earlier links"
- [x] D2: "Resending requires fresh authentication"
- [x] D2: "Until a valid link is used, the member may cancel"
- [x] D2: "Technical review must specify authentication freshness, CSRF/token replay protection, token secrecy, rate limiting, invalidation, OAuth-specific behavior, manual recovery, revocation and auditability"

**Essay Principles:**
- [x] "Distinguish a member-facing default from a valid privacy, safety, copyright, or legal request"
- [x] "Requests by legally authorized representatives require human review and verification of authority"
- [x] "Minimize proof retained and avoid disclosing other members' data"

---

## 📋 Deliverable 3: Conditional Deletion State Machine/Runbook

- [x] Design state machine: pending → emailSent → emailVerified → inProgress → completed
- [x] Document fresh authentication step
- [x] Document consequence disclosure step (what survives, what's removed)
- [x] Document email verification link step (30-min TTL, single-use)
- [x] Document access revocation step (session invalidation)
- [x] Document per-domain operations:
  - [x] Disassociate public contributions (Post, Comment, Quote, Vote, Message)
  - [x] Remove social graph edges (Buddy/Follow/Block)
  - [x] Handle pending reports (D7 preliminary hold)
  - [x] Reserve username/email (D9)
  - [x] Revoke sessions and credentials
  - [x] Trigger moderation evidence workflow
  - [x] Update counts and indexes
- [x] Document idempotency requirements (retries converge)
- [x] Document partial-failure recovery (resume from checkpoint)
- [x] Document cross-store verification (every operation verified)
- [x] Document evidence of completion (what proves it's done)
- [x] Document preflight checks (what must be true before starting)
- [x] Document failure modes and recovery strategies
- [x] Document timing edge cases (network failures, timeouts)
- [x] Mark each step as implemented/manual/proposed
- [x] Ensure no executable production commands included
- [x] Write runbook document → `03-deletion-state-machine.md`

**Issue Requirements:**
- [x] Conditional deletion state machine/runbook deliverable
- [x] D2: "Approved self-service sequence" (5 steps)
- [x] D8: "Complete requires verification of every required active-system operation"
- [x] D8: "Design idempotent execution, partial-failure retries/resume, cross-store checks"
- [x] D8: "A button click, closed session, soft-delete flag or request accepted event is insufficient"
- [x] "Do not include executable production deletion commands"

**Essay Principles:**
- [x] "Distinguish live-system verified completion from later restricted backup/processor expiration"
- [x] "Separate live-system verified completion from later restricted backup/processor expiration"
- [x] "No self-service recovery period"

---

## 📋 Deliverable 4: Retention and GDPR Analysis

- [ ] Inventory active data (what's in the database)
- [ ] Inventory archived data (what's been soft-deleted)
- [ ] Document current backup schedules
- [ ] Document current backup retention periods
- [ ] Inventory security data (logs, audit trails, rate-limit counters)
- [ ] Inventory legal hold data (pending reports, qualified evidence)
- [ ] Inventory external processor data (SendGrid, search indexes, caches)
- [ ] Analyze TermsAcceptance retention basis (contractual obligation vs. personal data)
- [ ] Analyze VoteLog retention basis (financial record vs. personal data)
- [ ] Analyze Article 9 special-category implications (civic posts/votes as opinions)
- [ ] Determine lawful basis for processing Article 9 data
- [ ] Analyze "Deleted member" anonymization (disassociation vs. true anonymization)
- [ ] Assess third-party copies and text content
- [ ] Analyze username reservation justification (GDPR Art. 6 lawful basis)
- [ ] Assess smallest justifiable reservation identifier
- [ ] Analyze post-deletion email-address processing (receipt email)
- [ ] Propose justified retention schedule for founder/legal review
- [ ] Document backup restoration replay requirements
- [ ] Assess GDPR applicability (data minimization, storage limitation, access, erasure)
- [ ] Document GDPR Articles 12/17 requirements
- [ ] Identify rights exceptions
- [ ] Assess processor/backup obligations
- [ ] Write GDPR analysis document

**Issue Requirements:**
- [ ] Retention and GDPR analysis deliverable
- [ ] D7: "Assess actual GDPR applicability, lawful basis and data minimization/storage limitation"
- [ ] D7: "Posts and votes may disclose Article 9 special-category opinions, requiring particular analysis"
- [ ] D7: "'Deleted member' is disassociation, not a guarantee of GDPR anonymization"
- [ ] D7: "The 30-day policy by itself does not establish GDPR compliance"
- [ ] D8: "Minimize and justify any post-deletion email-address processing"
- [ ] D9: "Implement the smallest justifiable reservation identifier, subject to GDPR lawful-basis and retention review"
- [ ] "Identify exact current backup schedules and propose a justified retention schedule for founder/legal review"
- [ ] "Verify restored-backup deletion replay before restored data becomes available to ordinary application use"

**Essay Principles:**
- [ ] "GDPR compliance and several exceptional workflows still require technical and legal review"
- [ ] "The 30-day policy by itself does not establish GDPR compliance"
- [ ] "No blanket claim of anonymization or GDPR compliance"
- [ ] "Founder policy vs. GDPR compliance are separate analyses"

---

## 📋 Deliverable 5: Synthetic-Data Fixtures and QA Plan

- [ ] Design synthetic account fixture: account with posts, comments, quotes, votes
- [ ] Design synthetic account fixture: account with DMs (sender and recipient)
- [ ] Design synthetic account fixture: account with social relationships (Buddy/Follow/Block)
- [ ] Design synthetic account fixture: account with pending reports (reporter and reported)
- [ ] Design synthetic account fixture: account with legacy data (Roster, DirectMessage)
- [ ] Design test scenario: D1 account state transitions (active → deleted)
- [ ] Design test scenario: D2 fresh auth, email link, cancellation before activation
- [ ] Design test scenario: D3 disassociation of public contributions, aggregate preservation
- [ ] Design test scenario: D4 post deletion tombstone, chat read-only enforcement
- [ ] Design test scenario: D5 DM preservation, read-only enforcement
- [ ] Design test scenario: D6 social graph cleanup, count updates
- [ ] Design test scenario: D7 2-business-day hold, 30-day purge, holiday calculation
- [ ] Design test scenario: D8 idempotent execution, partial-failure recovery
- [ ] Design test scenario: D9 username reservation, email reuse with new ID
- [ ] Design edge case: pending reports at deletion time
- [ ] Design edge case: weekend/holiday calculations (Pacific Time)
- [ ] Design edge case: late DM reports after deletion
- [ ] Design edge case: multiple deletion attempts
- [ ] Design edge case: network failures during deletion
- [ ] Design edge case: email delivery failure
- [ ] Distinguish executed tests from proposed tests
- [ ] Document test execution plan
- [ ] Document expected outcomes
- [ ] Document how to record results
- [ ] Write QA plan document

**Issue Requirements:**
- [ ] Synthetic-data fixtures and QA plan deliverable
- [ ] Verification checklist (synthetic accounts only) — 10 categories
- [ ] "Distinguish executed tests from proposed tests and cite results"
- [ ] "Record precise gaps as focused follow-up issues"
- [ ] "Do not imply features are deployed"

**Essay Principles:**
- [ ] "Synthetic-data fixtures and QA plan for D1–D9 and legacy-shaped records"
- [ ] "Do not imply features are deployed"

---

## 📋 Deliverable 6: Privacy Notice Readiness Assessment

- [ ] Review current Privacy Notice claims (from #566 / PR #569)
- [ ] Identify which claims are demonstrably supported now
- [ ] Identify which claims require implementation (cite specific deliverables)
- [ ] Identify which claims require legal review (cite specific questions)
- [ ] Assess accuracy of current Privacy Notice
- [ ] Identify gaps between promises and capabilities
- [ ] Document what can be promised vs. what cannot
- [ ] Coordinate with #566 / PR #569 (no publication authorized)
- [ ] Ensure no legal-copy changes are made
- [ ] Write Privacy Notice readiness assessment document

**Issue Requirements:**
- [ ] Privacy Notice readiness assessment deliverable
- [ ] "Identify which claims are demonstrably supported now, which require implementation, and which require legal review"
- [ ] "Coordinate with Draft and publish an accurate Privacy Notice at /privacy #566 / PR #569"
- [ ] "No publication or legal-copy change is authorized by this issue"

**Essay Principles:**
- [ ] "Privacy Notice is a promise document. Don't promise what the house cannot deliver"
- [ ] "Only verified outcomes appear in public copy"

---

## 🎯 Stage A Exit Gate

- [ ] All 6 deliverables completed
- [ ] PO/stakeholder review of all deliverables
- [ ] Founder decisions on refined open questions (3 answered by essay/founder, 3 answered by verification 2026-11-24, D7 timing answered by the essay cross-check 2026-11-25; 5 remain open — see Notes)
- [ ] Legal review of GDPR analysis (Deliverable 4)
- [ ] Approval to proceed to Stage B
- [ ] List of targeted follow-up issues created (specific gaps)
- [ ] Stage A exit documented (does not declare production readiness)
- [ ] Stage A exit documented (does not authorize production deletion)

---

## 📚 References

- [Issue #576](https://github.com/QuoteVote/quotevote-next/issues/576)
- [Issue #566 / PR #569: Privacy Notice](https://github.com/QuoteVote/quotevote-next/issues/566)
- [Issue #565 / #573: Terms of Service](https://github.com/QuoteVote/quotevote-next/issues/565)
- [Issue #508 / #169: Social-model migration](https://github.com/QuoteVote/quotevote-next/issues/508)
- Founder's essay: *What the Room Remembers* (policy context; the canonical technical policy and open decisions are maintained in #576, not in a versioned `.docx` draft)
- [GDPR full text](https://eur-lex.europa.eu/eli/reg/2016/679/oj/eng/)

---

## 📝 Notes

**Current Progress (2026-12-14):**
- Deliverable 1: ✅ Revised — PO review corrections applied (rework checklist complete); later baseline notes now distinguish Collection from removed Solid code and recognize the new backup tooling without claiming deployed behavior
- Deliverable 2: ✅ Revised — `02-authorization-security-assessment.md`; **#818 review comments reconciled against `upstream/main` `0ae2d2df`** — fresh credential presentation, atomic token/state design, qualified revocation, current-email lifecycle, reliable D8 ledger, D7 authorization, data access/portability, and #876/#877 baseline updates; ready for re-review
- Deliverable 3: ✅ Preliminary design reconciled — `03-deletion-state-machine.md` now keeps D7 evidence screening parallel to ordinary deletion, makes receipt delivery independent of completion, and preserves the retention-clock boundary as an explicit approval item
- Founder decision packet: ✅ Issued (2026-11-24) — `founder-decision-requests.md` (O1–O7); ✅ cross-checked against the essay (2026-11-25) — the D7 anchors are settled, but the O6 retention-clock boundary still requires an approved resolution; the other six decision/infra requests also remain open
- Deliverables 4–6: ⏳ Pending (Deliverable 4 next; blocked sections marked "pending founder/infra confirmation" until O1/O2/O7 answered)
- Working branch: `issue-818-authorization-security`; documentation and isolated prerequisite code are under review. No production mutation or self-service deployment has occurred

**Questions Already Answered by Essay/Founder:**
1. ~~"Deleted member" anonymization~~ → Disassociation, NOT anonymization (text remains identifying)
2. ~~GDPR Article 9 implications~~ → Flagged as requiring particular analysis
3. ~~D7 holiday calendar~~ → Pacific Time, IANA timezone, DST-aware

**Questions Answered by Verification (2026-11-24):**
1. ~~Legacy model usage~~ → **Roster:** read-only legacy — GraphQL-exposed, read by 4 frontend components (`BuddyListWithPresence`, `MessageSend`, `MessageBox`, `UserSearchResults`), zero runtime writes, idempotent backfill to BuddyRelationship/UserBlock exists. **DirectMessage:** dead model (schema only; no Mongoose model, no GraphQL exposure, no frontend usage). BuddyRelationship fully replaced Roster in runtime writes.
2. ~~UserReputation persistence~~ → Current backend never writes it; reads stored legacy rows or computes on the fly (not saved); `conductScore` exposed on profile queries via `User.reputation` field resolver; `getUserReputation` query declared with no resolver
3. ~~Session revocation capability~~ → None exists; user-record deletion is the only immediate session killer; disabled accounts retain ≤15 min GraphQL access; refresh tokens (7-day) are killed immediately by the DB re-check

**Open Questions for Founder/Legal (refined):**
1. TermsAcceptance retention basis — analysis drafted from `docs/backend/terms-acceptance.md`; needs legal sign-off
2. VoteLog retention basis — verified legacy-only (never written by current backend); recommend treating as deletable personal data unless legal says otherwise
3. Current backup schedules and retention periods — not answerable from the repo; infra confirmation required
4. UserReputation/`conductScore` — delete stored rows with the account **and** retire the on-the-fly calculation path, or keep? (Founder policy decision, persistent-reputation concern)
5. ~~D7 timing anchor — does the 2-business-day hold / 30-day retention window start at deletion **request** or at **verified completion**?~~ → **Answered by the essay (cross-checked 2026-11-25):** both windows anchor at **verified account deletion** — the hold expires 11:59 p.m. PT on the second business day following verified deletion (deletion date not counted), and the 30-day window runs from verified deletion inclusive of the preliminary period; unqualified holds expire. The remaining open piece is the **retention-clock boundary between authorization and verified completion** (essay Appendix B) — engineering may propose alternatives in `03-deletion-state-machine.md`, but the resolution requires founder/legal approval and must not be selected implicitly.

→ **Cross-checked against the founder's essay (2026-11-25).** The five (plus the user-record tombstone choice and Roster sequencing) are consolidated with options, evidence, and recommendations in [`founder-decision-requests.md`](founder-decision-requests.md) (O1–O7). **O6 remains unresolved (retention-clock boundary between authorization and verified completion)** — see "Questions Answered by the Essay" below and `founder-decision-requests.md` (O6). Answers to the rest unblock Deliverable 4 and finalize the state machine.

**Questions Answered by the Essay (2026-11-25 cross-check):**
1. ~~D7 timing anchors~~ → Windows A and B both anchor at **verified account deletion**; the preliminary days count inside the 30-day cap; **unqualified holds expire** (a report earns the preliminary look and nothing more). Our earlier A2/B1 + isolate-all recommendation is withdrawn as inconsistent with the approved policy.
2. ~~Backup principle~~ → approved in three parts (active systems clean; backups isolated until documented expiration; deletions reapplied before restore re-enters normal use). Only **exact durations** remain open (Appendix C).
3. Design constraint on "Deleted member": **no reconstructible per-member voting history** — a single shared sentinel identifier across a member's votes is forbidden.

**Follow-up Issue Candidates (file after Stage A review; NOT part of #576):**

*Routed (2026-12-01):* the audit's security/privacy findings are tracked by the reviewer under **#851–#855** — do not re-file: #851 getRoster email exposure, #852 public read receipts, #853 presence/Invisible (closed with a new lastSeen defect found), #854 recipient emails in logs (closed — fixed by #858), #855 bookmark visibility (closed — founder-approved private).

1. ~~Enforce `accountStatus` in GraphQL context hydration~~ **resolved by #835** (immediate on HTTP, ≤60 s on subscriptions; `disableUser`/`enableUser` exist, moderator-gated)
2. ~~Add an admin mutation to set `accountStatus`~~ **resolved by #835** (`disableUser`/`enableUser`)
3. D8 audit/verification ledger infrastructure — partially unblocked: `StaffAction` (#835) is an append-only staff audit precedent, but a per-deletion verification ledger still does not exist
4. ~~Social-graph cleanup depends on the #582 frontend buddy-mutation contract fix~~ **resolved on current `main`** (frontend no longer sends Roster-shaped writes)
5. Roster retirement plan (backend read paths only now — frontend weaned; O4 decision narrowed) and DirectMessage schema removal
6. Per Critical Gaps 1–6: deletion workflow (D2), "Deleted member" disassociation (D3–D5), read-only enforcement (D4–D5), social-graph cleanup (D6), moderation hold workflow (D7), username/email reservation **implementation** (D9 — policy already established)

**Critical Gaps Identified:**
1. No account deletion workflow (D2)
2. No "Deleted member" disassociation (D3, D4, D5)
3. No read-only enforcement (D4, D5)
4. No social graph cleanup (D6)
5. No moderation evidence workflow (D7)
6. No username/email reservation (D9)
