# CLAUDE.md

Guidance for Claude Code (and humans) working on this project.

## Project summary

A concert ticketing network built for the **Open Agentic Web Challenge** (Devpost, hosted by Cognizant).
Three separate websites, each with its own AI "helpers" (agents) that run in the visitor's browser:

1. **Ticket site** (main site, with `/admin` inside): events, prices, seat map, seat views, queue, bookings.
2. **Venue site**: seat-view photos, entry gates, entry rules, bag policy, accessibility info.
3. **Merch site**: tour merchandise pre-orders for pickup at the venue, with its own admin page.

The buyer only ever uses the **ticket site**. From its chat they can buy tickets, ask about seat views
(answered by the venue site) and pre-order merch (ordered on the merch site), without visiting or
logging in to the other sites.

## The challenge

- **Name:** Open Agentic Web Challenge
- **Page:** https://cognizant-agenticweb.devpost.com
- **Host:** Cognizant, with Cognizant AI Lab, MIT Project NANDA, Mozilla Otari and AWS
- **Deadline:** January 11, 2027, 8:00am PST (16:00 UTC) = January 12, 00:00 Kuala Lumpur time.
  Aim to submit on January 10.
- **Prizes:** 1st $5,000 + $1,500 Otari credit; 2nd $3,000 + $750; 3rd $2,000 + $500.
- **Everything must be open source.**

### Required in the submission

- A **public URL** to the site, with:
  - a publicly accessible, conforming `.json` file describing the agent network and its capabilities,
  - a `runtime` file that runs the network in the browser,
  - an interface for users or agents to interact with it,
  - optionally, an interface for configuring LLMs and keys.
- A text description of features and functionality.
- A **video under 2 minutes**, public on YouTube, showing the project in a browser, **narrated by me
  (not AI-generated)**, with no unlicensed trademarks or copyrighted music.
- One or more screenshots.
- If Mozilla Otari is used: the Otari account email, plus a sentence or two on a problem faced.

### Judging criteria

1. Technological implementation, including how well it uses the spec.
2. Design: a complete product experience, not only a proof of concept.
3. Potential impact, including tools or services shared with the community.
4. Quality of the idea.

### Key references

- Repo: https://github.com/cognizant-ai-labs/agentic-web
- MVP spec: https://github.com/cognizant-ai-labs/agentic-web/blob/main/docs/worldwide_agentic_web_mvp_spec.md
- Agentify skill: `skills/agentify-website/SKILL.md` in the repo (needs Node.js 22+)
- Browser runtime: `skills/agentify-website/runtime/` (nsDeploy runtime + `website_*` tools, `boot()` mounts
  chat, model settings and confirmation dialog)
- Partner check: `scripts/check_partner.mjs`
- Examples in the repo: pizza, guesthouse, Harbor Tours (plain and agentified versions)

Always re-read the spec before implementing anything spec-related. Do not guess field names.

## How an agentic site works (spec summary)

- The site publishes **data-only** agent definitions; the visitor's browser runs them. No server-side
  agent runtime and no central registry.
- **`agent-manifest.json`**: the site's index. Each entry has `name`, `front_man` (the public entry agent)
  and a pointer to the network definition. May include default router metadata and peer policy.
- **`<network>.network.json`**: the agent graph (Neuro SAN HOCON data model as JSON). Each agent has
  `name`, `function.description`, `instructions` and `tools` (other agents, peer network URLs, or MCP
  servers with allowed tool names). Inputs use JSON Schema.
- **`links.json`**: maps symbolic peer names (e.g. `venue`, `merch`) to peer network URLs.
- **Peer lookup:** a peer is a URL whose last path segment is the network name. The runtime fetches
  `agent-manifest.json` from the site base and requires an **exact name match**, or the load fails.
- **Model and key:** the visitor's BYOK key goes only to the selected router and is **never sent to peer
  sites**. A loaded peer inherits the caller's router and cannot replace it. One key, on the ticket site.
- **Consent:** before contacting any third-party origin, the runtime identifies the origin and purpose
  and gets approval.
- **Confirmation:** before any write or irreversible operation, the runtime validates arguments and shows
  the destination and arguments. **The runtime, not the model, owns confirmation.** A write that times
  out has an unknown outcome and must **not** be retried automatically.
- **Limits:** bounded depth, call counts, concurrency and time.
- **Tab-scoped:** agents only run while the page is open. No background tasks.
- **Peers are untrusted input.** Their instructions may try to manipulate our model.
- Cross-origin files need **HTTPS and CORS**.

## Architecture

| Site | Owns | Helpers | Calls |
|---|---|---|---|
| Ticket (+ `/admin`) | events, prices, seats, holds, queue, bookings | Greeter (`front_man`), Seat helper, Booking helper, Admin helper (login only) | venue, merch |
| Venue | seat-view photos, gates, entry rules, accessibility | View helper, Rules helper | nobody |
| Merch | products, sizes, stock, pre-orders, pickups | Merch helper; admin page + admin helper | nobody |

Only the ticket site starts cross-site requests. Venue and merch only answer.

### Backends

- **Ticket backend:** seat holds with locking (no double booking), hold timer (~5 min), queue counter
  ("you are number N"), bookings, admin actions. Small serverless functions + free-tier database.
- **Merch backend:** a small server exposing tools such as `get_products`, `check_stock`,
  `create_preorder(item, size, quantity, event, ticket_ref)` returning a pickup code and receipt.
  Static hosting cannot receive orders, so this server is required.
- **Venue:** static files only (data, photos, network files).

### Hosting

- Three deployments from one repo (see "Repo and folder layout"): ticket (pages + api), venue (pages only),
  merch (pages + api).
- Keep all sites online through the end of judging. Avoid backends that sleep, or warm them up.

## Key user flows (demo moments)

1. "Show me the view from the cheapest seat under RM 300" -> ticket site finds the seat and price ->
   asks venue for the view (description + photo URL) -> shows photo -> visitor confirms -> seat held.
2. "Add the tour hoodie in size M, pick up at gate 3" -> consent prompt for the merch site -> merch helper
   checks stock -> confirmation card (item, size, qty, price, destination) -> `create_preorder` ->
   pickup code + receipt shown in chat.
3. Failure path: item or size out of stock -> helper offers an alternative.
4. Queue: visitor pre-fills details (name, ticket count, max price) once; used when their turn comes.
5. Admin (ticket): "change Saturday VIP price to RM 480" -> confirmation -> updated; "how many VIP seats
   left and what's the revenue?" (read-only report).
6. Admin (merch): stock levels, pre-order totals, mark orders as collected.

## Gaps in the spec this project addresses

Be accurate and honest in the write-up. Claim only what is actually built.

1. **Cross-site actions (headline).** The spec does not define cross-origin invocation of site actions.
   We show the ticket site creating a merch pre-order on another origin via the merch site's declared
   tool, with consent, runtime-owned confirmation, a receipt, and no automatic retry on timeout.
   Present this as our approach, not as part of the standard.
2. **Re-consent on change (add-on).** Save a hash of each partner's network files when approved; if they
   change, ask the visitor again. The spec has no signatures, pinning or re-consent.
3. **Conformance checker (if time allows).** A script that checks each site: manifest exact-name match,
   valid network JSON, links resolve, HTTPS and CORS. The repo has no test suite.

Not claimed as spec gaps: per-person ticket limits and rate limits (good engineering, but the spec calls
these publisher concerns). Out of scope: OAuth/real identity, background tasks, registries, mobile.

## Rules for building

- **The AI is never the security guard.** Network JSON files are public. Never put secrets, passwords or
  API keys in them. Every write and every admin action is checked by the server (auth, validation, limits).
- Admin helpers are separate from customer helpers and only available after login. Use our own site
  login (session cookie) and say clearly that this is not a spec-standard solution.
- Keep customer-supplied text (reviews, notes) away from admin tools (prompt injection risk).
- Confirmation before every write: seat holds, bookings, pre-orders, price changes, new events.
- Limits: max 4 tickets per booking, max merch quantity per order, cap orders per ticket reference,
  validate every field server-side.
- Seat locking on the server to prevent two people holding the same seat.
- Only render images that are plain `https` URLs from approved partner origins. Never render HTML
  returned by a helper; use `textContent`.
- **Payments are fake** ("pay at pickup" / test mode). Never ask for real card details.
- **Demo data only.** No real personal information anywhere.
- Ticket data (prices, seats) lives only on the ticket site. Venue data lives only on the venue site.
  Pages and helpers read the same data source so they never disagree.

## Repo and folder layout (one repo, three deployments)

One public GitHub repo (monorepo) with an open-source licence (e.g. MIT). Each site is its own folder,
and each backend lives inside its site's folder so pages and functions deploy together.

```
/ticket-site            # host project "ticket", root folder = /ticket-site
  index.html, event pages, seat map, admin/
  agent-manifest.json
  ticket.network.json
  links.json            # venue -> venue site URL, merch -> merch site URL
  runtime/              # from the repo's agentify-website runtime
  data/                 # events, sections, prices (demo)
  api/                  # serverless: seat holds, queue, bookings, admin endpoints
/venue-site             # host project "venue", root folder = /venue-site (static only, no api)
  index.html, sections, photos/
  agent-manifest.json
  venue.network.json
  data/
/merch-site             # host project "merch", root folder = /merch-site
  index.html, products, admin/
  agent-manifest.json
  merch.network.json
  data/
  api/                  # serverless: get_products, check_stock, create_preorder, admin endpoints
/shared                 # shared code: confirmation card, image renderer, helpers (copied/bundled into sites)
/tools
  conformance-check     # optional checker script
LICENSE
README.md
CLAUDE.md
```

### Deployment rules

- Create **three host projects** (Vercel, Netlify or Cloudflare Pages) from this one repo, each with a
  different root folder. Each gets its own public `https` address, so the sites are separate origins.
- Set each project to rebuild only when its own folder (or `/shared`) changes.
- Secrets (database URLs, keys) go only in each host project's environment settings. Never commit them,
  and never share one site's secrets with another.
- Set CORS headers on venue and merch so the ticket site can read their network files and call merch tools.
- After deploying, put the real addresses into `ticket-site/links.json`.
- Database: ticket and merch each need storage (one free database with separate tables, or two small ones).
  Venue needs none.

## Timeline (to Jan 11, 2027)

- **Dec 21-27:** Plain ticket site (seat map, hold, fake checkout). Plain venue and merch sites with data.
  **Spike first:** prove that a ticket-site helper can call the merch site's `create_preorder` tool across
  origins with consent and confirmation. If it fails, fallback = pre-filled link to the merch order page.
- **Dec 28-Jan 3:** Ticket helpers, venue helpers, merch helpers. Cross-site calls working end to end.
- **Jan 4-8:** Admin pages and admin helpers, queue + pre-filled details, limits, re-consent hashing.
- **Jan 9-10:** Video (narrated by me), screenshots, Devpost description, public repo, final checks.
- **Jan 11:** Deadline 8:00am PST. Submit the day before.

Cuts if behind: queue becomes a simple counter; admin helper is reports-only; skip the conformance checker.

## Open questions / to verify

- Does the runtime show its own confirmation for a declared MCP tool that writes data, or must we add one?
- Does the repo's chat component render images, or do we add a renderer?
- Which models work reliably (some Otari models are reported to fail). Record results.
- Does merch require a valid ticket reference? (Nice to have; skip unless the rest works.)