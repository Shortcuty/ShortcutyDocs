# Discovery criteria and public version comparisons

Preview: discovery criteria and version comparisons are gated by server and client readiness.

## Discovery

`GET /api/discover` accepts `category` (canonical category, including secondary-category membership), `q`,
`sort`, `per_page` and filter-bound `cursor`. It adds `min_actions` and
`max_actions`: inclusive decimal integers in `0…2147483647`, with minimum no larger
than maximum. Unknown counts do not match a count filter. Known zero does.
Duplicate, unsupported, malformed and inverted parameters return 400.

`GET /api/discover/filters` returns contract version 1 and boolean `app`,
`category` and `action_count` capabilities. It accepts no query parameters.
The `app` parameter and app lookup endpoint remain supported for compatibility.

Discovery uses counts for the exact accepted public version only; pending or unproven counts never match. Permanent deactivation restrictions apply to published metadata, and temporarily banned authors are excluded from action-count filters. Capture is limited to 1000 candidates, with existing truncation semantics. Eligibility is rechecked on each page. `applied_filters` and cursor fingerprints include both count bounds.

## Comparison

`GET /api/shortcuts/<identifier>/versions/compare?from_update_id=21&to_update_id=22`
accepts exactly two distinct positive INT update IDs. Version labels are display
text, not identifiers. Non-V1 changelog entries may include `update_id`.

Version comparison is disabled by default. Both distinct update IDs must belong to the same currently approved, public shortcut and be approved. Owners/admins have no broader access. Account restrictions, visibility and update status are checked throughout; ineligible, cross-shortcut, pending, rejected and private targets return `404`. Responses use `Cache-Control: private, no-store`. Temporary bans preserve published release notes but suppress counts and optional evidence, including a ban detected during reads.

The version-1 response contains `scope: approved_public_updates`, `before` and
`after` with update ID, version, exact stored release notes/date, nullable action
count and evidence availability. `changes` has `apps`,
`capabilities` and `url_hosts`, each with boolean `available`, and nullable
`added`/`removed` arrays. Unavailable arrays are null, never empty. Available empty
arrays mean no difference in recorded static evidence, not proof that a workflow
has no capability or network behavior.

`evidence_basis` is `static_published_workflow_evidence`, `runtime_consent` is
`unknown`, and `network_activity` is `not_observed`.
Capabilities and URL hosts reflect static workflow evidence, not observed runtime behavior. Hosts are normalized HTTP(S) hostnames; apps are bundle IDs.

## Historical version evidence

Evidence is captured only when an exact approved update becomes the current accepted public publication. It may contain the accepted action count alone or the available static metadata for that exact approval. Missing or invalid evidence remains unknown, including historical releases without receipts, initial releases without an update ID, private approvals, and metadata refreshes.  If historical evidence is unavailable, release notes remain readable, and only the proven current update's count can be returned. Versions are not matched by display label or URL.

## Interface

Discovery and comparison availability are controlled separately for app and website; website comparisons are disabled by default.
