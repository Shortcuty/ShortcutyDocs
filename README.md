# Shortcuty API v1

Create shortcut drafts, submit them for review, release updates, and check their status.

## Getting started

**Base URL:** `https://shortcuty.app/api/v1`

[Quickstart](#quickstart-create-a-draft-then-submit-it) · [Apple Shortcuts](#apple-shortcuts-setup) · [Endpoints](#endpoints) · [Fields](#shortcut-fields) · [Taglines](#taglines) · [Action counts](#action-counts) · [Errors](#errors-and-retries)

## Authentication

Get an API key from your account settings at [browse.shortcuty.app](https://browse.shortcuty.app). Shortcut and screenshot endpoints require this header:

```http
Authorization: Bearer YOUR_API_KEY
```

Only [Get Categories](#get-categories) is public. The [Shortcuty CLI](https://github.com/Shortcuty/Shortcuty-CLI) is also available.

## Quickstart: create a draft, then submit it

Replace the placeholders below with your own values.

### 1. Create a draft

```sh
curl --request POST 'https://shortcuty.app/api/v1/shortcuts' \
  --header 'Authorization: Bearer YOUR_API_KEY' \
  --header 'Content-Type: application/json' \
  --data '{"sharing_url":"https://www.icloud.com/shortcuts/REPLACE_WITH_ICLOUD_SHARE_ID","tagline":"A quick daily plan"}'
```

Save `shortcut.uuid` from the `201` response. This is the **Shortcuty UUID**, which is different from the ID in the iCloud link.

### 2. Submit the draft

```sh
curl --request POST 'https://shortcuty.app/api/v1/shortcuts/REPLACE_WITH_SHORTCUT_UUID/submit' \
  --header 'Authorization: Bearer YOUR_API_KEY'
```

Submission starts review and scanning, not approval.

### 3. Check its status

Use **GET** `/shortcuts/<uuid>` with the same Authorization header. The shortcut's `status` shows the result. For later version updates, use [Get Shortcut History](#get-shortcut-history).

## Request body formats

[Create Shortcut](#create-shortcut) and [Update Shortcut](#update-shortcut) support these formats with the same [field names](#shortcut-fields):

| Format | Content-Type | Client option |
|---|---|---|
| JSON | `application/json` | JSON object / Shortcuts **JSON** |
| URL-encoded Form | `application/x-www-form-urlencoded` | curl `--data-urlencode` |
| Multipart Form | `multipart/form-data` | curl `--form-string` / Shortcuts **Form** |

See the [JSON and Form examples](#update-examples) or the [validation reference](#request-validation-reference).

### Apple Shortcuts setup

In **Get Contents of URL**:

1. Set **Method → POST**.
2. Add **Authorization → `Bearer YOUR_API_KEY`** in Headers.
3. Choose **Request Body → JSON** or **Request Body → Form**.
4. Set the URL and add the fields for your task:

| Task | URL | Fields for a minimal example |
|---|---|---|
| Create a draft | `https://shortcuty.app/api/v1/shortcuts` | `sharing_url` as **Text** |
| Release an update | `https://shortcuty.app/api/v1/shortcuts/<uuid>/update` | `sharing_url`, `version`, `changelog`, all as **Text** |

Use the Shortcuty UUID in the update URL. For example, enter `1.2.0` in the version Text field. Additional fields and their types are in [Shortcut fields](#shortcut-fields).

## Endpoints

Paths below are relative to the base URL.

| Method | Path | Task |
|---|---|---|
| GET | `/categories` | [Get Categories](#get-categories) |
| POST | `/shortcuts` | [Create Shortcut](#create-shortcut) |
| GET | `/shortcuts/my` | [Get My Shortcuts](#get-my-shortcuts) |
| GET | `/shortcuts/<uuid>` | [Get Shortcut](#get-shortcut) |
| POST | `/shortcuts/<uuid>/update` | [Update Shortcut](#update-shortcut) |
| POST | `/shortcuts/<uuid>/submit` | [Submit Draft Shortcut](#submit-draft-shortcut) |
| GET | `/shortcuts/<uuid>/history` | [Get Shortcut History](#get-shortcut-history) |
| POST | `/upload/screenshot` | [Upload Screenshot](#upload-screenshot) |
| DELETE | `/shortcuts/<uuid>/screenshots/<screenshot_id>` | [Delete Screenshot](#delete-screenshot) |

## Categories

### Get Categories

**GET** `/categories`

**Authentication:** None.

**Response:** `200`, an object containing a `categories` array of valid category names. Use these values in the `category` or `categories` fields.

```json
{"categories":["Productivity","Utilities"]}
```

The example is abbreviated; the endpoint returns the full list.

## Shortcuts

### Create Shortcut

**POST** `/shortcuts`

**Body:** JSON or Form. `sharing_url` is required; see [Shortcut fields](#shortcut-fields) for optional fields. Use `auto_submit: true` to submit immediately, or omit it to create a draft.

**Response:** `201`, containing `message` and a [shortcut object](#shortcut-object). A submitted response also includes `scan_queued`.

```json
{
  "message": "Draft shortcut created",
  "shortcut": {
    "uuid": "123e4567-e89b-12d3-a456-426614174000",
    "status": "draft"
  }
}
```


### Get My Shortcuts

**GET** `/shortcuts/my`

Returns the authenticated account's shortcuts, including private shortcuts and all lifecycle statuses.

| Query parameter | Default |
|---|---|
| `page` | `1` |
| `per_page` | `20` |

**Response:** `200`, containing:

| Field | Value |
|---|---|
| `shortcuts` | Array of [shortcut objects](#shortcut-object) |
| `total` | Total matching shortcuts |
| `pages` | Total pages |
| `current_page` | Requested page |

### Get Shortcut

**GET** `/shortcuts/<uuid>`

Returns one shortcut. See [Visibility and pending versions](#visibility-and-pending-versions) for access rules.

**Response:** `200`, containing `shortcut`, a [shortcut object](#shortcut-object).

### Update Shortcut

**POST** `/shortcuts/<uuid>/update`

**Access:** Owner only.

**Body:** JSON or Form; see [Shortcut fields](#shortcut-fields). Requests with no applicable changes may return `400`. An explicit `tagline`, even if unchanged, can return `200` or `201`.

Draft edits apply immediately. Other edits follow the applicable approval or review flow. If a proposal is already pending, see [Replacing a pending update](#replacing-a-pending-update).

**Response:** `200` or `201`; see [Understanding successful responses](#understanding-successful-responses).

#### Update examples

**JSON**

```sh
curl --request POST 'https://shortcuty.app/api/v1/shortcuts/REPLACE_WITH_SHORTCUT_UUID/update' \
  --header 'Authorization: Bearer YOUR_API_KEY' \
  --header 'Content-Type: application/json' \
  --data '{"sharing_url":"https://www.icloud.com/shortcuts/REPLACE_WITH_ICLOUD_SHARE_ID","version":"1.2.0","changelog":"Bug fixes"}'
```

**URL-encoded Form**

For Form requests, let the client set `Content-Type`. Remove any manual `application/json` header; multipart clients must also generate their own boundary.

```sh
curl --request POST 'https://shortcuty.app/api/v1/shortcuts/REPLACE_WITH_SHORTCUT_UUID/update' \
  --header 'Authorization: Bearer YOUR_API_KEY' \
  --data-urlencode 'sharing_url=https://www.icloud.com/shortcuts/REPLACE_WITH_ICLOUD_SHARE_ID' \
  --data-urlencode 'version=1.2.0' \
  --data-urlencode 'changelog=Bug fixes'
```

**Multipart Form**

```sh
curl --request POST 'https://shortcuty.app/api/v1/shortcuts/REPLACE_WITH_SHORTCUT_UUID/update' \
  --header 'Authorization: Bearer YOUR_API_KEY' \
  --form-string 'sharing_url=https://www.icloud.com/shortcuts/REPLACE_WITH_ICLOUD_SHARE_ID' \
  --form-string 'version=1.2.0' \
  --form-string 'changelog=Bug fixes'
```

### Replacing a pending update

A new update request replaces the pending proposal. Include all unapproved changes and release notes you want to keep. Omitted proposal fields are dropped **except `tagline`**: omitting it preserves the pending tagline, including a pending clear, for compatibility with older clients. Send `tagline` explicitly to replace or clear it.

For example, if the pending proposal changes the URL and version, sending only `changelog` drops those proposed URL and version changes. Send all three fields to retain them.

### Submit Draft Shortcut

**POST** `/shortcuts/<uuid>/submit`

**Access:** Owner only; the shortcut must be draft or rejected.

**Body:** None.

**Response:** `200` when scanning is admitted, or `202` when admission is deferred for recovery. Both include `message` and `scan_queued`. The submission remains pending.

### Get Shortcut History

**GET** `/shortcuts/<uuid>/history`

**Access:** See the owner-only history rule in [Visibility and pending versions](#visibility-and-pending-versions).

**Response:** `200`, containing `shortcut_name`, `shortcut_uuid`, and a `changelog` array:

```json
{
  "shortcut_name": "Example Shortcut",
  "shortcut_uuid": "123e4567-e89b-12d3-a456-426614174000",
  "changelog": [{
    "version": "1.2.0",
    "action_count": null,
    "changelog": "Bug fixes",
    "date": "2026-10-15T12:00:00Z",
    "status": "pending",
    "sharing_url": "https://www.icloud.com/shortcuts/EXAMPLE_SHARE_ID",
    "changes": {"new_version": "1.2.0"}
  }]
}
```

Entries include approved, pending, and rejected updates. `changes` contains proposed field changes; sharing URLs are exposed separately in `sharing_url`.

Entries include nullable `action_count`; see [Action counts](#action-counts) for the exact-update rule.

### Visibility and pending versions

| State or resource | Owner's API key | Another account's API key |
|---|---|---|
| Initial draft, pending, rejected, or delisted shortcut | Available in list/detail | Detail returns `404` |
| Approved shortcut with a pending update | List/detail show the approved base version | Detail shows the approved base version |
| Update history | Includes pending, approved, and rejected entries | `404`, including for an admin key |

An initial submission is stored on the shortcut itself; history does not synthesize an entry for it. While an update is pending, the approved version stays live. Draft edits, visibility changes, and automatically approved edits can apply immediately.

## Screenshots

### Upload Screenshot

**POST** `/upload/screenshot`

**Body:** Multipart Form.

| Field | Required | Value |
|---|---|---|
| `file` | Yes | PNG, JPEG, or GIF image file |
| `shortcut_id` | Yes | Shortcuty UUID |

Maximum five screenshots per shortcut. File extensions and file content are validated.

**Response:** `200`, containing `screenshot` with `id`, `shortcut_id`, `filename`, `url`, `order`, and `created_at`.

### Delete Screenshot

**DELETE** `/shortcuts/<uuid>/screenshots/<screenshot_id>`

**Response:** `200`.

```json
{"message":"Screenshot deleted successfully"}
```

## Shortcut fields

The table is the request field reference for create and update. A dash means the field is not accepted by that endpoint.

| Field | Type | Create | Update | Values / limit |
|---|---|---|---|---|
| `sharing_url` | String | **Required** | Optional | iCloud shortcut sharing URL |
| `description` | String or null | Optional | Optional | Up to 500,000 characters |
| `tagline` | String or null | Optional | Optional | Single-line plain text; up to 120 Unicode scalar values **after normalization**; see [Taglines](#taglines) |
| `category` | String or null | Optional | Optional | Primary; legacy writes preserve secondaries; see [Multiple categories](#multiple-categories) |
| `categories` | String array | Optional | Optional | 1–3 unique preset names; requires `primary_category` |
| `primary_category` | String | With `categories` | With `categories` | Exactly one member; agrees with `category` if supplied |
| `category_revision` | Integer | Omit | With explicit category edits | Last response's revision; stale edits return `409` |
| `requires_ios26_ai` | Boolean | Optional; default `false` | Optional | Whether iOS 26 AI features are required |
| `updater_type` | String | Optional; default `none` | Optional | `shortcuty`, `third_party`, `none` |
| `visibility` | String | Optional; default `public` | Optional | `public`, `private` |
| `auto_submit` | Boolean | Optional; default `false` | — | Submit at creation instead of saving a draft |
| `version` | String | — | Optional | Up to 50 characters, e.g. `"1.2.0"` |
| `changelog` | String | — | Optional | Release notes, up to 10,000 characters |

`action_count` is a response-only field. Sending it in a create or update body returns `400`; it cannot override the server's count.

### Multiple categories

The legacy `category` remains the primary category.

Use exact names from [Get Categories](#get-categories). On update, send the last response's `category_revision`; stale revisions return `409` without changing fields.

```json
{
  "categories": ["Productivity", "Utilities", "Education"],
  "primary_category": "Productivity",
  "category_revision": 4
}
```

Omit all category fields to keep the current selection, including pending proposals. Send a one-element array with its primary to remove secondaries. Empty/null arrays, duplicates, unknown names, more than three members, missing/conflicting primary values and invalid types return `400` atomically. Form clients send one `categories` Text field containing a JSON array and separate Text fields for primary and revision.

Existing clients can continue sending only `category`. Selecting an existing secondary promotes it while retaining the other members. A new category replaces the old primary and preserves its secondaries, including when there are already three members. An unchanged legacy scalar preserves a pending primary selection. A blank/null scalar removes only the primary and promotes the first secondary; with no remaining members it preserves the existing uncategorized behavior. Historical uncategorized shortcuts return `category: null`, `primary_category: null`, and `categories: []`; no arbitrary category is assigned.

Responses put the primary first. Category-only edits preserve version/review behavior. Pending sets appear in history at `changes.categories` and `changes.primary_category`, publishing only on approval. Actual selection/proposal changes advance `category_revision`; legacy scalar-only clients do not need it.

Category browsing/filtering matches any membership. A shortcut counts once in each matching category, so adding category totals can exceed the total number of shortcuts. Pending, private and unapproved data do not enter public counts. Category filtering does not change search ranking.

### Taglines

`tagline` is optional single-line plain text displayed on cards and below the shortcut name.

Whitespace runs collapse to one ASCII space; surrounding whitespace is trimmed and text normalized to NFC. The limit is 120 Unicode scalar values after normalization, not bytes, UTF-16 units or grapheme clusters. Remaining control characters and lone surrogates return `400`. Decomposed `e` plus an acute accent becomes one `é`; a non-BMP emoji is one scalar.

| Request value | Create | Update |
|---|---|---|
| Omitted | Store no tagline (`null`) | Preserve the current tagline, or the tagline in an existing pending proposal |
| Nonblank string | Store the normalized text | Propose/apply the normalized replacement |
| `""`, whitespace-only, or JSON `null` | Store no tagline | Explicitly clear the tagline |
| Form text `null` | Store the literal word `null` | Propose the literal word `null`; use an empty Form field to clear |
| Number, boolean, array, or object | `400` | `400` |

For example, `{"tagline":"  A\r\nquick\tplan  "}` stores `A quick plan`. A tagline-only edit does not require a new sharing URL, version, or changelog:

```sh
curl --request POST 'https://shortcuty.app/api/v1/shortcuts/REPLACE_WITH_SHORTCUT_UUID/update' \
  --header 'Authorization: Bearer YOUR_API_KEY' \
  --header 'Content-Type: application/json' \
  --data '{"tagline":"A faster daily plan"}'
```

Clear it with JSON `--data '{"tagline":null}'` or Form `--data-urlencode 'tagline='`. Edit through `/update` before submitting a stored draft if needed.

Draft edits apply immediately. Editing an initial pending submission queues a new scan and leaves it pending. Approved shortcuts assess changed taglines in the normal review flow; an approved tagline remains live while its replacement is pending.

`shortcut.tagline` is returned in create/detail/list and ordinary public/app shortcut responses, subject to existing access rules; it is `null` when cleared. Pending/history changes expose an explicit clear as `changes.tagline: null`. A tagline-only edit leaves `version` unchanged; plain-text version and download-redirect endpoints retain their formats.

Tagline translations are separate from author source. Submissions/edits and opt-in translation reads may queue matching translations; changed or cleared text cannot reuse a stale translation. Creator API responses always return original text. Saved translation routes (outside V1): `GET /api/shortcuts/<uuid>/translations/<target>?include_tagline=1` and `POST /api/shortcuts/translations/batch` with `include_tagline: true` (numeric IDs from ordinary JSON metadata). Approved public shortcuts are readable anonymously; nonpublic/pending sources require an authorized owner/admin session, not a Creator API key. Opt-in source hashes include name, description and tagline (`shortcut-fields-v2`); legacy requests retain name/description hash. Use translated tagline only for matching target and `field_hashes.tagline` (SHA-256 of original UTF-8 text); otherwise use source. Never write translated display text back as source.

### Action counts

Shortcut objects in create, list, and detail responses include the additive read-only field `action_count`. Ordinary app/website JSON shortcut responses, including catalogue lists, trending/recommendations, search, categories, feeds, and detail, use the same field and semantics under their existing access rules.

| Value | Meaning |
|---|---|
| Nonnegative integer | Number of entries in the accepted workflow's original, validated `WFWorkflowActions` array |
| `0` | The inspected workflow has an empty action array |
| `null` | A count for the published version is unknown or temporarily unavailable |
| Field absent | An older server response; handle it as unknown |

For example, shortcut response objects may contain:

```json
{"version":"1.2.0","action_count":27}
```

```json
{"version":"1.2.0","action_count":0}
```

```json
{"version":"1.2.0","action_count":null}
```

Counts come from original workflow bytes and include control-flow and comment entries. Nested shortcuts are not expanded; this is a static stored-action count, not an execution estimate or AI analysis.

Only a proven accepted published version has a count. List/detail keep that count while an update is pending. Draft, pending, rejected, delisted or unproven records return `null`. A successful security assessment alone does not establish a count; reading it never triggers a scan.

History and ordinary detail `latest_update` include a count only for the exact currently accepted approved update. Older, pending, rejected or unproven entries return `null`, even when version labels or URLs match. Clients must handle unknown/missing separately from zero and show only nonnegative integers. Plain-text version endpoints and download redirects retain their formats. Counts do not expose private content or scan reports.

### Field names and common mistakes

| Use | Instead of |
|---|---|
| `sharing_url` | `link` |
| `changelog` | `changes` |
| `auto_submit` during creation | `submit` |
| The name extracted from iCloud | Sending the read-only `name` field |

Unknown and read-only request fields return `400`.

## Request validation reference

These rules apply to shortcut creation and update bodies.

| Rule | Accepted | Rejected |
|---|---|---|
| Body structure | Nonempty JSON object or Form fields at the top level | Empty body, JSON array, wrappers such as `data` or `shortcut` |
| Field uniqueness | Each field once | Duplicate JSON or Form fields, even with identical values |
| Text values | JSON strings or Form Text fields | JSON numbers, objects, or arrays for text fields |
| Boolean values | JSON `true` / `false`; Form text `true` / `false` (case and surrounding whitespace ignored) | JSON strings/numbers/null; other Form boolean text |
| Clearing optional values | JSON `null` for `description`, `category`, or `tagline` | JSON `null` for other fields; Form `null` remains literal text |
| Files | Use [Upload Screenshot](#upload-screenshot) | File parts in shortcut creation or update bodies |

## Response Fields

### Shortcut Object

| Field | Type / values |
|---|---|
| `uuid` | String; Shortcuty UUID |
| `name` | String; extracted from iCloud |
| `description` | String or null |
| `tagline` | String or null; normalized original author text |
| `sharing_url` | String |
| `version` | String or null |
| `action_count` | Nonnegative integer or null; read-only count for the accepted published version; see [Action counts](#action-counts) |
| `status` | `draft`, `pending`, `approved`, `rejected`, `delisted` |
| `category` | String or null, primary |
| `categories` | Array of names, primary first; empty only for legacy uncategorized records |
| `primary_category` | String or null; same primary as `category` |
| `category_revision` | Nonnegative integer for explicit edit concurrency |
| `created_at`, `updated_at` | ISO 8601 string or null |
| `requires_ios26_ai` | Boolean |
| `updater_type` | `shortcuty`, `third_party`, `none` |
| `visibility` | `public`, `private` |
| `rejection_reason` | String or null; included when status is rejected |

### Understanding successful responses

| Request | Status | Meaning |
|---|---|---|
| Create | `201` | A draft was created, or submitted when `auto_submit` is `true`. |
| Update | `200` | Draft/visibility edits applied, automatic approval completed, or an initial pending submission was edited. Read `message` for the outcome. |
| Update | `201` | An update was accepted for processing, scanning, or manual review. Approval is still required. |
| Submit | `200` / `202` | See [Submit Draft Shortcut](#submit-draft-shortcut). |

| Response field | Meaning |
|---|---|
| `message` | Describes the outcome. |
| `update_id` | Identifies an update record, when created or replaced. |
| `status` | For update-record responses, `pending` or `approved`. |
| `replaced_pending` | For update-record responses, whether an existing pending proposal was replaced. |
| `scan_queued` | When present, `true` means scan admission succeeded; `false` means it was deferred for automatic recovery. |

## Errors and retries

Errors use this JSON shape:

```json
{"error":"Field version must be a string"}
```

| Status | Meaning |
|---|---|
| `400` | Invalid body, field, value, or lifecycle action. Check the error message and [validation reference](#request-validation-reference). |
| `401` | Missing or invalid API key. |
| `403` | Inactive account or insufficient ownership for the requested change. |
| `404` | Not found or access is unavailable; see [Visibility and pending versions](#visibility-and-pending-versions). |
| `413` | Request exceeds the server's body size limit. |
| `415` | Missing or unsupported `Content-Type`; see [Request body formats](#request-body-formats). |
| `500` | Server error; the request may already have saved data. |

### Checking an uncertain result

After a server error or lost response, check the result before manually repeating a POST:

| You were trying to… | Check with GET |
|---|---|
| Create a shortcut | `/shortcuts/my` |
| Submit an initial version | `/shortcuts/<uuid>` |
| Release an update | `/shortcuts/<uuid>/history` |

These checks use the owner's Authorization header. A repeated update can [replace the pending proposal](#replacing-a-pending-update).

## Broken links and update notifications

Use **Report → Broken link** on a shortcut detail page if its iCloud link no longer opens. Repeating a report does not create another open report; submission limits keep the review queue useful. Reporting does not remove the shortcut.

Start an update changelog with the most useful change. After approval, notifications for a changed iCloud link can include a short plain-text excerpt (up to 180 characters) and open the correct Shortcuty detail page. Existing likes, follows and notification preferences still determine delivery. Pending or rejected release notes are never used.

## Requests API

[Requests API v1](REQUESTS-API.md) documents the separate session-authenticated Requests endpoints under `/api`.

## Publication and previous-version downloads

Publication is separate from review status and direct-link visibility. `is_published` defaults to `true`. Unpublishing removes public access/discovery but preserves UUID, approved history, likes, lifetime downloads and owner statistics. Republishing restores approved content without changing dates or notifying followers. Pending approvals do not republish a shortcut. Account and moderation restrictions still apply.

`allow_historical_downloads` defaults to `false`. Owners can enable it in Publication settings. Visitors can then download eligible, recorded public releases while the parent shortcut is currently approved, public and published. The additive changelog fields `download_available` and `download_path` identify available releases. `GET /api/shortcuts/{uuid}/versions/{update_id}/get` checks eligibility again, tracks using the existing shortcut-level dedupe and burst policy, and redirects to the original validated iCloud link. A version label is not a release identifier. Old releases without a public-publication receipt stay unavailable; iCloud availability is not guaranteed. Turning the setting off or unpublishing blocks new Shortcuty-provided downloads, but copied links and files cannot be revoked.

Current/latest download formats are unchanged. Existing v1 and v2 edits preserve publication settings and cannot change them. Use the session-authenticated owner endpoint `PUT /api/shortcuts/{uuid}/publication`:

```json
{"publication_revision": 0, "is_published": false, "allow_historical_downloads": false}
```

Pass the latest publication revision. Success returns the three fields with updated revision; `409` requires reload before another edit. Nonowner/missing targets return `404`. Public shortcut totals, creator statistics, discovery, rankings and publication-based Discord roles exclude unpublished shortcuts; owner historical analytics retain them. Republishing does not create engagement, change dates/deduplication or refresh ranking. Historical downloads contribute once to the shortcut total, not separate version analytics.

## Personalized recommendations

[For You API](FOR-YOU-API.md) documents the session-authenticated likes-based feed, private caching, snapshot pagination and unavailable-state handling. It is separate from the V1 API-key endpoints.

[Search and related-shortcut retrieval](SEMANTIC-RETRIEVAL.md) explains saved-translation and deterministic workflow signals, compatibility and partial coverage.
