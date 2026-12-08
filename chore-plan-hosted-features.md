## Context

Trivia Builder runs on localhost only: JSON files for storage, one game room per server, and an API that refuses every device but the computer running it. I want it online at `trivia.je-ng.ca` for friends and family, with a database, a site password, accounts, shared questions, stats and online rooms. This PR adds the plans only, no code: one doc per feature in `docs/plans/` plus `00-roadmap.md`, which sets the build order and how the features connect. Each doc is written so a Claude Code session can build one step per PR from it.

| Doc | Feature |
| --- | --- |
| `01-ci.md` | GitHub Actions runs `npm test` and the build on every PR; `main` requires a green check |
| `02-database.md` | Supabase Postgres behind an async storage interface; JSON kept for offline |
| `03-security-and-hosting.md` | Threat model, hosting comparison (Fly.io behind Cloudflare), manual **Deploy** workflow, deployed behind a Cloudflare Access lock |
| `04-site-password-and-accounts.md` | Site password for everyone, QR room tickets, Supabase Auth accounts, then the public launch |
| `05-question-visibility.md` | Private/public questions and playlists, copy, "no longer available" |
| `06-stats-dashboard.md` | Play events, owner dashboard, public popularity board |
| `07-online-rooms.md` | Many rooms at once, remote play with a server-owned timer |

Doc numbers are the build order. CI comes first so the riskiest refactor (02 step 1) merges behind a required test check. The site is deployed third, before accounts, but locked: today's only protection, the loopback check in `server/game.js`, means nothing on a hosted server, so a Cloudflare Access policy that only lets my email through stands in until 04's last step swaps it for the site gate.

`docs/baseline/` records the app as it is before any of this starts, at `98c3dd1` (tagged `baseline-local`), so each build step can tell an intended change from a regression and find the code to restore:

- `specification.md`: architecture, run modes, the security boundary, data shapes, CSV rules, every API route and socket message, every `localStorage` key, limits, and which baseline facts each plan doc changes.
- `expected-behaviour.md`: 84 numbered checks (GM-1, PA-4, ...), each naming the test that covers it or marked manual (43 are), plus a 15-minute manual smoke run.

The roadmap's *How to apply a plan* has a new step 5: check the step against the baseline, list rows changed on purpose in the PR, and treat any other changed row as a regression. Compare code with `git diff baseline-local -- apps/`.

`08-api-learning.md` is a separate learning track: 14 small steps, each teaching one kind of API by adding something real to the app or its tools (MCP server, SOAP harvester source, Discord webhook, MQTT buzzers, public/partner API with signed webhooks, GraphQL, OData, SSE spectator board, gRPC, AMQP, hosted MCP with OAuth). Its *Order* table says which roadmap doc each step waits for; five steps have no prerequisites.

## Road not taken

- **SQLite or Turso** instead of Supabase: SQLite needs a disk on the app host, and Supabase also gives us Auth.
- **Supabase-only, dropping JSON mode:** party play on home Wi-Fi with no internet must keep working.
- **Cloudflare Workers + Durable Objects:** keeps everything on `je-ng.ca` and is free, but Express and `ws` don't run there, so the relay and API would be rewritten. Revisit if rooms outgrow one machine.
- **Deploying on every merge to `main`:** rooms live in memory on one machine, so a deploy mid-game drops every phone. Deploys are a manual **Run workflow** on `main` that reruns CI first.
- **Deploying only after accounts (the first draft's order):** the accounts doc used `03`'s rate limiter before `03` was built, and the first real-host test came last. The Access lock makes an earlier deploy safe.
- **Render free tier:** sleeps after 15 minutes idle and drops open WebSockets, so a slow question could kick every phone.
- **Moving the game engine to the server:** the host browser keeps owning game state; only the remote-mode timer moves server-side.
- **An open list of rooms:** rooms are found by code, link or QR only.
- **A separate repo for API practice:** most of the topics in `08` solve a real need here. gRPC and AMQP don't, so they live in their own `tools/*` workspaces, run locally and are never deployed.
- **The baseline as a README section:** the README tracks the current app and would drift away from the baseline. The baseline docs are frozen and pinned to a tag instead.
- **Serving SOAP or deploying RabbitMQ:** nobody would call a SOAP endpoint on this site, and a second service beside the single Fly machine isn't worth it. `08` consumes SOAP and keeps AMQP local.

## Known worst case to check

- **Plans drifting from the code.** The docs name real functions and files as of `98c3dd1`. If a later PR renames one, the doc is wrong; the roadmap tells the implementing session to follow the code and fix the doc in the same PR.
- **The first code step is the riskiest.** `02-database.md` step 1 makes every `library.js` export async. A missed `await` makes an endpoint return `{}` with a 200, so that step's tests must hit every endpoint.
- **Prices and free-tier limits** were checked on 2026-11-24 and will change. Fly's were rechecked on 2026-12-08 from its sign-up screen: the Free plan includes $5 of usage a month with a card on file, which covers the $2.19 machine, but past $5 the account moves to Pay As You Go with no cap. `03-security-and-hosting.md` says to recheck before signing up and puts a billing check in the pre-deploy checklist.
- **The Access lock is the only gate between 03 and 04.** If it's removed early, the API still refuses everything (03 step 1 makes hosted mode fail closed), but the app shell is public.
- **New hosted doors in `08`.** Steps 7, 9, 10, 11 and 14 add `/v1`, `/graphql`, `/odata`, a room event stream and `/mcp`. Each is read-only over public or own data (except hosted MCP writes, which are scoped by token), goes through the storage interface and `publicView`, and has a two-account test. The OData `$filter` parser is the riskiest piece: column allow-list, parameterized values, owner filter added outside the user's expression.
- **Some manual baseline rows are still unverified.** The smoke run on `baseline-local` (Playwright driving headless Chrome, phones on the LAN address) exercised 22 of the 43 manual rows and found two wrong: PL-6 ("Hurry!" shows for `min(5, timer / 4)` seconds, not 5) and SC-3 (a body over 1 MB resets the connection instead of returning 413). Both are fixed. The 21 rows it didn't reach, mostly media, audio and display, are listed in the doc's *Smoke run record* and still rest on reading the code.
- **The SOAP service's data is wrong in places.** CountryInfoService (checked working on 2026-12-07, plain `http` only) returns `371` as Andorra's dialling code; the real one is +376. Step 3 uses the currency field only and spot-checks 10 rows.

## Decisions to review

These were my calls, not ones we discussed. Each is listed in the roadmap:
- The browser never queries Supabase; the server sets its own `HttpOnly` session cookie.
- Email confirmation off and admin-only password resets, because Supabase's built-in mailer only delivers to project team members.
- Stats recorded when the host leaves the Answer Reveal, upserted per game and question, so BACK never double-counts.
- Popularity ranked by distinct host accounts over 30 days; miss rate shown only after 10 answers.
- Remote-mode pictures go through a media proxy, because harvested URLs like `Flag_of_France.svg` give the answer away.
- Exactly one app machine, since rooms live in memory.
- `source: 'public'` (phone-written) renamed to `source: 'phone'` so it can't be confused with the new public visibility.

Decided with me on 2026-12-08: CI first, deploy earlier, docs renumbered in build order. The Access lock as the way to deploy earlier was my call; it's listed in the roadmap's *review these*.

Decided with me for `08` (2026-12-07):
- **Buzz-in** uses the usual rules: a wrong answer loses the question's points and locks that team out for that question, then buzzing reopens for the others.
- **Partner API keys** (scope `webhooks:write`) are admin-issued only; any account can still make personal keys for its own data.
- **Hosted MCP** becomes step 14, after the API keys in step 7, with OAuth 2.1 and the sign-in page behind the site gate. Whether Supabase Auth or the app's own `/oauth/*` acts as the authorization server is decided at the start of that step.

Added after review: **exact duplicates** (same question, answer and attachment, trimmed and case-insensitive) are blocked in your own bank and among public questions, allowed between two accounts' private banks, and enforced by a `unique (owner_id, question_key)` index. The full case table is in `05-question-visibility.md` under *Decisions*. The current bank has 0 exact duplicates, so the migration won't trip on it.

## Manual testing

1. Open `docs/plans/00-roadmap.md` on GitHub; the mermaid diagram renders and every link to `01`-`08` opens.
2. The `PLAN.md` Phases 16-22 links and the new README lines open the right docs.
3. In `08-api-learning.md`, the links back to `02`-`07` open.
4. Searching the docs for an old file name (for example `01-database.md` or `07-api-learning.md`) finds nothing.
5. In `docs/baseline/`, the code links open and the roadmap's step 5 link opens `expected-behaviour.md`.
6. `git show baseline-local --stat` shows `98c3dd1` (Merge PR #24).

## Automated testing

No code changed. `npm test` on this branch: 145 tests, 32 suites, all passing; the baseline records this count. Checked by script as well: every function and file the docs name exists in `apps/` or `tools/` (or is marked new), and there are no em-dashes or US spellings.

## Where this is documented

- **The plans:** `docs/plans/`, with the API learning track in `docs/plans/08-api-learning.md`.
- **The app before the plans:** `docs/baseline/`, frozen at the `baseline-local` tag. The README and author notes keep tracking the current app.
- **Their place in the build history:** `PLAN.md` Phases 16-22, and the README links to the roadmap.
- **The decisions behind them:** the roadmap's two decision tables and each doc's *Decisions* section (`08`'s decisions with me are marked with the date).

## Interoperability and impact

- `PLAN.md` Phase 13 steps 2-3 (phone playlists, browsing the bank) are marked as superseded by `05-question-visibility.md`.
- No code, config or dependency changes.

## Deployment

None.

## `/personal-pragmatic-review` and `/security-review`

N/A: no code changed. Security is covered in the plans themselves (the threat model and pre-deploy checklist in `03-security-and-hosting.md`, and a *Security* section in every doc); both reviews run on each build PR.

🤖 Generated with [Claude Code](https://claude.com/claude-code)
