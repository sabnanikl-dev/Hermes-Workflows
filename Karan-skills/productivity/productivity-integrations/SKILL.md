---
name: productivity-integrations
description: "Use for productivity SaaS and document integrations: Airtable, Google Workspace, Linear, Notion, maps/geocoding, email actions, documents/OCR/PDFs, and meeting pipelines."
version: 1.0.0
author: Hermes Agent
license: MIT
metadata:
  hermes:
    tags: [productivity, airtable, google-workspace, linear, notion, documents, maps]
    related_skills: [google-workspace, github-operations]
---

# Productivity Integrations

## Overview
This umbrella covers operational productivity systems and document workflows. Use it for SaaS CRUD, calendars/email/Drive, issue trackers, databases, maps/geocoding, PDFs, OCR, presentations, and meeting pipelines.

## When to Use
- Airtable, Google Workspace, Linear, Notion, or Maps API tasks.
- Email action workflows or terminal email via Himalaya.
- PDF, OCR, slide deck, document, or resume workflows.
- Teams meeting summary pipeline operation.
- Cross-system operations that require careful read-before-write verification.

## Subworkflows

### SaaS CRUD and trackers
Search/read before creating or updating. Use stable IDs and verify mutations by reading back the changed record/item.

### Local automation servers: n8n
For local n8n requests, start the server as a tracked background process, verify port `5678` and HTTP readiness before reporting success, and treat password resets as explicit account mutations. See `references/n8n-local-operations.md` for exact commands and password/account inspection guidance.

#### Linear API notes
- Use GraphQL with `LINEAR_API_KEY` when available; never print token values.
- Read issues by identifier with `issue(id: "JMD-23")` (or aliases for several identifiers). `IssueFilter` may not support `identifier`, so avoid `issues(filter:{identifier:{...}})` unless introspection confirms it.
- Common mutations: `issueUpdate(id: ..., input: { stateId: ... })` for status changes and `commentCreate(input: { issueId: ..., body: ... })` for comments.
- After updating Linear, read back each issue’s `state { name type }` and recent comments to verify links/notes landed.

### Google Workspace and email
Respect contact-confirmation rules. For email actions, read the source thread/message before drafting or sending.

Treat `gws auth login` as a repair/setup command, not a prerequisite for normal Workspace operations. First run `gws auth status`; when it reports `has_refresh_token: true`, `token_valid: true`, the intended user, and all required scopes, call the Calendar/Drive/Sheets API directly. The encrypted refresh token renews short-lived access tokens automatically, so starting another login flow only forces needless account selection and consent (`prompt=select_account+consent`). Reauthorize only when the refresh token is absent/revoked/expired or a genuinely new scope is required.

When adding scopes with `gws auth login --scopes`, pass complete OAuth scope URLs (for example, `https://www.googleapis.com/auth/calendar`), not shorthand names such as `calendar`, `drive`, or `sheets`; shorthand values are forwarded literally and Google rejects them with `Error 400: invalid_scope`. Preserve every existing required scope URL when reauthorizing, then verify the authenticated account and scopes with `gws auth status`. If reauthorization recurs about every seven days, check the Google Auth Platform publishing status: external OAuth apps left in **Testing** receive short-lived refresh tokens for these Workspace scopes. Move the app to **In production** when appropriate, then authorize once again and verify the saved refresh token.

For a Google Sheets link, prefer the authenticated `gws sheets` API before generic web extraction or browser access. A Google sign-in page from an unauthenticated web request is not proof that the sheet is inaccessible. Read spreadsheet metadata plus the relevant value ranges, then summarize or act from the returned workbook data; claim an access limitation only after the authenticated Workspace call fails too.

### Google Search Console API checks
When asked whether Google Search Console API access works, verify the dedicated Search Console OAuth token and call the live API rather than relying on broad Google Workspace auth. `gws auth status` can prove the Google Workspace identity, but its OAuth grant may omit `webmasters.readonly` and the CLI may not expose Search Console resources. Use `references/google-search-console-api-checks.md` for the token paths, direct `webmasters/v3/sites` probe, Search Analytics smoke test, and common error interpretation.

### Calendar imports from schedule PDFs

- Name Amanda's Primrose Cottage work-shift events exactly `Primrose` rather than `Amanda — Work` or `Amanda — Work (Lyric)`, per Karan's naming preference. Preserve Lyric/source details in the description; do not apply this title to unrelated employers' shifts.

- Karan's preference: Amanda's work-schedule events on `sabnani.kl@gmail.com` use pink (Google Calendar event `colorId: "4"`, Flamingo). Apply this explicitly on future imports, including Lyric shifts; do not recolor the entire personal calendar. Use `visibility: "default"` for Amanda's work events, inheriting the personal calendar's sharing settings rather than forcing private visibility, per Karan's correction. This is an agent import convention, not a Google Calendar title-based automatic rule.

- Visually render calendar-grid PDFs before mapping dates: linear text/table extraction can associate a shift with the preceding column. Use the rendered date-cell boundaries as the mapping authority.
- Preserve explicit shift times and ask about missing end times; do not infer them from neighboring shifts. Use `America/New_York` or the source's named timezone so daylight-saving transitions are handled correctly.
- Read the destination calendar and full covered event range before inserting, deduplicate overlapping files, and read back every inserted event. Set privacy, reminders, availability, and notification behavior explicitly; distinguish another person's informational shifts from the calendar owner's busy time.
- For idempotent Google Calendar imports, custom event IDs must use base32hex characters (`0-9`, `a-v`); arbitrary prefixes containing `w`–`z` fail with `Invalid resource id value`. A hexadecimal SHA-256 digest with a valid prefix is safe.

### Gmail triage
Use the absorbed Google Workspace helper scripts for read-only checks:
- `references/absorbed/google-workspace/scripts/setup.py` for auth validation
- `references/absorbed/google-workspace/scripts/google_api.py` for Gmail search/get calls
- `references/absorbed/google-workspace/scripts/gws_hermes.sh` for advanced Gmail API endpoints when the Python wrapper does not expose a needed method (for example, `users.threads.get` to verify replies)
- See `references/gmail-triage-notes.md` for the canonical unread/sent/reply-check queries and thread-search pitfalls.
- See `references/gmail-reply-verification.md` for the thread-level reply check workflow and the sent-message metadata pitfall.

### Google Sheets shopping-list workflow

Choose the layout by who fills it in: a family contributing wishes needs a place to type; a buyer comparing options needs a decision table.

**Shared family wish lists**
1. On an existing list, use `gws sheets spreadsheets get` and `values batchGet` before changing the layout. Preserve the same link and keep each existing wish, link, and size together. If an entry has no clear owner, leave it intact rather than assigning it by guesswork.
2. Use **one visible tab, with a clearly marked section per person**. Put the first name in the section heading once, not in a column on every row. When the roster is unknown, make editable `First Name` headings with several blank rows below each; relatives can claim a section without a roster interview.
3. Freeze a short instruction and plain column labels: **Gift idea · Purchase link · Size / color · Notes**. Only the wish is required. Skip priority dropdowns, buyer status, and separate preferences tabs unless requested. For Christmas, use an evergreen banner, alternating holly-red and green name bands, and a gold accent; keep entry cells pale and legible.
4. Write labels with `values batchUpdate`; use `spreadsheets batchUpdate` to merge only section headings, not entry rows. Avoid a global sort or filter on this layout: the name belongs to the block, so sorting individual wishes can separate them from their owner. Read back headings, merged ranges, entry-row spacing, and visible tabs before sharing the link.

**Researched shopping lists and purchase roadmaps**

1. **Resolve the subject first.** A shopping list without its build/event/use case is underspecified; retrieve prior context if possible, otherwise ask one focused question.
2. **Research before pricing.** Use current retailer/manufacturer sources for pivotal items and present ranges rather than pretending a volatile SKU price is fixed. Include purchase links as formulas (`HYPERLINK`) or dedicated link columns.
   Open each final purchase URL and match its live product title and purchase path to the row; a search result, HTTP 200, or formula readback alone can hide a maintenance page, wrong item, or sold-out listing. When variant stock matters, check the named variant. Replace unverified links rather than making the buyer troubleshoot them.
3. **Use a decision-ready schema.** Default columns: Phase, Category, Priority, Item, Recommended Buy, Cheaper Alternative, Premium Alternative, Target Price Range, three purchase links, and Buy Trigger/Notes. Keep a separate Sources & Notes tab for date-stamped pricing and compatibility evidence.
4. **For hardware lists, verify compatibility from primary specs.** Do not merely label parts “compatible”: compare the exact enclosure, motherboard, GPU, cooler, and storage-form-factor limits. Preserve conditional constraints in the sheet (for example, a 4U case may have one clearance with a card retainer installed and another without it). Prefer the native desktop storage form factor (usually M.2 2280); call out when smaller M.2 sizes require a board-specific standoff or adapter.
5. **Write safely and read back.** Read the destination sheet first. After creating/updating, verify row count, key inserted/replaced rows, and intentionally removed rows with a Sheets API readback. If the sheet is agent-owned, share it only with the known intended collaborator and verify the resulting permission.
6. **Revision discipline.** When a user changes a build direction, replace or remove the affected rows rather than appending contradictory choices. Keep optional pivots as explicitly named, lower-priority rows next to the default decision.

See `references/google-sheets-shopping-lists.md` for a reusable row model and compatibility/pivot checklist.

When one phased hardware roadmap has **two divergent north stars**, model a shared infrastructure spine plus explicit architecture-specific lanes, keep compute fabric separate from storage/control networking, and preserve storage portability through standard removable media and protocol-level access. See `references/dual-north-star-hardware-roadmaps.md` for the North Stars tab schema, topology/cabling checks, HDD/SATA SSD/NVMe placement rules, staged cluster purchasing, evidence hierarchy, and stable-key verification procedure.

### Scheduled deal watches and quiet alerts
For recurring product-price monitoring, use a script-only (`no_agent: true`) cron wrapper that emits stdout only for a verified qualifying deal; empty stdout stays silent. For Telegram-specific alerts, resolve the configured Telegram home destination and set an explicit `telegram:<chat_id>` delivery target rather than fan-out. See `references/quiet-price-watch-cron.md` for the reusable prompt, parsing, verification, and delivery pattern.

### Documents and presentations
Prefer format-specific tooling. Verify output files exist and, where possible, inspect the resulting content.

### Maps and local operations
Geocode explicitly, cite coordinates/providers, and avoid overclaiming business/local SEO effects without source evidence.

### Grocery / cart APIs
For Kroger cart testing, service-to-service product search is only a preflight; real cart writes require customer OAuth Authorization Code flow, an exactly registered redirect URI, and cart scope. See `references/kroger-api-cart-testing.md` for the credential smoke test, OAuth sequence, endpoint/payload shape, and common 401/redirect pitfalls. For a reusable local OAuth + cart mutation helper, copy/run `scripts/kroger_oauth_cart_add.py` with a local credential file and explicit `--item UPC:quantity:PICKUP` arguments.

## Package References
Historical source skill packages were re-homed under `references/absorbed/<skill-name>/`.

## Verification Checklist
- [ ] Read-before-write for external systems.
- [ ] Mutations verified with IDs/URLs/readbacks.
- [ ] Files generated or edited are inspected after creation.
- [ ] Sensitive contact/email/calendar data is minimized in summaries.
