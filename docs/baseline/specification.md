# Baseline specification: local Trivia Builder

What the app is before the hosted work in [docs/plans/](../plans/00-roadmap.md) starts. Read this when a plan step needs to know how something worked originally, or when deciding whether a change is a regression or was always that way.

This file is frozen. Do not edit it to match new code; the README and `docs/author-notes.md` track the current app. Fix a fact here only if it was wrong about the baseline.

## Baseline reference

| Item | Value |
| --- | --- |
| Code baseline | `main` at `98c3dd1` (Merge PR #24, phone chat, 2026-11-14) |
| Later commits | Docs and `import/` CSVs only; `apps/`, `tools/` and `package.json` are unchanged since `98c3dd1` |
| Node | 24 (`.nvmrc`); README says 18+ works |
| Tests | `npm test`: 145 tests, 32 suites, all passing (run 2026-12-07) |
| Local data at baseline | 321 questions (5 written on phones), 4 playlists in `data/` (gitignored, not in the repo) |

To see or restore baseline code: `git show 98c3dd1:apps/builder/server/library.js`, or `git checkout 98c3dd1 -- apps/builder/server/library.js` for one file. Tagging it (`git tag baseline-local 98c3dd1`) gives every plan step a fixed name to diff against: `git diff baseline-local -- apps/`.

## Architecture

One Node process, one port, no database, one game room.

| Part | Where | What it does |
| --- | --- | --- |
| API | [apiHandler.js](../../apps/builder/server/apiHandler.js) | Connect-style middleware for `/api/*`. Mounted by Vite in dev and by Express in production, so the API code exists once. |
| Question bank | [library.js](../../apps/builder/server/library.js) | Questions and playlists in two JSON files. Synchronous, reads the file on every call (no cache). |
| CSV | [csv.js](../../apps/builder/server/csv.js) | Lists, parses and validates `import/*.csv`. |
| Phone relay | [game.js](../../apps/builder/server/game.js) | `GameHub` on WebSocket `/ws/game`. One room per server process. Relays only; holds no game logic. |
| Host client | [store.js](../../apps/builder/client/src/store.js), [multiplayer.js](../../apps/builder/client/src/multiplayer.js) | The host browser is the source of truth for the game. It publishes a trimmed snapshot to the relay. |
| Phone client | [PhoneApp.vue](../../apps/builder/client/src/phone/PhoneApp.vue) | Served on `/play`. [main.js](../../apps/builder/client/src/main.js) mounts it instead of the host app when the path starts with `/play`. |
| Harvester | [tools/harvester](../../tools/harvester/README.md) | Standalone CLI that writes CSVs into `import/`. Not part of the running app. |

### Run modes

| Command | Port | Phones can reach it | `/api/lan` `enabled` |
| --- | --- | --- | --- |
| `npm run dev` | 5173 | No (Vite binds to localhost) | `false` |
| `npm run party` | 5173 | Yes (`--host`) | `true` |
| `npm run build && npm start` | `PORT` or 3001 | Yes (Express binds every interface) | `true` |

Production Express serves `apps/builder/client/dist` and falls back to `index.html` for any unknown path, which is how `/play` loads.

### Environment variables

| Variable | Default | Effect |
| --- | --- | --- |
| `PORT` | `3001` | Production port only |
| `TRIVIA_DATA_DIR` | `<repo>/data` | Where `questions.json` and `playlists.json` live. Tests point it at a temp folder. |

There is no other configuration: no `.env` is read, no secrets exist.

## Security boundary

The only access control is the loopback check, `isLoopback(req.socket.remoteAddress)` in [game.js](../../apps/builder/server/game.js), accepting `127.0.0.1`, `::1` and `::ffff:127.0.0.1`.

- Every `/api/*` request from another address gets `403 { error: 'The API is only available on the host computer.' }`. Phones never call the API.
- Only a loopback socket may send `{ t: 'host' }`. Anyone on the LAN may open `/ws/game` and join with the room code.
- The room code is 4 letters from `ABCDEFGHJKLMNPQRSTUVWXYZ` (no I or O): 331,776 codes, no rate limit on guesses.
- Request bodies are capped at 1 MB; over the cap the connection is reset rather than answered with 413. WebSocket messages are capped at 64 KB.
- `resolveImportPath` rejects any file name that resolves outside `import/`.

Non-obvious: the loopback check trusts the TCP peer address. Behind a reverse proxy on the same machine (nginx, Caddy, `cloudflared`), every request arrives from `127.0.0.1`, so the whole API, including writes and correct answers, would be open to the internet. The roadmap's rule "never reachable without the Cloudflare Access lock or the site gate" (docs 03 and 04) is what covers this.

## Data model

### Question (`data/questions.json`, an array)

| Field | Type | Notes |
| --- | --- | --- |
| `id` | UUID string | From `crypto.randomUUID()` |
| `question` | string | Required, trimmed |
| `options` | `{ text, attachment }[]` | Multiple Choice: 2 to 5, each with text or attachment. True or False: always `[TRUE, FALSE]`. Single Choice: `[]`. |
| `currentAnswer` | string | Required. True or False answers are stored upper case. |
| `categories` | string[] | Trimmed, deduplicated case-insensitively, first spelling kept |
| `type` | `'Single Choice' \| 'Multiple Choice' \| 'True or False'` | |
| `attachment` | string | Question media URL, `''` for none |
| `points` | number | Blank input becomes 2 with a hint, 1 without |
| `hint` | string | |
| `explanation` | string | Shown on Answer Reveal |
| `delaySecs` | number ≥ 0 | Reading delay before options appear |
| `createdAt`, `updatedAt` | ISO string | |
| `source` | `'public'` or absent | Present only on phone-written questions. Absent means a host question. |
| `submittedBy` | string | Phone nickname (phone questions only) |
| `authorToken` | string | Phone's player token (phone questions only). Never sent to phones. |
| `seenAt` | ISO string or `null` | `null` while unread in the builder (phone questions only) |

### Playlist (`data/playlists.json`, an array)

`{ id, name, ordered, questionIds[], createdAt, updatedAt }`. Names are unique case-insensitively. A playlist references questions by id; the question lives once in the bank.

### Identity of a question

`questionKey = norm(question) :: norm(currentAnswer) :: norm(attachment)` where `norm` is trim plus lower case. The same key is used in two places, and they must agree:

- [library.js](../../apps/builder/server/library.js) `importCsv`: a CSV row whose key is already in the bank is reused, not copied.
- [store.js](../../apps/builder/client/src/store.js) played history.

### Writes

Every write is read-modify-write of the whole file: load JSON, change it, write `<file>.tmp`, rename over the original. There is no lock. Two writes at the same moment (say the host saving in the builder while a phone submits) can lose one of them; this has not been seen in practice because one person edits at a time.

## CSV format

Header row required. Columns, in export order:

`Question, Option 1..5, Current Answer, Categories, Type, Question Attachments, Points, Hint 1, Option 1..5 Attachment, Explanation, question timer delay by secs`

- Required: `Question`, `Current Answer`, `Type`.
- `Type` is case-insensitive. Legacy `Single Choice w/ Media` and `Multiple Choice w/ Media` map to their base types.
- `Attachments` is read when `Question Attachments` is blank (older files).
- An invalid row is skipped and reported as `{ row, field, message }` with the 1-based CSV row number (header is row 1).
- `import/background audio.csv` is reserved for music (`link,title`) and left out of the file list.

Two rules differ from the builder, on purpose or by history:

| Rule | CSV | Builder and phones |
| --- | --- | --- |
| True or False answer must be TRUE or FALSE | Not checked; such a row loads and just doesn't auto-grade | Rejected with 400 |
| Blank `Points` | Defaulted and **written back into the CSV file** | Defaulted in the saved question only |

The write-back happens on any parse, including a plain `GET /api/files/<name>` from the Game Mode dropdown, and also for rows that fail validation for another reason.

## HTTP API

All routes are loopback only. Errors are JSON `{ error, problems? }`; `problems` is `[{ field, message }]` for validation failures.

| Method and path | Returns | Errors |
| --- | --- | --- |
| `GET /api/health` | `{ ok: true }` | |
| `GET /api/files` | `{ files: string[] }` sorted `.csv` names in `import/` | |
| `GET /api/files/:name` | `{ name, questions, problems, total }` (CSV rows have numeric `id` = row index) | 400 bad name, 404 |
| `GET /api/lan` | `{ enabled, addresses: string[] }` LAN IPv4s | |
| `GET /api/background-audio` | `{ tracks: { link, title }[] }` | |
| `GET /api/library` | `{ questions, playlists, categories }`; categories = 22 known plus any in use, sorted | |
| `POST /api/library/import` `{ fileName }` | `{ playlist, added, reused, skipped }` | 400, 404 |
| `POST /api/library/seen` `{ ids }` | `{ changed }` | |
| `POST /api/library/questions` | 201, the question. Optional `playlistIds` sets membership. | 400 |
| `PUT /api/library/questions/:id` | The question. Keeps `source`, `submittedBy`, `authorToken`, `seenAt`. | 400, 404 |
| `DELETE /api/library/questions/:id` | `{ ok: true }`; also removed from every playlist | 404 |
| `POST /api/library/playlists` `{ name, ordered?, questionIds? }` | 201, the playlist | 400 |
| `GET /api/library/playlists/:id` | `{ name, ordered, questions, problems: [], total }`, same shape as a CSV file | 404 |
| `PUT /api/library/playlists/:id` `{ name?, ordered?, questionIds? }` | The playlist. `questionIds` replaces the list; unknown ids are dropped. | 400, 404 |
| `DELETE /api/library/playlists/:id` | `{ ok: true }`; questions stay in the bank | 404 |
| `POST /api/library/playlists/:id/add` `{ questionIds }` | The playlist; ids already present are not repeated | 404 |
| `GET /api/library/playlists/:id/csv` | `text/csv` attachment in the import column layout | 404 |

Anything else under `/api/` returns 404. An uncaught error returns 500 with `Server error: <message>`.

## WebSocket protocol (`/ws/game`)

Messages are JSON with a `t` field. Malformed messages are ignored silently.

### Host to relay

| Message | Effect |
| --- | --- |
| `{ t: 'host' }` | Attach as host (loopback only). Creates the room code on first call. |
| `{ t: 'state', state }` | Replace the room state and push each phone its trimmed copy. Ignored from non-hosts. |

### Phone to relay

| Message | Effect |
| --- | --- |
| `{ t: 'join', code, token, name, team }` | Join. Code case-insensitive; token `/^[A-Za-z0-9-]{8,64}$/`; name trimmed to 24 chars and required; team kept only if a valid index. |
| `{ t: 'team', team }` | Pick or clear (`null`) a team |
| `{ t: 'answer', n, choice }` or `{ t: 'answer', n, text }` | Forwarded to the host as `{ t: 'answer', team, n, choice \| text }`. Team comes from the join record. Text trimmed to 80 chars. Dropped if no team, no host, blank text, or the phone wrote the current question. |
| `{ t: 'submit', question }` | Save a question to the bank. Only in phases `lobby`, `reveal`, `scores`, `final`. Max 20 per token per server process. |
| `{ t: 'chat', channel: 'all' \| 'team', text }` | Trimmed to 200 chars; one per 500 ms per token |

### Relay to clients

| To | Message |
| --- | --- |
| Host | `room { code }`, `roster { teams: { [team]: count }, total }` (counts distinct tokens), `answer`, `submitted { by }`, `error` |
| Phone | `joined { code, categories }`, `state { state }`, `chatHistory { all, team }`, `chat { message }`, `chatError`, `submitted { question }`, `rejected { error, problems }`, `error` |

### Snapshot the host publishes ([multiplayer.js](../../apps/builder/client/src/multiplayer.js) `snapshot()`)

| Host screen | `phase` | Includes |
| --- | --- | --- |
| Game Mode, Builder | `lobby` | `teams` (from the name slots, so phones can pick before the game) |
| Question | `question` | `open`, `question { n, total, text, options[{ label, text, picture }], author? }`, `answers` with labels only |
| Answer Reveal | `reveal` | Question plus `answer`, `answers` with `correct`, `standings` |
| Scoreboard | `scores` | Same as reveal |
| Final Scores | `final` | `standings`, `winners` |

The relay's `stateFor` removes every other team's entry from `answers` (a phone sees only `mine`) and swaps `author { name, token }` for `author: name` plus `wrote: true|false`.

Room lifetime: the code and chat history last until the server process exits. A host tab closing or reloading does not end the room.

## Client storage (host and phone browsers)

All in `localStorage`. Every read and write is wrapped in try/catch; a blocked store means the preference just isn't kept.

| Key | Browser | Shape |
| --- | --- | --- |
| `trivia-settings` | Host | `{ fileName, numPlayers 1-8, numQuestions, timer 0-300, mode, recordPoints, recordHints, hintsSubtract, phones, categories[] }`. Saved only when a game starts. |
| `trivia-player-names` | Host | `string[]` by slot, blank = `Team/User N` |
| `trivia-played-questions` | Host | `{ [source]: questionKey[] }`. Source is the CSV file name or `playlist:<id>`. |
| `trivia-audio` | Host | `{ link, title, volume 0-100 (default 30), muted }` |
| `trivia-display` | Host | `{ scale: 0.9 \| 1 \| 1.15 \| 1.3 \| 1.5, theme: auto \| light \| dark }` |
| `trivia-phone` | Phone | `{ token (24 hex chars), code, name, team }` |
| `trivia-phone-draft` | Phone | The unsent Write-a-question form |

Played history lives in one host browser. A second laptop, a cleared browser, or importing the same CSV as a playlist each starts a fresh pool.

## Limits and constants

| Constant | Value | Where |
| --- | --- | --- |
| Teams | 1 to 8 | store, relay `MAX_TEAMS` |
| Options per question | 2 to 5 (Multiple Choice) | csv, library |
| Timer | 0 to 300 s, 0 = none | store |
| Phone nickname | 24 chars | relay |
| Typed answer | 80 chars | relay and store |
| Chat message | 200 chars, 500 ms gap, 50 kept per channel | relay |
| Phone submissions | 20 per player token per server run | relay |
| Phone categories | 5 per question | library |
| Phone attachment | `http://` or `https://` only; no option media | library |
| Known categories | 22 | library `KNOWN_CATEGORIES` |
| Phone reconnect delay | 1.5 s, retried forever until an `error` | PhoneApp, multiplayer |

## What the roadmap will change

So a reviewer knows which baseline facts are expected to move and which must hold in offline mode (`TRIVIA_STORAGE=json`).

| Baseline fact | Changed by | Offline mode after the change |
| --- | --- | --- |
| Synchronous `library.js` on two JSON files | 02 step 1 (async storage interface) | Same JSON files, same results |
| `source: 'public'` on phone questions | 02 step 1 (renamed `source: 'phone'`) | The JSON adapter maps old `'public'` values on read, so `data/questions.json` needs no edit |
| The builder can save an exact duplicate; only CSV import (reuses) and phones (fuzzy check) stop them | 02 (`unique (owner_id, question_key)`) | Check doc 02 for the builder's new behaviour |
| Played history in host `localStorage` | 02 (`played_history` table, hosted mode) | `localStorage`, as today |
| Loopback check is the only gate | 04 site password and accounts | Loopback check unchanged |
| No rate limits beyond chat and the 20-question cap | 03 `rateLimit()` for sign-in, sign-up and socket connections | Not stated; check doc 03 |
| One room per process, 4-letter code | 07 online rooms (room registry) | One room hosted by loopback; `game.test.js` must pass unchanged |
