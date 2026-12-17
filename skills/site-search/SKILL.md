---
name: site-search
description: Semantic search over all public omnichannel.cx content via GET /api/search - returns ranked snippets with source URLs.
---

# Search omnichannel.cx

`GET https://omnichannel.cx/api/search?q=<query>&limit=<1-10>` runs hybrid semantic + keyword
search (with reranking) over every page in the sitemap. Documented as `searchSite` in
https://omnichannel.cx/openapi.json.

## Request

- `q` (required): natural-language query, 1-500 characters.
- `limit` (optional): 1-10, default 5.
- `channel` is reserved for the site's own search UI (`web-ui`) - agents should omit the parameter.

## Response

```json
{ "query": "cx maturity", "results": [{ "url": "https://omnichannel.cx/...", "snippet": "...", "score": 0.82, "section": "guides" }] }
```

Fetch a result `url` with `Accept: text/markdown` for the full page.

## Errors and limits

- Errors are JSON `{ error, code, hint }`: `400 VALIDATION_ERROR`, `405 METHOD_NOT_ALLOWED`,
  `429 RATE_LIMITED` (honour `Retry-After`), `502 UPSTREAM_FETCH_FAILED`,
  `503 SEARCH_NOT_CONFIGURED`.
- Every response carries `RateLimit-Limit` / `RateLimit-Remaining` / `RateLimit-Reset`.
  Self-throttle rather than retrying in a tight loop. Budgets are per-IP and periodic.

## Notes

- No authentication; CORS `*`. Retrieval only - this endpoint never generates answers.
- The same index is available over MCP (`search_site` and `ask` tools at
  https://omnichannel.cx/mcp) and NLWeb (`POST https://omnichannel.cx/ask`).
