---
name: site-content-markdown
description: Read any omnichannel.cx page as clean Markdown instead of HTML - via Accept text/markdown or the page's .md twin.
---

# Read omnichannel.cx pages as Markdown

Every public page on https://omnichannel.cx has a Markdown rendering generated at build time.
Prefer it over HTML: it has no navigation chrome and opens with a YAML frontmatter block
(`title`, `description`, `canonical`, `last_updated`).

## How

1. Request the page URL with `Accept: text/markdown`, e.g.
   `GET https://omnichannel.cx/services` with header `Accept: text/markdown`.
2. Or fetch the twin directly: `<route>.md` (the homepage is `/index.md`). HTML responses
   advertise it with `Link: </route.md>; rel="alternate"; type="text/markdown"`.

`text/markdown;q=0` is honoured as a refusal. An unknown path requested as Markdown returns a
small Markdown 404 listing the site's machine-readable indexes.

## When to use

- Summarising, quoting or citing the firm's services, regional coverage
  (Australia, New Zealand and Asia-Pacific) or blog posts.
- After `site-search` returns a result URL and you need the full page.

## Notes

- Read-only, no authentication.
- Cite the canonical URL from the frontmatter, not the `.md` URL.
