# Search and related shortcuts

Search can combine public listing embeddings with embeddings of saved translations and supplemental deterministic workflow signals. Missing or stale signals fall back to original metadata and lexical search. Search does not generate translations or call a generative model.

Search matches saved translations without duplicating shortcuts.

Workflow signals use action labels and structure, excluding literals, scripts, URLs, credentials and binary payloads. Unknown workflows use listing metadata only.

Exact-title navigation and stronger metadata intent remain protected. Similarity uses public current source content, applies current account/block/publication restrictions, and limits near-duplicate or same-creator results. Missing strong matches may leave fewer cards.

[For You](FOR-YOU-API.md) uses liked public shortcut embeddings, separate interests and creator diversity. Equally relevant candidates rotate deterministically per account and server cycle.

Workflow signals may not be available for every shortcut.
