# Feedback worker

Relays the extension's in-built feedback form (Settings > Submit Feedback, 1.6.0) to email via
Resend, and the extension's anonymous usage statistics (1.8.0, D27) to Google Analytics and
PostHog. Adapted from the Gmail Labels as Tabs relay.

The extension cannot call Resend directly: a published extension is a zip anyone can unpack, so
an API key inside it is a public key. This Worker holds the key instead (D16 in
[DECISIONS.md](../DECISIONS.md)). It is one of two servers of ours the extension talks to; the other is the online connector
(`connector/`), used only while Connect Claude or ChatGPT is on.

## What it does

`POST /feedback` with JSON:

```json
{
  "category": "bug|feature|question|other",
  "message": "...",
  "replyTo": "optional@example.com",
  "diagnostics": { "version": "1.6.0", "browser": "Chrome/156.0.0.0 on Linux", "bookmarks": 794, "folders": 12, "view": "grid" },
  "website": ""
}
```

It accepts only our extension's origins (`ALLOWED_ORIGINS`; a web page from any other origin gets
`403`, a request with no Origin still meets every limit), validates, rate limits per network, sends one email to `FEEDBACK_TO` from `FEEDBACK_FROM`,
and stores no message content. `GET /health` returns `{ "ok": true }`.

Protections: JSON only, 16 KB body cap, 4,000-character message cap, plausible-email check,
honeypot field (`website`) answered with a silent 200, and a generic error on provider failure
so no account detail leaks. Errors are always `{ "error": "..." }`, which the form shows as is.

Rate limits, cheapest first:

1. Cloudflare's `BURST` binding: about 3 a minute per network, per data centre.
2. 5 messages per network per hour (`429`).
3. 30 messages a day for everyone together (owner decision 2026-11-09) (`503`).

Limits 2 and 3 live in one Durable Object, `FeedbackLimiter` (`src/limiter.ts`). It handles one
request at a time, so counts are exact under concurrency (KV counters were not: review of PR #11).
If the limiter cannot be reached the relay answers `503` and sends nothing. A send that fails
(`502`/`504`) gives the allowance back. An IPv6 address counts as its /64 network.

A network's counter is named by an HMAC-SHA256 of its address under `IP_HASH_SECRET`, never the
address; an hourly alarm deletes stale counters, so none outlives 26 hours. The Resend call times out after 8 seconds (`504`),
inside the extension's 12-second timeout.

## Usage statistics (`POST /events`, D27)

The extension's pages post batches of feature events here. Only our extension origins are
answered. Every value is checked again (event names and keys are short identifiers; values
are numbers, booleans or short words without spaces or slashes; at most 20 events), then the
batch goes to Google Analytics (Measurement Protocol, stream `G-Y7EQS9EYQB`) and PostHog
(`POSTHOG_HOST`) after the reply (`204`). Only the country goes on, never the IP. Development
copies are sent with GA4 debug mode and `dev: true` in PostHog. Nothing is stored. Without
`GA4_API_SECRET` or `POSTHOG_KEY` that service is skipped. A rate-limit binding
(`EVENTS_BURST`) allows 60 batches a minute per network.

Where the data lands (set up 2026-11-11): GA4 property "Bookmarks as Thumbnails Website", web
stream "Chrome extension" (`G-Y7EQS9EYQB`, which also holds the Measurement Protocol secret
"bookmarks-feedback worker"); PostHog EU Cloud, project 344404 (the relay sends no client IP;
turning on "Discard client IP data" there is a second guard). Both keys are Worker secrets, set 2026-11-11 and checked with a test event each.

GA4 setup for these events (2026-11-11): a **Developer traffic** data filter, Active, so events
from development copies (`debug_mode`) appear in DebugView and never in reports; and 11
event-scoped custom dimensions for the parameters: `panel`, `open`, `surface`, `provider`,
`folder`, `kind`, `mode`, `previous`, `count`, `tool`, `ext_version`. A new parameter needs its
own custom dimension (Admin > Custom definitions) before it shows in reports. In PostHog, the
project's "Filter out internal and test users" holds `dev` doesn't equal `true` and is on for new
insights (2026-11-11), so development copies are hidden there too.

## Setup

```bash
npm install
npx wrangler secret put RESEND_API_KEY                 # send-only key scoped to palworks.ai
openssl rand -base64 48 | npx wrangler secret put IP_HASH_SECRET
npx wrangler secret put GA4_API_SECRET                 # GA4 stream G-Y7EQS9EYQB, Measurement Protocol secret
npx wrangler secret put POSTHOG_KEY < key-file         # PostHog EU project 344404, project API key (phc_...)
npx --yes node@22.18 --test test/index.test.ts && npm run typecheck
npx wrangler deploy
```

`FEEDBACK_FROM` and `FEEDBACK_TO` are plain vars in `wrangler.toml`; the API key and
`IP_HASH_SECRET` are secrets and never in this repository. The Worker fails closed without
`IP_HASH_SECRET`.

## Feedback counter (2026-11-30)

After a message is delivered, the Worker writes one key to the shared `palworks-feedback-log` KV
namespace (binding `FEEDBACK_LOG`): `visual-bookmark-manager/<category>/<time>/<random>`. Never
the message, the reply address or the diagnostics. The PalWorks ops dashboard reads these keys
with a read-only token. Best-effort and after the reply, so it cannot change what the user sees;
keys expire after 400 days.

## Deployed instance

`https://bookmarks-feedback.palworks.ai` (custom domain, attached 2026-11-10) and
`https://thumbnail-bookmarks-feedback.sunmooncal.workers.dev` (kept for 1.6.0 and 1.7.0), first
deployed 2026-11-09 and redeployed from `main` on 2026-11-10 (version `abd38be9`) and on 2026-11-11 with `/events` and
its two secrets (version `c151758e`) on the PalWorks
Cloudflare account, which is shared with the owner's other projects (AGENTS rule 25); preview URLs
off. Durable Object `FeedbackLimiter`
(SQLite-backed, migration `v1`, redeployed 2026-11-09); rate-limit namespaces `2003` (`BURST`) and `2310` (`EVENTS_BURST`) (2001 and 2002 belong to
other PalWorks workers on the same account). Sender `feedback.ThumbnailBookmarks@palworks.ai`,
recipient `support@palworks.ai`. The Resend key is a sending-only key named
"thumbnail-bookmarks-feedback worker", scoped to the `palworks.ai` domain.

## Pointing the extension at it

`FEEDBACK_ENDPOINT` in [../src/lib/feedback.ts](../src/lib/feedback.ts) holds the deployed URL.
Change it there and rebuild the extension if the Worker moves.
