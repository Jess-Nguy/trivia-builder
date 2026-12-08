# Roadmap: hosted Trivia Builder

From a localhost party app to a site at `trivia.je-ng.ca` for friends and family. Source: the six bullets in `notes.md`, decided with Jess on 2026-11-24.

## The plans

| Doc | Feature | PLAN.md phase |
| --- | --- | --- |
| [01-ci.md](01-ci.md) | GitHub Actions: tests and build on every PR, protected `main` | 16 |
| [02-database.md](02-database.md) | Supabase Postgres, JSON kept for offline | 17 |
| [03-security-and-hosting.md](03-security-and-hosting.md) | Threat model, hosting choice, deploy workflow, behind a Cloudflare Access lock | 18 |
| [04-site-password-and-accounts.md](04-site-password-and-accounts.md) | Site password, QR room tickets, accounts, public launch | 19 |
| [05-question-visibility.md](05-question-visibility.md) | Private and public questions and playlists | 20 |
| [06-stats-dashboard.md](06-stats-dashboard.md) | Play stats, dashboard, popularity board | 21 |
| [07-online-rooms.md](07-online-rooms.md) | Many rooms, remote play | 22 |
| [08-api-learning.md](08-api-learning.md) | API learning track: MCP, webhooks, SSE, MQTT, GraphQL, OData and more | n/a; slots in between, see its *Order* table |

Doc numbers are the build order: build 01 to 07 in sequence.

```mermaid
flowchart LR
  D01[01 CI] --> D02[02 Database]
  D02 --> D03[03 Deploy behind lock]
  D03 --> D04[04 Password + accounts, launch]
  D04 --> D05[05 Visibility]
  D05 --> D06[06 Stats]
  D06 --> D07[07 Online rooms]
  D01 -. every PR gated by .-> D02 & D03 & D04 & D05 & D06 & D07
  D03 -. threat model and checklist used by .-> D04 & D05 & D06 & D07
```

## Why this order

1. **CI first.** It needs nothing else, and the next step is the riskiest refactor in the set: 02 step 1 makes every `library.js` export async, where a missed `await` answers 200 with `{}`. That step should merge only behind a required test check. The repo is public, so Actions and branch rulesets are free.
2. **Database second** because every later feature stores something per account. Its step 1 lands while the app still behaves exactly as today, so a regression shows up on its own.
3. **Deploy third, locked.** Today's protection is "only the computer running the app can use the API" (`isLoopback` in `apps/builder/server/game.js`), which means nothing on a hosted server, so the site must never be reachable without a gate. A Cloudflare Access lock that only Jess's email passes is that gate until 04 exists. Deploying here, not after accounts, means the pipeline, TLS and origin lock are proven early, 04's cookies and sockets are tested through Cloudflare as they're built, and 04 gets the `rateLimit()` helper it needs from a doc that's already done.
4. **Accounts fourth, ending in the launch.** Its last step swaps the Access lock for the site gate after the full pre-deploy checklist passes.
5. **Visibility before stats**, because the public popularity board only ranks public questions.
6. **Online rooms last.** It changes the relay that every phone feature depends on, and its remote mode builds on everything above: accounts for room ownership, public playlists for games, stats with `mode: 'remote'`.

## What each feature hands the next

- **01 → all:** `ci.yml` (later docs add jobs to it, not new workflows) and the required checks on `main`.
- **02 → all:** `getStorage()` with JSON and Supabase adapters; every library call takes `ownerId`; `source: 'phone'` replaces `source: 'public'`; the `supabase` CI job.
- **03 → all:** the deployed host and the **Deploy** workflow, the pre-deploy checklist, the `rateLimit()` helper, `PUBLIC_ORIGIN`, the hosted error-message rule.
- **04 → 05, 07:** `req.account` on API requests, `accountId` and the room ticket on sockets, `profiles.is_admin`, and an open site.
- **05 → 06, 07:** the availability rule (`owner_id = me or visibility = 'public'`, not deleted) and `publicView()`.
- **06 → 07:** `reportPlay()` and the `mode` column.

## Rules that apply to every doc

- **Offline mode keeps working.** `TRIVIA_STORAGE=json` (the default) runs with no gate, no accounts, one room and loopback hosting, as today. Every new check sits behind the hosted flag, and the existing tests keep passing in JSON mode.
- **Only the Node server talks to Supabase.** No Supabase URL or key in the client bundle. RLS on, no policies.
- **Owner scoping on every query.** The server's database connection bypasses RLS, so a missing `owner_id` filter is a data leak. Each storage method has a two-account test.
- **Never trust ids or names from the client** for who is acting: account from the session cookie, team and nickname from the join record (as the chat relay already does).
- **Parameterized queries only** (`postgres` tagged templates).
- **Update the root docs in the same PR** (`README.md`, `SCOPE.md`, `PLAN.md`, and `CLAUDE_PROMPTS.md` when a prompt is involved). Each doc lists which.

## How to apply a plan in a Claude Code session

1. Start the session with: "Read `docs/plans/00-roadmap.md` and `docs/plans/<doc>.md`, then build step N."
2. One step = one branch and one PR, branch named `feat/<doc-topic>-step-<n>` (for example `feat/database-step-1`), off an up-to-date `main`.
3. Before coding, check the doc's **Open questions**; ask Jess any that affect the step.
4. If the code has moved on and the doc is wrong (a renamed function, a file split), follow the code, fix the doc in the same PR, and say so in the PR description.
5. Check the step against [the baseline](../baseline/expected-behaviour.md): any row the step changes on purpose goes in the PR description; any other changed row is a regression. Use the baseline's smoke run for areas without tests.
6. Finish with `npm test`, the step's **Verify** items, the docs listed in **Docs to update**, and tick the step in the status table below. The PR merges only when CI is green.
7. Deploy by running the **Deploy** workflow on `main` when no game is on, not on every merge. From 03 onwards, a step isn't done until its Verify items pass on the deployed site too.

## Status

| Doc | Step 1 | Step 2 | Step 3 | Step 4 | Step 5 | Step 6 |
| --- | --- | --- | --- | --- | --- | --- |
| 01 CI | ☐ | ☐ | | | | |
| 02 Database | ☐ | ☐ | ☐ | ☐ | | |
| 03 Security + hosting | ☐ | ☐ | ☐ | ☐ | | |
| 04 Password + accounts | ☐ | ☐ | ☐ | ☐ | ☐ | |
| 05 Visibility | ☐ | ☐ | ☐ | ☐ | | |
| 06 Stats | ☐ | ☐ | ☐ | ☐ | | |
| 07 Online rooms | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ |

Doc 08 has 14 small steps and keeps its own status table.

## Decisions made with Jess

| Topic | Decision |
| --- | --- |
| Database | Supabase Postgres; JSON files kept for offline party mode |
| Existing data | One-time migration into Jess's account; harvester gets `--to-db` |
| Hosting | Compared in 03; recommended Fly.io (Free plan, $0 with a card on file) behind Cloudflare on `trivia.je-ng.ca` |
| Build order | CI first, deploy earlier, doc numbers renumbered to match the build order (2026-12-08) |
| Accounts | Supabase Auth, email + password, self sign-up past the site password |
| Site password | Required for everyone; a room QR link carries a ticket for that room only |
| Phone-written questions | Saved private in the host's account |
| Public questions | Playable and addable to playlists by reference (read-only); can also be copied as an independent question |
| Public playlists | Yes; may hold only public questions |
| Unpublish or delete | Drops out of others' playlists as "no longer available"; copies unaffected |
| Exact duplicates | Blocked in my own bank and among public questions; allowed between two accounts' private banks; see 05 *Duplicates* |
| Stats visibility | Owner sees own; everyone sees a public-only popularity board |
| Online rooms | Many rooms at once, and a remote mode with full questions and media on each screen |
| Finding rooms | Code, link or QR only |

## Decisions made in the plans (review these)

- The browser never queries Supabase; the server sets its own `HttpOnly` session cookie (04).
- Email confirmation is off and resets are admin-only, because Supabase's built-in mailer only delivers to project team members (04).
- Stats are recorded when the host leaves the Answer Reveal, upserted per game and question (06).
- Popularity ranks by distinct host accounts, then games, over 30 days; miss rate needs 10 answers (06).
- The host browser stays in charge of game state; only the remote-mode timer moves to the server (07).
- Pictures in remote mode go through a media proxy so URLs like `Flag_of_France.svg` don't give answers away (07).
- Deploy before accounts, behind a Cloudflare Access lock that only Jess's email passes, removed at launch (03, 04 step 5).
- Exactly one app machine, since rooms live in memory (03).
- Deploys run by hand from the **Deploy** workflow, never on merge, so a merge can't drop a game in progress (03).
- Third-party GitHub Actions are pinned to a commit SHA (01).

## Left out of the whole roadmap

- PLAN.md Phase 10 (hard mode, order questions, study mode) and Phase 13 step 4 (Stump the room). Independent of hosting; build them any time. Phase 13 steps 2 and 3 are superseded by 05.
- Native apps, push notifications, payments, and any open sign-up without the site password.
