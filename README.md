# Trivia Builder

A localhost web app for building and running a couch-party trivia night. Write
questions in the **Question Builder**, group them into playlists (or drop CSVs into
`/import`), set up teams, and play through a host-controlled flow with manual
scoring. No database: CSV files in `/import` plus two JSON files in `data/`.

See [SCOPE.md](SCOPE.md) for the full feature scope and [PLAN.md](PLAN.md) for the build plan.
Plans for the hosted version (database, accounts, online rooms) are in [docs/plans/](docs/plans/00-roadmap.md), along with an [API learning track](docs/plans/08-api-learning.md).

The repo is a monorepo of trivia tools, each an npm workspace, all run from the root:

- `apps/builder/`: this app (`server/`, `client/`, `test/`).
- [tools/harvester](tools/harvester/README.md): pulls questions from Open Trivia DB,
  Wikidata, OpenTriviaQA and a Jeopardy clue dataset into `import/` CSVs.

`data/` (question bank and playlists) and `import/` (CSVs) stay at the root, shared
by the app and the tools.

## Requirements

- Node.js 18+ (developed on Node 24; run `nvm use` to pick up the version in `.nvmrc`)

## Run it

```bash
npm install    # every workspace: server, client and tools
npm run dev    # starts the app on http://localhost:5173
```

`npm run dev` runs the Vite dev server, which also serves the API (`/api/...`) as
middleware — a single process on one port, no separate backend to start.

For **phone play** (see *Phone play* below), start with `npm run party` instead. It
is the same dev server, also listening on your network so phones on the same Wi-Fi
can reach it.

### Tests

```bash
npm test               # node:test, no extra dependencies
```

`apps/builder/test/library.test.js` runs the Question Builder against a copy of
`import/316 - Total Trivia Mix w_ hints - ALL.csv`: importing it, saving every row
back through the builder's validation, exporting a playlist and parsing it again,
playlist membership, and ordered play. It sets `TRIVIA_DATA_DIR` to a temp folder,
so your real `data/` bank and the committed CSV are never touched. The ordered-play
test imports `apps/builder/client/src/store.js`, which needs the client's packages
from the root `npm install`.

`apps/builder/test/game.test.js` covers the phone-play relay (room code, who may host, what each
phone sees, which team an answer counts for, who receives each chat message) with fake connections, and
`apps/builder/test/store-phones.test.js` covers locking in, grading and
pre-awarded points in the store.

`npm test` also runs `tools/*/test/*.test.js`: the harvester's parsers, duplicate
check and CSV writer, against fixtures with no network calls.

### Production

```bash
npm run build          # builds the client into apps/builder/client/dist
npm start              # Express serves the built app + API on http://localhost:3001
```

Express listens on every network interface, so phone play works from `npm start`
without an extra flag.

## Question Builder

Click **✏️ Build questions** on the Game Mode screen. The builder has three columns:

- **Playlists** (left): *All questions* (the whole bank) and each playlist with its
  question count (`↧` marks one that plays in order). Create a playlist here and
  choose **Play in order** or leave it shuffled. **Import a CSV** copies a file from
  `/import` into the bank and makes a playlist from it; rows already in the bank
  (same question + answer + question attachment) are reused, not duplicated.
- **Questions** (middle): search by question or answer text, filter by category,
  type or who wrote it (host or public), and tick rows to **Add to playlist…** in bulk.
  Questions written on phones show *by <nickname>*, and a **New** tag until you open
  them; **Unread (N)** in the header lists them and **Mark all read** clears the tags. Inside a playlist you can
  rename it, switch between **Shuffle** and **Play in order**, **Export CSV** (the
  same columns as `/import`, so it can be dropped back in or shared), remove
  questions (× or bulk), and delete the playlist (its questions stay in the bank).
  For an ordered playlist, ↑/↓ reorder questions; clear the filters first.
- **Editor** (right): pick the type, then fill the fields it needs. Multiple Choice
  shows option boxes A to E with a ✓ to mark the correct one, which fills the
  Answer; it warns when the Answer doesn't exactly match an option, because then
  the question won't auto-grade. True or False is a TRUE/FALSE choice.
  **Categories** suggest the 22 known ones (Animal, Biology, Meme/Trends …) plus any
  already used; type a new name and press `Enter` or `,` to make your own.
  **Playlists** checkboxes put the question in any number of playlists. Hint,
  explanation, reading delay and per-option media sit under a collapsible section.
  Media URLs have a **Preview** link. **Save & add another** keeps the type,
  categories and playlists for the next question. Unsaved edits prompt before you
  switch questions or leave.

A question lives once in the bank and is *referenced* by playlists, so editing it
changes it everywhere; deleting it removes it from every playlist.

### Storage

- `data/questions.json`: the question bank, in the same shape the CSV parser
  produces, plus an `id` and timestamps. Questions written on phones also carry
  `source: "public"`, `submittedBy` (the nickname), `authorToken` (the phone's
  player token, never sent to other phones) and `seenAt` (when you first opened it,
  `null` while unread). A question without `source` is a host question.
- `data/playlists.json`: `{ id, name, ordered, questionIds[] }` per playlist.

Both are created on the first save and written atomically (temp file + rename).
Set `TRIVIA_DATA_DIR` to keep them somewhere else (the tests use this).
Validation matches the CSV rules below (and also requires a True or False answer to be TRUE or FALSE) and runs on the server. Played history for
a playlist is tracked separately from any CSV it was imported from.

## Adding questions as CSV

Drop a `.csv` file into the `import/` folder. It appears in the file dropdown on
the Game Mode screen automatically.

### CSV format

Columns (header row required):

```csv
Question, Option 1, Option 2, Option 3, Option 4, Option 5,
Current Answer, Categories, Type, Question Attachments, Points, Hint 1,
Option 1 Attachment, Option 2 Attachment, Option 3 Attachment,
Option 4 Attachment, Option 5 Attachment, Explanation,
question timer delay by secs
```

- **Required:** `Question`, `Current Answer`, `Type`. (`Points` is now optional —
  see *Points* below.)
- **Type** must be one of: `Single Choice`, `Multiple Choice`, `True or False`.
  The old `Single Choice w/ Media` type was retired — **any** type can now carry
  media, so a media question is just a `Single Choice` with a `Question Attachments`
  value. Legacy type names (`Single Choice w/ Media`, `Multiple Choice w/ Media`)
  are still accepted and folded into their base type for backward compatibility.
- **Options** are required only for `Multiple Choice` (at least 2). `True or False`
  hardcodes TRUE/FALSE; `Single Choice` uses no options. An option counts as
  present when **either** its `Option N` text **or** its `Option N Attachment` is
  filled — so an image-only option (no text) is still a valid, selectable choice.
- **Categories** may be comma-separated for multiple categories.
- **Question Attachments** is an image/video/audio URL shown with the question,
  regardless of type. Keep video/audio short (~1 minute). YouTube URLs
  (`watch`, `youtu.be`, `embed`, `shorts`, `music.youtube.com`, with optional start
  time) are detected and embedded automatically; everything else is treated as
  image/video/audio by its file extension. *(Older files that still use an
  `Attachments` column header keep working — it's read as a fallback.)*
- **Audio-only YouTube ("name this song" questions):** a YouTube embed always shows
  the video, whose thumbnail or on-screen title can give the answer away. To play a
  YouTube link as **audio only**, add `#audio` to the end of the URL (e.g.
  `https://youtu.be/9bZkp7q19f0#audio`, or with a start time
  `…?t=30#audio`; `&audio=1` also works). The question then renders a compact audio
  player — play/pause button, progress bar, and elapsed/total time — while the video
  plays hidden, so nothing on screen spoils the answer. Works for option attachments
  too. Notes: the track tries to autoplay on landing, but if the browser blocks
  autoplay-with-sound the **play button always works** (it's a direct user action);
  this needs the YouTube IFrame API, so an ad/tracker blocker that blocks
  `youtube.com/iframe_api` will stop it (the same dependency as background music).
- **Option N Attachment** (`Option 1 Attachment`…`Option 5 Attachment`) is an
  optional per-option image/video/audio URL, rendered next to that option for
  `Multiple Choice` and `True or False` questions.
- **Points** (optional): when blank, it's defaulted by hint presence — a question
  *with* a hint is worth `2`, one *without* is worth `1` — and the defaulted value
  is **written back into the CSV** so it persists next time. When present it must
  be a number.
- **Hint 1** is optional; a SHOW HINT / HIDE HINT toggle (or `H`) appears only when it's filled in.
- **Explanation** (optional) is prose shown on the Answer Reveal page. Keep it
  separate so `Current Answer` can stay an *exact* answer.
- **question timer delay by secs** (optional): a non-negative number of seconds to
  pause *before* the question goes live. During the delay the question (and its
  media) shows while options/buttons stay hidden, so the host can read it aloud;
  the answer timer only starts once the delay ends or is skipped. Blank/0 = none.

Rows that fail validation are skipped and reported on the Game Mode screen; they
don't crash the app.

### Harvesting questions from the internet

`npm run harvest -- <source>` writes a ready-to-play CSV into `import/` from Open
Trivia DB (`opentdb`), Wikidata (`wikidata`: capitals, flag pictures, element
symbols), OpenTriviaQA (`opentriviaqa`) or the Jeopardy clue dataset (`jeopardy`).
It drops questions already in the bank or in `import/`, and checks every row
with the same rules as above before writing. See
[tools/harvester/README.md](tools/harvester/README.md) for sources, licences and
options.

### Background music

`import/background audio.csv` holds the optional background-music playlist. It has
just two columns:

```csv
link,title
https://www.youtube.com/watch?v=hmKq26RO8n8,Pico Park Theme
https://www.youtube.com/watch?v=lI_C1Bjdqn4,Animal Crossing Theme
```

- **link** is a YouTube URL (same formats as question media — `watch`, `youtu.be`,
  `embed`, `shorts`). **title** is the label shown in the picker.
- This file is **not** a questions file — it's filtered out of the questions-file
  dropdown and read separately for the **Background music** picker on the Game Mode
  screen. Rows with a blank `link` are ignored; if the file is missing, the picker
  just offers *None*.

### Answer grading (auto)

*(Competition mode only — see **Mode** below. Showcasing mode never grades.)*

For `Multiple Choice` and `True or False`, if `Current Answer` exactly matches one
of the options (or is `TRUE`/`FALSE`), the app grades the selected answer and
announces correct/wrong on the Answer Reveal page (highlighting the correct option
and striking the chosen-wrong one). A wrong answer **locks points** on the Manual
Scoreboard — the board still appears (so any hints can be recorded), but it shows
"Answer was incorrect — no points to award" and hides the point controls. Rows
whose `Current Answer` isn't an exact match (and all open-answer types) aren't
graded — they go to the manual scoreboard as usual. So keeping `Current Answer`
exact (with prose in `Explanation`) is what unlocks grading.

## Setting up a game (Game Mode screen)

- **Mode:** **Competition** (default) or **Showcasing**. Competition grades choice
  answers and tracks who got them right. Showcasing is a host-presentation mode —
  options are shown for context but **not selectable**, nothing is graded, and the
  action button reads **REVEAL ANSWER**. It lets you present questions and answers
  like a proper host without having to know the right answer yourself. (Showcasing
  still always stops at the Manual Scoreboard so you can hand out points for fun —
  see *How a game flows*.)
- **Teams/users:** 1–8. Each slot has an editable name (blank = a default
  `Team/User N`). Names are saved to the browser's localStorage so they survive
  reloads and carry across rounds; two teams can't share a name (case-insensitive).
- **Questions:** one dropdown with your builder **Playlists** first (with their
  count, and "in order" for ordered ones), then every `.csv` in `/import`. An
  ordered playlist plays its first N unplayed questions in saved order instead of
  a random sample; category filtering still applies and keeps that order.
- **Category filter:** once a file loads, its categories appear as checkboxes
  (with a "Select all"). Pick one or more to narrow the pool to questions in those
  categories; questions with no category fall into an `Uncategorized` bucket so they
  stay playable. The question-count field clamps to the size of the filtered pool.
- **Played-question history:** each question shown is recorded per file (in
  localStorage) and excluded from future games, so you don't repeat questions across
  rounds. The screen shows how many of the filtered questions are still unplayed,
  with a **Clear played history** button to reset that file's pool. A question is
  identified by its text **plus** its answer and attachment, so media rounds that
  reuse one prompt (e.g. "what flag is this?" across many flags) are tracked as
  distinct questions rather than all being marked played at once.
- **Background music:** a dropdown of the tracks in `import/background audio.csv`
  (plus *None*). Picking one starts it immediately — looping the single song — and
  it keeps playing through the whole game, including across screen changes. The
  choice, volume, and mute state are saved to localStorage. A small control sits in
  the bottom-right corner of every screen with a **mute toggle** and a **volume
  slider**.
- **Number of questions, timer, and the record/subtract checkboxes** work as before.
- **📱 teams answer on their phones** (competition only): opens a room and shows a
  QR code, the join address and a 4-letter room code, with how many phones have
  joined each team. See *Phone play*.
- **Settings are remembered:** the form's choices — mode, team/question counts,
  timer, the record/subtract checkboxes, **the selected file, and the category
  selection** — are saved to localStorage when you start a game and restored as the
  defaults next time, so you can re-run a similar round without re-picking
  everything. (The saved categories are restored only when the previous file
  reopens, limited to categories that still exist; switching to another file
  defaults to "all selected".)

## Look and feel

The app has two looks, one per theme. **Light** is a family-friendly pixel arcade in blue, red, white, green and yellow: a pixel platformer day behind the board (banded sky, glowing sun, shaded clouds, far hills, a castle on a hill, trees, a floating grass platform, dirt-block ground, gold blocks, a mushroom) with game-style life: clouds drift, coins spin, sparkles twinkle and a slime hops; with reduced motion the scene is still. Motion runs on frame-stepped timing, a picked answer bumps up like a hit block, and a correct reveal pops a spinning coin out of the ✓ block. It has a blue "Trivia Builder" sign with the lightbulb app icon (also the browser tab icon), the Pixelify Sans pixel font on headings (Fredoka everywhere else, for readability), square corners, a white question box, and blue answer buttons with a bevelled edge that turn yellow when picked, green when right and red when wrong. **Dark** is a neon city at night: a faint grid over a starry purple sky with a moon, a striped retro sun behind a spire tower, low-poly neon mountains, a skyline of corner-on 3D towers (a lit face and a shaded face meeting at a neon-striped corner, rooflines and window rows sloping toward the horizon) reflected in a grid floor, and, flanking the board like a street, two 3D towers (side walls receding toward the horizon, glowing panes, floor ledges, QUIZ BAR / ARCADE shop signs) beside solid neon palms with segmented trunks and layered fronds. The scene moves like a neon-city game: the floor grid rolls toward you, the sun's stripes slide down, two hover cars cross the sky, windows, tower panes and shop signs flicker, beacons blink, stars twinkle and a shooting star passes every 11 seconds. With reduced motion turned on in the OS, the scene is completely still. It also has a lit "TRIVIA *builder*" neon sign that flickers on at Game Mode, and glowing tube outlines with a yellow accent, a cyan ✓ for right and a pink ✗ for wrong. In both, right and wrong always pair the colour with ✓ or ✗, and option pills carry A–E letter badges so the room can shout "B!". The toolbar's theme button switches between them. Fonts are Fredoka for text, Pixelify Sans for light-theme headings, plus Tilt Neon, Monoton and Yellowtail for the dark neon sign and titles, all from Google Fonts; offline they fall back to Comic Sans.

**Toolbar (top-right, every screen; larger on Game Mode, where you set up the TV, and compact during play):**

- **A− / A+** scales the game board from 90% to 150% so the back of the couch can read it on a TV. Remembered across reloads.
- **Theme** cycles Auto, Light, and Dark. Auto follows the OS. Remembered across reloads.
- **⌨ Keys** opens the shortcut list for the current screen. Pressing `?` anywhere does the same, and `Esc` closes it. While it is open, game keys like `Enter` are ignored.
- **Fullscreen** toggles fullscreen.

**Play aids:** every in-game screen shows "Question N of M" with a progress bar. The answer timer drains as a bar and switches to an orange "⏰ Hurry!" for the last 5 seconds. Press `P` or the Pause button to freeze the answer timer while the room argues; the timer reads "⏸ Paused". The Scoreboard shows each team as a contestant podium: running score on a lit display, the team number (matching the `1`–`8` keys) on the front, and "+N pts" awarded this question under it. Whoever is ahead gets a bold yellow "👑 LEADING" pill, and the names, scores and +/− buttons are sized to read from the couch. In dark mode, question and option images sit on a white backing card, so diagrams drawn in dark lines on a transparent background stay readable. Final Scores is a finale. Winners stand on the top podium step with a 👑 that drops onto their head and keeps floating, and 2nd and 3rd place stand beside them; ties share a step. Dead-last teams (everyone tied on the lowest total, if it trails the top) get no podium: they go to **The Graveyard**, where crooked R.I.P. tombstones rise from the dirt with a joke epitaph and a bobbing 👻. The results table adds silly title chips: 👑 Champion, 🧠 No Hints Needed, 🥈 So Close, 🪦 Six Feet Under, 💡 Hint Goblin (most hints taken) and 🥚 Goose Egg Club (zero points). If nobody scored, it reads "Nobody scored. Everyone loses together!" With reduced motion, the crown, graves and ghosts fade in and hold still.

**Flair on the reveal** (borrowed from the Halloween Heist trivia site): in competition, a graded answer gets a verdict stamp that slams down with a random quip (in dark it is a neon sign that also flickers on) ("Nailed it!", "Objection!"), a wrong answer shakes the question card once, and the correct option pulses. A "🔥 N in a row" badge appears beside the question progress once the room gets two graded answers right in a row. Final Scores adds a room title from the share of graded questions answered right (from "Better Luck Next Round" up to "Trivia Royalty"), the best streak, a collapsible "Questions to revisit" list of misses with the right answers, and a burst of confetti when someone scored. `< BACK` on the Answer Reveal undoes that question's effect on the streak and record.

**Colour and contrast:** colours are tokens at the top of `apps/builder/client/src/style.css`, each with a light and a dark value via `light-dark()`, so the app needs Chrome 123+, Safari 17.5+ or Firefox 120+. Every text and button pair was checked against WCAG 2 (4.5:1 for text, 3:1 for large text and control edges). Keep new pairs on the tokens so they stay that way.

**Motion** is budgeted: one hero per screen (the question card and options arriving, the verdict and answer on Answer Reveal, the winner on Final Scores), a short fade between screens, the Final Scores podiums rising from the floor, a hover lift on pickable options, and press feedback on buttons. The inventory comment at the top of `style.css` lists each one; stay inside it. Everything that moves respects `prefers-reduced-motion`: fades stay, sliding and scaling stop.

## How a game flows

Game Mode → Question → Answer Reveal → Manual Scoreboard (loops) → Final Scores.

- **Reading delay:** if a question has a `question timer delay by secs` value, it
  opens in a reading phase (question + media visible, options hidden) counting down
  that many seconds. Press `Space` to skip straight to answering.
- **Timer:** set per-question seconds (0 = none, max 300). At 0 the question
  auto-advances to the answer.
- **Question screen keys:** `A`–`E` or `1`–`5` select an option, `H` reveals the
  hint (when one exists), `Enter` submits (or reveals, in showcasing). In showcasing
  mode the options aren't selectable, so those keys do nothing.
- **Answer Reveal** lists choice options in the **same order and lettering** as the
  Question screen (Multiple Choice options are shuffled per question, so the two
  pages stay in sync). A `< BACK` button — also `Backspace` or `←` — returns to the
  question if you advanced by accident; it un-records the reveal so the question
  stays in the pool, and re-shows any hint already taken. `Enter` goes forward.
- **Manual Scoreboard** appears after each question to award points/hints.
  Keyboard: `1`–`8` select a player, `+`/`-` adjust points, `]`/`[` adjust hints,
  `Enter` = next. In **competition** it's skipped when neither "record points" nor
  "record how many hints taken" is enabled (or shows with points locked on a wrong
  graded answer). In **showcasing** it always appears, with point controls active,
  so you can award points for fun even with both checkboxes off.
- **Final Scores** tallies points, hints, and total (total subtracts hints when
  "hints subtracts points" is on), names the winner, and `NEW GAME` returns to Game Mode.

A **fullscreen toggle** sits in the toolbar on every screen (great for casting the
game to a TV). The screen always autoplays video/YouTube media — and masks the
YouTube title bar — so a paused thumbnail or title can't give the answer away.
YouTube media plays through the IFrame API and is **forced unmuted on play**, so a
stuck player-mute (whose control only shows in fullscreen) can't leave it silent. For
"name this song" questions where even the video would spoil it, tag the YouTube link
with `#audio` to play it as audio only with the video fully hidden (see
*Question Attachments* above).

## Phone play

Kahoot/Jackbox-style: the TV stays the main screen, and each team answers on phones.

1. Start the app with `npm run party` (or `npm start`), on a computer on the same
   Wi-Fi as the phones.
2. On Game Mode, tick **📱 teams answer on their phones**. Phones scan the QR code
   (or open the address and type the room code and a nickname), then pick a team.
   Any number of phones can join one team.
3. Start the game. Once the reading delay ends, phones show the option letters
   (A–E, or TRUE/FALSE) or, for Single Choice, a text box. **The first answer from a
   team locks it in** for the whole team. The Question screen shows who's locked
   in; press `Enter` (or let the timer run out) to reveal.
4. The Answer Reveal lists every team's answer, pre-marked ✓ when it exactly matches
   the answer (ignoring case and leading or trailing spaces). Click a team or press its number (`1`–`8`)
   to flip it right/wrong, e.g. for a typo in a typed answer. Phones show their own
   verdict.
5. NEXT pre-fills the Scoreboard: teams marked right get the question's points (with
   **record points** on), the rest get 0. Adjust as usual; hints are still charged by
   hand.

What phones see: the question text and option letters/text (picture options say
"Picture on the TV"; media only plays on the TV). They never get the correct
answer before the reveal, and never see another team's pick. The room-wide verdict
stamp and streak record are off in phone play, since each team gets its own verdict.

Phones reconnect on their own after sleeping or reloading, back to the same team.

### Writing questions on phones

Players can add questions on topics they know, to stump the room. **✍️ Write a
question** is on the phone in the lobby, on the reveal and on the scores; the form
closes while a question is being answered and keeps the draft (also across a
reload). A question goes straight into the bank, tagged public and unread (see
*Question Builder*), and can be played in any game.

- **Types:** Single Choice, Multiple Choice (2 to 5 text options, tick the right
  one) and True or False, plus up to 5 categories (the same chip picker as the
  builder, with its suggestions), a hint and a fun fact. The server runs the same
  validation as the builder.
- **Media:** one picture, video or YouTube link for the question, which must start
  with `http://` or `https://`. The phone previews it, and **ADD TO THE BANK** stays
  disabled until the preview loads and the player ticks *Preview looks right*.
  Options can't carry media from a phone.
- **Duplicates:** the check is strict on purpose. It ignores case, accents,
  punctuation and filler words ("what", "the", "which", ...) and rejects a question
  whose words match one in the bank, overlap by 60% or more, or overlap by 40% or
  more with the same answer. The phone is told it's too close without being shown
  the bank question.
- **Limit:** 20 questions per player each time the server starts.
- **When it's played:** the Answer Reveal shows *✍️ Written by <nickname>*. The
  author's phone shows "You wrote this one!" instead of the answer buttons, and the
  relay drops any answer from it; teammates can still answer.

### Phone chat

Under the main card, every joined phone has a **💬 Chat** panel (collapsed, with an
*N new* count). It stays below the answer buttons, so a team can talk while a
question is live.

- **Channels:** the player's own team (only its phones see it) and **Everyone**
  (every phone in the room, marked "Every team can read this"). A phone without a
  team only has Everyone.
- **What the relay enforces:** the sender's name and team come from the phone's
  join record, not the message; messages are trimmed and capped at 200 characters;
  one player can send at most one message per 500 ms ("Slow down a little.").
- **Not on the TV:** the host gets no chat, so team talk can't leak onto the big
  screen.
- **History:** the relay keeps the last 50 messages per channel in memory and sends
  them to a phone when it joins, reloads or switches team. They count as read and
  are gone when the server restarts. Nothing is written to disk.

The room code lasts until the server restarts, so reloading the host page keeps
everyone in.

**Security:** only the computer running the app can host a room or use `/api/...`
(question bank, CSVs, answers). Requests from other devices get `403`, so phones can
load the page and the game socket only.

**Background music auto-pause:** when a question (or one of its options) has its own
YouTube/video/audio media on screen, the background music **pauses automatically**
so the two don't clash, and resumes once that media is gone. The corner control
shows a ⏸ marker while it's paused for this reason. (Images don't pause the music.)
