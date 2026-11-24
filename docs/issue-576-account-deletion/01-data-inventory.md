# Stage A — Evidence-Linked Data Inventory

**Issue:** [#576 Document and Validate a Verified Account Deletion Runbook](https://github.com/QuoteVote/quotevote-next/issues/576)
**Branch:** `issue-576-account-deletion-audit`
**Date:** 2026-11-05 (revised 2026-11-24 — PO review corrections and runtime verification applied)
**Status:** In Progress — Stage A (no production mutation)

---

## Table of Contents

1. [Schema Overview](#schema-overview)
2. [Model-by-Model Inventory](#model-by-model-inventory)
3. [Current Deletion Behavior](#current-deletion-behavior)
4. [Policy Mapping Matrix](#policy-mapping-matrix)
5. [Gaps and Unknowns](#gaps-and-unknowns)
6. [Dependencies and Cross-References](#dependencies-and-cross-references)
7. [Next Steps](#next-steps)

---

## Schema Overview

**Database:** MongoDB via Prisma ORM
**Schema Files:** `quotevote-backend/prisma/schema/*.prisma`

**Counts (verified 2026-11-24):** **27 models total; 24 reference users** (corrected — previously reported as 22). 3 models have no user references and are out of scope: `Content`, `Creator`, `Domain` (verified unused by executable paths — see the #500 data-access audit note at `quotevote-backend/app/data/resolvers/tagResolver.ts:3-9`).

**Evidence labels used throughout this document:**
- ✅ **Verified** — behavior confirmed in runtime code (file:line cited)
- 📋 **Schema-only** — derived from the Prisma schema; no runtime code path examined
- ⚠️ **Legacy** — model exists but is **never written** by the current backend (read paths may exist)

### Runtime classification of the 24 user-referencing models (verified 2026-11-24)

| Status | Models |
|--------|--------|
| ✅ Runtime-active (17) | User, TermsAcceptance, Post, Comment, Quote, Vote, Reaction, Message, MessageRoom, Notification, Activity, BuddyRelationship, UserBlock, UserInvite, BotReport, Presence, Typing |
| ⚠️ Legacy — no runtime write path (7) | VoteLog, DirectMessage, Roster, UserReputation, UserReport, Tag, Collection |

Legacy notes: `UserReport` — `reportUser` is declared in the mutation SDL (`mutation_definition.ts:127`) but has **no resolver**; only `reportBot` (`userResolver.ts:862`) and `reportPost` (`postsResolver.ts:655`) write report data. `Tag` — read-only (`tagResolver.ts:42,71`); `createTag` declared, no resolver. `Collection` — dead per the #500 audit note. Details in the per-model sections.

### Models with User References

| Model | Collection | User Reference | Relation Type |
|-------|-----------|----------------|---------------|
| User | users | id (PK) | Primary account |
| TermsAcceptance | terms_acceptances | userId (FK) | Required |
| Post | posts | userId (FK) | Required |
| Comment | comments | userId (FK) | Required |
| Quote | quotes | userId (FK, mapped from `quoter`) | Required |
| Vote | votes | userId (FK) | Required |
| VoteLog | votelogs | userId (FK) | Required |
| Reaction | reactions | userId (FK) | Required |
| Message | messages | userId (FK) | Required |
| DirectMessage | directmessages | userId (FK) | Required |
| MessageRoom | messagerooms | userIds[] (array) | Array of IDs |
| Notification | notifications | userId (recipient), userIdBy (sender) | Required, optional |
| Activity | activities | userId (FK) | Required |
| Roster | rosters | userId, buddyId (FKs) | Required |
| BuddyRelationship | buddyrelationships | requesterId, recipientId (FKs) | Required |
| UserBlock | userblocks | blockerId, blockedUserId (FKs) | Required |
| UserInvite | userinvites | invitedById (FK) | Optional |
| UserReport | userreports | reporterId, reportedUserId (FKs) | Required |
| BotReport | botreports | reporterId, userId (FKs) | Required |
| UserReputation | userreputations | userId (FK, unique) | Required |
| Tag | groups | creatorId (FK), adminIds[], allowedUserIds[] | Required, arrays |
| Presence | presences | userId (FK, unique) | Required |
| Typing | typings | userId (FK) | Required |
| Collection | collections | userId (FK) | Required |

### Embedded User References

- **Post.votedBy**: Json field storing `{ type, userId }` objects or legacy user ID arrays
- **MessageRoom.userIds**: String[] array of participant ObjectIds
- **Message.readBy**: String[] array of ObjectIds who have read the message
- **Message.deliveredTo**: Composite type array with userId fields
- **User.followingIds/followerIds**: String[] arrays (denormalized social graph)
- **User.blockedUserIds**: String[] array (denormalized blocks)
- **Tag.adminIds/allowedUserIds**: String[] arrays

---

## Model-by-Model Inventory

### User Model

**File:** `prisma/schema/user.prisma`
**Collection:** `users`

**Fields with privacy implications:**
- `email` (unique, verified)
- `username` (unique, public)
- `name`, `bio`, `location`, `website`, `companyName` (profile data)
- `avatar` (Json, public)
- `password` (mapped to `hash_password` for legacy compatibility)
- `accountStatus` (AccountStatus enum: active, disabled, suspended, pending)
- `followingIds`, `followerIds`, `blockedUserIds` (denormalized social graph)

**Current deletion behavior:**
- ❌ **No deletion mechanism exists**
- `accountStatus` field exists but only supports: active, disabled, suspended, pending
- No "deleted" or "permanently_deleted" status

**Policy requirement (D1):**
- Account states: **active** or **permanently deleted** (no hibernation/pause)
- Deletion is irreversible; no reactivation
- Admin suspensions are separate from member-initiated deletion

**Gaps:**
1. Missing `deleted` status in AccountStatus enum
2. No deletion mutation or workflow
3. No email verification link flow
4. No session revocation mechanism
5. No deletion receipt email

**Unknowns:**
- How to handle username/email reservation after deletion (D9)
- Whether to hard-delete or soft-delete the User record
- Backup retention and processor obligations

---

### TermsAcceptance Model — ✅ verified (retention analysis added 2026-11-24)

**File:** `prisma/schema/user.prisma`
**Collection:** `terms_acceptances`

**Purpose:** Append-only proof of which Terms of Service version a member accepted

**Verified runtime behavior:**
- ✅ Written exactly once per (user, terms version) — nested atomically with user creation at registration (`app/data/utils/authentication.ts:236-242`) or invite completion (`app/data/resolvers/userInviteResolver.ts:598-604`)
- ✅ Server-derived values only: `userId` from the authenticated/invited identity (never client-forged); `termsVersion` and `termsHash` from server constants (`app/data/utils/termsPolicy.ts`) — the server never trusts a client-supplied hash or timestamp
- ✅ Unique per `(userId, termsVersion)`; a new Terms version creates a new row
- ✅ Not exposed on any public User GraphQL field; retrieval is intended to be admin-only (see `docs/backend/terms-acceptance.md`)

**What is retained:** `userId`, `termsVersion`, SHA-256 `termsHash`, `acceptedAt`, `source` (`direct_registration` | `invite_completion`). **No IP address, no user-agent, no device data.**

**Why it exists:** to prove, in a dispute or regulatory request, which Terms version a specific member accepted and when. Without it, terms enforcement is unverifiable.

**Actual legal/financial purpose:** candidate **contractual-obligation record** (GDPR Art. 6(1)(c) — proof of contract / compliance with a legal obligation). It is **not** a financial record. It is minimal: one row per accepted version, no behavioral data.

**Current deletion behavior:**
- ❌ No deletion mechanism; records persist indefinitely

**Gaps:**
- Retention policy after account deletion is undecided (pending legal review)
- If retained post-deletion, the `userId` link must be handled (e.g., replaced with an unlinkable one-way digest) — TBD by legal

**Recommendation for legal review:**
- If legal confirms Art. 6(1)(c) basis: retain **minimally and disassociated** (keep `termsVersion`/`termsHash`/`acceptedAt`/`source`; replace `userId` with an unlinkable digest). If no basis is confirmed: delete with the account. Decision reserved for legal review per PO (2026-11-24).

---

### Post Model

**File:** `prisma/schema/post.prisma`
**Collection:** `posts`

**Fields:**
- `userId` (FK, required) — author
- `title`, `text`, `url`, `citationUrl`, `attribution` (content)
- `upvotes`, `downvotes` (aggregate counts)
- `votedBy` (Json) — legacy voted user references
- `approvedBy`, `rejectedBy`, `reportedBy`, `bookmarkedBy` (String[] arrays)
- `deleted` (Boolean, default false) — soft-delete flag
- `messageRoomId` — linked chat room

**Current deletion behavior:**
- ✅ `deletePost` mutation exists (soft-delete via `deleted: true`)
- ✅ Soft-deleted posts return null in queries
- ✅ Post deletion is author-only (authorization check present)

**Policy requirement (D3, D4):**
- **D3:** On account deletion, remaining public contributions stay visible as "Deleted member"
- **D4:** Deleting original post removes source text, leaves stable deleted-post placeholder at permalink
- **D4:** Chat becomes read-only after post deletion

**Gaps:**
1. Account deletion does not disassociate posts from user (no "Deleted member" attribution)
2. Deleted post does not leave a stable permalink placeholder
3. Post deletion does not enforce read-only chat (no subscription/query gating)
4. Aggregate vote counts not validated against policy (D3: unwithdrawn votes remain in totals)

**Unknowns:**
- Whether `votedBy` Json field is still written (legacy shape vs. new shape)
- How to handle `approvedBy`/`rejectedBy`/`reportedBy` arrays containing deleted user IDs

---

### Comment Model

**File:** `prisma/schema/post.prisma`
**Collection:** `comments`

**Fields:**
- `userId` (FK, required) — author
- `postId` (FK, optional) — linked post
- `content` (text)
- `startWordIndex`, `endWordIndex` (passage-level comment span)
- `deleted` (Boolean, default false) — soft-delete flag

**Current deletion behavior:**
- ✅ `deleteComment` mutation exists (soft-delete via `deleted: true`)
- ✅ Soft-deleted comments are not editable
- ✅ Author-only deletion (authorization check)

**Policy requirement (D3, D4):**
- **D3:** On account deletion, remaining comments stay visible as "Deleted member"
- **D4:** Deleting individual comment leaves in-place tombstone: "Message deleted by its author"

**Gaps:**
1. Account deletion does not disassociate comments (no "Deleted member" attribution)
2. No tombstone text for deleted comments (only `deleted: true` flag)
3. Tombstone constant exists (`DELETED_MESSAGE_TEXT`) but not applied to comments

**Unknowns:**
- Whether passage-level comments (startWordIndex/endWordIndex) need special handling
- How to render deleted comments in UI (tombstone vs. hidden)

---

### Quote Model

**File:** `prisma/schema/post.prisma`
**Collection:** `quotes`

**Fields:**
- `userId` (FK, mapped from `quoter`) — quote author
- `quoted` (FK, optional) — legacy post-author ID
- `postId` (FK, required) — source post
- `quote` (text) — quoted passage
- `startWordIndex`, `endWordIndex` (passage span)
- `deleted` (Boolean, default false) — soft-delete flag

**Current deletion behavior:**
- ✅ `deleteQuote` mutation exists (soft-delete via `deleted: true`)
- ✅ Author-only deletion (authorization check)
- ✅ Soft-deleted quotes filtered in queries (`deleted: { $ne: true }`)

**Policy requirement (D4):**
- **D4:** Independently authored quote-and-response survives deletion of quoted source post
- **D4:** Source author may request voluntary removal through DMs; no automated consent workflow

**Gaps:**
1. Account deletion does not disassociate quotes (no "Deleted member" attribution)

**Intentionally out of policy (confirmed by PO 2026-11-24):**
- No quotation-notification mechanism — quote authors are **not** notified when a quoted source post is deleted. Excluded from the approved policy by design; **not a missing feature.**
- No dedicated removal-request workflow — source authors may request voluntary removal through DMs (D4); no automated consent workflow. Excluded from the approved policy by design; **not a missing feature.**

**Unknowns:**
- Whether `quoted` field is still written (legacy field)
- How to handle quotes of deleted posts in UI

---

### Vote Model

**File:** `prisma/schema/post.prisma`
**Collection:** `votes`

**Fields:**
- `userId` (FK, required) — voter
- `postId` (FK, required) — voted post
- `type` (VoteType: up, down)
- `startWordIndex`, `endWordIndex` (passage-level vote span)
- `tags` (String[])
- `content` (optional text)
- `deleted` (Boolean, default false) — soft-delete flag (withdrawal)

**Current deletion behavior:**
- ✅ `deleteVote` mutation exists (soft-delete via `deleted: true`)
- ✅ Vote withdrawal reduces aggregate counts (verified in code)
- ✅ Author-only deletion (authorization check)

**Policy requirement (D3):**
- **D3:** Previously unwithdrawn votes remain in aggregate totals after account deletion
- **D3:** Individual voter-to-account attribution/history must be removed
- **D3:** No stable "deleted voter" pseudonym that enables reconstructing voting history
- **D3:** Account deletion alone does not decrement existing counts

**Gaps:**
1. Account deletion does not sever voter-to-account link
2. Vote history APIs still expose user attribution
3. No mechanism to preserve aggregate totals while removing user attribution
4. VoteLog records still reference user

**Unknowns:**
- Whether passage-level votes need special handling
- How to handle `tags` and `content` fields after account deletion
- GDPR implications of civic posts/votes (Article 9 special-category opinions)

---

### VoteLog Model — ⚠️ legacy (retention analysis added 2026-11-24)

**File:** `prisma/schema/post.prisma`
**Collection:** `votelogs`

**Purpose (legacy):** audit log of vote actions in the legacy token economy (tokens spent, direction changes)

**Verified runtime behavior:**
- ⚠️ **Never written by the current backend.** No resolver, service, GraphQL type, or frontend usage writes or reads `votelogs` (repo-wide verification 2026-11-24; the Mongoose model at `app/data/models/VoteLog.ts` is referenced only by CRUD test scripts). All existing rows are pre-migration legacy data.

**What is retained:** `userId`, `voteId`, `postId`, `title`, `author`, `description`, `action`, `type` (up/down), `tokens`, `created` — a per-user behavioral voting history tied to a legacy internal token economy.

**Why it exists:** the legacy system logged each vote action with its token cost, apparently for an audit/history view. **No current feature consumes it.**

**Actual legal/financial purpose:** **weak.** The token economy is not a real currency; no current financial system writes or reads these records; no terms or policy references them as financial records. Calling VoteLog a "financial record" is not supportable today.

**Current deletion behavior:**
- ❌ No deletion mechanism; legacy records persist indefinitely

**Gaps:**
- Retention policy undecided (pending legal review)

**Recommendation for legal review:**
- Treat as **deletable personal data** — a per-user behavioral history with no active legal or financial purpose. Recommended: delete with the account. If legal insists on retention, disassociate `userId`. Decision reserved for legal review per PO (2026-11-24).

---

### Reaction Model

**File:** `prisma/schema/post.prisma`
**Collection:** `reactions`

**Fields:**
- `userId` (FK, required) — reactor
- `actionId`, `messageId` (FKs, optional) — reacted entity
- `emoji` (text)

**Current deletion behavior:**
- ✅ `deleteActionReaction` mutation exists (hard-delete)
- ✅ Author-only deletion (authorization check)

**Policy requirement:**
- Reactions are user-authored contributions; follow D3/D4

**Gaps:**
1. Account deletion does not remove or disassociate reactions
2. No clear policy on whether reactions are "contributions" or "metadata"

**Unknowns:**
- Whether reactions should be deleted, disassociated, or retained
- How to handle reactions on messages after account deletion

---

### Message Model

**File:** `prisma/schema/messaging.prisma`
**Collection:** `messages`

**Fields:**
- `userId` (FK, required) — author
- `messageRoomId` (FK, required) — chat room
- `userName` (optional) — cached author name
- `title`, `text` (content)
- `readBy`, `readByDetailed`, `deliveredTo` (read receipts)
- `deleted` (Boolean, default false) — soft-delete flag

**Current deletion behavior:**
- ✅ `deleteMessage` mutation exists (soft-delete via `deleted: true`)
- ✅ Only post-chat messages can be deleted (USER messageType forbidden)
- ✅ Deleted messages show tombstone: "Message deleted by its author"
- ✅ Author-only deletion (authorization check)

**Policy requirement (D4, D5):**
- **D4:** Deleting individual chat message leaves in-place tombstone
- **D5:** Direct messages cannot be deleted, unsent, or hidden
- **D5:** After account deletion, DM recipient retains history; sender becomes "Deleted member"

**Gaps:**
1. Account deletion does not disassociate messages (no "Deleted member" attribution)
2. No mechanism to make DM rooms read-only after account deletion
3. No subscription gating to prevent sending to deleted account

**Unknowns:**
- How to handle `readBy`/`readByDetailed`/`deliveredTo` arrays containing deleted user IDs
- Whether `userName` cache needs invalidation

---

### DirectMessage Model — ⚠️ dead (verified 2026-11-24)

**File:** `prisma/schema/messaging.prisma`
**Collection:** `directmessages`

**Verified classification: dead model — not in use anywhere in the current stack.**
- No Mongoose model exists (`app/data/models/` has `Message.ts` and `MessageRoom.ts`, no DirectMessage)
- No GraphQL type, resolver, or subscription references it
- No frontend usage — `ChatList.tsx`'s `isDirectMessage` is an unrelated local helper over `ChatRoom`, not this model
- Referenced only by the Prisma schema (including the `User.directMessages` relation, `prisma/schema/user.prisma:48`) and CRUD test scripts
- Current 1:1 chats use `MessageRoom` with `messageType: USER`

**Current deletion behavior:** N/A in runtime; any legacy production rows persist unmanaged.

**Policy relevance (D5):** none for the live system — the DM policy applies to `Message`/`MessageRoom`.

**Follow-up (filed separately after Stage A review):**
1. Confirm whether the production `directmessages` collection holds legacy documents
2. If empty: drop the model from the schema; if not: decide migration to `MessageRoom(messageType: USER)` or archival

---

### MessageRoom Model

**File:** `prisma/schema/messaging.prisma`
**Collection:** `messagerooms`

**Fields:**
- `userIds` (String[] array) — participant IDs
- `postId` (FK, optional) — linked post (for post-chat rooms)
- `messageType` (MessageType: USER, POST, SYSTEM)
- `isDirect` (Boolean) — legacy flag
- `lastSeenMessages` (Json) — per-user read state
- `unreadMessages` (Int)

**Current deletion behavior:**
- ❌ No deletion mechanism
- ❌ No mechanism to remove user from `userIds` array
- ❌ No mechanism to make room read-only

**Policy requirement (D4, D5):**
- **D4:** Post-chat room becomes read-only after post deletion
- **D5:** DM room becomes read-only after participant account deletion
- **D5:** Shared DM rooms survive independently of Buddy status (D6)

**Gaps:**
1. No mechanism to remove deleted user from `userIds`
2. No read-only flag or enforcement
3. No subscription/query gating for deleted users
4. `lastSeenMessages` contains deleted user IDs

**Unknowns:**
- How to handle room queries when participant is deleted
- Whether to keep deleted user in `userIds` for history or remove them

---

### Notification Model

**File:** `prisma/schema/messaging.prisma`
**Collection:** `notifications`

**Fields:**
- `userId` (FK, required) — recipient
- `userIdBy` (FK, optional) — sender/actor
- `label`, `status`, `notificationType`, `postId` (metadata)

**Current deletion behavior:**
- ✅ `removeNotification` mutation exists (soft-delete via `status: 'deleted'`)
- ✅ Recipient-only removal (authorization check)

**Policy requirement:**
- Notifications are derived records; follow D3/D6

**Gaps:**
1. Account deletion does not remove or disassociate notifications
2. No mechanism to handle notifications from deleted users
3. `userIdBy` may reference deleted accounts

**Unknowns:**
- Whether notifications should be deleted, disassociated, or retained
- How to render notifications from deleted users in UI

---

### Activity Model

**File:** `prisma/schema/activity.prisma`
**Collection:** `activities`

**Purpose:** Activity feed events (posted, voted, commented, etc.)

**Fields:**
- `userId` (FK, required) — actor
- `postId`, `voteId`, `commentId`, `quoteId` (FKs, optional) — related entities
- `activityType`, `content` (metadata)

**Current deletion behavior:**
- ❌ No deletion mechanism; records persist indefinitely

**Policy requirement:**
- Activity is a derived record; follow D3/D6

**Gaps:**
- Account deletion does not remove or disassociate activity records
- No clear policy on activity retention

**Unknowns:**
- Whether Activity records should be deleted or disassociated
- How to handle activity feed for deleted users

---

### Roster Model — ⚠️ read-only legacy, UI-active (verified 2026-11-24)

**File:** `prisma/schema/social.prisma`
**Collection:** `rosters`

**Verified classification: legacy with an active read path.**
- ❗ **Zero runtime write paths** — no mutation anywhere creates, updates, or deletes rosters; writes exist only in local fixture/test scripts
- ✅ GraphQL-exposed read: `getRoster` query (`app/data/resolvers/rosterResolver.ts:12-52`, read-only) plus `User.rosters` and `Tag.rosters` field resolvers
- ❗ **Four frontend components actively read it**: `BuddyListWithPresence`, `MessageSend`, `MessageBox`, `UserSearchResults` via `GET_ROSTER` (`quotevote-frontend/src/graphql/queries.ts:52-54`) — stale roster entries remain visible to other members until backfilled or removed
- ✅ `BuddyRelationship`/`UserBlock` fully replaced Roster in runtime writes (`buddyResolver.ts:154-209`, `userBlockResolver.ts:42-44`); no code path writes both collections
- ✅ One-time idempotent backfill exists: `scripts/roster-backfill.ts` (reads rosters, writes BuddyRelationship/UserBlock, never mutates rosters; `pnpm roster:audit` / `roster:backfill` / `roster:seed-fixtures`)
- ⚠️ Frontend buddy **write** mutations still send legacy Roster-shaped arguments — a known broken contract (#582; see `app/data/utils/frontendContract.ts:30-36`)

**Policy relevance (D6):** because the UI reads rosters, deletion cleanup must remove the deleted user's roster rows (or the backfill must run first), or other members' buddy lists keep surfacing the deleted account.

**Current deletion behavior:**
- ❌ No runtime deletion path for individual users' roster rows (backfill scripts are operator-run, not part of any workflow)

**Gaps:**
1. No deletion-workflow step covers rosters today
2. Retirement plan (post-backfill hard-drop) undecided

**Decision for founder:** confirm whether production `rosters` still holds un-migrated rows, and whether to (a) run the backfill as a deletion-workflow prerequisite, or (b) treat rosters as dead once the UI is weaned off `GET_ROSTER`.

---

### BuddyRelationship Model

**File:** `prisma/schema/social.prisma`
**Collection:** `buddyrelationships`

**Purpose:** Mutual buddy relationships (replaces Roster)

**Fields:**
- `requesterId`, `recipientId` (FKs, required) — participants
- `pairKey` (unique) — "<smallerId>:<largerId>"
- `status` (BuddyStatus: pending, accepted)

**Current deletion behavior:**
- ❌ No deletion mechanism

**Policy requirement (D6):**
- **D6:** Remove all incoming/outgoing Buddy relationships
- **D6:** Cancel pending Buddy requests

**Gaps:**
1. Account deletion does not remove BuddyRelationship records
2. No bulk deletion by requesterId or recipientId

**Unknowns:**
- How to handle pending vs. accepted relationships
- Whether to notify other party of relationship removal

---

### UserBlock Model

**File:** `prisma/schema/social.prisma`
**Collection:** `userblocks`

**Purpose:** User-to-user blocking

**Fields:**
- `blockerId`, `blockedUserId` (FKs, required) — participants

**Current deletion behavior:**
- ❌ No deletion mechanism

**Policy requirement (D6):**
- **D6:** Remove all incoming/outgoing UserBlock relationships

**Gaps:**
1. Account deletion does not remove UserBlock records
2. No bulk deletion by blockerId or blockedUserId

**Unknowns:**
- How to handle blocks after account deletion
- Whether blocked user should be notified

---

### UserInvite Model

**File:** `prisma/schema/social.prisma`
**Collection:** `userinvites`

**Purpose:** Invitation system

**Fields:**
- `email`, `code`, `status` (invite data)
- `invitedById` (FK, optional) — inviter

**Current deletion behavior:**
- ❌ No deletion mechanism

**Policy requirement:**
- UserInvite is an administrative record
- Retention basis may differ from account data

**Gaps:**
- Account deletion does not remove or disassociate invites
- No clear policy on invite retention

**Unknowns:**
- Whether UserInvite records should be deleted or retained
- How to handle pending invites from deleted accounts

---

### UserReport Model

**File:** `prisma/schema/social.prisma`
**Collection:** `userreports`

**Purpose:** User-to-user reports (harassment, spam, etc.)

**Fields:**
- `reportedUserId`, `reporterId` (FKs, required) — participants
- `reason`, `description`, `status`, `severity`, `adminNotes` (report data)

**Verified runtime behavior (2026-11-24):** ⚠️ **no runtime write path** — `reportUser(reportUserInput: ReportUserInput!)` is declared in the mutation SDL (`mutation_definition.ts:127`) but has **no resolver**; only `reportBot` (`userResolver.ts:862`, writes `botReport`) and `reportPost` (`postsResolver.ts:655`, writes a Post array field) exist. Existing `userreports` rows are legacy data. **D7 relevance:** the moderation-hold workflow's core model has no active write path today — D7 implementation will need to restore or replace it.

**Current deletion behavior:**
- ❌ No deletion mechanism; records persist indefinitely

**Policy requirement (D7):**
- **D7:** Pending reports trigger 2-business-day preliminary hold
- **D7:** Only incident-specific evidence eligible for hold
- **D7:** 30-day max investigative retention
- **D7:** Reports after departure remain possible

**Gaps:**
1. No mechanism to trigger preliminary hold on account deletion
2. No 2-business-day screening workflow
3. No 30-day automatic purge
4. No evidence isolation mechanism
5. No audit trail for reviewer qualification

**Unknowns:**
- How to calculate 2-business-day window (weekends, US federal holidays, Pacific Time)
- How to handle pending reports when account is deleted
- Whether reporter identity should be protected

---

### BotReport Model

**File:** `prisma/schema/social.prisma`
**Collection:** `botreports`

**Purpose:** Bot/spam reports

**Fields:**
- `userId`, `reporterId` (FKs, required) — participants

**Current deletion behavior:**
- ❌ No deletion mechanism; records persist indefinitely

**Policy requirement (D7):**
- Bot reports follow same retention policy as UserReports

**Gaps:**
- Same as UserReport model

**Unknowns:**
- Whether BotReport follows D7 policy
- How to handle if bot reports are separate from user reports

---

### UserReputation Model — ⚠️ persistent-reputation concern (analysis added 2026-11-24)

**File:** `prisma/schema/social.prisma`
**Collection:** `userreputations`

**Verified runtime behavior:**
- ⚠️ **Never written by the current backend** (writes exist only in tests/scripts)
- ✅ Read path: `loadUserReputation` (`app/data/resolvers/utils/reputation.ts:340-361`) reads a stored legacy row **raw**; if none exists it **calculates a fresh score on the fly and does not save it**
- ✅ Exposed on profiles via the `User.reputation` field resolver (`userResolver.ts:954-961`), consumed by frontend Profile components
- ❗ `getUserReputation(userId: String!): UserReputation` is **declared in the GraphQL SDL (`query_definition.ts:55`) but has no resolver** — a dead declaration
- ⚠️ `inviteNetworkScore` is a stub that always returns 0; report metrics are hardcoded 0 (TODOs at `reputation.ts:209-215`)

**What `conductScore` actually is (verified, `reputation.ts:141-159`):**
- A 0–500 behavioral score: neutral baseline 300, up to +100 for a favorable up/down-vote ratio, up to +50 for post count, up to +50 for comment count
- Weighted at **40% of `overallScore`** (`reputation.ts:32-36`)
- Derived entirely from public activity — **not** from reports (report metrics are unimplemented stubs)

**Persistent-reputation analysis (PO concern, 2026-11-24):**
- The **stored rows** are legacy data; the current backend does not perpetuate them
- However, the **on-the-fly calculation keeps the concept alive**: a user with no stored row still gets a computed, publicly displayed score. Removing stored rows alone does not stop reputation scoring — the calculation path itself (`User.reputation` resolver + frontend consumers) is a separate decision
- The score is per-user profiling (behavioral history reduced to a number, publicly displayed) — squarely the persistent-reputation tracking the founder flagged

**Current deletion behavior:**
- ❌ No deletion mechanism; stored legacy rows persist indefinitely

**Gaps:**
1. No deletion mechanism for stored rows
2. No policy on whether the on-the-fly calculation should exist at all

**Decision for founder (per PO 2026-11-24):** delete stored rows with the account **and** retire the on-the-fly `User.reputation` calculation, or keep the concept. This decision affects D3 (what "Deleted member" profiles expose) and the Stage B implementation scope.

---

### Tag Model

**File:** `prisma/schema/tag.prisma`
**Collection:** `groups`

**Purpose:** Content tags/groups (legacy "groups")

**Verified runtime behavior (2026-11-24):** ⚠️ read-only — `tag`/`tags` queries exist (`tagResolver.ts:42,71`); `createTag` is declared in the mutation SDL (`mutation_definition.ts:37`) but has **no resolver**. Existing rows are legacy data.

**Fields:**
- `creatorId` (FK, required) — creator
- `adminIds`, `allowedUserIds` (String[] arrays) — participants
- `privacy`, `title`, `description` (metadata)

**Current deletion behavior:**
- ❌ No deletion mechanism

**Policy requirement:**
- Tag creator/admin/allowed lists may contain deleted user IDs
- Follow D6 (social graph removal)

**Gaps:**
1. Account deletion does not remove user from Tag arrays
2. Tag creator may be deleted; no ownership transfer

**Unknowns:**
- How to handle Tag when creator is deleted
- Whether to remove deleted users from adminIds/allowedUserIds

---

### Presence Model

**File:** `prisma/schema/realtime.prisma`
**Collection:** `presences`

**Purpose:** Real-time presence/availability status

**Fields:**
- `userId` (FK, required, unique) — user
- `status`, `statusMessage`, `lastHeartbeat`, `lastSeen` (status data)

**Current deletion behavior:**
- ❌ No deletion mechanism

**Policy requirement:**
- Presence is ephemeral session data
- Should be removed on account deletion

**Gaps:**
1. Account deletion does not remove Presence records
2. No automatic cleanup on session end

**Unknowns:**
- Whether Presence records should be hard-deleted
- How to handle if user deletes account while online

---

### Typing Model

**File:** `prisma/schema/realtime.prisma`
**Collection:** `typings`

**Purpose:** Real-time typing indicators

**Fields:**
- `userId` (FK, required) — user
- `messageRoomId` (FK, required) — chat room
- `isTyping`, `timestamp`, `expiresAt` (status data)

**Current deletion behavior:**
- ✅ Typing indicators are cleaned up on room exit (in chatResolver)
- ❌ No deletion mechanism for account deletion

**Policy requirement:**
- Typing is ephemeral session data
- Should be removed on account deletion

**Gaps:**
1. Account deletion does not remove Typing records
2. No bulk deletion by userId

**Unknowns:**
- Whether Typing records should be hard-deleted
- How to handle if user deletes account while typing

---

### Collection Model

**File:** `prisma/schema/content.prisma`
**Collection:** `collections`

**Purpose:** User-curated post collections

**Verified classification (2026-11-24):** ⚠️ **dead** — Mongoose and Prisma models exist but there are **no executable GraphQL query or mutation resolver paths** on current main; Solid Pods portable state uses its own embedded schema (`app/solid/`). See the #500 data-access audit note at `tagResolver.ts:5-9`. Any production rows are legacy.

**Fields:**
- `userId` (FK, required) — owner
- `name`, `description`, `postIds` (collection data)

**Current deletion behavior:**
- ❌ No deletion mechanism

**Policy requirement:**
- Collection is user-authored content; follow D3

**Gaps:**
1. Account deletion does not remove Collections
2. No clear policy on collection retention

**Unknowns:**
- Whether Collections should be deleted or retained
- How to handle `postIds` array after account deletion

---

### Domain, Creator, Content Models

**File:** `prisma/schema/content.prisma`
**Collections:** `domains`, `creators`, `contents`

**Purpose:** External content references (Solid pods, etc.)

**Current deletion behavior:**
- ❌ No user references; not affected by account deletion

**Policy requirement:**
- These models do not reference User; not in scope

**Gaps:**
- None

**Unknowns:**
- None

---

## Current Deletion Behavior

### What Exists

1. **Soft-delete flags:**
   - Post: `deleted: Boolean`
   - Comment: `deleted: Boolean`
   - Quote: `deleted: Boolean`
   - Vote: `deleted: Boolean` (withdrawal)
   - Message: `deleted: Boolean`
   - Notification: `status: 'deleted'`

2. **Hard-delete mutations:**
   - Reaction: `deleteActionReaction`

3. **Tombstone text:**
   - Message: `DELETED_MESSAGE_TEXT = 'Message deleted by its author'`

4. **Authorization checks:**
   - Author-only deletion for Post, Comment, Quote, Vote, Message, Reaction
   - Recipient-only removal for Notification

### What Does NOT Exist

1. ❌ **No account deletion workflow**
2. ❌ **No "Deleted member" disassociation**
3. ❌ **No email verification link flow**
4. ❌ **No session revocation mechanism**
5. ❌ **No deletion receipt email**
6. ❌ **No bulk deletion by userId**
7. ❌ **No read-only enforcement for deleted post chats**
8. ❌ **No DM room read-only enforcement**
9. ❌ **No social graph cleanup**
10. ❌ **No moderation evidence hold workflow**
11. ❌ **No username/email reservation**
12. ❌ **No write path sets `accountStatus: 'disabled'`** — verified 2026-11-24: the field is read for enforcement (login, refresh, invite flows) but only registration/invite flows ever write it; no admin mutation exists to disable an account

---

## Policy Mapping Matrix

| Model | D1 Lifecycle | D2 Authorization | D3 Contributions | D4 Post/Chat | D5 DMs | D6 Social | D7 Moderation | D8 Fulfillment | D9 Identifiers |
|-------|--------------|------------------|------------------|--------------|--------|-----------|---------------|----------------|----------------|
| User | ❌ No deleted status | ❌ No workflow | N/A | N/A | N/A | N/A | N/A | ❌ No receipt | ❌ No reservation |
| TermsAcceptance | ❓ Retention? | N/A | N/A | N/A | N/A | N/A | ❓ Legal hold? | ❌ No verification | N/A |
| Post | ❌ No disassociation | ❌ No bulk delete | ❌ No "Deleted member" | ❌ No permalink | N/A | N/A | ❌ Evidence hold? | ❌ No verification | N/A |
| Comment | ❌ No disassociation | ❌ No bulk delete | ❌ No "Deleted member" | ❌ No tombstone | N/A | N/A | ❌ Evidence hold? | ❌ No verification | N/A |
| Quote | ❌ No disassociation | ❌ No bulk delete | ❌ No "Deleted member" | ❌ No source check | N/A | N/A | ❌ Evidence hold? | ❌ No verification | N/A |
| Vote | ❌ No disassociation | ❌ No bulk delete | ❌ Attribution remains | N/A | N/A | N/A | ❌ Evidence hold? | ❌ No verification | N/A |
| VoteLog | ❓ Retention? (⚠️ legacy, never written) | N/A | N/A | N/A | N/A | N/A | ❓ Financial? (claim is weak) | ❌ No verification | N/A |
| Reaction | ❌ No disassociation | ❌ No bulk delete | ❌ Attribution remains | N/A | N/A | N/A | N/A | ❌ No verification | N/A |
| Message | ❌ No disassociation | ❌ No bulk delete | ❌ No "Deleted member" | ✅ Tombstone exists | ❌ No read-only | N/A | ❌ Evidence hold? | ❌ No verification | N/A |
| DirectMessage | ⚠️ Dead (not in runtime) | N/A | N/A | N/A | N/A (dead) | N/A | N/A | N/A | N/A |
| MessageRoom | ❌ No user removal | N/A | N/A | ❌ No read-only | ❌ No read-only | ❌ DM survives | N/A | ❌ No verification | N/A |
| Notification | ❌ No disassociation | N/A | ❌ Attribution remains | N/A | N/A | N/A | N/A | ❌ No verification | N/A |
| Activity | ❌ No disassociation | N/A | ❌ Attribution remains | N/A | N/A | N/A | N/A | ❌ No verification | N/A |
| Roster | ❌ No removal (⚠️ UI reads it) | N/A | N/A | N/A | N/A | ❌ No cleanup | N/A | ❌ No verification | N/A |
| BuddyRelationship | ❌ No removal | N/A | N/A | N/A | N/A | ❌ No cleanup | N/A | ❌ No verification | N/A |
| UserBlock | ❌ No removal | N/A | N/A | N/A | N/A | ❌ No cleanup | N/A | ❌ No verification | N/A |
| UserInvite | ❓ Retention? | N/A | N/A | N/A | N/A | N/A | N/A | ❌ No verification | N/A |
| UserReport | ❌ No hold | N/A | N/A | N/A | N/A | N/A | ❌ No workflow | ❌ No verification | N/A |
| BotReport | ❌ No hold | N/A | N/A | N/A | N/A | N/A | ❌ No workflow | ❌ No verification | N/A |
| UserReputation | ❌ No removal | N/A | N/A | N/A | N/A | N/A | N/A | ❌ No verification | N/A |
| Tag | ❌ No user removal | N/A | N/A | N/A | N/A | ❌ No cleanup | N/A | ❌ No verification | N/A |
| Presence | ❌ No removal | N/A | N/A | N/A | N/A | N/A | N/A | ❌ No verification | N/A |
| Typing | ❌ No removal | N/A | N/A | N/A | N/A | N/A | N/A | ❌ No verification | N/A |
| Collection | ❌ No removal | N/A | ❌ Attribution remains | N/A | N/A | N/A | N/A | ❌ No verification | N/A |

**Legend:**
- ✅ Implemented
- ❌ Not implemented (gap)
- ❓ Requires legal/policy decision
- N/A Not applicable

---

## Gaps and Unknowns

### Critical Gaps (Blocking Stage B)

1. **Account deletion workflow (D2):**
   - Fresh authentication check
   - Consequence disclosure
   - Email verification link (30-min TTL, single-use)
   - Session revocation
   - Deletion receipt email

2. **"Deleted member" disassociation (D3, D4, D5):**
   - User attribution replacement in Post, Comment, Quote, Vote, Message
   - Aggregate vote preservation
   - Voter-to-account link severance

3. **Read-only enforcement (D4, D5):**
   - Post-chat read-only after post deletion
   - DM room read-only after account deletion
   - Subscription/query gating

4. **Social graph cleanup (D6):**
   - Remove all Buddy/Follow/Block relationships
   - Cancel pending requests
   - Update counts and indexes

5. **Moderation evidence workflow (D7):**
   - 2-business-day preliminary hold
   - 30-day max investigative retention
   - Evidence isolation and audit trail
   - US federal holiday calendar (Pacific Time)

6. **Username/email reservation (D9):**
   - Reserve old usernames
   - Allow email reuse with new internal ID
   - Prevent profile URL rebinding

### Legal/Policy Unknowns

1. **TermsAcceptance retention:**
   - Is this a contractual obligation record or personal data?
   - What is the lawful basis for retention?

2. **VoteLog retention:**
   - Is this a financial record (tokens spent)?
   - What is the lawful basis for retention?

3. **GDPR Article 9 implications:**
   - Civic posts/votes may disclose special-category opinions
   - What is the lawful basis for processing?

4. **Backup retention:**
   - What are the current backup schedules?
   - What is the justified retention period?

5. **"Deleted member" anonymization:**
   - Is disassociation sufficient for GDPR anonymization?
   - What about third-party copies and text content?

### Technical Unknowns

1. **Legacy model usage — ANSWERED (verified 2026-11-24):**
   - `DirectMessage`: dead — no model/resolver/exposure/frontend usage
   - `Roster`: read-only legacy — exposed and read by 4 frontend components; zero runtime writes; idempotent backfill exists
   - `UserReport`: no runtime write path (`reportUser` declared, no resolver) — D7 implementation must restore or replace it
   - `VoteLog` / `UserReputation` / `Tag` / `Collection`: never written by the current backend (legacy data)
   - Remaining: whether legacy documents exist in the production collections (founder/infra to confirm)

2. **Json field shapes:**
   - What is the current shape of `Post.votedBy`?
   - Is legacy shape still written?

3. **Denormalized arrays:**
   - How to handle `User.followingIds/followerIds/blockedUserIds`?
   - How to handle `MessageRoom.userIds`?
   - How to handle `Message.readBy/readByDetailed/deliveredTo`?

4. **Subscription gating:**
   - How to prevent sending messages to deleted account?
   - How to prevent notifications to/from deleted account?

5. **Search and indexes:**
   - How to handle search indexes after account deletion?
   - How to handle cached names and profile data?

---

## Dependencies and Cross-References

### Models with Circular Dependencies

- **User ↔ User:** followingIds, followerIds, blockedUserIds (denormalized)
- **MessageRoom ↔ User:** userIds array (participants)
- **Message ↔ Message:** readBy, deliveredTo arrays (read receipts)

### Models with Hard Foreign Keys (Prisma Relations)

All models with `userId` FK have Prisma relations that will fail if User is hard-deleted:
- Post, Comment, Quote, Vote, VoteLog, Reaction
- Message, DirectMessage, Notification, Activity
- Roster, BuddyRelationship, UserBlock, UserInvite
- UserReport, BotReport, UserReputation
- Tag, Presence, Typing, Collection

### Models with Soft References (Json/Arrays)

These models contain user IDs but no Prisma relations:
- Post.votedBy (Json)
- Post.approvedBy/rejectedBy/reportedBy/bookmarkedBy (String[])
- MessageRoom.userIds (String[])
- Message.readBy/readByDetailed/deliveredTo (String[]/composite)
- User.followingIds/followerIds/blockedUserIds (String[])
- Tag.adminIds/allowedUserIds (String[])

---

## Next Steps

### Immediate (This Document)

1. ✅ Inventory all models with user references
2. ✅ Document current deletion behavior
3. ✅ Map to D1–D9 policy requirements
4. ✅ Identify gaps and unknowns

### Stage A Deliverables (Next)

1. **Authorization/security assessment** — Document auth patterns, identify missing checks
2. **Conditional deletion state machine/runbook** — Design workflow, mark implemented/proposed
3. **Retention and GDPR analysis** — Analyze backup/processor obligations
4. **Synthetic-data fixtures and QA plan** — Design test scenarios for D1–D9
5. **Privacy Notice readiness assessment** — Identify demonstrable vs. requiring implementation

### Questions Already Answered by Essay/Founder

1. ~~Is "Deleted member" disassociation sufficient for GDPR anonymization?~~ **Answered:** No — "'Deleted member' is disassociation, not a guarantee of GDPR anonymization." Text content remains identifying.
2. ~~What is the US federal holiday calendar for D7 calculations?~~ **Answered:** "Monday–Friday, excluding U.S. federal holidays, in America/Los_Angeles (Pacific Time). Use the IANA timezone with daylight saving time handled automatically."
3. ~~What are the GDPR Article 9 implications?~~ **Answered:** Flagged — "Posts and votes may disclose Article 9 special-category opinions, requiring particular analysis." The 30-day policy does not establish GDPR compliance.

### Questions for Founder/Legal (refined 2026-11-24)

1. **TermsAcceptance retention** — retention analysis added (see model section). Is Art. 6(1)(c) contractual retention confirmed, and if so, is a disassociated form acceptable?
2. **VoteLog retention** — verified legacy-only with a weak financial claim (see model section). Delete with account, or retain disassociated?
3. **Backup schedules and retention periods** — verified NOT in the repo; infra questionnaire below.
4. ~~How should legacy models (DirectMessage, Roster) be handled?~~ **Answered by verification** — DirectMessage dead; Roster read-only legacy with UI reads. Remaining founder decision: run backfill as a deletion-workflow prerequisite vs. retire after UI weaning; confirm legacy production data.
5. **UserReputation/`conductScore`** — delete stored rows and retire the on-the-fly calculation, or keep? (see model section)

### Backup questionnaire for founder/infra (added 2026-11-24)

Verified: **no backup mechanism exists in the repository** — no scripts, no cron, no `mongodump`, no CI workflow; the database is externally hosted (replica set required for Prisma transactions, `scripts/check-replica-set.ts`). To complete Deliverable 4, the infra operator must confirm:

1. Provider and backup type (provider-automatic snapshots, PITR, external dumps?)
2. Snapshot schedule and retention period
3. Whether restores are tested, and where the restore runbook lives
4. Policy for replaying a deletion against restored backups (the issue requires: "verify restored-backup deletion replay before restored data becomes available to ordinary application use")
5. Log/processor retention (SendGrid delivery logs, any search index or cache stores)

---

## Appendix: File References

**Schema files:**
- `quotevote-backend/prisma/schema/user.prisma`
- `quotevote-backend/prisma/schema/post.prisma`
- `quotevote-backend/prisma/schema/messaging.prisma`
- `quotevote-backend/prisma/schema/social.prisma`
- `quotevote-backend/prisma/schema/realtime.prisma`
- `quotevote-backend/prisma/schema/activity.prisma`
- `quotevote-backend/prisma/schema/content.prisma`
- `quotevote-backend/prisma/schema/tag.prisma`
- `quotevote-backend/prisma/schema/enums.prisma`

**Resolver files:**
- `quotevote-backend/app/data/resolvers/userResolver.ts`
- `quotevote-backend/app/data/resolvers/postsResolver.ts`
- `quotevote-backend/app/data/resolvers/commentResolver.ts`
- `quotevote-backend/app/data/resolvers/quoteResolver.ts`
- `quotevote-backend/app/data/resolvers/chatResolver.ts`
- `quotevote-backend/app/data/resolvers/buddyResolver.ts`
- `quotevote-backend/app/data/resolvers/userBlockResolver.ts`
- `quotevote-backend/app/data/resolvers/notificationResolver.ts`

**Constants:**
- `DELETED_MESSAGE_TEXT = 'Message deleted by its author'` (in `utils/messageWrites.ts`)

---

## Appendix: Verification Log (2026-11-24)

Runtime verification performed per PO review. Method: repo-wide grep + resolver/schema/type-definition reads; every reclassification cites file:line. Schema reads alone are labeled 📋; runtime-confirmed behavior is labeled ✅/⚠️.

**Answered:**
1. **Model count** — 24 of 27 user-referencing (executive summary previously said 22)
2. **`DirectMessage`** — dead: no Mongoose model, no GraphQL exposure, no resolver, no frontend usage; schema + CRUD-test scripts only
3. **`Roster`** — read-only legacy: 4 frontend components read `GET_ROSTER`; zero runtime writes; idempotent backfill (`scripts/roster-backfill.ts`) writes BuddyRelationship/UserBlock only; frontend buddy writes are a known broken contract (#582, `frontendContract.ts:30-36`)
4. **`UserReputation`** — never written by the current backend; legacy rows read raw (`reputation.ts:340-361`) or computed on the fly (unsaved); `conductScore` exposed on profiles (`userResolver.ts:954-961`); `getUserReputation` declared without resolver (`query_definition.ts:55`)
5. **`VoteLog`** — never written by the current backend; no GraphQL exposure; no frontend usage (frontend "matches" were `QuoteVoteLogo.png` substrings)
6. **`UserReport`** — `reportUser` declared without resolver (`mutation_definition.ts:127`); only `reportBot` (`userResolver.ts:862-922`) and `reportPost` (`postsResolver.ts:655`) write report data
7. **`Tag`, `Collection`, `Domain`, `Creator`, `Content`** — no executable write paths (#500 data-access audit note, `tagResolver.ts:3-9`)
8. **Backups** — none in-repo; founder/infra questionnaire issued (see above)
9. **`accountStatus`** — read at login/refresh/invite flows; **not checked in GraphQL context** (≤15-min residual access window); no write path sets `disabled`
10. **TermsAcceptance** — written atomically at signup/invite completion with server-derived values (`authentication.ts:236-242`, `userInviteResolver.ts:598-604`)

**Runtime-active writes confirmed for:** Post, Comment, Quote, Vote, Reaction, Message, MessageRoom (`messageWrites.ts:93`), Notification (`notifications.ts:132`), Activity (`activities.ts:58`), BuddyRelationship (`buddyResolver.ts:154-209`), UserBlock (`userBlockResolver.ts:42-44`), UserInvite (`userInviteResolver.ts:227`), BotReport (`userResolver.ts:922`), Presence (`heartbeatResolver.ts:131,150,203`), Typing (`typingResolver.ts:93`), TermsAcceptance (nested).
