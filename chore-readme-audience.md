## Context

The README had grown to 403 lines mixing install steps, storage schemas, test internals, CSV legacy rules, WCAG and motion-budget rules, and a long description of the background art. Nobody could tell who it was for. This PR splits it by reader:

- **`README.md` (about 130 lines):** for people installing and running it themselves, like interviewers reviewing the code and friends with little coding experience. What it is, installing Node, Download ZIP or `git clone`, `npm install`, `npm run dev`, a 5-step first game using the sample CSVs in `import/`, phone play, three ways to add questions (with a 10-row column table), troubleshooting, and a short *For developers* section (stack, layout, test and build commands).
- **`docs/author-notes.md` (new):** everything else from the old README, regrouped: architecture, what each test file covers, storage format, CSV edge cases, grading, Game Mode settings, phone-play internals and security, look and feel, and the colour and motion rules.
- **`docs/plans/00`-`04`, `06`:** the "docs to update" lines now send Storage, Tests, Security and Deploying updates to the author notes instead of the README. The roadmap states the split so build sessions follow it.

## Road not taken

- **Keeping one README with an "Internals" section at the bottom:** interviewers and friends would still scroll past schemas to find the run command, and plan PRs would keep growing it.
- **Splitting the old README into several user guides** (builder guide, phone guide, CSV reference): more files to keep in sync for a solo project. The app's `?` shortcut list and on-screen labels already cover most of what a builder guide would.
- **Moving the root PR description files** (`feat-*.md`, `chore-*.md`) into a folder: they are also author-only, but that's a separate tidy-up.

## Known worst case to check

- **Lost information.** Every fact from the old README should be in one of the two files. The test-file breakdown, `TRIVIA_DATA_DIR`, the phone duplicate thresholds (60% and 40%), and the `403` rule for non-host devices are the easiest to miss.
- **Merge conflict with #25's follow-up work.** Another branch is adding `docs/plans/07-api-learning.md` and a README link to it. This PR leaves that link out because the file doesn't exist here yet. Whichever branch merges second needs a small fix in `README.md` and `00-roadmap.md`.

## Manual testing

1. Open `README.md` on GitHub: the anchor links (*Playing with phones*, *What you need*) jump to the right sections, and the links to `docs/author-notes.md`, `tools/harvester/README.md` and `docs/plans/` open.
2. Open `docs/author-notes.md`: the table of contents links work and the relative links back to `SCOPE.md`, `PLAN.md`, `CLAUDE_PROMPTS.md` and the README open.
3. Follow the README from a fresh clone: `npm install`, `npm run dev`, open `http://localhost:5173`, play `Example - Happy Path Verify.csv` with 2 teams.

## Automated testing

N/A: docs only. The README's claims were checked against the code: port 5173 and Vite's move to the next free port when it's busy (`apps/builder/client/vite.config.js` sets no `strictPort`), port 3001 for `npm start`, the Google Fonts links in `index.html`, the template and example CSV names in `import/`, and the **START GAME** and **✏️ Build questions** labels in `GameMode.vue`.

## Where this is documented

- **Who reads which doc:** the roadmap's rule list in `docs/plans/00-roadmap.md`.
- **Why the split:** this PR and the commit body.

## Interoperability and impact

- No code, config or dependency changes.
- Stacked on #25 (`chore/plan-hosted-features`) because the plan docs it edits only exist there. Retarget to `main` after #25 merges.

## Deployment

None.

## `/personal-pragmatic-review` and `/security-review`

N/A: no code changed. The security rules for phone play moved unchanged to *Phone play internals* in `docs/author-notes.md`.

🤖 Generated with [Claude Code](https://claude.com/claude-code)
