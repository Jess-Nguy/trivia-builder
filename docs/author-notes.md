# Author notes

Jess's reference for how Trivia Builder behaves and why it is built the way it is. The [README](../README.md) covers installing and playing; this file holds the detail behind it: storage format, test coverage, CSV edge cases, design rules, and phone-play internals.

Other author docs:

- [SCOPE.md](../SCOPE.md): the feature scope.
- [PLAN.md](../PLAN.md): the build plan, phase by phase.
- [CLAUDE_PROMPTS.md](../CLAUDE_PROMPTS.md): the prompts used to build it.
- [docs/plans/](plans/00-roadmap.md): plans for the hosted version (database, accounts, online rooms).
- [tools/harvester/README.md](../tools/harvester/README.md): harvester sources, licences and options.

## Contents

- [Architecture](#architecture)
- [Tests](#tests)
- [Storage](#storage)
- [CSV rules in detail](#csv-rules-in-detail)
- [Answer grading](#answer-grading)
- [Game Mode settings](#game-mode-settings)
- [How a game flows](#how-a-game-flows)
- [Phone play internals](#phone-play-internals)
- [Look and feel](#look-and-feel)
- [Design rules: colour and motion](#design-rules-colour-and-motion)

## Architecture

The repo is a monorepo of trivia tools, each an npm workspace, all run from the root:

- `apps/builder/`: the app (`server/`, `client/`, `test/`).
- `tools/harvester/`: pulls questions from Open Trivia DB, Wikidata, OpenTriviaQA and a Jeopardy clue dataset into `import/` CSVs.

`data/` (question bank and playlists) and `import/` (CSVs) stay at the root, shared by the app and the tools.

`npm run dev` runs the Vite dev server, which also serves the API (`/api/...`) as middleware: a single process on one port, no separate backend to start. `npm run party` is the same server with `--host`, so it also listens on the local network.

`npm start` runs Express, which serves the built client and the API on port 3001 (`PORT` overrides it). Express listens on every network interface, so phone play works from `npm start` without an extra flag.

## Tests

`npm test` runs `node:test` with no extra dependencies.

- `apps/builder/test/library.test.js` runs the Question Builder against a copy of `import/316 - Total Trivia Mix w_ hints - ALL.csv`: importing it, saving every row back through the builder's validation, exporting a playlist and parsing it again, playlist membership, and ordered play. It sets `TRIVIA_DATA_DIR` to a temp folder, so the real `data/` bank and the committed CSV are never touched. The ordered-play test imports `apps/builder/client/src/store.js`, which needs the client's packages from the root `npm install`.
- `apps/builder/test/game.test.js` covers the phone-play relay (room code, who may host, what each phone sees, which team an answer counts for, who receives each chat message) with fake connections.
- `apps/builder/test/store-phones.test.js` covers locking in, grading and pre-awarded points in the store.
- `tools/*/test/*.test.js` covers the harvester's parsers, duplicate check and CSV writer, against fixtures with no network calls.

## Storage

No database: CSV files in `import/` plus two JSON files in `data/`.

- `data/questions.json`: the question bank, in the same shape the CSV parser produces, plus an `id` and timestamps. Questions written on phones also carry `source: "public"`, `submittedBy` (the nickname), `authorToken` (the phone's player token, never sent to other phones) and `seenAt` (when the host first opened it, `null` while unread). A question without `source` is a host question.
- `data/playlists.json`: `{ id, name, ordered, questionIds[] }` per playlist.

Both are created on the first save and written atomically (temp file + rename). Set `TRIVIA_DATA_DIR` to keep them somewhere else (the tests use this).

Validation matches the CSV rules below (and also requires a True or False answer to be TRUE or FALSE) and runs on the server. Played history for a playlist is tracked separately from any CSV it was imported from.

A question lives once in the bank and is *referenced* by playlists, so editing it changes it everywhere; deleting it removes it from every playlist. Importing a CSV reuses rows already in the bank (same question + answer + question attachment) instead of duplicating them.

## CSV rules in detail

The column list and the short version of these rules are in the README.

- **Type** must be `Single Choice`, `Multiple Choice` or `True or False`. The old `Single Choice w/ Media` type was retired: any type can carry media, so a media question is a `Single Choice` with a `Question Attachments` value. Legacy names (`Single Choice w/ Media`, `Multiple Choice w/ Media`) are still accepted and folded into their base type.
- **Options** are required only for `Multiple Choice` (at least 2). `True or False` hardcodes TRUE/FALSE; `Single Choice` uses no options. An option counts as present when either its `Option N` text or its `Option N Attachment` is filled, so an image-only option is still a valid choice.
- **Question Attachments**: YouTube URLs (`watch`, `youtu.be`, `embed`, `shorts`, `music.youtube.com`, with optional start time) are detected and embedded; everything else is treated as image, video or audio by its file extension. Older files with an `Attachments` header still work; it is read as a fallback.
- **Audio-only YouTube** (`#audio` or `&audio=1` on the URL): the question renders a compact player (play/pause, progress bar, elapsed/total time) while the video plays hidden. Works for option attachments too. The track tries to autoplay; if the browser blocks autoplay with sound, the play button still works because it is a direct user action. It needs the YouTube IFrame API, so a blocker that blocks `youtube.com/iframe_api` stops it (the same dependency as background music).
- **Option N Attachment** renders next to that option for `Multiple Choice` and `True or False`.
- **Points**: when blank, a question with a hint is worth 2 and one without is worth 1, and the defaulted value is written back into the CSV so it persists. When present it must be a number.
- **question timer delay by secs**: during the delay the question and its media show while options and buttons stay hidden; the answer timer starts once the delay ends or is skipped.

Rows that fail validation are skipped and reported on the Game Mode screen; they don't crash the app.

`import/background audio.csv` is filtered out of the questions dropdown and read separately for the Background music picker. Rows with a blank `link` are ignored; if the file is missing, the picker offers only *None*.

## Answer grading

Competition mode only; Showcasing never grades.

For `Multiple Choice` and `True or False`, if `Current Answer` exactly matches one of the options (or is `TRUE`/`FALSE`), the app grades the selected answer and announces correct or wrong on the Answer Reveal (highlighting the correct option and striking the chosen wrong one). A wrong answer locks points on the Manual Scoreboard: the board still appears so hints can be recorded, but it shows "Answer was incorrect — no points to award" and hides the point controls. Rows whose `Current Answer` isn't an exact match, and all `Single Choice` questions, aren't graded and go to the manual scoreboard as usual. Keeping `Current Answer` exact, with prose in `Explanation`, is what unlocks grading.

## Game Mode settings

- **Mode:** Competition grades choice answers and tracks who got them right. Showcasing shows options for context but not selectable, grades nothing, and the action button reads **REVEAL ANSWER**, so the host can present without knowing the answer. Showcasing always stops at the Manual Scoreboard so points can be handed out for fun.
- **Teams:** 1 to 8. Blank names default to `Team/User N`. Names are saved to localStorage; two teams can't share a name (case-insensitive).
- **Questions:** one dropdown with builder playlists first (with count, and "in order" for ordered ones), then every `.csv` in `import/`. An ordered playlist plays its first N unplayed questions in saved order instead of a random sample; category filtering still applies and keeps that order.
- **Category filter:** questions with no category fall into an `Uncategorized` bucket so they stay playable. The question-count field clamps to the size of the filtered pool.
- **Played-question history:** each question shown is recorded per file in localStorage and excluded from future games. A question is identified by its text plus its answer and attachment, so media rounds that reuse one prompt ("what flag is this?") are tracked as distinct questions. **Clear played history** resets that file's pool.
- **Background music:** picking a track starts it immediately, looping, across every screen. Choice, volume and mute are saved to localStorage. It pauses automatically while a question or option has its own YouTube, video or audio media on screen, and the corner control shows ⏸ while it is paused for this reason. Images don't pause it.
- **Remembered settings:** mode, team and question counts, timer, the record/subtract checkboxes, the selected file and the category selection are saved when a game starts and restored next time. Saved categories are restored only when the same file reopens, limited to categories that still exist.

## How a game flows

Game Mode → Question → Answer Reveal → Manual Scoreboard (loops) → Final Scores.

- **Reading delay:** a question with a delay opens with options hidden, counting down. `Space` skips to answering.
- **Timer:** 0 to 300 seconds per question (0 = none). When it runs out the question advances to the answer.
- **Answer Reveal** lists options in the same order and lettering as the Question screen (Multiple Choice options are shuffled per question). `< BACK` (also `Backspace` or `←`) returns to the question; it un-records the reveal so the question stays in the pool, re-shows any hint already taken, and undoes that question's effect on the streak and record.
- **Manual Scoreboard:** in Competition it is skipped when neither "record points" nor "record how many hints taken" is on, and shows with points locked after a wrong graded answer. In Showcasing it always appears with point controls active.
- **Final Scores:** total subtracts hints when "hints subtracts points" is on.
- **Media:** the screen always autoplays video and YouTube media and masks the YouTube title bar, so a paused thumbnail or title can't give the answer away. YouTube plays through the IFrame API and is forced unmuted on play, so a stuck player mute (whose control only shows in fullscreen) can't leave it silent.

## Phone play internals

- **Answers:** the first answer from a team locks it in for the whole team. Typed answers are pre-marked right when they exactly match, ignoring case and leading or trailing spaces. NEXT pre-fills the Scoreboard: teams marked right get the question's points (with **record points** on), the rest get 0. Hints are still charged by hand.
- **What phones see:** question text and option letters/text (picture options say "Picture on the TV"; media only plays on the TV). They never get the correct answer before the reveal and never see another team's pick. The room-wide verdict stamp and streak record are off in phone play, since each team gets its own verdict.
- **Reconnects:** phones reconnect on their own after sleeping or reloading, back to the same team. The room code lasts until the server restarts, so reloading the host page keeps everyone in.
- **Security:** only the computer running the app can host a room or use `/api/...` (question bank, CSVs, answers). Requests from other devices get `403`, so phones can load the page and the game socket only.

### Questions written on phones

- The form closes while a question is being answered and keeps the draft, also across a reload. A question goes straight into the bank, tagged public and unread.
- **Types:** Single Choice, Multiple Choice (2 to 5 text options) and True or False, up to 5 categories, a hint and a fun fact. The server runs the same validation as the builder.
- **Media:** one picture, video or YouTube link for the question, starting with `http://` or `https://`. **ADD TO THE BANK** stays disabled until the preview loads and the player ticks *Preview looks right*. Options can't carry media from a phone.
- **Duplicates:** strict on purpose. It ignores case, accents, punctuation and filler words ("what", "the", "which", ...) and rejects a question whose words match one in the bank, overlap by 60% or more, or overlap by 40% or more with the same answer. The phone is told it's too close without being shown the bank question.
- **Limit:** 20 questions per player each time the server starts.
- **When it's played:** the author's phone shows "You wrote this one!" instead of the answer buttons, and the relay drops any answer from it; teammates can still answer.

### Phone chat

- **Channels:** the player's own team (only its phones see it) and **Everyone**. A phone without a team only has Everyone.
- **What the relay enforces:** the sender's name and team come from the phone's join record, not the message; messages are trimmed and capped at 200 characters; one player can send at most one message per 500 ms ("Slow down a little.").
- **Not on the TV:** the host gets no chat, so team talk can't leak onto the big screen.
- **History:** the relay keeps the last 50 messages per channel in memory and sends them to a phone when it joins, reloads or switches team. They count as read and are gone when the server restarts. Nothing is written to disk.

## Look and feel

The app has two looks, one per theme.

**Light** is a family-friendly pixel arcade in blue, red, white, green and yellow: a pixel platformer day behind the board (banded sky, glowing sun, shaded clouds, far hills, a castle on a hill, trees, a floating grass platform, dirt-block ground, gold blocks, a mushroom) with game-style life: clouds drift, coins spin, sparkles twinkle and a slime hops. Motion runs on frame-stepped timing, a picked answer bumps up like a hit block, and a correct reveal pops a spinning coin out of the ✓ block. It has a blue "Trivia Builder" sign with the lightbulb app icon (also the browser tab icon), Pixelify Sans on headings (Fredoka everywhere else, for readability), square corners, a white question box, and blue answer buttons with a bevelled edge that turn yellow when picked, green when right and red when wrong.

**Dark** is a neon city at night: a faint grid over a starry purple sky with a moon, a striped retro sun behind a spire tower, low-poly neon mountains, a skyline of corner-on 3D towers reflected in a grid floor, and, flanking the board like a street, two 3D towers (QUIZ BAR / ARCADE shop signs) beside neon palms. The floor grid rolls toward you, the sun's stripes slide down, two hover cars cross the sky, windows and signs flicker, beacons blink, stars twinkle and a shooting star passes every 11 seconds. A lit "TRIVIA *builder*" neon sign flickers on at Game Mode, with glowing tube outlines, a yellow accent, a cyan ✓ for right and a pink ✗ for wrong.

In both, right and wrong always pair the colour with ✓ or ✗, and option pills carry A to E letter badges so the room can shout "B!". Fonts are Fredoka, Pixelify Sans, Tilt Neon, Monoton and Yellowtail from Google Fonts; offline they fall back to Comic Sans.

**Play aids:** "Question N of M" with a progress bar on every in-game screen; the timer drains as a bar and turns into an orange "⏰ Hurry!" for the last 5 seconds; `P` pauses it ("⏸ Paused"). The Scoreboard shows each team as a contestant podium with the team number matching the `1` to `8` keys, "+N pts" for this question, and a "👑 LEADING" pill. In dark mode, images sit on a white backing card so dark line diagrams on transparent backgrounds stay readable.

**Final Scores** is a finale: winners on the top podium step with a 👑 that drops onto their head, 2nd and 3rd beside them, ties sharing a step. Dead-last teams (everyone tied on the lowest total, if it trails the top) go to **The Graveyard** with crooked R.I.P. tombstones and a bobbing 👻. Title chips: 👑 Champion, 🧠 No Hints Needed, 🥈 So Close, 🪦 Six Feet Under, 💡 Hint Goblin (most hints) and 🥚 Goose Egg Club (zero points). If nobody scored: "Nobody scored. Everyone loses together!"

**Flair on the reveal** (borrowed from the Halloween Heist trivia site): in Competition, a graded answer gets a verdict stamp with a random quip ("Nailed it!", "Objection!"), a wrong answer shakes the question card once, and the correct option pulses. A "🔥 N in a row" badge appears after two graded answers right in a row. Final Scores adds a room title from the share of graded questions answered right ("Better Luck Next Round" up to "Trivia Royalty"), the best streak, a collapsible "Questions to revisit" list, and confetti when someone scored.

## Design rules: colour and motion

Follow these when changing the UI.

- **Colour:** colours are tokens at the top of `apps/builder/client/src/style.css`, each with a light and a dark value via `light-dark()`. That is why the app needs Chrome 123+, Safari 17.5+ or Firefox 120+. Every text and button pair was checked against WCAG 2 (4.5:1 for text, 3:1 for large text and control edges). Keep new pairs on the tokens so they stay that way.
- **Motion budget:** one hero per screen (the question card and options arriving, the verdict and answer on Answer Reveal, the winner on Final Scores), a short fade between screens, the Final Scores podiums rising, a hover lift on pickable options, and press feedback on buttons. The inventory comment at the top of `style.css` lists each one; stay inside it.
- **Reduced motion:** everything that moves respects `prefers-reduced-motion`. Fades stay; sliding and scaling stop; the background scenes are completely still; the crown, graves and ghosts fade in and hold still.
