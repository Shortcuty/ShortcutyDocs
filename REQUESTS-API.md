# Shortcuty Requests API

**Base URL:** `https://shortcuty.app/api`

## Authentication and availability

Use session cookies, not V1 API keys. Check `GET /requests/capabilities` (always available) before displaying entry points. Render new text as plain text. Authenticated writes require `Content-Type: application/json`, `X-Shortcuty-Request: 1`, and an exact Shortcuty browser Origin when supplied. Responses use `private, no-store`.

## Requests

### `GET /requests?filter=open|solved|my&limit=20&before=<uuid>`

→ `{requests:[Request],next_cursor:null|uuid}`. `my` requires sign-in. Default open, max limit 50, cursor anchored to server ordering.
### `POST /requests/suggestions`

`{title,body?:<0–1000>,exclude_request_id?:<uuid>,translation_locale?:<supported locale>}` → `{shortcuts:[ShortcutPreview],requests:[Request]}` (signed in; at most 3 each). Title 3–120. Exclude the request being edited. Locale selects saved display fields, not draft language; `X-Page-Language` is a fallback. Unsupported explicit locale returns 400. Only approved/public/published, account-eligible and unblocked candidates with current sources are returned. Suggestions are optional: unavailable results do not prevent posting. Debounce 600ms; discard stale draft/account/locale responses; no polling or automatic navigation.
### `POST /requests`

`{title,body,idempotency_key:<uuid>}` → `{request:Request}` (201). Title 3–120; body 1–5000. New writes are spam-checked and held Pending while text review is enabled; see Moderation.
### `GET /requests/<uuid>`

→ `{request:Request}`.
### `PUT /requests/<uuid>`

`{title,body}` (owner only). Edits clear acceptance, reopen and queue a new text review; moderator Hidden holds remain.
### `DELETE /requests/<uuid>`

`{}` (owner only; admins cannot delete another user's request) → `{deleted:true,request_id:<uuid>,tombstone:{request_id:<uuid>,deleted_at:<ISO UTC>,recoverable:true}}`. Idempotent withdrawal hides the request and discussion and cancels pending review/notifications. Older clients can read `deleted:true`.
### `GET /requests/<uuid>/tombstone`

(owner only) → `{tombstone:{request_id:<uuid>,deleted_at:<ISO UTC>,recoverable:true}}` without request text. `POST /requests/<uuid>/restore` `{}` (owner only) → `{request:Request}`. Restores as Open/Pending for fresh review; Hidden holds remain Hidden. Missing AI schema readiness returns 503. No automatic restore, purge or notification replay.
## Comments and solutions

### `GET /requests/<uuid>/comments?limit=20&before=<integer-id>`

→ `{comments:[Comment],next_cursor:null|id}`. Flat comments, oldest-to-newest; accepted comment separately pinned in Request, so pagination cannot lose it.
### `POST /requests/<uuid>/comments`

`{body,idempotency_key:<uuid>,solution:null|{kind:"shortcuty",shortcut_uuid:<uuid>}|{kind:"icloud",url:"https://www.icloud.com/shortcuts/<32hex>"}}` → `{comment:Comment}` (201). Body 1–3000; at most 2 solutions/request/user and 1000 comments/request. Shortcuty solutions require an approved/public shortcut and eligible author at every read/write/accept/delivery. iCloud URLs must be canonical HTTPS without query, fragment, credentials or port.
### `DELETE /requests/<uuid>/comments/<id>`

`{}` (comment author/admin); accepting a removed or hidden solution is forbidden. Removing an accepted solution reopens the request and clears the pin.
## Votes, followers and acceptance

### `PUT /requests/<uuid>/vote`

`{wanted:true|false}` → `{request:Request}`. Idempotent; “I want this too” does not follow or earn points.
### `PUT /requests/<uuid>/follow`

`{following:true|false,muted:true|false}` → `{request:Request}`. Both fields required; idempotent. Following explicitly opts into future activity; see Notifications.
### `POST /requests/<uuid>/accept`

`{comment_id:<integer>}` → `{request:Request}` (requester/admin only; visible solution required). First nonself acceptance awards 10 nonmonetary points once per request. Self acceptance earns no points and consumes the award slot. Edit, withdrawal, restore, reopen, reassignment, or later acceptance cannot reaward or transfer points. Moderator fraud reversal is permanent.
### `POST /requests/<uuid>/reopen`

`{}` → `{request:Request}` (requester/admin).
## Reports, blocking and reputation

### `POST /requests/<uuid>/reports`

`{reason:"spam"|"abuse"|"unsafe_link"|"other",body:<0–1000>,comment_id:null|integer}` → `{reported:true}`. Repeated reports deduplicated per reporter/target.
### `PUT /requests/blocks/<user-id>`

`{blocked:true|false}` → `{blocked:bool}` (signed in). Applies bidirectionally to Requests visibility, interactions and delivery.
### `GET /users/<user-id>/request-reputation`

→ `{user_id,request_points,requests_solved}`. Counts eligible public accepted requests; points are summed audited awards (may persist after reopening), neither metric is a security endorsement.
### `GET /requests/profiles/<username>`

→ `{username:<canonical>,target_ref:null|<64hex>,requests_solved:null|<integer>,viewer:{is_self,blocked_by_viewer,can_block}}`. Resolve public profiles by canonical username, never their legacy placeholder numeric ID. Guests receive no target reference/block capability. Blocked visibility suppresses the count while preserving only the viewer's own Unblock state. No private rewards/real numeric identity is returned.
### `PUT /requests/profiles/<username>/block`

`{blocked:<bool>,target_ref:<last reference>}` → `{username,target_ref,blocked}`. Existing cookie/header/Origin guards apply. The opaque reference is viewer-bound, not an encoded ID or independent authorization. Renamed/reassigned/stale targets return `409 REQUESTS_TARGET_CHANGED`; refetch and require a fresh user action, never automatically retry the block. Unblock never replays notifications. Existing numeric Requests-author endpoints remain compatible.
## Administration

* Admin: `GET /admin/requests/reports?limit=20`, `GET /admin/requests/pending?limit=20`, `POST /admin/requests/<uuid>/moderate` `{hidden:boolean,comment_id:null|integer,reason:<1–1000>}` → `{moderated:true}` (audited; approve pending with hidden false), `POST /admin/requests/<uuid>/reverse-award` `{reason:<1–1000>}` → `{reversed:true}` (audited once).

## Response objects

`Request`: `{id:<uuid>,title,body,status:"open"|"solved",moderation_status:"approved"|"pending"|"hidden",author:{id,username,profile_picture:null|"/uploads/<safe-relative-path>"},created_at:<ISO UTC>,updated_at:<ISO UTC>,wanted_count,comment_count,viewer:{is_owner,can_moderate,wanted,following,muted},accepted_comment:null|Comment}`.

`Comment`: `{id:<integer>,request_id:<uuid>,body,moderation_status,author:{id,username,profile_picture:null|"/uploads/<safe-relative-path>"},created_at:<ISO UTC>,solution:null|{kind,shortcut_uuid:null|uuid,url,review_status:"unreviewed"|"published_on_shortcuty"}}`. Hidden/unavailable Shortcuty solutions return `solution:null` without private metadata or URLs. A request is projected open when its accepted solution becomes unavailable.

## Moderation

Pending content is visible only to its author and moderators. AI approval publishes benign text; uncertain or flagged text remains for human review. Owners and moderators may receive nullable `approval:{state,code,retry_at}` on requests/comments. States: `queued|scanning|retrying|needs_review|failed|approved|cancelled`; `code` is a sanitized finite status code and `retry_at` is nullable ISO UTC. Public viewers receive no private review diagnostics; provider prose, prompts and responses are not exposed. `moderation_status`, not the job state, determines publication. Approved open requests remain in Open; Pending stays in My/owner detail. Only bounded text and proposed-link metadata are sent to OpenAI for moderation, not linked workflows; no fallback provider is used. Links are not fetched or executed. `published_on_shortcuty` and text approval do not certify safety or authorship. Review retries at most five times per revision within 24 hours, with two concurrent calls; edits, withdrawals, restrictions and moderator decisions prevent stale approvals. Pausing AI with schema readiness retained leaves new content Pending.

## Errors

Errors `{error:<stable code>}`: 400 invalid input, 401 sign-in, 403 permissions/account capability/CSRF, 404 unavailable/blocked/hidden target, 409 conflicting idempotency key/state, 413 >16KiB payload, 429 rate/quota, 503 disabled/unready. Requests errors start `REQUESTS_`; existing authentication/account restriction guards keep their established response shapes. Native clients send the request header but do not need an Origin. No bearer-only route support is added.

## Limits

Admission: 120 authenticated mutation attempts/hour/user, even when later denied; 3 creations/day/user; 30 comments/day/user; 60 interaction writes/hour/user; 5 accept/reopen changes/hour/user; 10 reports/day/user. Max 100 followers/request and 200 active follows/user. Award limits: 50 points/day/recipient and 10 points/30 days per requester/recipient pair; acceptance beyond them returns 429. No analytics or fingerprinting.

## Notifications

Only explicitly followed requests send new activity to current eligible followers. Creation, voting and commenting do not auto-follow; no actor/self notifications. Unfollow/mute cancels pending delivery. `request_activity` also applies; absent preference defaults enabled only for explicit follows. Pending comments retain submission-time follower events, released on approval within 24 hours; request approval is not a broadcast. Delivery rechecks visibility, restrictions, follow state and global preference. `notifications` capability is `inbox_only` or `inbox_and_push`; push goes only to eligible registered devices for new activity. No replay to later followers/devices or of existing inbox events. Lock-screen copy excludes authored text; provider acceptance does not prove display, and OS permission is required.

## Previews

Request authors, commenters, proposers and accepted solvers use `author.profile_picture`, a validated relative avatar path or null. Reuse the client's normal avatar fallback.

`ShortcutPreview`: `{uuid,name,tagline,icon_filename,url,author:{id,username,profile_picture},description?,display_fields?:{name,tagline,description},display_locale?}`. Links derive from validated UUIDs and canonical Shortcuty origin. Compose suggestions provide source `description` ≤280 characters and saved display name/tagline/description ≤120/160/280 for the chosen locale. Prefer matching-locale display fields; fall back per field to source when missing, stale, blank or wrong-locale. Requests include plain `body_preview` ≤280 and original `body` in their source language. Render preview text as plain text, not HTML or Markdown. Missing translations do not trigger translation work.

Shortcuty solutions include nullable `solution.shortcut:ShortcutPreview`, including pinned accepted comments. They retain source fields; missing previews retain authorized legacy links or `solution:null`. Older clients can ignore additive fields.

Compose suggestion limits: 180/hour/account and 30/minute burst; separate from mutation/creation quotas. Draft text and results are not durably stored or tracked; opaque vectors/keys may live briefly in bounded RAM. Suggestions use existing public shortcut relevance signals with optional lexical fallback; results do not trigger automatic posting, points, following or notifications.
