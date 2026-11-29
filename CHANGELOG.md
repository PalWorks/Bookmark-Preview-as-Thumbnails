# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Changed

- **The feedback worker counts delivered messages for the maintainer's ops dashboard** (2026-11-29T20:16:12+00:00). After a message is sent, it writes one key to the shared `palworks-feedback-log` KV namespace (binding `FEEDBACK_LOG`) naming the product, the category and the time; never the message, the reply address or the diagnostics. Best-effort, after the reply through `waitUntil`; keys expire after 400 days. Honeypot hits are not counted. The extension is unchanged.

## [1.8.1] - 2026-11-11 (prepared 2026-11-11T05:35:36+00:00; submitted to the Web Store 2026-11-11T06:23:47+00:00, in review)

The connector part is live already.

### Added

- **Keyboard support in the top bar menus** (Settings, Filter, Sort): focus moves into a menu
  when it opens, Arrow Up and Down, Home and End move, Escape closes it and returns to its button.
- **AI Tools tabs** are one tab stop; the Left and Right arrows, Home and End open the next tab.

### Changed

- Menu labels use one style (Title Case): **Share Usage Statistics**, **Generate Preview
  Settings**, **Recently Opened**, **Rating (Highest First)**, **Most Visited**.

### Security

- **An online connection unused for 90 days is removed** (SECURITY F2): its token stops working
  and Claude or ChatGPT has to connect again. Coding agents on this computer are not affected.
- **Connector (Worker, deployed):** requests with a token the browser has not yet accepted have
  their own budget of 20 a minute, so someone who knows a link's address cannot use up the 60 a
  minute of the real connection; a token the browser refused is answered "sign in again" for 10
  minutes without reaching the browser (F6).

### Fixed

- With split incognito, a rating and an Auto-Tag on the same link at the same moment no longer
  lose one of the two (F17): each write is read back and merged again if the other worker wrote
  in between. The check ignores key order, so a normal write still happens once.
- Answers finished while the Claude and ChatGPT connection was reconnecting are sent once it is
  back, so the AI app is not told a change failed when it was applied (F15).
- An online connection that expired is gone from the Connect page straight away, and the AI app
  is told it was removed after 90 days without use.
- A user name and password written into a link never reach an AI, whatever the "hide query
  strings" choice (Ask AI, connections, copy and paste, Smart Search).
- Alt, Ctrl or Cmd with an arrow key is left to the browser in the menus and AI Tools tabs
  (Alt+Left goes Back again).
- On touch screens the end of an API key is no longer hidden under the show/hide button.
- The AI Changes tab and page titles use the same capitals as the other tabs.
- Build and test tools updated for published security advisories (Vite, Vitest and their
  dependencies; nothing in the extension's own code changed). The website's tools likewise.
- **Connector (Worker):** a token issued at sign-in is known at once, so a new connection never
  shares the smaller budget; a removed token is forgotten; rate counters are always cleaned up;
  the "too many requests" message no longer names a fixed number.

## [1.8.0] - 2026-11-11 (release prepared 2026-11-11T02:41:14+00:00; submitted 2026-11-11T04:31:04+00:00; live at 100% on 2026-11-11)

### Added

- **Usage statistics** (D27, 2026-11-10T21:11:02+00:00). Anonymous counts of which features are
  used, so the product can follow real use. On by default; turn them off in **Settings > Share
  usage statistics**, and nothing more is sent. Incognito windows never send them.
  - What is sent: a random install id (not linked to any account), a session number, the
    version, feature event names with numbers, on/off values or short words, and the country.
    Never links, titles, folder names, searches, chat text, keys or exact library sizes (counts
    go as ranges such as 11-100). The extension and the relay both drop anything else.
  - Events go to our own relay (`https://bookmarks-feedback.palworks.ai/events`), which holds
    the keys and passes them to Google Analytics and PostHog (EU). The extension holds no
    analytics key and asks for no new permission.
  - Copies loaded unpacked are marked as test traffic (GA4 DebugView, `dev` in PostHog).

### Changed

- Privacy policy, the website's privacy page and its "No tracking" claim describe usage
  statistics and how to turn them off.
- The website lists Ask AI, Trash with Undo and bulk organising among its features.
- "Choose storage folder" in Settings is now **Connect a Folder**, the name used everywhere else.

### Fixed

From a full audit before release (2026-11-11T04:23:23+00:00):

- **Ask AI never sends to Trash without your OK**, even when the AI wraps its changes in a code
  fence or a sentence. Before, such a change set skipped the approval card. Chat cards also show
  what those changes did.
- Closing the preview window during **Generate Preview** stops the batch. Before, every remaining
  bookmark got an error image in place of its preview.
- A long page load or capture delay no longer lets Chrome stop the background worker mid-batch,
  and a batch that fails to start no longer leaves the button stuck.
- Finishing an AI change set after an interruption, or days later, still links its items to
  Trash, so Undo brings them back.
- A backup with an over-long preview id is skipped item by item instead of stopping the import.
- Links shared with an AI lose any user name and password when query strings are hidden, and a
  folder inside a hidden folder is never shared.
- **Ask AI on phones:** "Set up an AI provider", "Use Claude or ChatGPT instead" and "All AI
  changes" close the panel and open the page; the panel sits above the selection bar.
- Ask AI picks up a provider saved while the panel is open, without reopening it.
- Each tab keeps its own open chat, so two tabs no longer overwrite each other's messages.
- A tag filter no longer follows you into other folders. An empty view under a filter says so
  and offers **Show all**.
- The Connect page reports a failed remove or save instead of claiming success, and polls the
  browser only while it is open.
- An AI change set that no longer exists shows a message instead of loading forever.
- Saving Provider Settings shows an error if it fails. Pasting a copied folder confirms it, or
  says what failed.
- Accessibility: every Provider Settings field has a name, the key button says Show or Hide key,
  tap targets on the AI Tools pages and the Back button are at least 40px on touch screens, and
  the welcome dialog is a proper dialog that follows the dark theme.
- Error messages name **AI Tools > Provider Settings** instead of the old "AI settings".
- Usage statistics: the switch shows the saved choice before it can be changed, and import and
  view-mode events count real changes only.
- **Connector (Worker):** a request in flight when the browser's connection drops is answered
  once it reconnects, instead of failing as "not connected" for a change that was applied; IPv4
  addresses written as IPv6 are limited as IPv4.

## [1.7.1] - 2026-11-10 (with helper 1.7.2 on npm; release prepared 2026-11-10T20:02:43+00:00; live at 100% on 2026-11-11)

Recorded 2026-11-10T08:23:46+00:00 (owner review of 1.7.0 in the test browser); provider fixes
and addresses 2026-11-10T11:23:53+00:00.

### Added

- **Ask AI knows the open folder** (D26, 2026-11-10T19:20:55+00:00). In the side panel, a chip above the message box
  names the open folder, and each message tells the AI which folder that is, so "how many
  bookmarks are in this folder?" just works. Click the chip to leave the folder out. Day
  dividers stay at the top while the chat scrolls and read Today, Yesterday, the weekday, then
  the date.

### Changed

- **One AI Tools page.** The menu's four AI items (AI Settings, Ask AI, AI changes, Connect
  Claude or ChatGPT) are now one item, **AI Tools**. It opens a page with tabs: Ask AI first, then
  Provider Settings, Auto-Tag, Smart Search, Duplicate Finder, Connect Claude or ChatGPT and AI
  changes (with the count waiting for review). The tabs scroll sideways on phones.
- The **Ask AI** button in the top bar is the icon alone (named "Ask AI" for screen readers). It
  opens AI Tools on the Ask AI tab.
- **Our own addresses.** The connector is now `https://bookmarks-connector.palworks.ai` and the
  feedback form posts to `https://bookmarks-feedback.palworks.ai`. The old workers.dev addresses
  stay on, so connections made with them keep working.
- **Current default models** where the old one stopped working: Groq `openai/gpt-oss-120b`,
  DeepSeek `deepseek-v4-flash`, Gemini `gemini-3.1-flash-lite`, Cerebras `gpt-oss-120b`, Anthropic
  `claude-haiku-4-5`, OpenRouter `openai/gpt-4o-mini`, xAI `grok-4.6`. A saved model that is exactly
  an old retired default is upgraded on load; a model you chose yourself is never changed.

- Error fixes and helper messages that name a menu path now say **AI Tools > Connect Claude or
  ChatGPT** (extension now; the `bookmarks-thumbnails-mcp` helper with its next npm release).
- The privacy policy (and the website copy) names the two relay addresses.

- **Ask AI beside your bookmarks** (owner, 2026-11-10; D24). The top bar's Ask AI icon opens Ask AI
  as a side panel next to the folders and tiles, so you watch the bookmarks change while you
  chat; it is a full-screen sheet on phones. The menu's **AI Tools** item opens the full page.
- **Chats are kept** on this device (up to 50), grouped Today, Yesterday and by date, with Delete
  and Delete all. Every message shows its time, with a divider when the day changes. The AI's
  replies are bubbles too.
- **Choose the model** from a pill under the message box: it lists every chat model your saved key
  can reach, with search. The choice applies to Ask AI only.
- **The AI says which model it is**: the instructions name the real model and provider (a Groq
  model had answered "GPT-4 Turbo").
- **Previews**: the AI Tools page shows previews of the bookmarks the AI changed or looked at in
  the chat. Only http(s) links open, in a new tab.
- **Undo and Redo**: prominent Undo and Redo for the latest change in the chat, and Redo on every
  undone change card. Redo replays the change as a new set, once.
- **Trash needs your OK** in Ask AI: changes apply at once except sending to Trash, which waits on
  an Apply card (Apply or Don't). This also limits what a hostile bookmark title can make the AI do.

### Security

- **Helper 1.7.2 (npm): asks before allowing an unpacked copy** (D25, review F7,
  2026-11-10T19:20:55+00:00). `install` shows each unpacked copy it finds and allows it only after you answer yes in a
  terminal; the answer is remembered. A copy in a folder another user owns or can change is never
  allowed. `--extension-id` takes a comma-separated list. `uninstall` forgets the answers.

From a review of every AI surface on 2026-11-10 (findings in SECURITY.md):

- Only the extension's own pages can message the service worker; the capture content script
  never could, and now nothing else can either (F5). Stored data is set to trusted contexts only.
- A backup or settings file never sets the AI mode, provider or server address (F4), with or
  without a saved key.
- A server you type (Ollama, custom) must use https unless it is on this computer or the local
  network (F9). The panel names that server's address.
- A coding-agent token works only on its own transport, local or online (F8).
- New Claude and ChatGPT connections hide query strings in links by default (F2, part).
- The helper's update instruction is pinned to its version (F11).

### Fixed

Provider rules ported from the owner's ai-provider-kit (`src/lib/ai_provider_rules.ts`):

- Newer OpenAI models work: OpenAI gets `max_completion_tokens` and no temperature.
- Reasoning models no longer return empty tags: a 300-token floor, headroom for models that think
  anyway, and Gemini thinking switched off by a named list rather than a name pattern.
- An empty answer cut at the token limit is reported ("the model used its whole reply budget
  thinking") and stops a tagging batch, instead of tagging every bookmark "Other".
- An OpenRouter key is checked at `/key`. Before, any text passed, because the model list is public.
  A management key is refused.
- Out of credit is named as such, even when the provider sends 429, and stops a tagging batch.
  xAI's 400 for a bad key and 403 for an unfunded team point at the right fix.
- Calls retry 429 (unless out of credit), 5xx and network errors up to twice, honouring
  `Retry-After` (at most 10 s). Our own Stop and timeouts are never retried.

## [Helper 1.7.1] - 2026-11-10 (`bookmarks-thumbnails-mcp` on npm only; the extension is unchanged)

Recorded 2026-11-10T08:04:16+00:00.

### Changed

- `install` sets up unpacked copies of the extension by itself. It reads each Chrome profile's
  Preferences for copies loaded from a folder whose manifest name matches the extension, and adds
  their ids to the helper manifest. No `--extension-id` needed.
- `install` also covers Chrome started with its own `--user-data-dir` (test profiles, automation):
  it finds the running ones and writes the helper manifest into their data folder, where that
  Chrome looks for it. Folders without the extension are left alone. `uninstall` and `doctor`
  cover the same folders.
- The extension's setup command points at `@1.7.1` from its next release; 1.7.0 keeps working.

## [1.7.0] - 2026-11-10 (submitted to the Web Store 2026-11-10T06:33:36+00:00; live at 100% on 2026-11-11)

Merged in PR #16 and tagged `v1.7.0`. The connector Worker is live, `bookmarks-thumbnails-mcp@1.7.0`
is on npm, and real Claude and ChatGPT accounts passed connect, read, change and Undo. First live
sign-in found one bug, fixed before release: the sign-in page asked Chrome to send no referrer, so
the code form posted `Origin: null` and was refused.

AI that organises your bookmarks for you, with one-click Undo
([docs/designs/ai-assistant.md](docs/designs/ai-assistant.md), DECISIONS D18, D19 and D20).

### Added

- **Ask AI.** A labelled **Ask AI** button in the top bar (and in the menu) opens a chat. Type
  what you want ("move my recipe bookmarks into a Cooking folder") and the AI you set up in AI
  Settings reads your bookmarks and makes the changes. Works with OpenAI, Anthropic, Google
  Gemini, Groq, Mistral, DeepSeek, xAI, Together, Cerebras, OpenRouter, a local Ollama or any
  OpenAI-compatible server, with your own key (Perplexity and Chrome's built-in model cannot use
  tools, so they are not offered). It sees every folder except those hidden from search. Each
  change shows a card with **Undo**. The panel names the provider and model that receive your
  titles, links and tags. The conversation is kept only until the browser closes.
- **Connect Claude or ChatGPT.** Menu > Connect Claude or ChatGPT > turn on "Let Claude and
  ChatGPT organise my bookmarks", copy the address, and add it in Claude (Settings > Connectors >
  Add custom connector) or in ChatGPT (developer mode app, Plus or Pro). Sign in by typing the
  6-digit code the extension shows (it changes every 10 minutes; 5 wrong tries end it). Then ask
  Claude or ChatGPT from any device, phone included, while Chrome is open on your computer. You
  choose the folders and whether it may read only, suggest changes for you to review, or change
  with Undo (the default). "Make a new address" disconnects every app at once. Requests pass
  through our relay, which stores none of your bookmarks.
- **Coding agents on this computer.** Claude Code, Cursor or VS Code connect through the
  `bookmarks-thumbnails-mcp` npm package (Chrome on Linux and macOS, Node 22): pair with a
  6-digit code shown in the extension and choose the folders each agent may read. The same
  three modes apply; new pairings may change with Undo. The CLI adds `apply` and `undo` next to
  `propose`.
- **AI changes.** Menu > AI changes ("See and undo what AI changed") lists every change an AI
  made or suggested, each with one-click Undo, and Finish for a set that was interrupted.
  Suggestions from a connection set to review first show every change with before and after and
  a tick box; "Apply N changes" runs them as one step. An item changed since is skipped, Undo
  never overwrites a newer change, and a set that cannot be applied is refused whole with a
  reason per change.
- **Other ways: copy and paste.** Without a key or a connector, share the folders you tick as
  text for any AI and paste its answer back for review (in Ask AI and in the AI changes empty
  state).
- Optional permission `nativeMessaging`, requested only when the coding-agent switch is turned
  on; install warnings are unchanged from 1.6.0.

### Changed

- The top bar's AI Settings button is now **Ask AI**; AI Settings stays in the menu.
- Menu: "Coding agents" is now **Connect Claude or ChatGPT**, with the coding-agent helper in a
  collapsed "Coding agents on this computer" section.
- Trash labels items removed by AI changes, and keeps the restore record of those items for 30
  days so their Undo works later.

## [Docs] - 2026-11-09 (documentation only, between 1.6.0 and 1.7.0)

### Documentation

- Agent changes plan approved after /gstack-autoplan and merged into one spec
  ([docs/designs/agent-bridge.md](docs/designs/agent-bridge.md), D18): change sets from a paste
  or file, reviewed in an Agent changes panel with one-step Undo, come first; a coding-agent
  bridge only after a demand check. Not built yet.
- Documentation brought in line with 1.6.0: the feedback relay in README, AGENTS, ARCHITECTURE
  (with the diagram), DATA_MODEL, PRIVACY, PRIVACY_DETAILS (dashboard data usage), PLAYBOOK
  (relay deploy and rollback), TESTING (1.6.0 coverage rows), CONTRIBUTING (Node 22, CI scope),
  ROADMAP status; `website/README.md` rewritten.

## [1.6.0] - 2026-11-09

Settings menu rework and an in-built feedback form, from the owner's mark-up of 2026-11-09.
Released 2026-11-09T13:51:14+00:00, after 1.5.0 went live on the Chrome Web Store; submitted
2026-11-09T13:56:04+00:00 and live at 100% (confirmed through the store API at 2026-11-09T16:13:49+00:00).

### Added

- **Feedback form inside the extension.** Settings > Submit Feedback opens a form (topic,
  message, optional reply address, optional technical details) instead of a mail link. It posts
  to a new relay, `worker/` (a Cloudflare Worker), which emails support@palworks.ai from
  feedback.ThumbnailBookmarks@palworks.ai through Resend; the Resend key lives only in the
  Worker (D16). Technical details are counts only: version, browser build, bookmark and folder
  counts, view. What the user typed survives any send error.

### Changed

- **Folders button** in the top bar is now a plain menu icon (three lines), no text or frame;
  its tooltip and accessible name say what it does.
- **Settings menu:** Open in Incognito Window, Use Active Tab Capture and Screen Capture Delay
  moved under a collapsed "Generate Preview settings" item. Export Backup, Export Settings and
  Import Backup are one row of icon buttons with tooltips. The Auto-Tag item is replaced by
  **AI Settings**, which opens the AI page (Auto-Tag runs from its Auto-Tag tab, as before) and
  still shows tagging progress.
- "Open in Incognito Window" is renamed **Use Incognito Window**. Each Generate Preview setting
  explains itself in plain words on hover.
- Backup icons: Export Backup shows an arrow out (upload), Import Backup an arrow in (download).
- List view and folder tiles show **Delete** as a trash icon only (tooltip "Delete (you can
  undo)"; screen readers still hear "Delete" and the item name).
- On desktop, a tile's or row's ⋮ and trash buttons appear on hover or keyboard focus, like the
  selection checkbox; on touch screens they stay visible.
- The folder panel no longer has an **AI Settings** link; AI Settings is in the top bar and the
  settings menu.
- **Fewer failed previews on modern sites.** The background capture library is now
  html2canvas-pro 2.5.2 (a maintained fork with the same API) instead of html2canvas 1.4.1, which
  failed on CSS colour functions such as `color()`, `oklch()` and `lab()` (Google Docs and others),
  forcing a slower fallback. The page copy it makes no longer includes the page's scripts, so
  Chrome stops logging a blocked-script error for each one.
- **Feedback relay hardening (pre-landing review).** Rate-limit counters moved from KV to a
  Durable Object, which counts exactly under concurrency and refuses when it cannot count; only
  the extension's own origins may post; an IPv6 sender counts as its /64; a failed send gives the
  allowance back only when the provider failed on its side (never after a timeout, which may have
  sent, or a 4xx); stale counters are swept hourly; a chunked oversized body is cut off while
  reading; invisible control and bidi characters are stripped; reply addresses must be plain;
  multi-line messages keep their line breaks; a non-object JSON body is a 400; the
  body size is checked in bytes and against Content-Length first. At most 30 messages a day are accepted in total (owner decision). The form ignores a double
  submit, counts its technical details once when it opens, and reports Edge as Edge.
- Expected per-site capture failures are logged as warnings, not errors, so the extension's
  Errors page in `chrome://extensions` shows only real faults.
- Privacy policy (PRIVACY.md and the website) describes the feedback data flow.

## [1.5.0] - 2026-11-08T13:54:32+00:00

Undo for rename and move (ROADMAP row 6). Submitted to the Chrome Web Store for review 2026-11-08T18:13:35+00:00; it also carries 1.3.0 and 1.4.0, which were not released on their own (owner decision, 2026-11-08). The store description, reviewer test instructions and the website privacy policy were updated for this release. The first submission was rejected on 2026-11-08 for excessive keywords (the description listed AI provider names); the provider list was removed, the five store screenshots were replaced with images of the current interface, and it was resubmitted 2026-11-09T03:11:55+00:00.

### Added

- **Rename has Undo.** After renaming from the menu, the toast offers Undo (also Ctrl/Cmd+Z while
  it shows). Undo puts the old name back only if nobody renamed it since; otherwise it says so
  and leaves the newer name.
- **Cut and Paste has Undo.** Pasting a cut bookmark or folder now says where it went ("Moved
  'Alpha' to 'Recipes'.") with Undo, which puts it back in its original place.

### Changed

- Cut and Paste uses the same move as Move to…: a folder can't be pasted into itself or into one
  of its own subfolders, and Chrome's own folders can't be moved; the toast says why, and the
  clipboard keeps the item so it can be pasted elsewhere.
- Undo of a move (Move to… or Paste) leaves anything that was moved again since where it is now,
  and the rest return in their original order.
- A cut item that was deleted elsewhere no longer stays on the clipboard after a failed Paste.
- Rename is greyed out for Chrome's own folders (Bookmarks bar, Other bookmarks, Mobile bookmarks).

### Developer

- `src/lib/rename.ts` (`renameNode`, `undoRename`); `MoveRecord.to` and
  `UndoMoveResult.changed` in `src/lib/bulk_move.ts`.
- DECISIONS D15. Tests: `rename.test.ts`, `components/Edits.test.tsx`, three more in
  `bulk_move.test.ts` (one for the order fix below).

## [1.4.0] - 2026-11-08T13:24:59+00:00

Organise and recover: the rest of the requests from the user who asked for bookmark manager
parity, plus recovery of bookmarks deleted outside this extension. Not released on its own: these
changes reach users in 1.5.0 (owner decision, 2026-11-08).

### Added

- **Deletes made outside the extension go to Trash.** Bookmarks and folders deleted in Chrome's
  own bookmark manager, by sync or on your other devices land in Trash while Chrome is open on
  this computer, as one row per burst marked "Deleted outside this extension", and restore like
  any other delete (to the original place, in the original order, or a folder you pick). A
  bookmark or folder that already came back from another device is not duplicated. A switch at
  the top of Trash turns this off; what is already kept stays.
- **Select several items.** A **Select** button in the top bar, checkboxes on tiles and rows,
  Shift+click for a range, Ctrl/Cmd+A for everything in view, Escape to stop. The selection bar
  (bottom of the screen on phones) offers **Move to...**, **Delete** and **Open**. Delete is one
  Undo; Move has Undo in its toast; opening more than 20 tabs asks first, inside the bar.
- **Folder colours**: eight colours plus the default yellow, from a folder's **More actions**
  menu, shown in the folder panel, tiles, list rows, Trash and the folder picker.
- **Hide folders from search**: from a folder's **More actions** menu. Matches inside hidden
  folders (and their subfolders) are held back with "N more matches in folders hidden from
  search · Show them". Smart Search leaves them out too.
- **List view columns**: Added, Opened (from this page or Chrome's bookmark manager), Rating (1
  to 5 stars, per link), and with Chrome's optional history permission Visits and Last visited.
  A **Columns** menu chooses them; Sort gains Recently opened, Rating and Most visited.
- **Backups** now include ratings, tags and opened times for every link, and folder colours and
  hidden folders by folder path; settings exports include the folder choices too.

### Changed

- The top bar never truncates the title between 720 and 1599 px: Filter and Sort become icon
  buttons below 1280 px, the Select label below 1440 px.
- Restoring a delete also brings back the folder's colour and search setting.

### Fixed

- Metadata written by extension pages and backups is checked field by field: wrong types, unknown
  fields and oversized values are dropped. Importing a backup never overwrites a rating or tags
  you set on this device.

### Permissions

- Adds `history` as an **optional** permission, requested only when you turn on Visits or Last
  visited. Install warnings are identical to 1.3.0 (checked on Chrome 156).

### Developer

- `src/sw/folder_prefs.ts` (single writer of `fpref_*`), `src/lib/metadata_sanitize.ts`
  (allowlist), `src/lib/bulk_move.ts`, `src/lib/list_columns.ts`; hooks `useSelection`,
  `useLinkMeta`, `useHistoryStats`, `useFolderPrefs`.
- `npm run e2e`: a real-Chrome smoke test in a throwaway headless profile; CI runs it as the
  "Real-Chrome smoke test" job.
- 322 tests (257 before).

## [1.3.0] - 2026-11-08T12:18:14+00:00

Not released on its own: these changes reach users in 1.4.0 (owner decision, 2026-11-08).

A safer, more familiar bookmark manager: every delete can be undone, and the
gaps against Chrome's own bookmark manager reported by a daily user are closed.

### Added

- **Trash with Undo.** Deleting a bookmark or folder in this extension (tile button,
  list row, right-click menu, Delete key, or Duplicate Finder) moves it to Trash and
  shows a toast with **Undo** (also Ctrl+Z or Cmd+Z). Undo puts it back where it was,
  with the same titles, links, order and subfolders; previews and AI tags come back
  without a recapture. A Duplicate Finder "remove all" is one Undo.
- **Trash view** (sidebar, or the settings menu): one row per delete with previews,
  original location, and when it expires. Restore, Restore all, Retry, and
  **Restore to...** (a folder picker grouped by "On this device" and "Synced to your
  account"). Items stay 30 days, then they and their cached previews are removed.
  **Empty Trash** asks you to type EMPTY and also removes previews no other bookmark
  uses.
- **Delete button on every tile and row**, always visible (no hover needed), with a
  text label in list view.
- **Site icons for bookmarks without a preview**, from Chrome's local favicon cache,
  with the domain underneath, instead of "No Preview".
- **Folder counts include subfolders** (sidebar and folder tiles), with a tooltip
  saying so.
- **Yellow folder icons**, readable in light and dark themes.
- **Show or hide the folder panel** with the new **Folders** button; the choice is
  remembered. On phones and narrow windows the panel becomes a drawer.
- **Export Settings**: a small file with your preferences only (no previews, never an
  API key). Import accepts it as well as full backups.
- The page now updates by itself when bookmarks change anywhere (another tab, Chrome's
  bookmark manager, sync, an import).

### Changed

- **Works on small screens** (360px wide and up): compact top bar, full-width search,
  one-column grid, folder drawer, full-width toast and dialogs.
- **Keyboard and screen reader support**: real buttons throughout, visible focus
  rings, arrow keys in menus, Escape closes menus, drawers and dialogs, and focus moves
  to the next item after a delete. Touch targets are at least 40px.
- Backup import and export messages appear as a toast instead of a pop-up, and an import
  applies without reloading the page.
- Pasting a copied folder keeps its children in their original order.
- Settings import ignores unknown settings and wrong types, and never changes the AI
  provider or server address while an API key is saved (it asks you to review AI
  Settings instead).

### Fixed

- The storage warning banner was unstyled outside list view.
- Opening a folder after it was deleted elsewhere now falls back to its parent.
- Faint helper text did not meet contrast guidelines.
- The browser tab was titled "bookmarks-thumbnails"; it now reads "Bookmarks as Thumbnails".
- The search box showed a second, square focus ring inside the rounded field.
- In narrow windows the preview and view buttons were 24px tall; they are now 40px.
- The Undo toast no longer runs out while the tab is in the background; its 8 seconds
  restart when you come back.
- In the Restore to... picker, long folder paths no longer shrink the radio button.

### Permissions

- Adds `favicon` (site icons) and `alarms` (daily Trash clean-up). Chrome shows no new
  install warning for either; verified on Chrome 156 that the warning list is identical
  to 1.2.1.

### Licence

- Now `AGPL-3.0-only` with a paid commercial licence for use without AGPL obligations.
  `LICENSE` holds the unmodified AGPL 3.0 text; see `COMMERCIAL-LICENSE.md`. Source files
  carry SPDX headers.

### Developer

- Trash runs in the service worker (`src/sw/trash.ts`) as the single writer, with crash
  recovery and resumable restores; see `ARCHITECTURE.md` and `DATA_MODEL.md`.
- In-memory Chrome bookmarks fake for tests; 257 tests (160 before).
- CI runs `npm run check:bundle` after the build: no DOM or React in the service worker,
  no secrets, no source maps.

## [1.2.1] - 2026-11-08T03:30:39+00:00

### Fixed

- **Updates no longer touch saved AI settings.** The update step used to rename every
  extension-local storage key it did not recognise, which would have removed the saved
  AI API key on the first update after 1.2.0. It now runs once per storage version and
  only moves old-format preview records.
- **AI tags survive a recapture.** Regenerating a preview, a failed capture, a backup
  import or a manual tag edit no longer overwrites the bookmark's tags. Writes for the
  same bookmark are applied one after another.

### Security

- **The saved API key stays with its provider.** The key is now tied to the provider
  (and, for custom or local servers, the server address) it was entered for. If the
  provider or address changes without the key being re-entered, the key is not sent and
  AI Settings asks for it again. Editing the server address in AI Settings no longer
  checks the saved key against the new address. Keys saved by earlier versions are tied
  to the current settings during this update. Local servers that need no key (Ollama,
  custom) keep working when a key for another provider is saved.

## [1.2.0] — 2026-06-03

### Added

- **AI Auto-Tag** — automatically categorise bookmarks with open-vocabulary tags.
  Uses Chrome's built-in Gemini Nano (on-device, nothing leaves your machine) by
  default, or any cloud provider / local server with your own API key.
- **Smart Search** — natural-language bookmark search powered by the same AI backend.
- **Duplicate Finder** — detect and merge duplicate bookmarks; shows folder and date
  detail; supports keep-oldest / keep-newest merge strategy.
- **AI Settings page** — configure built-in vs. cloud mode, provider, model, API key
  validation, model discovery, and preferred auto-tag vocabulary.
- **Cancellable batch capture** — Stop now aborts in-flight captures immediately via
  AbortController; previously it waited out full navigation timeouts.
- Architecture diagram (`architecture.d2`).
- Developer documentation (`agents.md`, `CONTRIBUTING.md`).
- GitHub Issue and PR templates.

### Changed

- Updated `README.md` and `PRIVACY.md` to accurately describe cloud-AI data flow.
- Updated `PRIVACY_DETAILS.md` (Chrome Web Store privacy questionnaire).

### Fixed

- Gemini API key is now sent via `x-goog-api-key` header, never embedded in the URL.
- Backup import validates bookmark IDs/URLs and only fetches `data:` URLs (prevents SSRF).
- File System Access handle is only retained when permission is actually granted.
- Auto-capture re-checks the batch guard after its `await` to prevent double-queuing.
- `error_generator` FileReader now rejects on error (no worker hang).
- AI Settings save-confirmation timers are guarded against setState-after-unmount.
- TopBar search input is controlled and clears on folder navigation.

## [Early, undated]

### Added

- Deployment visualization in architecture diagram.
