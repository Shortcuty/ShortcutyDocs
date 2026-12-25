# Search and related shortcuts

Search can combine public listing embeddings with embeddings of saved translations and supplemental deterministic workflow signals. Missing or stale signals fall back to original metadata and lexical search. Search does not generate translations or call a generative model.

Saved translations are versioned by source content, locale, translation model/pipeline and saved text. Search chooses the best matching variant for each shortcut without duplicate cards or a score bonus; display text is separate from ranking.

Workflow signals use allowlisted action labels and structural/type relationships from accepted workflow bytes. Literals, scripts, URLs, credentials and binary payloads are excluded. Unknown workflows remain metadata-only; searches and detail reads do not fetch, execute, scan or infer per-card workflow vectors.

Exact-title navigation and stronger metadata intent remain protected. Similarity uses public current source content, applies current account/block/publication restrictions, and limits near-duplicate or same-creator results. Missing strong matches may leave fewer cards.

[For You](FOR-YOU-API.md) uses liked public shortcut embeddings, separate interests and creator diversity. Equally relevant candidates rotate deterministically per account and server cycle.

Supplemental coverage grows as missing or stale public documents are processed; existing valid vectors are reused. Activation does not guarantee full coverage.
