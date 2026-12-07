# Trivia Builder

A web app for hosting a trivia night on your TV. You write questions (or import them from a spreadsheet), split your friends into teams, and run the game from your laptop: the TV shows each question, then the answer, then the scores. Teams can answer out loud or on their phones.

It runs on your own computer. There is no account and no sign-up. It only uses the internet to load fonts and any pictures or YouTube clips linked in your questions.

## What you need

- A computer (Mac, Windows or Linux) with a modern browser: Chrome 123+, Safari 17.5+ or Firefox 120+.
- **Node.js 18 or newer.** Download the "LTS" installer from [nodejs.org](https://nodejs.org/) and run it. To check it worked, open a terminal (Terminal on Mac, PowerShell on Windows) and type `node --version`; it should print `v18` or higher.
- Optional: a TV or projector, and phones on the same Wi-Fi as the computer.

## Install

1. Get the code. Either click **Code → Download ZIP** on the GitHub page and unzip it, or run:

   ```bash
   git clone https://github.com/Jess-Nguy/trivia-builder.git
   ```

2. Open a terminal in the project folder:

   ```bash
   cd trivia-builder
   ```

3. Install what the app needs (once; takes about a minute):

   ```bash
   npm install
   ```

## Run it

```bash
npm run dev
```

Open [http://localhost:5173](http://localhost:5173) in your browser. To stop the app, go back to the terminal and press `Ctrl + C`.

If you want people to answer on their phones, start it with `npm run party` instead (see [Playing with phones](#playing-with-phones)).

## Play your first game

1. On the Game Mode screen, pick a question file from the **Questions** dropdown. `Example - Happy Path Verify.csv` is a short sample; `316 - Total Trivia Mix w_ hints - ALL.csv` has 316 questions.
2. Choose how many teams (1 to 8) and name them.
3. Set the number of questions and the timer, then press **START GAME**.
4. For each question: teams answer, the host reveals the answer, then awards points on the scoreboard.
5. After the last question, Final Scores shows the winners.

Press `?` on any screen to see its keyboard shortcuts. The toolbar in the top-right corner has fullscreen, light and dark themes, and **A− / A+** to make text bigger for the TV.

**Competition** mode (the default) checks multiple-choice answers for you. **Showcasing** mode just presents questions and answers, for when the host is reading along with everyone else.

## Playing with phones

The TV stays the main screen; each team answers on their phones.

1. Start the app with `npm run party` on a computer that is on the same Wi-Fi as the phones.
2. On Game Mode, tick **📱 teams answer on their phones**. A QR code and a 4-letter room code appear.
3. Players scan the QR code (or type the address and room code), enter a nickname and pick a team. Any number of phones can join one team.
4. Start the game. The first answer from a team counts for the whole team.
5. On the answer screen, the host can flip any team between right and wrong, for example to accept a typo.

Phones also have a team chat and a **✍️ Write a question** button, which adds a player's question to your question bank for a future round.

## Adding your own questions

There are three ways.

**In the app.** Click **✏️ Build questions** on Game Mode. Write questions, group them into playlists, and pick a playlist from the Questions dropdown when you start a game.

**From a spreadsheet.** Copy `import/Template - Trivia Questions.csv`, fill it in with Excel, Google Sheets or Numbers, save it as CSV, and put it in the `import/` folder. It appears in the Questions dropdown straight away. The columns that matter most:

| Column | What to put |
| --- | --- |
| `Question` | The question text. Required. |
| `Type` | `Single Choice` (answered out loud), `Multiple Choice` or `True or False`. Required. |
| `Current Answer` | The answer. Required. For Multiple Choice, copy the correct option exactly so the app can mark it. |
| `Option 1` to `Option 5` | The choices, for Multiple Choice only (at least 2). |
| `Categories` | Optional. Separate several with commas. |
| `Points` | Optional. Blank means 2 points with a hint, 1 without. |
| `Hint 1` | Optional. Adds a SHOW HINT button. |
| `Question Attachments` | Optional link to a picture, video, audio file or YouTube video. Add `#audio` to the end of a YouTube link to play the sound with the video hidden, for "name this song" rounds. |
| `Explanation` | Optional fun fact shown with the answer. |
| `question timer delay by secs` | Optional seconds to show the question before answering opens, so the host can read it aloud. |

If a row has a mistake, the app skips that row and lists it on the Game Mode screen.

**From the internet.** `npm run harvest -- opentdb` downloads 50 questions from [Open Trivia DB](https://opentdb.com/) into a new CSV in `import/`. Other sources and options are in [tools/harvester/README.md](tools/harvester/README.md).

**Background music.** Add YouTube links to `import/background audio.csv` (columns `link,title`) and pick a track from the **Background music** dropdown on Game Mode.

## Troubleshooting

| Problem | Fix |
| --- | --- |
| `npm: command not found` | Node.js isn't installed, or the terminal was open before you installed it. Install it and open a new terminal. |
| The terminal shows `localhost:5174` instead of `5173` | Port 5173 was busy, usually because the app is already running in another terminal. Open the address the terminal shows, or stop the other one with `Ctrl + C`. |
| Phones can't open the page | Start with `npm run party`, not `npm run dev`, and check the phones are on the same Wi-Fi as the computer. Some guest and office networks block devices from reaching each other. |
| YouTube questions or music don't play | An ad or tracker blocker may be blocking YouTube. Turn it off for `localhost`. |
| Colours look wrong | Update the browser to the versions listed under [What you need](#what-you-need). |

## For developers

**Stack:** Vue 3 and Vite on the client; Node with Express, `ws` (WebSockets for phone play) and Papa Parse (CSV) on the server; `node:test` for tests. No database: questions live in CSV files in `import/` and two JSON files in `data/`.

**Layout:** an npm workspaces monorepo.

- `apps/builder/server/`: the API, CSV and question-bank storage, and the phone-play relay.
- `apps/builder/client/`: the Vue app (`screens/` for the host, `phone/` for players).
- `apps/builder/test/`: app tests.
- `tools/harvester/`: a command-line tool that turns open trivia datasets into import CSVs.

**Commands** (all from the repo root):

```bash
npm test         # every test, no network calls
npm run build    # build the client into apps/builder/client/dist
npm start        # serve the built app and API on http://localhost:3001
```

**More detail:** [docs/author-notes.md](docs/author-notes.md) covers storage format, test coverage, CSV edge cases, phone-play rules and security, and the colour and motion rules. [SCOPE.md](SCOPE.md) and [PLAN.md](PLAN.md) are the original scope and build plan. [docs/plans/](docs/plans/00-roadmap.md) plans a hosted version with accounts and online rooms.
