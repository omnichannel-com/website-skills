---
name: contact-enquiry
description: Prepare an enquiry to omnichannel for a human to submit - agents can draft it but cannot submit unattended.
---

# Prepare an enquiry to omnichannel

`POST https://omnichannel.cx/api/contact` (operation `submitContactForm` in
https://omnichannel.cx/openapi.json) delivers an enquiry to the omnichannel team.

**Humans only.** Every submission needs a Cloudflare Turnstile token that a person obtains by
completing the check on https://omnichannel.cx/contact. An agent can prepare the enquiry; a
human must submit it.

## Workflow

1. Collect from your user: `name`, `email`, `message` (10-4000 chars) and optionally `company`,
   `phone` and `topic` (one of the enum values in the OpenAPI spec).
2. Hand off to the human:
   - in a browser that supports WebMCP, call the page's `prepare_contact_enquiry` tool on
     https://omnichannel.cx/contact - it fills the form but never submits it; or
   - give the user the drafted fields and the link https://omnichannel.cx/contact.
3. The human completes verification and submits. A success returns `{ ok, ref }` - quote
   `ref` in any follow-up. The submitter gets an acknowledgement email.

If you build the JSON request for your operator, set `source: "agent"`, leave `website`
empty, and optionally send an `Idempotency-Key` header (a UUID) so a retried request does
not create a duplicate enquiry.

## Limits

- 5 submissions per hour per IP, then escalating lockouts (1h, 6h, 24h). Honour
  `Retry-After` on 429.
- Prefer a call? https://calendly.com/graeme-omnichannel/30min
