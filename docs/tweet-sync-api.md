# Tweet Sync API Contract (Device ↔ Companion App)

**Status:** Draft v1 (protocol version `1`)  
**Scope:** Companion / fork app concept. Not part of CrossPoint Reader core
mission (`SCOPE.md` treats live social clients as out of scope). This document
defines the LAN sync contract so an iPhone (or other) companion can feed an
offline tweet inbox on the e-reader.

## Roles

| Party | Responsibility |
|-------|----------------|
| **Companion app** (iPhone) | X OAuth, paid X API, timeline fetch, like/bookmark/hide execution |
| **Device** (e-reader) | Offline inbox, reading UI, local mark-read / favorite / bookmark queue |

The device never talks to X. The companion never renders the reading UI.

## Transport

- **Base:** same HTTP server used for File Transfer (port `80`)
- **Discovery:** reuse existing mDNS (`crosspoint.local` or fork hostname),
  on-screen IP, QR URL, and optional UDP `8134` `hello` probe
- **Content-Type:** `application/json; charset=utf-8` for all tweet endpoints
- **Auth (v1):** none — trusted LAN / device hotspot only (same trust model as
  today's file-transfer webserver). A shared sync token may be added in v2.
- **TLS (v1):** not required on the LAN hop

Sync is intended to be a short, user-initiated session (Join Network or Create
Hotspot), not a background always-on link.

## Protocol versioning

Every request and response that carries a body includes:

```json
"protocolVersion": 1
```

`GET /api/tweets/status` also returns `protocolVersion` and
`minProtocolVersion`.

| Device behavior | Companion behavior |
|-----------------|--------------------|
| Reject bodies with unsupported `protocolVersion` (`426` or `400` + error) | Read status first; refuse to sync if outside `[min, max]` |
| May accept older versions while advertising a newer max | Prefer the highest mutually supported version |

Additive JSON fields are backwards-compatible within a major `protocolVersion`.
Removing/renaming fields requires bumping `protocolVersion`.

## SD layout (device-owned)

```text
/.tweets/
  inbox.jsonl          # one Tweet record per line (upsert source of truth)
  state.json           # cursor / counts / last sync metadata
  actions.jsonl        # pending Action records (device → companion)
  media/               # reserved; empty in v1 (no image blobs)
```

Hidden tree. Companion must not WebDAV-edit these files directly — use the
HTTP API so the device can enforce limits and keep indexes consistent.

## Limits (v1)

Chosen for ESP32-C3 heap and short sync sessions:

| Limit | Value | Notes |
|-------|------:|-------|
| Tweets per `POST /api/tweets/sync` | 50 | Companion pages larger fetches across syncs |
| Max stored inbox tweets | 200 | Device may evict oldest **read** tweets first |
| Tweet `text` UTF-8 bytes | 4000 | Truncate on companion with `textTruncated: true` |
| Actions returned per sync | 100 | Oldest first |
| Action queue retained | 500 | Device drops oldest acked; refuses new local actions if full |
| Request body size | 256 KiB | Hard cap; return `413` |
| `authorName` / `authorHandle` | 64 / 32 chars | UTF-8 code units; truncate on companion |
| URL entries per tweet | 8 | Extra links omitted |
| Media descriptors per tweet | 4 | Metadata only in v1 |

## Objects

### Tweet

Minimal text-first record. IDs are **strings** (X snowflake IDs).

```json
{
  "id": "1948123456789012345",
  "authorName": "Jane Doe",
  "authorHandle": "janedoe",
  "createdAt": "2026-07-24T12:34:56Z",
  "text": "Hello from the timeline.\nSecond line.",
  "textTruncated": false,
  "conversationId": "1948123456789012345",
  "replyToId": null,
  "quotedId": null,
  "likeCount": 12,
  "repostCount": 3,
  "isFavorited": false,
  "isBookmarked": false,
  "urls": [
    {
      "display": "example.com/x",
      "expanded": "https://example.com/x"
    }
  ],
  "media": [
    {
      "type": "photo",
      "alt": "A desk with an e-reader"
    }
  ]
}
```

| Field | Required | Notes |
|-------|----------|-------|
| `id` | yes | Stable primary key; upsert key |
| `authorName` | yes | Display name |
| `authorHandle` | yes | Without leading `@` |
| `createdAt` | yes | RFC 3339 UTC |
| `text` | yes | Plain text; companion expands t.co where useful |
| `textTruncated` | no | Default `false` |
| `conversationId` | no | Thread root id when known |
| `replyToId` | no | Parent tweet id |
| `quotedId` | no | Quoted tweet id (quoted body not inlined in v1) |
| `likeCount` / `repostCount` | no | Display hints; may be stale |
| `isFavorited` / `isBookmarked` | no | Companion truth at push time |
| `urls` | no | Default `[]` |
| `media` | no | Descriptors only; `type` is `photo` \| `video` \| `gif` \| `other` |

**Upsert rules**

- Same `id` replaces the stored record (companion wins for content fields).
- Device-owned fields (`readAt`, local hide) are **not** overwritten by sync
  unless the companion sends an explicit action ack path that clears them.
- Unknown fields are ignored by the device.

### Action (device → companion)

```json
{
  "actionId": "a_01J6Z8K3Q9",
  "tweetId": "1948123456789012345",
  "type": "favorite",
  "createdAt": "2026-07-24T13:00:01Z"
}
```

| `type` | Meaning | Companion must |
|--------|---------|----------------|
| `favorite` | User favorited on device | Call X like endpoint |
| `unfavorite` | User removed favorite | Call X unlike |
| `bookmark` | User bookmarked | Call X bookmark |
| `unbookmark` | User removed bookmark | Call X unbookmark |
| `mark_read` | User read / scrolled past | Omit from future pushes; local analytics optional |
| `hide` | User hid tweet | Never push this id again for this account |

`actionId` is device-generated, opaque, unique in the queue. Companion acks by
id after successful X application (or durable decision to drop).

### Error object

```json
{
  "error": "protocol_mismatch",
  "message": "Device supports protocolVersion 1 only",
  "protocolVersion": 1
}
```

| `error` | Typical HTTP | When |
|---------|-------------:|------|
| `protocol_mismatch` | 400 / 426 | Unsupported version |
| `payload_too_large` | 413 | Body over cap |
| `batch_too_large` | 400 | `tweets.length` > 50 |
| `inbox_full` | 507 | No room even after eviction policy |
| `storage_error` | 500 | SD write failed |
| `busy` | 503 | Another sync in progress |
| `not_in_sync_mode` | 409 | Tweet API disabled outside sync activity |
| `invalid_json` | 400 | Malformed body |

## Endpoints

All paths are under the device HTTP root.

### `GET /api/tweets/status`

Capability handshake. Call this before every sync.

```bash
curl http://192.168.4.1/api/tweets/status
```

Response `200`:

```json
{
  "protocolVersion": 1,
  "minProtocolVersion": 1,
  "maxProtocolVersion": 1,
  "api": "tweet-sync",
  "device": "X4",
  "firmware": "tweetreader-0.1.0",
  "accountId": "u_123",
  "inbox": {
    "unread": 12,
    "total": 48,
    "capacity": 200
  },
  "actions": {
    "pending": 3,
    "capacity": 500
  },
  "lastSyncAt": "2026-07-24T12:00:00Z",
  "freeHeap": 92000,
  "sdFreeBytes": 12000000000
}
```

| Field | Notes |
|-------|-------|
| `accountId` | Last synced companion account key, or `null` if never synced |
| `inbox.*` | Device counts after last completed mutation |
| `lastSyncAt` | RFC 3339 or `null` |

### `POST /api/tweets/sync`

Single round-trip sync: push tweets + ack prior actions + pull new actions.

```bash
curl -X POST http://192.168.4.1/api/tweets/sync \
  -H "Content-Type: application/json" \
  -d @sync-request.json
```

#### Request

```json
{
  "protocolVersion": 1,
  "accountId": "u_123",
  "replaceAccount": false,
  "tweets": [ { "...": "Tweet" } ],
  "actionAcks": ["a_01J6Z8K3Q9", "a_01J6Z8K3QA"],
  "pruneRead": true
}
```

| Field | Required | Notes |
|-------|----------|-------|
| `protocolVersion` | yes | Must be supported |
| `accountId` | yes | Companion-stable account key (X user id string recommended) |
| `replaceAccount` | no | If `true` and `accountId` differs from stored, wipe inbox + actions first |
| `tweets` | no | Default `[]`; upsert list |
| `actionAcks` | no | Default `[]`; remove matching pending actions |
| `pruneRead` | no | Default `true`; after upsert, delete read tweets until under capacity |

**Account mismatch:** if `accountId` ≠ stored and `replaceAccount` is not
`true`, respond `409` with `error: "account_mismatch"`.

#### Response `200`

```json
{
  "protocolVersion": 1,
  "accountId": "u_123",
  "accepted": 40,
  "updated": 5,
  "skipped": 0,
  "evicted": 8,
  "acked": 2,
  "pendingActions": [
    {
      "actionId": "a_01J6Z9AA01",
      "tweetId": "1948123456789012345",
      "type": "favorite",
      "createdAt": "2026-07-24T13:00:01Z"
    }
  ],
  "inbox": {
    "unread": 45,
    "total": 80,
    "capacity": 200
  },
  "rejected": [
    {
      "id": "1948999",
      "error": "text_too_long"
    }
  ]
}
```

| Field | Notes |
|-------|-------|
| `accepted` | New ids written |
| `updated` | Existing ids replaced |
| `skipped` | Duplicate payload identical to stored (optional optimization) |
| `evicted` | Removed by prune/capacity policy this call |
| `acked` | Action ids removed due to `actionAcks` |
| `pendingActions` | Oldest-first, ≤ 100 |
| `rejected` | Per-tweet failures; other tweets still applied |

Processing order on device:

1. Validate protocol + body size + batch length  
2. Account check / optional wipe  
3. Apply `actionAcks`  
4. Upsert `tweets`  
5. Prune if needed  
6. Snapshot `pendingActions` + inbox counts  

### `GET /api/tweets` (optional debug)

Lists stored tweets for companion reconciliation. Not required on the hot path.

```bash
curl "http://192.168.4.1/api/tweets?cursor=0&limit=50&unreadOnly=1"
```

Response `200`:

```json
{
  "protocolVersion": 1,
  "cursor": 50,
  "done": false,
  "tweets": [ { "...": "Tweet plus device fields" } ]
}
```

Each element may include device fields:

```json
{
  "id": "1948123456789012345",
  "readAt": "2026-07-24T13:05:00Z",
  "hidden": false
}
```

### `POST /api/tweets/actions` (optional)

Device UI normally enqueues actions locally without HTTP. This endpoint exists
so a future debug harness (or on-device test) can inject an action.

```json
{
  "protocolVersion": 1,
  "tweetId": "1948123456789012345",
  "type": "bookmark"
}
```

Response `201`:

```json
{
  "protocolVersion": 1,
  "action": {
    "actionId": "a_01J6Z9BB02",
    "tweetId": "1948123456789012345",
    "type": "bookmark",
    "createdAt": "2026-07-24T13:10:00Z"
  }
}
```

## Sync session flow

```mermaid
sequenceDiagram
  participant Phone as Companion (iPhone)
  participant Device as Reader HTTP API
  participant X as X API

  Note over Device: User opens Tweet Sync mode<br/>(STA or hotspot)
  Phone->>Device: GET /api/tweets/status
  Device-->>Phone: protocol + inbox + pending counts
  Phone->>X: Fetch timeline / apply prior work
  X-->>Phone: Tweets
  Phone->>Device: POST /api/tweets/sync (tweets + actionAcks)
  Device-->>Phone: pendingActions + inbox
  Phone->>X: favorite / bookmark / hide as needed
  Note over Device: User leaves sync mode,<br/>reads offline
  Note over Device: Scroll = mark_read<br/>Confirm = favorite / bookmark
  Note over Phone: Next session acks those actions
```

### Companion algorithm (normative sketch)

1. Ensure device is reachable; `GET /api/tweets/status`.  
2. If `accountId` mismatch → prompt user → retry with `replaceAccount: true`.  
3. Load local outbox of unacked device actions from previous response; finish
   any still pending against X; collect successful ids as `actionAcks`.  
4. Fetch new tweets from X since last successful push; map to `Tweet` objects;
   strip/omit image bytes; truncate text to 4000 bytes.  
5. Prefer **unread-friendly** batches: do not re-push ids the device has
   `mark_read` or `hide` unless the user explicitly refreshed that tweet.  
6. `POST /api/tweets/sync` with ≤ 50 tweets.  
7. Persist returned `pendingActions` for step 3 next time.  
8. Repeat 4–7 if more timeline pages remain and user keeps sync mode open.

### Device reading semantics (companion-visible)

| UI gesture | Local effect | Enqueued action |
|------------|--------------|-----------------|
| Open / scroll past tweet | set `readAt` | `mark_read` (once) |
| Favorite | set local favorited flag | `favorite` |
| Unfavorite | clear flag | `unfavorite` |
| Bookmark | set local bookmarked flag | `bookmark` |
| Hide / dismiss | set `hidden` | `hide` |

Duplicate gestures must not create duplicate pending actions of the same
`type`+`tweetId` while one is still unacked.

## Idempotency

- Tweet upsert by `id` is idempotent.  
- Re-sending an `actionId` in `actionAcks` is a no-op once removed.  
- Re-posting the same logical user gesture while an identical pending action
  exists is a device no-op.  
- Companion may retry `POST /api/tweets/sync` safely after transport failure;
  partial apply is possible — treat response counters as authoritative when
  `200` is received.

## Media policy (v1)

- No image/video bytes over the sync API.  
- `media[].alt` / `type` may be shown as a one-line placeholder in the reader.  
- Future versions may add optional small dithered bitmaps under `/.tweets/media/`
  with a separate upload endpoint; that requires a protocol bump.

## Non-goals (v1)

- Posting tweets / replies from the device  
- Direct messages  
- Full thread expansion / quoted body inline  
- Streaming / push from companion while reading  
- End-to-end encryption of the LAN hop  
- Running against X API from firmware  

## Implementation checklist (later)

Firmware:

- [ ] Sync activity gate (`not_in_sync_mode` when inactive)  
- [ ] Handlers for `/api/tweets/status` and `/api/tweets/sync`  
- [ ] JSONL inbox + action queue with the limits above  
- [ ] Reader activity: list → read → enqueue actions  

Companion:

- [ ] Status handshake + account wipe UX  
- [ ] X → `Tweet` mapper + truncation  
- [ ] Action executor + durable ack outbox  
- [ ] Sync UI while device shows QR / IP  

## Document history

| Date | Protocol | Notes |
|------|----------|-------|
| 2026-07-24 | 1 | Initial draft contract |
