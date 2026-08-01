# Messaging Restructure Plan — Teams / Channels / Groups / Direct Messages

> Status: **proposed** (not yet implemented). This document specifies the changes
> to reshape the chat feature into the four-section workspace hierarchy.

## Context

The chat sidebar today has an ad-hoc layout (Search → interleaved "Recent" →
Channels → Users directory). The goal is to reshape it into the four-section
workspace hierarchy:

```
Teams          → Engineering, Sales, Design      (navigation to existing team pages)
Channels       → #backend, #product-launch, ...  (existing feature)
Groups         → temporary multi-person chats     (NEW: add a 3rd person to a 1:1)
Direct Messages→ 1:1 conversations                (existing feature)
```

### Decisions

- **Scope:** view + light wiring first. No large new subsystems.
- **Teams:** navigation only — the section lists teams and links to the existing
  `/teams/:slug` workspace pages. Channels are NOT nested under teams.
- **Groups:** real multi-person chat. Creating a group = being in a 1:1 DM and
  adding a 3rd person; a group only exists with **> 2 people**.

### Key design insight (what keeps this "light")

**A Group is modelled as a `channels` row with `kind='group'`.** This reuses the
entire existing channel stack — `channel_members`, `channel_messages`, threading,
the WebSocket send/fan-out path, E2E envelope-per-member encryption, and RLS
policies — instead of building a new multi-party conversation model. The
`messages` table (strictly 2-party) is left untouched. Groups differ from
channels only in: they're private, not discoverable/joinable by non-members, and
they render in their own sidebar section.

---

## Backend changes

### 1. Schema — add a `kind` discriminator to channels

`infra/postgres/init.sql` (the `channels` table, ~line 738):

- Add `kind TEXT NOT NULL DEFAULT 'channel'` plus the idempotent
  `ALTER TABLE channels ADD COLUMN IF NOT EXISTS kind TEXT NOT NULL DEFAULT 'channel';`
  (matches the existing `visibility` pattern directly below it).
- No new tables. Groups reuse `channel_members`, `channel_messages`,
  `channel_invites`, and the chat RLS policies unchanged.

### 2. Accept and store `kind` on create

- `chat/dto.rs` — add `pub kind: Option<String>` to `CreateChannelInput`.
- `chat/helpers.rs` — add `normalize_channel_kind(Option<&str>) -> &'static str`
  returning `"group"` for `"group"` else `"channel"` (mirror
  `normalize_channel_visibility`).
- `chat/channel_create.rs` — bind `kind` into the `INSERT INTO channels (...)`;
  include `"kind"` in the JSON response. For groups: force `visibility='private'`,
  and if `name` is empty allow it (display name derived client-side) — relax the
  current "name required" 400 only when `kind='group'`.

### 3. Scope groups to members only in the channel list

`chat/channel_queries.rs` (`get_channels`):

- Add `c.kind` to the SELECT and to the returned JSON.
- Add to the WHERE clause:
  `AND (c.kind <> 'group' OR mine.user_id IS NOT NULL)`
  so groups are visible **only to their members** (regular channels keep the
  existing scope-based discovery). **This is the one security-relevant line** —
  without it, groups would leak into the channel directory for the whole scope.

No changes needed to `chat/websocket.rs`, `channel_messages.rs`,
`channel_members.rs`, or the E2E path — a group is a channel to all of them.

---

## Frontend changes

### 4. Type + API

- `src/api/chat.ts` — add `kind: "channel" | "group"` to `ChatChannel`; add a thin
  `createChatGroup(memberIds: number[])` that POSTs `/api/chat/channels` with
  `{ kind: "group", visibility: "private", member_ids }` (reuses the same endpoint
  as `createChatChannel`).
- `src/chat/types.ts` — groups stay `type:"channel"` in the `Conversation` union
  (they *are* channels), so message fetch/send (`getChannelMessages`, the WS
  channel path) work with zero changes. The `kind` field drives only sidebar
  placement.

### 5. Sidebar — four sections

`src/chat/components/ConversationSidebar.tsx` is the single place to restructure.
Replace the current body with, top to bottom:

1. **Search** (keep the existing `global-search-box`).
2. **Teams** — new. Fetch via `listTeams()` (`src/api/workspace.ts`, already
   `GET /api/teams`); render each team as a row linking to `/teams/${slug}` with
   `useNavigate`. Navigation only, no chat state. Factor into a small `TeamNav.tsx`.
3. **Channels** — reuse `ChannelList`, filtered to
   `channels.filter(c => c.kind !== "group")`.
4. **Groups** — reuse `ChannelList` (or a thin wrapper) with
   `channels.filter(c => c.kind === "group")`; label section "Groups". No "+"
   create button here (groups are born from DMs, per the flow below).
5. **Direct Messages** — the existing DM UI. Reuse `PersonalChatList` (it already
   has an unused `section="recent"` mode rendering Unread + Recent subgroups) plus
   the people directory, consolidated under one "Direct Messages" header. The
   current interleaved `RecentConversations` (mixing DMs + channels) is replaced
   by this cleaner split.

Match section styling to the existing `.conversation-section-header` /
`.conversation-section-title` classes in `src/chat/chat.css`; add a `--teams` /
`--groups` modifier if a distinct color is wanted.

### 6. The "add a person to a 1:1 → create group" flow

- Add an **"Add people"** affordance in the DM conversation header
  (`src/chat/components/ChatHeader.tsx`) — visible only when the selected
  conversation is `type:"user"`.
- Clicking it opens a people picker (reuse the member-picker pattern from
  `ChannelCreateForm`/`ChannelSettingsPanel`). On confirm with ≥1 additional
  person, call `createChatGroup([peerId, ...pickedIds])`, then select the returned
  group as the active conversation and refresh the channel list
  (`refreshChannels` in `src/chat/hooks/useChatConversations.ts`).
- Enforce the ">2 people" rule in the UI: the confirm button is disabled until at
  least one person *beyond* the existing peer is chosen (peer + new + self = 3).
- **Behavior to surface in the PR:** the prior 1:1 history stays in the DM; the
  group starts fresh (no message migration). This is intentional and keeps the
  change light.

### 7. Wire fetch of teams

`src/chat/hooks/useChatConversations.ts` currently `Promise.all`s
users/channels/summary. Add `listTeams()` to that fan-out and expose `teams`,
passed down to `ConversationSidebar` (or fetch locally inside `TeamNav.tsx` —
either is fine; prefer the hook for one load).

---

## Critical files

**Backend:** `infra/postgres/init.sql`,
`backend/crates/wayve-server/src/chat/dto.rs`, `.../chat/helpers.rs`,
`.../chat/channel_create.rs`, `.../chat/channel_queries.rs`.

**Frontend:** `frontend/src/api/chat.ts`, `frontend/src/chat/types.ts`,
`frontend/src/chat/components/ConversationSidebar.tsx`,
`.../components/ChannelList.tsx`, `.../components/ChatHeader.tsx`,
`.../hooks/useChatConversations.ts`,
`frontend/src/api/workspace.ts` (`listTeams` — already exists),
`frontend/src/chat/chat.css`.

## Reused, not rebuilt

- `create_channel` handler + `channel_members` insert loop — group creation.
- `channel_messages` + `websocket.rs` channel send/fan-out — group messaging (no changes).
- `e2ee.ts` `recipientPublicKeysFor` (channel branch = all member public keys) — group E2E (no changes).
- Chat RLS channel policies — group access control (no changes).
- `listTeams()` / `/api/teams` — Teams navigation.
- `PersonalChatList` `section="recent"` mode — Direct Messages section.

---

## Verification

1. **DB migrate:** `just db-reset` (re-applies `init.sql`), confirm `\d channels`
   shows the `kind` column.
2. **Backend:** `cd backend && cargo build && cargo clippy -- -D warnings`; run
   `cargo test --no-fail-fast -- --test-threads=1` (existing chat tests must still
   pass — groups reuse channel paths).
3. **Frontend:** `cd frontend && npx tsc --noEmit && npm test`.
4. **End-to-end (drive the app — `just up`):**
   - Sidebar shows Teams, Channels, Groups, Direct Messages sections; Teams rows
     navigate to `/teams/:slug`.
   - Open a 1:1 DM, use "Add people", pick a 3rd user → a new group appears under
     **Groups**, is the active conversation, and sending a message delivers to all
     three (open the 3rd user's session to confirm real-time fan-out).
   - Confirm the group does NOT appear in the Channels list, and a scope-mate who
     is not a member cannot see it in their channel list (the `kind='group'`
     member-only WHERE clause).
   - Confirm E2E: the group message round-trips decrypted for all members
     (non-enterprise tier).
