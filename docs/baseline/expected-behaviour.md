# Baseline expected behaviour: local Trivia Builder

How the app behaves at the baseline (`main` at `98c3dd1`), written as checks. Use it in two ways:

- **During a plan step:** the roadmap says offline mode (`TRIVIA_STORAGE=json`) must behave as today. Every row here is "today". A step that changes a row on purpose says so in its PR; any other changed row is a regression.
- **When something looks wrong later:** find the row, check whether the baseline did the same, and use the commit to compare or restore (see [specification.md](specification.md#baseline-reference)).

This file is frozen like the spec. The **Covered by** column names the test that guards a row, so `npm test` checks those rows for you; rows marked **Manual** need the smoke run at the end.

Test file short names: `library` = `apps/builder/test/library.test.js`, `game` = `apps/builder/test/game.test.js`, `phones` = `apps/builder/test/store-phones.test.js`.

## Game setup (Game Mode)

| ID | Behaviour | Covered by |
| --- | --- | --- |
| GM-1 | The questions dropdown lists builder playlists first (with count, and "in order" when ordered), then every `.csv` in `import/` except `background audio.csv`. | Manual |
| GM-2 | Teams are 1 to 8. A blank name plays as `Team/User N`. Two slots with the same name (ignoring case) block the start. | Manual |
| GM-3 | Picking categories narrows the pool; a question with no category is in `Uncategorized`. The question-count field clamps to the filtered pool. | Manual |
| GM-4 | Starting a game saves the form (including file and categories) to `trivia-settings`. Reopening the same file restores its saved categories that still exist; another file defaults to all selected. | Manual |
| GM-5 | Showcasing mode turns off phone play; the phones checkbox is competition only. | Manual |
| GM-6 | A file with no valid rows shows "This selection has no valid questions." Invalid rows are listed with their CSV row number and don't stop the rest loading. | Manual |

## Play loop

| ID | Behaviour | Covered by |
| --- | --- | --- |
| PL-1 | Flow is Game Mode → Question → Answer Reveal → Scoreboard (loops) → Final Scores. **End game** jumps to Final Scores with the tally so far. | Manual |
| PL-2 | A shuffled source serves a random sample of unplayed questions; an ordered playlist serves its first N unplayed in saved order. | `library`: "a game from an ordered playlist starts with its first questions in order" |
| PL-3 | If fewer unplayed questions remain than requested, the game serves what is left and shows a notice. | Manual |
| PL-4 | Multiple Choice options shuffle once per question; True or False stays TRUE then FALSE; Single Choice has no options. The Answer Reveal uses the same order and letters. | Manual |
| PL-5 | With a reading delay, the question and media show with options hidden; only `Space` works (skips the delay). The answer timer starts after the delay. | Manual |
| PL-6 | At timer 0 the question auto-submits. `P` pauses only when a timer is set and the delay is over. "Hurry!" shows for the last `min(5, timer / 4)` seconds, so a 10 s timer shows it at 2 s. | Manual |
| PL-7 | `H` or the button shows the hint. The hint counts once per question; hiding it again does not refund it. | Manual |
| PL-8 | Keys on Question: `A`-`E` or `1`-`5` select, `Enter` submits. In showcasing or phone play the options aren't selectable and the button reads REVEAL ANSWER. | Manual |
| PL-9 | `< BACK`, `Backspace` or `←` on the Answer Reveal returns to the question with the same option order, un-records the question from played history, undoes its streak change, and re-shows a hint already taken. | Manual |
| PL-10 | Question media autoplays; the YouTube title bar is masked; YouTube is forced unmuted on play. A `#audio` or `&audio=1` YouTube link plays audio only with the video hidden. | Manual |
| PL-11 | Background music loops the chosen track across all screens, pauses while question video, audio or YouTube media is on screen (not images), and resumes after. | Manual |

## Grading and scoring

| ID | Behaviour | Covered by |
| --- | --- | --- |
| GS-1 | Competition auto-grades only Multiple Choice whose answer exactly matches an option text, and True or False whose answer is TRUE or FALSE (trim, case-insensitive). Everything else goes to manual scoring. Showcasing never grades. | Manual |
| GS-2 | A graded wrong answer (single-screen play) locks points: the Scoreboard still shows, says no points to award, and hides point controls. | Manual |
| GS-3 | The Scoreboard appears in competition only when "record points" or "record hints" is on; in showcasing it always appears with point controls. | Manual |
| GS-4 | A team's points for one question are bounded to 0 or up to the question's points; each `+` or `-` moves by the full point value. Hints per team per question are bounded to the hints taken. | Manual |
| GS-5 | Scoreboard keys: `1`-`8` pick a team, `+`/`=`/`↑` and `-`/`↓` points, `]` and `[` hints, `Enter` next. | Manual |
| GS-6 | Final total = points, minus hints when "hints subtract points" is on. Every team on the top total is a winner. | Manual |
| GS-7 | The streak and accuracy record counts graded questions only, is skipped in phone play, and feeds the Final Scores title, best streak and "Questions to revisit". | `phones`: "the room-wide streak record is skipped" |

## Played history

| ID | Behaviour | Covered by |
| --- | --- | --- |
| PH-1 | A question is marked played when its Answer Reveal shows, keyed by question text + answer + attachment, per source (CSV name or `playlist:<id>`). | Manual |
| PH-2 | Played questions are excluded from later games of the same source; **Clear played history** resets one source. | Manual |
| PH-3 | Two rows sharing a prompt ("What flag is this?") with different answers or attachments are tracked separately. | Manual |
| PH-4 | History is per host browser in `localStorage`; deleting a question from the bank does not remove its history entry. | Manual |

## Question bank and Builder

| ID | Behaviour | Covered by |
| --- | --- | --- |
| QB-1 | A question lives once; editing it changes it in every playlist that holds it. | `library`: "an edit to a question shows in every playlist that holds it" |
| QB-2 | Unticking a playlist in the editor removes the question from that playlist only. | `library`: "unticking a playlist removes the question from that playlist only" |
| QB-3 | Deleting a question removes it from every playlist. | `library`: "deleting a question removes it from every playlist" |
| QB-4 | Deleting a playlist keeps its questions in the bank. | `library`: "deleting a playlist keeps its questions in the bank" |
| QB-5 | Adding a question already in a playlist does not repeat it. | `library`: "adding a question already in a playlist does not repeat it" |
| QB-6 | Playlist names are unique ignoring case. | `library`: "rejects a playlist name that differs only by case" |
| QB-7 | Ordered playlists keep their saved order after a reorder. | `library`: "play back in their saved order after a reorder" |
| QB-8 | Builder validation matches the CSV: question, answer and type required; Multiple Choice needs 2+ options; blank points default to 2 with a hint, 1 without. | `library`: "builder validation matches the CSV" suite |
| QB-9 | The builder rejects a True or False answer that isn't TRUE or FALSE (the CSV does not). | `library`: "rejects a True or False answer that is not TRUE or FALSE" |
| QB-10 | The builder saves an exact duplicate without complaint. | Manual |
| QB-11 | Editing a phone-written question keeps `source`, `submittedBy`, `authorToken` and `seenAt`. | `library`: "keep their public fields when the host edits them" |
| QB-12 | Opening a phone question marks it read; **Mark all read** clears every New tag; host questions are untouched. | `library`: "marking questions read" suite |
| QB-13 | The category picker offers the 22 known categories plus any in use; `Enter` or `,` adds a new one. | `library`: "the known category list covers every category in the file" |
| QB-14 | Unsaved edits prompt before switching questions or leaving the builder. **Save & add another** keeps type, categories and playlists. | Manual |

## CSV import and export

| ID | Behaviour | Covered by |
| --- | --- | --- |
| CSV-1 | Importing adds every valid row to the bank and creates a shuffled playlist named after the file, in CSV row order. | `library`: "importing the 316-question CSV" suite |
| CSV-2 | Re-importing reuses existing questions (same text + answer + attachment) and names the new playlist `<name> (2)`. | `library`: "re-importing reuses…", "a second import of the same file gets a numbered playlist name" |
| CSV-3 | A playlist exported to CSV parses back to the same questions. | `library`: "parses back to the same questions as the original file" |
| CSV-4 | Loading a CSV with blank `Points` rewrites the file with the defaulted values, even from the Game Mode dropdown. | Manual (check `git status` on `import/` after loading) |
| CSV-5 | Legacy types `… w/ Media` load as their base type; an `Attachments` column is read when `Question Attachments` is blank. | Manual |

## Phone play: room and joining

| ID | Behaviour | Covered by |
| --- | --- | --- |
| RM-1 | The host gets a 4-letter code; a host reconnecting gets the same code; the room lasts until the server stops. | `game`: "hosting" suite |
| RM-2 | Only a loopback connection can host or broadcast state. | `game`: "a device on the LAN cannot host", "only the host can broadcast state" |
| RM-3 | A wrong code, a missing nickname or a bad token is refused; the code is case-insensitive; nicknames cap at 24 chars. | `game`: "joining" suite |
| RM-4 | A team index past the host's team count is ignored. | `game`: "a team past the host's team count is ignored" |
| RM-5 | The roster counts a player with two tabs once and updates when a phone leaves. | `game`: "the roster counts a player with two tabs once", "a phone leaving updates the roster" |
| RM-6 | A phone gets the current state and the bank's categories as soon as it joins. | `game`: "the current state as soon as it joins", "a joined phone gets the bank's categories" |
| RM-7 | A phone reconnects every 1.5 s after sleep or reload and rejoins its saved team; an `error` (bad code) stops retrying and returns to the code screen. | Manual |
| RM-8 | The QR code and join URL use the first LAN IPv4 and the page's port, path `/play?code=XXXX`. Under `npm run dev` the panel says phones can't reach the machine. | Manual |

## Phone play: answers

| ID | Behaviour | Covered by |
| --- | --- | --- |
| PA-1 | A phone sees only its own team's locked answer, and none before picking a team. | `game`: "what a phone sees" suite |
| PA-2 | Answers are credited to the phone's joined team, not one named in the message; a phone with no team can't answer. | `game`: "answers" suite |
| PA-3 | Typed answers are trimmed and capped at 80 chars; blank ones are dropped. | `game`: "typed answers are trimmed…", "a blank typed answer is dropped" |
| PA-4 | The first answer from a team wins. Answers for another question, after the reveal, past the shown options, or typed on a choice question are dropped. | `phones`: "locking in" suite |
| PA-5 | Answers open only after the reading delay ends. | Manual |
| PA-6 | A typed answer that matches exactly (ignoring case and outer spaces) is pre-marked right; anything else wrong. | `phones`: "typed answers" suite |
| PA-7 | On the reveal, clicking a team or pressing `1`-`8` flips its verdict. | Manual |
| PA-8 | With "record points" on, NEXT pre-awards full points to teams marked right and 0 to the rest; host overrides apply; nothing is pre-awarded with it off. | `phones`: "going to the Scoreboard" suite |
| PA-9 | In phone play a wrong team does not lock other teams' points. | `phones`: "a wrong team doesn't lock everyone's points" |
| PA-10 | Phones never receive the correct answer before the reveal, and media plays only on the TV (picture options read "Picture on the TV"). | Manual (snapshot in `multiplayer.js`) |

## Phone-written questions

| ID | Behaviour | Covered by |
| --- | --- | --- |
| PQ-1 | Writing is open in lobby, reveal, scores and final, and closed while a question is live or before the host has shared state. The draft survives closing and reloads. | `game`: "submitting questions" suite |
| PQ-2 | A saved question is tagged public and unread, credited to the phone's join record (nickname and token), and the host is told one arrived. | `library`: "are saved as public and unread…"; `game`: "credits the phone's own nickname and token…", "tells the host a question arrived" |
| PQ-3 | Same validation as the builder, plus: at most 5 categories, http(s) attachment only, no option media. | `library`: "questions written on phones" suite |
| PQ-4 | The duplicate check ignores case, accents, punctuation and filler words; rejects identical word sets, overlap ≥ 60%, or ≥ 40% with the same answer; a shared TRUE/FALSE answer doesn't count. Rejection is 409 without showing the bank question. | `library`: "duplicate check" suite |
| PQ-5 | A player stops at 20 questions per server run. | `game`: "stops after 20 questions from one player" |
| PQ-6 | When played, the reveal shows "Written by" plus the nickname; only the author's phone is told it wrote it; no phone gets the token; the author can't answer but teammates can. | `game`: "player-written questions on screen" suite |
| PQ-7 | **ADD TO THE BANK** stays disabled until the media preview loads and *Preview looks right* is ticked. | Manual |

## Chat

| ID | Behaviour | Covered by |
| --- | --- | --- |
| CH-1 | `all` reaches every phone; `team` reaches teammates only; the host never receives chat. | `game`: "chat" suite |
| CH-2 | Sender name comes from the relay; only the sender sees `mine`; no phone gets another's token. | `game`: "chat" suite |
| CH-3 | Text is trimmed and capped at 200 chars; blank is dropped; a no-team phone can't use `team`; messages under 500 ms apart get "Slow down a little." | `game`: "chat" suite |
| CH-4 | Joining sends the last 50 messages per channel; switching team swaps in the new team's history. History is memory only. | `game`: "a joining phone gets…", "switching teams…", "history keeps the last 50…" |

## Security

| ID | Behaviour | Covered by |
| --- | --- | --- |
| SC-1 | Any `/api/*` request from a non-loopback address returns 403. | Manual (`curl http://<lan-ip>:5173/api/health` from another device under `npm run party`) |
| SC-2 | `GET /api/files/..%2Fpackage.json` returns 400. | Manual |
| SC-3 | A body over 1 MB gets the connection reset, not a 413: the handler destroys the request before the response goes out. The server keeps running. Non-JSON returns 400. | Manual |
| SC-4 | Malformed socket messages are ignored. | `game`: "malformed messages are ignored" |

## Display and preferences

| ID | Behaviour | Covered by |
| --- | --- | --- |
| DP-1 | A− / A+ steps the board through 90%, 100%, 115%, 130%, 150%; Theme cycles Auto, Light, Dark; both persist. | Manual |
| DP-2 | `?` opens the shortcut list (not while typing); `Esc` or `Enter` closes it; game keys are ignored while it is open. | Manual |
| DP-3 | Team names, music choice, volume and mute persist across reloads. | Manual |
| DP-4 | With OS reduced motion on, backdrops stand still and sliding and scaling stop; fades stay. | Manual |

## Manual smoke run (about 15 minutes)

Run on the baseline once to see it, then after any plan step that touches the area. Use a copy of the data: `TRIVIA_DATA_DIR=/tmp/trivia-smoke npm run party`.

1. **Builder:** import `Example - Happy Path Verify.csv`. Check the playlist appears with a count (CSV-1). Import it again: `(2)` suffix, nothing added (CSV-2). Switch the first playlist to **Play in order**, add a Multiple Choice question to it, edit that question, then export the playlist CSV and open it.
2. **Single-screen game:** competition, 2 teams, record points and hints on, timer 10, that ordered playlist. Play one question right, one wrong (GS-1, GS-2), take a hint (PL-7), press BACK once (PL-9), let the timer run out once (PL-6). End game; check the totals and the "Questions to revisit" list (GS-6, GS-7).
3. **Played history:** start the same playlist again; the played count dropped (PH-2). Clear it.
4. **Phones:** tick phones, join from a phone and a second tab on the same phone (RM-5). Play a Multiple Choice and a Single Choice question; answer from both teams; flip a typed answer on the reveal (PA-7); check the Scoreboard pre-fill (PA-8).
5. **Phone extras:** write a question from the phone in the lobby (PQ-2), then try a reworded copy (PQ-4). Send team and Everyone chat (CH-1). Reload the phone: it rejoins its team with chat history (RM-7, CH-4).
6. **Security:** from the phone's browser open `http://<lan-ip>:5173/api/library`; expect 403 (SC-1).
7. **Showcasing:** one question; options not selectable, Scoreboard always shows (PL-8, GS-3).

## Smoke run record

Run on `baseline-local` on 2026-12-07, scripted with Playwright 1.60 driving headless Chrome: a host page on `localhost`, two phone contexts on the LAN address (so the relay saw them as non-loopback), and a throwaway `TRIVIA_DATA_DIR`. All seven steps ran.

- **Passed:** CSV-1 to CSV-4, QB-1, PL-1, PL-2, PL-6, PL-7, PL-8, PL-9, GS-1, GS-2, GS-3, GS-5, GS-6, GS-7, PH-1, PH-2, GM-4, GM-5, RM-3, RM-5, RM-7, RM-8, CH-1, CH-4, PQ-2, PQ-4, PA-4, PA-6 to PA-10, SC-1 to SC-3. PA-10 was checked on every WebSocket frame the phones received during the question phase.
- **Corrected in this file after the run:** PL-6 (the "Hurry!" threshold) and SC-3 (no 413). The CSV rows also confirmed the spec: a blank `Points` is written back even on a row that fails validation, and a True or False row with the answer `Maybe` loads.
- **Not exercised by the smoke run** (still checked against code only): GM-1, GM-2, GM-3, GM-6, PL-3, PL-4, PL-5, PL-10, PL-11, GS-4, PH-3, PH-4, QB-10, QB-14, CSV-5, PA-5, PQ-7, DP-1 to DP-4. Media and audio rows need a person listening.

## Left out on purpose

- **Visual detail** (backdrop scenes, colours, animation inventory): described in the README and the motion inventory comment in `style.css`, and none of the hosted plans change it.
- **Harvester behaviour:** a separate CLI with its own fixture tests; the plans touch it only to add `--to-db`.
- **Final Scores titles and quips:** cosmetic text, checked by eye in smoke step 2.
