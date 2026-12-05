---
name: website-tech-stack
description: Find what a list of websites is built with (CMS, ecommerce platform, analytics, frameworks, CDN, hosting, email provider) and, optionally, their published contact details. Use for "what is this site built on", "which of these companies use Shopify or HubSpot", lead lists by technology, or competitor stack checks.
---

# Website tech stack (and contacts)

Uses `wisekit/tech-stack-detector`, plus `wisekit/contact-finder` if contacts are wanted, through the Apify MCP server.

## Connect (once)
`https://mcp.apify.com/?tools=wisekit/tech-stack-detector,wisekit/contact-finder` (Claude Code: `claude mcp add --transport http apify "<that URL>"`). The user signs in to Apify. Billing per result: $0.002 per site analysed, and $0.004 per site where contact details are found. Unreachable or blocked sites are free.

## Tech stack
Call `wisekit--tech-stack-detector` with:
```json
{"urls": ["example.com", "another-store.com"], "includeEmailProvider": true}
```
You get one row per site. Report the CMS or ecommerce platform first, then analytics and marketing tools, then hosting and CDN. Report only what the rows show; don't guess beyond them.

## Contacts (optional)
Call `wisekit--contact-finder` with `{"websites": ["https://example.com"]}`. It returns published emails, phones, social profiles and contact-page URLs. Use them for legitimate business outreach only, and respect each person's local rules (e.g. GDPR).

## Limits
The tool sees only what a site's public pages and DNS show. Tools loaded only after a login, or only inside an app, won't appear.
