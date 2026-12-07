# 07: API learning track

Part of the [hosted Trivia Builder roadmap](00-roadmap.md). Not a single feature: a set of small steps, each one teaching one kind of API by adding something real to Trivia Builder or its tools. Steps slot in between the roadmap docs; the **After** column says when each one can start.

## Goal

Learn MCP, SOAP, webhooks, SSE, MQTT, GraphQL, OData, gRPC and AMQP, plus the public, partner, composite, OS and hardware categories of API, by building each one into this project where it solves a real problem, and keeping the rest in `tools/` where they can't widen the hosted site's attack surface.

Done when: every step in the status table is ticked, and each step left a short learning note (see *How to use this doc*).

## Decisions

- **One repo, not a separate playground.** Most topics fit a real need here (see the table below). The two that don't (gRPC, AMQP) live in their own `tools/*` workspaces, run locally, and are never deployed.
- **Read-only for second API surfaces.** GraphQL and OData expose public library data and the caller's own stats, never writes. Every new door to owner-scoped data is a place to forget the `owner_id` filter ([01](01-database.md) *Security*), and writes would double that risk for no learning gain.
- **Every resolver and handler goes through the storage interface and `publicView`** ([01](01-database.md), [04](04-question-visibility.md)), never raw SQL of its own. That keeps the availability rule in one place.
- **MCP starts local (stdio), goes hosted in step 14.** A hosted MCP server needs OAuth 2.1 under the MCP authorization spec, a token flow that [03](03-site-password-and-accounts.md)'s cookie-only design doesn't have. Step 14 adds it once step 7's tokens, scopes and per-key rate limits exist to build on (decided with Jess, 2026-12-07).
- **Partner keys are admin-only** (decided with Jess, 2026-12-07). Any account can create personal keys for its own data (`public:read`, `stats:read`); only an admin (`profiles.is_admin` from [03](03-site-password-and-accounts.md)) can issue a key with the partner scope `webhooks:write`.
- **Buzz-in uses the usual rules** (decided with Jess, 2026-12-07); see step 6.
- **Consume SOAP, don't serve it.** Nobody would call a SOAP endpoint on this site. The useful skill is reading a WSDL and calling a legacy service, so step 3 adds a harvester source.
- **MQTT and the buzzer feature are offline-mode only.** The broker runs on the home network next to `npm run party`. Exposing a broker to the internet is a new service to secure for a feature that only makes sense in one room.

## Where each topic is learned

| Topic | Where | Notes |
| --- | --- | --- |
| MCP, JSON-RPC | Step 1 | MCP's wire format is JSON-RPC 2.0, so this covers generic RPC too |
| OAuth 2.1, hosted MCP | Step 14 | Streamable HTTP transport, authorization code with PKCE |
| Browser device APIs | Step 2 | Wake Lock, Vibration, Web Share |
| SOAP | Step 3 | Harvester source |
| Node OS APIs | Step 4 | Signals and graceful shutdown; `os.networkInterfaces()` already in `lanAddresses()` in `game.js` |
| Webhooks (outgoing, simple) | Step 5 | Discord |
| Hardware APIs, MQTT | Step 6 | Gamepad API, then ESP32 buzzers over MQTT |
| Public and partner APIs, signed webhooks | Step 7 | API keys, OpenAPI, Standard Webhooks |
| Composite API | Step 8 | `GET /api/game-setup` |
| GraphQL | Step 9 | Read-only public graph |
| OData | Step 10 | Stats feed for Excel |
| SSE | Step 11 | Spectator scoreboard |
| gRPC | Step 12 | `tools/`, local only |
| AMQP | Step 13 | `tools/`, local only |
| WebSockets | [06](06-online-rooms.md) steps 1 and 4 | Already planned: room registry and the server-owned clock |
| Library API design | [01](01-database.md) step 1 | Already planned: `getStorage()` adapter contract |

## Order

| Step | Topic | After | Hosted surface? |
| --- | --- | --- | --- |
| 1 | MCP server | [01](01-database.md) step 1 | No (stdio) |
| 2 | Browser device APIs | Any time | Client only |
| 3 | SOAP harvester source | Any time | No |
| 4 | Graceful shutdown | Any time; matters from [02](02-security-and-hosting.md) step 2 | No new route |
| 5 | Discord webhook | [03](03-site-password-and-accounts.md) step 3 | Outbound only |
| 6 | Gamepad and MQTT buzzers | Any time (offline mode) | No |
| 7 | Public and partner API | [04](04-question-visibility.md) | Yes: `/v1/*` |
| 8 | Composite game setup | [05](05-stats-dashboard.md) | Yes, behind the session |
| 9 | GraphQL | Step 7 | Yes: `/graphql` |
| 10 | OData | Step 7 and [05](05-stats-dashboard.md) | Yes: `/odata/*` |
| 11 | SSE spectator board | [06](06-online-rooms.md) step 2 | Yes: `/rooms/:code/events` |
| 12 | gRPC | Any time | No (`tools/`) |
| 13 | AMQP | Any time | No (`tools/`) |
| 14 | Hosted MCP with OAuth | Steps 1 and 7 | Yes: `/mcp`, `/oauth/*` |

Steps marked **Hosted surface: Yes** go through [02](02-security-and-hosting.md)'s pre-deploy checklist before deploying.

## Steps

Each step is its own branch and PR, named `feat/api-<topic>` (for example `feat/api-mcp`).

### Step 1: MCP server for the question bank

**Learn:** the MCP primitives (tools, resources, prompts), the stdio transport, JSON-RPC 2.0 requests versus notifications and error objects, and how a model chooses tools from their descriptions and input schemas.

- New workspace `tools/mcp` with `@modelcontextprotocol/sdk` and `zod`. Entry `tools/mcp/src/server.js`, run with `npm run mcp`.
- Calls the async storage interface from [01](01-database.md) step 1 with `ownerId = 'local'`, so the MCP server is a second caller of the new interface. In JSON mode it shares `data/` with a running `npm run dev`; `library.js` rereads the files on every call, so both see each other's writes, and a simultaneous write from both is last-writer-wins (acceptable for one person).
- Tools, each a thin wrapper over a library function so validation stays in `library.js`:

  | Tool | Calls | Writes? |
  | --- | --- | --- |
  | `search_questions { text?, category?, type? }` | `getLibrary`, filtered | No |
  | `get_playlist { id }` | `getPlaylistGame` | No |
  | `check_duplicate { question, answer }` | `findDuplicate` | No |
  | `create_question { ...fields }` | `createQuestion` (gets the exact-duplicate 409 from [01](01-database.md)) | Yes |
  | `add_to_playlist { playlistId, questionIds }` | `addToPlaylist` | Yes |
  | `harvest { source, amount, category }` | the harvester with `--dry-run` | No |

- Resources: `trivia://playlists/{id}` (questions in play order) and `trivia://categories`. Prompt: `write_round { topic, count }`, which asks the model to check duplicates before creating.
- Validation errors from `LibraryError` return as tool results with `isError: true` and the `problems` list, so the model can fix the field and retry, rather than as protocol errors.
- Never write to stdout except through the SDK: stdout carries the JSON-RPC stream, and one stray `console.log` corrupts it. Log with `console.error`.
- Register locally: `claude mcp add trivia -- node tools/mcp/src/server.js`.
- Keep the tool definitions in `tools/mcp/src/tools.js`, taking `{ storage, ownerId }`, separate from the stdio entry point. Step 14 mounts the same tools over HTTP with a per-request `ownerId`.

**Done when:** in Claude Code, "write 5 questions about Canadian provinces and add them to a new playlist" creates 5 questions that show up in the Builder, and asking again refuses the duplicates.

### Step 2: browser device APIs

**Learn:** feature detection, secure-context requirements, and permission-free versus permission-gated device APIs.

- **Screen Wake Lock** on the host's game screens and on `PhoneApp.vue` while joined: `navigator.wakeLock.request('screen')`, re-requested on `visibilitychange` because the lock is released whenever the tab is hidden.
- **Vibration** on phones at "Time's up" and on reveal: `navigator.vibrate(200)`. Safari on iOS doesn't implement it; feature-detect and do nothing.
- **Web Share** for the join link in `JoinPanel.vue`: `navigator.share({ url })`, falling back to copy-to-clipboard.
- Watch out: Wake Lock and Web Share need a secure context. They work on `localhost` and the hosted HTTPS site, but **not** on a phone opening `http://192.168.x.x:5173` during `npm run party`, where `navigator.wakeLock` is `undefined`. Feature-detect every call; never assume.

**Done when:** on the TV laptop the screen stays on through a 10-minute game with no input; an Android phone buzzes at time-up; on the LAN party URL nothing errors in the console.

### Step 3: SOAP harvester source

**Learn:** WSDL, the SOAP envelope, namespaces, SOAP faults, and why legacy APIs need their data checked.

- New source `tools/harvester/src/sources/countryinfo.js` against the public CountryInfoService (`http://webservices.oorsprong.org/websamples.countryinfo/CountryInfoService.wso`, WSDL at `?WSDL`). Checked working on 2026-12-07; plain `http` only.
- Build the envelope by hand with `fetch` and parse the response with `fast-xml-parser`. Rejected: the `soap` npm package, which generates the client from the WSDL and hides exactly the wire format this step is for. Add a `postXml(url, body)` helper to `tools/harvester/src/http.js` next to `getJson`.
- Calls: `FullCountryInfoAllCountries` (246 countries in one response, cached with `cache.js`) and `ListOfCurrenciesByName` (ISO code to currency name).
- Questions: **currency only**, "What currency is used in Japan?" with three distractors from other countries' currencies. Not capitals or flags: the `wikidata` source already makes those (`capitals.rq`, `flags.rq`). Not dialling codes or languages: the service's data is wrong in places (it returns `371` for Andorra, whose code is +376; `371` is Latvia's), so only the currency field is used, and Verify spot-checks it.
- Skip countries sharing the euro or US dollar when the question would have more than one right answer among the options (the distractors must not be the same currency).

**Done when:** `npm run harvest -- countryinfo --amount 30` writes a CSV that imports cleanly, and 10 random rows checked by hand are right.

### Step 4: graceful shutdown

**Learn:** process signals, shutdown ordering, and WebSocket close codes.

- `apps/builder/server/index.js`: on `SIGTERM` and `SIGINT`, stop accepting connections (`server.close()`), send every phone and host `{ t: 'serverRestarting' }`, close sockets with code `1012` (Service Restart), then exit. Hard exit after 4 seconds, inside Fly's default 5-second kill timeout.
- Phone and host show "Server restarting, reconnecting…" and reconnect with backoff (1, 2, 4, 8 seconds, then every 10). The existing team-token rejoin keeps their team.
- Offline mode gets the same behaviour on Ctrl-C.

**Done when:** `fly deploy` mid-lobby (or Ctrl-C and restart locally) shows the restarting message on phones, and they rejoin their teams without rescanning.

### Step 5: outgoing webhook to Discord

**Learn:** webhooks as "an HTTP POST you send when something happens", treating the URL as a secret, rate-limit responses, and not letting the user's URL make your server fetch arbitrary places.

- `profiles.discord_webhook_url text null`, set in a small account settings panel. Stored server-side only; a Discord webhook URL is a credential (anyone holding it can post to the channel).
- Accept only URLs starting `https://discord.com/api/webhooks/` (or `discordapp.com`). That allow-list is the whole SSRF defence here, so the server can never be pointed at an internal address.
- Final Scores calls `POST /api/webhooks/game-ended` with the standings; the server posts an embed to Discord. Opt-in per game with a **Post to Discord** button: [05](05-stats-dashboard.md) decided not to store scores or team names, so this never runs automatically and nothing is saved.
- On `429`, wait `retry_after` from the response body and retry once; otherwise log and give up. A failed post never blocks the game.

**Done when:** a finished game posts its standings to a test Discord channel, and a non-Discord URL is refused on save.

### Step 6: buzzers (Gamepad API, then MQTT)

**Learn:** polling hardware from the browser, then pub/sub: topics, QoS 0/1/2, retained messages, last will, and who decides "first" when messages race.

This adds a game feature: a **Buzz-in** question mode where the first team to buzz answers aloud and the host marks it. Add it to PLAN.md as a phase before starting.

Rules (the usual buzz-in rules, decided with Jess):

| Event | What happens |
| --- | --- |
| First buzz after the question opens | That team answers; every buzzer locks |
| Host marks it right | The team gains the question's `points`; on to the reveal |
| Host marks it wrong | The team loses the question's `points` (scores can go negative) and is locked out for this question; buzzing reopens for the other teams |
| Buzz before the question opens (during `delaySecs` reading time) | Ignored, no penalty |
| Every team locked out, or the timer runs out | No points change; on to the reveal |

These are the defaults; a "no deduction" toggle in Game Mode is easy to add later if a party wants a gentler game.

- **6a, Gamepad API (no extra hardware):** USB controllers plugged into the host computer. A `requestAnimationFrame` loop reads `navigator.getGamepads()`; in the lobby each team presses a button to claim a controller. First press after the question opens wins; others lock until the host re-opens. Gamepads only appear after a button press on the page (browser privacy rule), so the lobby prompt says "press any button".
- **6b, MQTT:** ESP32 boards with one arcade button each, publishing `trivia/buzz/<deviceId>` to a Mosquitto broker (`eclipse-mosquitto` in Docker) on the home network. The server subscribes with the `mqtt` package and maps device to team using the same claim-in-lobby flow.
  - **First buzz = first message the server receives.** MQTT 3.1.1 messages carry no timestamp, and the boards' clocks aren't synced; server receipt order is fair enough on one Wi-Fi network.
  - QoS 1, so a press isn't lost; QoS 1 can deliver twice, so the server ignores repeats per device per question.
  - Each board sets a last-will message on `trivia/status/<deviceId>` so the host sees a buzzer drop off the network.
  - Mosquitto 2.x only accepts connections from the local machine until a `listener 1883` line is added; also add a password file (`allow_anonymous false`) so another device on the guest Wi-Fi can't buzz.
- Hosted mode ignores both: no broker, and the Gamepad loop only runs on the host screen in offline mode.

**Done when:** with two controllers (6a) or two boards (6b), the first press locks the other team out and the host sees who buzzed; a wrong answer deducts points and reopens buzzing for the other team only.

### Step 7: public and partner API, with signed webhooks

**Learn:** API keys, scopes, versioning, an OpenAPI contract, per-key rate limits, and signing webhooks so a receiver can trust them.

- Table `api_keys(id, owner_id, name, prefix, key_hash, scopes text[], last_used_at, revoked_at)`. The key (`tb_<prefix>_<32 random bytes base64url>`) is shown once at creation and stored as SHA-256. A fast hash is right here: unlike passwords, the key has 256 bits of randomness, so it can't be brute-forced. Created and revoked from an **API keys** panel, only by a signed-in account, so the site gate still stands between strangers and keys.
- Routes under `/v1/`, authenticated by `Authorization: Bearer <key>` instead of `tb_site`/`tb_session`. No CORS headers: the API is for servers and scripts, which keeps keys out of browser JavaScript.
  - **Public** (scope `public:read`): `GET /v1/questions` and `GET /v1/playlists` over the public library through `publicView`; `GET /v1/popular` from [05](05-stats-dashboard.md).
  - **Owner** (scope `stats:read`): `GET /v1/me/stats`.
  - **Partner** (scope `webhooks:write`): a key handed to one friend's app, for example a Discord bot, that may subscribe to events. Issued only by an admin, from an admin section of the panel (`POST /admin/api-keys`, next to [03](03-site-password-and-accounts.md) step 4's account routes); the key belongs to the friend's account so its events are scoped to that account. A non-admin requesting `webhooks:write` gets 403.
- `docs/api/openapi.yaml` (OpenAPI 3.1) describes every `/v1` route. A test loads it and checks each documented route's response against its schema, so the docs can't drift.
- Rate limit per key: 60 requests/minute, using [02](02-security-and-hosting.md)'s `rateLimit()` keyed by key id.
- **Signed webhooks:** `webhook_subscriptions(id, owner_id, url, secret, events text[])`. Events: `question.published` (another account published a question) and `game.ended` (own games). Signed per the Standard Webhooks spec: `webhook-id`, `webhook-timestamp`, and `webhook-signature: v1,<base64 HMAC-SHA256 of id.timestamp.body>`. Receivers reject timestamps older than 5 minutes (replay protection). Retries at 1 minute, 10 minutes and 1 hour, held in memory; lost on a restart, which is accepted on one machine.
- Subscription URLs are arbitrary, so delivery reuses [06](06-online-rooms.md) step 5's SSRF guard (https only, private and loopback addresses refused after DNS and after redirects). If 06 isn't built yet, build the guard here as `apps/builder/server/safeFetch.js` and 06 reuses it.
- `tools/webhook-receiver`: a 40-line local server that verifies signatures, for testing the sender and as the receiving-side exercise.

**Done when:** `curl -H "Authorization: Bearer tb_..." https://trivia.je-ng.ca/v1/popular` returns data; a revoked key gets 401; the receiver verifies a `question.published` event and rejects one with a changed body.

### Step 8: composite game setup

**Learn:** composite endpoints (one call that gathers what a screen needs) versus chatty APIs, and when a composite should stay internal.

- `GET /api/game-setup?playlist=<id>` returns, in one response, the available questions, the `unavailable` count ([04](04-question-visibility.md)), each question's `difficulty` ([05](05-stats-dashboard.md) step 4), and the played-history keys for that playlist ([01](01-database.md)). Game Mode makes one request instead of three.
- Built from the same library and stats functions the separate routes use, run with `Promise.all`; no new queries.
- Internal only (session auth, not `/v1`): its shape follows Game Mode's needs and will change with it.

**Done when:** starting a game from a playlist makes one setup request (Network tab), and the old separate routes still work for the Builder.

### Step 9: GraphQL, read-only

**Learn:** schemas and resolvers, the N+1 problem and DataLoader, and why GraphQL needs depth and cost limits that REST doesn't.

- `/graphql` with `graphql-yoga`, authenticated like `/v1` (scope `public:read`) or by session cookie from the Builder.
- Types: `PublicQuestion`, `PublicPlaylist { questions }`, `Owner { displayName, publicPlaylists }`, `Popularity`. Query root: `publicQuestions(search, category, first, after)`, `publicPlaylist(id)`, `popular(range)`. No mutations.
- Every resolver calls the storage interface and returns `publicView` output. Supabase's built-in `pg_graphql` is not used: with RLS on and no policies, it returns nothing, by design ([01](01-database.md)).
- `DataLoader` batches `playlist.questions` and `question.owner` so a list of 50 playlists is a handful of queries, not 50 or more.
- Depth limit 5 and a 100-node page cap, so `owner → publicPlaylists → questions → owner → ...` can't fan out. GraphiQL on in development, off in hosted mode.

**Done when:** one query fetches a public playlist with its questions and owners; the server log shows 3 or fewer SQL queries for it; a depth-6 query is refused.

### Step 10: OData stats feed

**Learn:** OData v4's `$metadata` (CSDL), system query options, and turning a user-written filter language into safe parameterized SQL.

- `/odata/v4/` with a service document, `$metadata`, and two read-only entity sets over the caller's own stats ([05](05-stats-dashboard.md)): `QuestionStats` (one row per own question: plays, answers, correct, miss rate, last played) and `PlayEvents`.
- Supported: `$select`, `$filter` (`eq ne gt ge lt le and or not`, `contains`, `startswith`), `$orderby`, `$top`, `$skip`, `$count`. Anything else returns `501` with an OData error body.
- `$filter` is parsed into an AST by a small hand-written parser. Column names are checked against a fixed allow-list from the entity's `$metadata`; values become `postgres` tagged-template parameters; the owner filter is added by the server outside the user's expression, so `or` can't widen it. The JSON adapter evaluates the same AST in memory, so one parser serves both storage modes.
- Auth: Excel's OData connector can't do the cookie flow. Accept HTTP Basic with any username and an API key (scope `stats:read`) as the password, which Excel supports. Confirm Excel's credential options when building; if it also supports a header key, prefer that.
- Rejected: an OData library (`odata-v4-server` and similar are unmaintained); the parser is the part worth learning.

**Done when:** Excel's **Get Data → From OData Feed** loads `QuestionStats` with a `$filter` on miss rate, and a filter naming a column outside the allow-list returns 400.

### Step 11: SSE spectator scoreboard

**Learn:** Server-Sent Events, `EventSource` reconnect with `Last-Event-ID`, and proxy timeouts on long-lived HTTP responses.

- `GET /rooms/:code/events` (`text/event-stream`) sends `phase` and `scores` events: the scoreboard and which screen the game is on. Never the question's answer, never team answers before the reveal; it uses the same stripped state a phone gets.
- A **Spectator link** in `JoinPanel.vue` for remote games ([06](06-online-rooms.md)): a read-only screen for someone watching on a second monitor or a stream. Authorized by the room's `tb_room` ticket ([03](03-site-password-and-accounts.md)), which `EventSource` sends because it's same-origin.
- A `: ping` comment line every 30 seconds, well under Cloudflare's 100-second proxy timeout, so a quiet stretch doesn't drop the stream.
- Event ids are a per-room counter; on reconnect the server reads `Last-Event-ID` and sends the current state once, rather than a backlog.
- Counts toward [06](06-online-rooms.md) step 2's 40-connections-per-room limit.
- Why SSE and not another WebSocket: the spectator only listens, and SSE gives reconnects and plain-HTTP auth for free. Phones still need the WebSocket because they send answers.

**Done when:** the spectator screen follows a full game, recovers after Wi-Fi is turned off and on, and never shows an answer before the TV does.

### Step 12: gRPC harvester service (tools only)

**Learn:** protobuf schemas, code-free loading with `proto-loader`, unary versus server-streaming RPCs, and deadlines.

- `tools/harvest-service` with `@grpc/grpc-js` and `@grpc/proto-loader`. `harvester.proto`: `rpc ListSources(Empty) returns (SourceList)` and `rpc Harvest(HarvestRequest) returns (stream HarvestProgress)`, streaming "fetched 40/200 from wikidata" messages and a final summary.
- Wraps the existing harvester modules; no logic copied. A small CLI client in the same workspace sets a 5-minute deadline.
- Local only. Browsers can't call gRPC without gRPC-Web or Connect, and the app is one process, so there's nothing to deploy.

**Done when:** the client streams progress for an `opentdb` harvest and a 1-second deadline ends the call with `DEADLINE_EXCEEDED`.

### Step 13: AMQP harvest queue (tools only)

**Learn:** exchanges, queues and bindings, prefetch, acks and nacks, retry with a delay via dead-letter exchanges, and a final dead-letter queue.

- RabbitMQ in Docker (`rabbitmq:management`), `amqplib` in `tools/harvest-queue`.
- One queue per source (`harvest.opentdb`, `harvest.wikidata`, ...) because each has its own rate limit: OpenTDB allows one call per 5 seconds (`WAIT_MS` in `opentdb.js`), so its queue has a single consumer with prefetch 1.
- A failed fetch is nacked to a delay queue (TTL 30 seconds, dead-lettering back to the source queue); after 3 attempts it goes to `harvest.failed` for inspection in the management UI.
- Local only, never deployed: the hosted app has no job queue need, and RabbitMQ would be a second service beside the single Fly machine.

**Done when:** a batch of 5 harvest jobs runs with one source's network turned off; those jobs retry 3 times and land in `harvest.failed`, the rest complete.

### Step 14: hosted MCP server with OAuth

**Learn:** the Streamable HTTP transport, OAuth 2.1 authorization code flow with PKCE, protected resource metadata, and how an AI client discovers where to sign in.

- `/mcp` on the hosted app serves step 1's tools (`tools/mcp/src/tools.js`) over Streamable HTTP, with `ownerId` taken from the access token, never from tool arguments.
- **Authorization server:** first check whether Supabase Auth's OAuth 2.1 server support is generally available and works with MCP clients; if it is, use it, since accounts already live there. Otherwise the app acts as its own small authorization server under `/oauth/*` (authorize, token, and client registration), reusing step 7's key storage pattern for tokens: random, stored hashed, scoped, revocable. Decide this at the start of the step and record the choice here.
- `/.well-known/oauth-protected-resource` points clients at the authorization server, and a `401` from `/mcp` carries a `WWW-Authenticate` header naming it, which is how a client like Claude finds the sign-in page.
- **The authorize page sits behind the site gate.** The user signs in through `tb_site` and `tb_session` in the browser as usual, then sees a consent screen ("Claude wants to read and write your questions"). Strangers still never get past [03](03-site-password-and-accounts.md)'s gate.
- Scopes: `mcp:read` (search, get playlist, check duplicates) and `mcp:write` (create, add to playlist). The `harvest` tool stays local-only: it makes the server fetch third-party APIs on demand.
- Access tokens last 1 hour, refresh tokens 30 days and rotate on use. Revoking from the **API keys** panel kills both. Bumping `profiles.session_version` ([03](03-site-password-and-accounts.md)) also revokes them.
- Validate the `Origin` header on `/mcp` requests (the MCP spec requires it, against DNS rebinding) and rate-limit per token with `rateLimit()`.
- `/mcp` and `/oauth/*` get no exemption from [02](02-security-and-hosting.md)'s origin-secret check: they go through Cloudflare like every other route.

**Done when:** adding `https://trivia.je-ng.ca/mcp` as a connector in Claude opens the gate, then sign-in, then consent; Claude can then search your questions; a second account's connector sees only its own bank; revoking the token makes the next call fail with 401.

## Security

- Steps 7, 9, 10, 11 and 14 add hosted routes. Each one gets a two-account test (account B's key or session never sees account A's private questions or stats) and goes through [02](02-security-and-hosting.md)'s checklist.
- API keys: stored hashed, shown once, revocable, scoped, rate-limited per key. Never accepted from a query string, so they don't land in Cloudflare or Fly logs.
- Outbound requests to user-supplied URLs (step 5 Discord allow-list, step 7 webhook delivery) go through an allow-list or the SSRF guard. Never a plain `fetch(userUrl)`.
- OData `$filter` and GraphQL arguments never reach SQL as text: allow-listed columns, parameterized values, owner filter added outside the user's expression.
- MCP (step 1) runs with your own local access and can write to the bank; only register it in your own Claude Code.
- Hosted MCP (step 14): tokens hashed, short-lived, scoped and revocable; PKCE required; redirect URIs matched exactly against the registered client; the authorize page behind the site gate.
- Partner keys (step 7): admin-issued only.
- MQTT (step 6): broker password file, not reachable from the internet.

## Tests

- `tools/mcp/test/server.test.js`: each tool against a temp `TRIVIA_DATA_DIR` through the SDK's in-memory transport; a validation error comes back as `isError: true` with `problems`.
- `tools/harvester/test/countryinfo.test.js`: envelope shape, response parsing and a SOAP fault, from a saved XML fixture; no network.
- `apps/builder/test/shutdown.test.js`: close code `1012` and the restart message are sent before exit.
- `apps/builder/test/webhooks.test.js`: Discord allow-list; Standard Webhooks signature round trip, tampered body and stale timestamp rejected.
- `apps/builder/test/buzzer.test.js`: first press wins, repeats ignored, claim flow; wrong answer deducts points, locks that team and reopens for the rest; early buzz ignored; MQTT client faked.
- `apps/builder/test/api-keys.test.js`: hash and lookup, revoked key 401, wrong scope 403, non-admin refused `webhooks:write`, OpenAPI schema check of each `/v1` route.
- `apps/builder/test/mcp-oauth.test.js`: PKCE verifier mismatch refused, redirect URI mismatch refused, expired and revoked tokens 401, refresh rotation (old refresh token refused), `ownerId` from the token, two-account isolation, `harvest` absent over HTTP.
- `apps/builder/test/graphql.test.js`: depth limit, DataLoader batching (query count), private questions absent.
- `apps/builder/test/odata.test.js`: parser cases, unknown column 400, `or` can't escape the owner filter, same results from the JSON and Supabase adapters.
- `apps/builder/test/sse.test.js`: event stream format, no answer before reveal, `Last-Event-ID` resume.
- gRPC and AMQP: a smoke test each that skips with `Start RabbitMQ with "docker run -p 5672:5672 rabbitmq" to run the queue tests.` when nothing is listening.
- Run: `npm test`.

## How to use this doc

- Start a session with: "Read `docs/plans/00-roadmap.md` and `docs/plans/07-api-learning.md`, then build step N."
- Write the code yourself where the point is learning it (the OData parser, the webhook signature, the SSE handler); ask Claude to review rather than write.
- After each step, write a short learning note on the topic (the `new-skill-doc` skill's format): what it is, when to choose it over the alternatives, and the gotcha you hit.

## Status

| Step | Topic | Done |
| --- | --- | --- |
| 1 | MCP server | ☐ |
| 2 | Browser device APIs | ☐ |
| 3 | SOAP harvester source | ☐ |
| 4 | Graceful shutdown | ☐ |
| 5 | Discord webhook | ☐ |
| 6 | Gamepad and MQTT buzzers | ☐ |
| 7 | Public and partner API | ☐ |
| 8 | Composite game setup | ☐ |
| 9 | GraphQL | ☐ |
| 10 | OData | ☐ |
| 11 | SSE spectator board | ☐ |
| 12 | gRPC | ☐ |
| 13 | AMQP | ☐ |
| 14 | Hosted MCP with OAuth | ☐ |

## Docs to update

- `README.md`: *MCP server* section (step 1, then the hosted connector URL in step 14); buzzers and their rules under *Phone play* (step 6); *API* section linking `docs/api/openapi.yaml` and saying partner keys are admin-issued (step 7); *Spectator link* (step 11).
- `tools/harvester/README.md`: the `countryinfo` source and its data caveat (step 3).
- `PLAN.md`: a phase for the buzz-in mode before step 6.
- `SCOPE.md`: feature rows for the public API, buzzers and spectator view as each is built.

## Open questions

- Step 14: Supabase Auth as the OAuth server, or the app's own `/oauth/*`? Decided at the start of the step, once Supabase's support is checked.
- Step 14: should `mcp:write` be offered to every account, or only to you at first?

## Left out

- Kafka: overlaps AMQP for this project's scale, and needs more infra than one laptop comfortably runs.
- tRPC: TypeScript-first, and this repo is JavaScript; the JSON-RPC lessons come from MCP.
- WebRTC: [06](06-online-rooms.md) leaves out player video and voice.
- A SOAP server: nobody would call it (see *Decisions*).
- Native OS APIs beyond Node (macOS notifications, menu bar apps): no part of the game needs them.
