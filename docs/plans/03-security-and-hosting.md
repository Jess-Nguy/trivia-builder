# 03: Security and hosting

Part of the [hosted Trivia Builder roadmap](00-roadmap.md). Build order: **3rd**. The app is deployed here behind a temporary Cloudflare Access lock that only Jess's email gets through; [04](04-site-password-and-accounts.md)'s last step replaces the lock with the site gate and opens the site. The threat model and the pre-deploy checklist below apply to every later doc.

## Goal

Run Trivia Builder at `https://trivia.je-ng.ca` for friends and family, with the site password, accounts and game rooms safe against strangers on the internet, for a few dollars a month.

Done when: the app is deployed from the GitHub Actions **Deploy** workflow, `https://trivia.je-ng.ca` asks for the Access login, and a request that skips Cloudflare (straight to the host's own URL) is refused. The full *Pre-deploy checklist* is run at launch, in [04](04-site-password-and-accounts.md) step 5.

## Threat model

Today's only control is `isLoopback()` in `apps/builder/server/game.js`: the API and hosting are refused to anything but the host computer. Hosted, every request arrives through a proxy, so that check stops meaning anything and every rule below replaces it.

| Who | What they could try | Control (doc) |
| --- | --- | --- |
| Stranger on the internet, no password | Read questions or answers, sign up, brute-force the site password | Until launch: Cloudflare Access lock and an API that refuses everything. After: site gate on every route, per-IP rate limit, Cloudflare WAF ([04](04-site-password-and-accounts.md), this doc) |
| Guest with a room QR link | Use the ticket beyond that room: browse the bank, host a room, sign up | Ticket scoped to `/play` and that room's socket only, expires with the room ([04](04-site-password-and-accounts.md)) |
| Player in a room | Read the answer or other teams' picks before the reveal | Server strips per-player state; in remote mode the server, not the host browser, decides what each phone sees ([07](07-online-rooms.md)) |
| Friend with an account | Read or edit another account's private questions; inflate stats | `owner_id` in every query ([02](02-database.md)); stats trusted from hosts, a known limit ([06](06-stats-dashboard.md)) |
| Anyone | Steal the Supabase secret key or DB URL | Server-only env vars, never in the client bundle or repo ([02](02-database.md)) |
| Malicious page in another tab | Open the game WebSocket with the victim's cookie (cross-site WebSocket hijacking) | `Origin` check on the upgrade (this doc) |
| Player | Post a question whose attachment URL is hostile | `http(s)` only (exists today), CSP limits what the page can load, media renders in `<img>`/`<video>`/YouTube iframe only |

## Hosting comparison

Requirements from the code: one long-lived Node process (Express plus the `ws` relay; rooms live in memory in `GameHub`), always on during a party, HTTPS, WebSockets. Supabase hosts the data, so the app host needs no disk.

Prices checked 2026-11-24, Fly's rechecked 2026-12-08 from its sign-up screen; recheck before signing up.

| Option | Runs today's code? | Cost | Sleeps? | Security posture | Verdict |
| --- | --- | --- | --- | --- | --- |
| **Fly.io** + Cloudflare proxy | Yes, as a Docker image | $0 on the Free plan: it includes $5 of usage a month once a card is on file ($1 starter credit without one), and shared-cpu-1x 256 MB costs $2.19/month ([Fly 2026 pricing update](https://fly.io/pricing-update/)). Past $5 in a month the account moves to Pay As You Go with no spending cap | No, with auto-stop off | Isolated VM, secrets via `fly secrets`, no machine to patch | **Recommended** |
| Railway + Cloudflare proxy | Yes | Hobby $5/month including $5 of usage ([Railway docs](https://docs.railway.com/pricing/plans)) | No | Similar to Fly | Good fallback; simpler dashboard, but $5/month against Fly's $0 |
| Render free | Yes | $0 | Yes: after 15 minutes idle, about 1 minute to wake, and open WebSockets drop ([Render docs](https://render.com/docs/free)) | Fine | Rejected: a quiet stretch mid-party (a long question read aloud) can drop every phone |
| Cloudflare Workers + Durable Objects | No: Express and `ws` don't run on Workers; the relay must be rewritten for the Workers runtime | Free plan covers 100,000 requests/day ([DO pricing](https://developers.cloudflare.com/durable-objects/platform/pricing)) | Hibernates, wakes on message | Strongest edge posture, everything on `je-ng.ca` | Rejected for now: a rewrite of `game.js`, `apiHandler.js` and the dev server. Revisit if rooms ever outgrow one machine |
| Home machine + Cloudflare Tunnel | Yes | $0 | When the laptop sleeps | Exposes a personal machine; its other services, files and OS patching become part of the attack surface | Rejected: up only when the laptop is, and a compromise reaches personal files |
| VPS (Hetzner, DigitalOcean) | Yes | About $4-6/month | No | You patch the OS, configure the firewall and TLS | Rejected: more to maintain for the same result as Fly |

**Recommendation:** Fly.io on the Free plan with a card on file, one machine in Toronto (`yyz`) if Fly still offers it, else the nearest region, with Supabase in `ca-central-1`. Cloudflare proxies `trivia.je-ng.ca` in front of it.

## Decisions

- **Deploy before accounts, behind Cloudflare Access.** A Cloudflare Access application on `trivia.je-ng.ca` lets only Jess's email in (one-time PIN), so the deploy pipeline, TLS, the origin lock and the headers are proven on the real host before [04](04-site-password-and-accounts.md) starts, and 04's cookies, `CF-Connecting-IP` handling and `wss://` socket are tested through Cloudflare as each step lands. Rejected: deploying only after 04 (the old order), which left 04's `rateLimit()` dependency on this doc built backwards and put the first real-host test at the end. The lock is temporary; see *Left out* for why Access isn't the permanent gate.
- **Deploys are manual, from GitHub Actions.** `deploy.yml` runs only from the **Run workflow** button on `main`, after the same jobs as `ci.yml`. Rejected: deploying on every merge, because rooms live in memory on one machine and a deploy during a game night drops every phone ([08](08-api-learning.md) step 4 adds reconnects, but until then a merge would end the party). Rejected: deploying from the laptop with `fly deploy`, which skips CI and needs a personal Fly token on the machine.
- **Exactly one app machine.** Rooms, chat history and rate-limit counters live in memory, so a second machine would split rooms in half. `fly launch` creates two machines by default for availability; `deploy.yml` passes `--ha=false`, and `fly.toml` sets `min_machines_running = 1`, `auto_stop_machines = "off"` in `fly.toml`. Scaling past one machine is out of scope (see *Left out*).
- **Cloudflare in front, and the origin refuses anything that didn't come through it.** Without this, `https://<app>.fly.dev` bypasses Cloudflare's WAF and rate limits. A Cloudflare Transform Rule adds `X-Origin-Auth: <ORIGIN_SECRET>` to every request; the app returns 403 when it's missing or wrong, except `GET /healthz` for Fly's health check. Rejected: running `cloudflared` inside the container so the app has no public ingress at all. Stronger, but it adds a second process to the image and Fly's health checks must go through the tunnel; worth revisiting if the header approach is ever bypassed.
- **Client IP comes from `CF-Connecting-IP`, trusted only after the origin header checks out.** Otherwise anyone hitting the origin directly could set it and dodge per-IP rate limits.
- **Supabase keep-alive.** Free projects pause after a week of low activity. The app server runs `select 1` against Postgres once a day from a `setInterval` in `apps/builder/server/index.js` (hosted mode only), which keeps it awake as long as the Fly machine is up. Rejected: a GitHub Actions cron, because GitHub disables scheduled workflows after 60 days without repo activity.

## Steps

### Step 1: production hardening in the server (before any deploy)

- `apps/builder/server/index.js`: in hosted mode (`TRIVIA_STORAGE=supabase`), add middleware in this order: origin-secret check, security headers, site gate from [04](04-site-password-and-accounts.md) (an empty slot until then), then `apiMiddleware` and static files.
- Fail closed: in hosted mode the server refuses to start if `ORIGIN_SECRET` or `PUBLIC_ORIGIN` is unset, and `apiMiddleware` answers every `/api/*` request with 403 until [04](04-site-password-and-accounts.md) step 3 replaces that with the session check. Hosted mode never trusts the loopback address, since behind a proxy it no longer means "the host computer" ([baseline](../baseline/specification.md)).
- Headers (set by hand; one dependency fewer than `helmet` and the list is short):
  - `Strict-Transport-Security: max-age=31536000; includeSubDomains`
  - `Content-Security-Policy`: `default-src 'self'; script-src 'self' https://www.youtube.com https://s.ytimg.com; frame-src https://www.youtube.com https://www.youtube-nocookie.com; style-src 'self' 'unsafe-inline' https://fonts.googleapis.com; font-src https://fonts.gstatic.com; img-src 'self' https: data:; media-src https:; connect-src 'self' wss://trivia.je-ng.ca; frame-ancestors 'none'; base-uri 'none'; form-action 'self'`. Question media are arbitrary `https:` URLs, which is why `img-src`/`media-src` allow `https:`. The YouTube hosts come from `apps/builder/client/src/youtube.js`, `Media.vue` and `BackgroundAudio.vue`; the Google Fonts link is in `apps/builder/client/index.html`. Check the browser console during a full game for CSP violations and adjust the list, not the policy's shape.
  - `X-Content-Type-Options: nosniff`, `Referrer-Policy: same-origin`.
- `attachGameSocket` in `game.js`: reject an upgrade whose `Origin` isn't `PUBLIC_ORIGIN` (env, `https://trivia.je-ng.ca`). Browsers send cookies on WebSocket upgrades from any site, and the socket doesn't follow CORS, so this check is the only thing stopping another page from joining as the victim.
- Rate limits in memory, keyed by client IP: site-password and sign-in attempts 5/minute, sign-ups 3/hour, socket connections 30/minute. One small `rateLimit(key, limit, windowMs)` helper in `apps/builder/server/rateLimit.js`.
- `GET /healthz` returning 200 with no body.
- Error responses: today `apiMiddleware` returns `Server error: ${err.message}` on 500s, which can leak SQL or file paths once Postgres is behind it. In hosted mode log the message and return `Server error.` only.

### Step 2: container and Fly

- `Dockerfile` at the repo root: `node:24-slim` (matches `.nvmrc`), `npm ci`, `npm run build`, run `node apps/builder/server/index.js` as the non-root `node` user. `.dockerignore` excludes `data/`, `import/`, `.env*`, `node_modules`, `tools/harvester/.cache`.
- `fly.toml` with the machine settings above and an HTTP health check on `/healthz`.
- Secrets via `fly secrets set`, never in `fly.toml`, which is committed. This step sets `ORIGIN_SECRET`, `PUBLIC_ORIGIN` and `SUPABASE_DB_URL`; [04](04-site-password-and-accounts.md) adds `SUPABASE_URL`, `SUPABASE_SECRET_KEY`, `SITE_PASSWORD_HASH`, `SESSION_SECRET` and `TICKET_SECRET` as its steps need them.
- Fly account on the Free plan with a card on file, so the $5 monthly usage covers the machine. Create the app once by hand (`fly launch --no-deploy`, region `yyz`), commit the generated `fly.toml` after setting the machine options above.
- CI: add a `docker` job to `ci.yml` that builds the image with `docker build .` and doesn't push it, so a broken `Dockerfile` fails the PR ([01](01-ci.md) *Extensions*).
- `.github/workflows/deploy.yml`:
  - `on: workflow_dispatch` only; `concurrency: deploy` so two runs never overlap.
  - Job `checks` calls `./.github/workflows/ci.yml` (`uses:`), so a deploy runs the tests, the Supabase suite and the Docker build first.
  - Job `deploy` (`needs: checks`, `if: github.ref == 'refs/heads/main'`, `environment: production`): `actions/checkout`, `superfly/flyctl-actions/setup-flyctl` pinned by SHA, then `flyctl deploy --remote-only --ha=false` with `FLY_API_TOKEN` from the environment. `--remote-only` builds on Fly's builder, so the runner needs no registry login.
- GitHub environment `production` (*Settings → Environments*): deployment branches limited to `main`, and `FLY_API_TOKEN` stored as an environment secret, so only a job running in that environment on `main` can read it. The token comes from `fly tokens create deploy --expiry 8760h`: it can deploy this one app and nothing else in the Fly account. Put its expiry date in a calendar reminder.


### Step 3: Cloudflare

- DNS: `trivia.je-ng.ca` CNAME to the Fly app, proxied (orange cloud). `fly certs add trivia.je-ng.ca`.
- SSL/TLS mode **Full (strict)**, *Always Use HTTPS* on, minimum TLS 1.2.
- Transform Rule adding `X-Origin-Auth`.
- WAF rate-limiting rule (the free plan includes one): `/auth/*` and `/gate` at 10 requests per 10 seconds per IP, as a second layer over the app's own limits.
- WebSockets are on by default for proxied hostnames; confirm under *Network*.
- The temporary lock: *Zero Trust → Access → Applications*, a self-hosted application on `trivia.je-ng.ca` with one Allow policy, *Emails* = Jess's address, login by one-time PIN. To let a tester's phone in before launch, add their email to the policy. Fly's health checks reach the machine without going through Cloudflare, so Access doesn't affect them.

### Step 4: backups

- Supabase free projects have no downloadable backups. A weekly manual `npx supabase db dump --data-only -f backup-YYYY-MM-DD.sql` to an encrypted folder outside the repo, plus one before every migration. Write the restore command in `README.md` and test a restore into the local `supabase start` once.

## Pre-deploy checklist

Tick all before the Access lock comes off ([04](04-site-password-and-accounts.md) step 5). After launch, rerun it before any deploy whose PR touched the server's security code (middleware, cookies, sockets, rate limits) and note the result in that PR. Items that test the gate can't pass before 04 is built.

- [ ] The **Deploy** run's `checks` job passed (tests on both adapters, client build, Docker build).
- [ ] The Fly dashboard's billing page shows this month's usage under $5.
- [ ] `grep -ri supabase apps/builder/client/dist` finds no URL or key.
- [ ] `curl -i https://<app>.fly.dev/` returns 403 (origin lock).
- [ ] `curl -i https://trivia.je-ng.ca/api/library` without cookies returns 401/redirect, never data.
- [ ] A WebSocket from a page on another origin is refused (test with `new WebSocket('wss://trivia.je-ng.ca/ws/game')` in the console of any other site).
- [ ] Six wrong site-password attempts in a minute get 429.
- [ ] Response headers include the CSP and HSTS above (`curl -sI`).
- [ ] A full game, including YouTube media, runs with no CSP errors in the console.
- [ ] Two test accounts cannot see each other's private questions (see [05](05-question-visibility.md) once built).
- [ ] RLS is enabled on every table: `select relname from pg_class where relrowsecurity = false and relnamespace = 'public'::regnamespace and relkind = 'r';` returns no rows.
- [ ] A backup was taken in the last 7 days.

## Tests

- `apps/builder/test/security.test.js`: origin-secret check (missing, wrong, right, `/healthz` exempt), header presence, the WebSocket `Origin` rejection, rate limiter window and reset, the hosted 500 message.
- Run: `npm test`.

## Verify

1. Run **Deploy** from a branch other than `main`: `checks` runs, `deploy` is skipped.
2. Run it from `main`: the app deploys, and `fly status` shows one machine in `yyz` (or the chosen region).
3. `curl -i https://<app>.fly.dev/` returns 403; `curl -i https://<app>.fly.dev/healthz` returns 200.
4. `https://trivia.je-ng.ca` in a private window shows the Cloudflare Access login; after the PIN, the app shell loads and `curl -sI` (with the Access cookie) shows the CSP and HSTS headers.
5. `/api/library` through Access returns 403 (the API is closed until [04](04-site-password-and-accounts.md) step 3).

A real game on two phones over mobile data happens at launch, in [04](04-site-password-and-accounts.md) step 5.

## Docs to update

- `README.md`: new *Deploying* section (the **Deploy** workflow and when not to run it, Fly, Cloudflare and the Access lock, secrets list, rotating `FLY_API_TOKEN`, backup and restore), and the *Security* paragraph under *Phone play* rewritten for hosted mode.
- `SCOPE.md`: §5 row 4 (remote play) moves in scope with [07](07-online-rooms.md).
- `PLAN.md`: tick Phase 18.

## Open questions

- Fly's `yyz` region: confirm it's still offered when creating the app.
- Fly moves the account to Pay As You Go with no cap after $5 in a month. Does Fly offer a spending alert? If not, the checklist's billing check is the only guard.
- Cloudflare Zero Trust's free plan (Access for up to 50 users): confirm the sign-up terms when enabling it.
- Does Jess want an uptime alert (Fly emails on failed health checks; a free external monitor is optional)?

## Left out

- More than one app machine. Rooms in memory would need a shared store (Redis or Postgres `LISTEN/NOTIFY`) and sticky routing; a friends-and-family site doesn't need it.
- Cloudflare Access as the permanent gate. It's the pre-launch lock here, and it could replace the site password, but Jess chose a password plus QR tickets, and Access's email one-time codes add friction for party guests.
- Penetration testing tools and a formal audit. The checklist covers the realistic attacks for this audience.
