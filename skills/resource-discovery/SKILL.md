---
name: resource-discovery
description: Map omnichannel.cx's machine-readable surface - API catalog, ARD/AI catalog, MCP server, NLWeb, OpenAPI and schema feeds.
---

# Discover omnichannel.cx's agent surface

Start from any of these. They all point at each other.

| Resource | URL | Use |
| --- | --- | --- |
| API catalog (RFC 9727) | https://omnichannel.cx/.well-known/api-catalog | Linkset of every machine-readable resource |
| ARD manifest | https://omnichannel.cx/.well-known/ard.json | Agentic resources with `urn:air:omnichannel.cx:*` identifiers |
| AI catalog | https://omnichannel.cx/.well-known/ai-catalog.json | Same entries in ai-catalog shape, incl. the MCP server card |
| MCP server | https://omnichannel.cx/mcp | Streamable HTTP, read-only tools `search_site`, `get_page` and `ask`; card at `/mcp/server-card` |
| NLWeb | `POST https://omnichannel.cx/ask` | NLWeb v0.55 retrieval (list mode, optional SSE) |
| OpenAPI | https://omnichannel.cx/openapi.json | Typed REST surface |
| Developer docs | https://omnichannel.cx/developers | Human-readable guide to all of the above |
| Schema feed | https://omnichannel.cx/schemamap.xml | NLWeb Schema Feeds map of the site's schema.org JSON-LD |
| A2A card | https://omnichannel.cx/.well-known/agent-card.json | Discovery only - not an A2A endpoint |
| Protected resource metadata | https://omnichannel.cx/.well-known/oauth-protected-resource | RFC 9728 - declares the surface anonymous; `agent_auth.skill` points at auth.md |
| auth.md | https://omnichannel.cx/auth.md | WorkOS agent-auth walkthrough - anonymous only, no credentials |
| pricing.md | https://omnichannel.cx/pricing.md | Engagement pricing model (quoted per scope, no self-serve tiers) |

## Notes

- All of these are public and read-only, with no authentication. The only write endpoint is
  `POST /api/contact`, which needs a human-completed Turnstile check (see `contact-enquiry`).
- HTML pages send `Link: </.well-known/api-catalog>; rel="api-catalog"`.
