# For You API

`GET /api/recommendations/for-you` returns recommendations for the current authenticated app/web account. It uses a session, not a V1 API key; supplying another account ID is unsupported. The legacy `/api/recommendations/for-me` alias retains its top-level `shortcuts` array.

## Request

| Query | Behavior |
|---|---|
| `limit` | Default 20; positive integer, capped at 40. Legacy alias defaults to 10. |
| `cursor` | Opaque next cursor from this account's previous response. |
| `refresh=0` or `refresh=1` | Accepted for older clients; ignored. |

Unknown or repeated parameters return `400`. Account restrictions apply.

## Response

```json
{
  "shortcuts": [],
  "feed": {
    "kind": "for_you",
    "state": "no_matches",
    "available": false,
    "personalized": true,
    "reason": null,
    "snapshot_id": null,
    "generated_at": null,
    "expires_at": null,
    "refresh_after_seconds": 21600,
    "next_cursor": null,
    "has_more": false,
    "limit": 20
  }
}
```

Ready responses contain standard shortcut cards, including categories and nullable action counts. Cursors belong to one account and snapshot; do not combine pages from different snapshots.

| State | HTTP | Client behavior |
|---|---|---|
| `ready` |200| Show only when `available`, `personalized` and nonempty. |
| `needs_likes`, `no_matches` |200| Hide the entry and feed. |
| `sign_in_required` |401| Clear account-scoped results and hide. |
| `unavailable` |403/503| Hide; respect account restrictions and `Retry-After` when present. |
| `snapshot_expired` |409| Discard cursor and reload the first page once. |
| `rate_limited` |429| Respect `Retry-After`. |

Non-ready results have `available=false` and an empty `shortcuts` array. Neither route falls back to a general feed or promotional empty state. Errors and empty responses must not change navigation.

## Refresh and privacy

Snapshots last six hours from server generation. Only a saved like/unlike change permits an earlier normal rebuild. `refresh_after_seconds` is the time remaining; clients cannot force a rebuild. Server restart or cache eviction can expire a snapshot. A stale cursor returns `409` without recomputing; revalidate with a first-page GET after expiry or account changes. Limits: 12 reads/minute/account/process, two concurrent calculations/process, one active read per account.

Responses use `private, no-store`, CDN `no-store`, and `Vary: Cookie, Authorization`. Bypass shared caches and clear local results on sign-out or account replacement. Home shows up to six cards and See All; paginate only in the full view.

Ranking uses fresh embeddings of public shortcuts the account liked. Own, already liked, restricted, unpublished, blocked-creator and viewer-reported items are excluded. Visibility, publication, blocks, viewer reports, source freshness and account restrictions are rechecked on reads without reranking. No likes or history are sent to a model provider, and no persistent personal vector or new tracking is created. The process-local private cache expires without processing inactive accounts.
