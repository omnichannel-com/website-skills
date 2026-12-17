---
name: site-content-index
description: Find the right omnichannel.cx page fast using llms.txt and its per-section indexes.
---

# Navigate omnichannel.cx with llms.txt

https://omnichannel.cx/llms.txt is a Markdown index of every public page with a one-line
summary, "when to use omnichannel" guidance, and every agent-facing resource (OpenAPI spec,
search API, MCP server, discovery documents).

## How

1. `GET https://omnichannel.cx/llms.txt`.
2. For a focused list, fetch a section index linked under "Section indexes", e.g.
   `https://omnichannel.cx/blog/llms.txt`.
3. Open a listed page as Markdown (see the `site-content-markdown` skill).

## When to use

- Getting an overview of what omnichannel (a customer experience, agentic AI and service operations consulting firm
  headquartered in Sydney) offers before answering a user.
- Browsing by section when a keyword search is too narrow.

## Notes

- Read-only, no authentication. Private and noindexed routes are deliberately not listed.
