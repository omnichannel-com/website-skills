# Agent Notes - website-skills/ (companion skills repo staging)

Staging tree for the publishable content of
`https://github.com/omnichannel-com/website-skills` - the Agent Skills
package agents install via `npx skills add omnichannel-com/website-skills`.
This is not the site's discovery surface: the canonical copies live under
`web/public/.well-known/agent-skills/` and are served from omnichannel.cx;
the files here are byte-for-byte mirrors staged for the separate repo.

## Layout

```
website-skills/
  plugin.json            agent-plugins.org 1.0.0 manifest (closed schema)
  skills/<name>/SKILL.md five skills:
                           site-search            retrieval - site search
                           site-content-markdown  retrieval - page-as-Markdown
                           site-content-index     discovery - surface index
                           resource-discovery     discovery - well-known docs
                           contact-enquiry        action-prepare - enquiry draft
```

## Invariants

- **Agents prepare, humans submit.** `contact-enquiry` helps an agent fill and
  validate an enquiry for a human to review and send - the site's
  `/api/contact` stays humans-only (server-verified Turnstile + honeypot).
  Never reword the skill to imply an agent may submit directly, and never
  publish a contact inbox address in this tree.
- **Byte-for-byte mirroring.** Each `skills/<name>/SKILL.md` is identical to
  `web/public/.well-known/agent-skills/<name>/SKILL.md` - edit the site copy,
  then mirror here; `deployment-config.test.ts` fails on drift and on a
  frontmatter `name` that does not match its directory.
- **plugin.json is a closed schema** (agent-plugins.org 1.0.0): no keys
  outside the manifest set; plugin-relative paths stay `./`-prefixed and
  resolve inside this directory; `name` is lowercase/hyphen.
- Retrieval and discovery only - no write tools, no generation endpoints,
  no claims beyond what `https://omnichannel.cx` actually serves.
