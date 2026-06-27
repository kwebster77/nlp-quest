# NLP Quest — Exam Prep

A self-contained study app for the NLP exam (Jurafsky & Martin SLP3). 178 multiple-choice questions auto-generated from the lecture decks across 8 topics, plus study notes and a slot for the professor's practice exam. Clean UI with light/dark themes, Lucide icons, XP/streaks, spaced-repetition, and links into the textbook.

## Run it
Open `app/index.html` in any browser. No server, no install — works offline and on phones.

> Keep the `app/` folder together. It contains: `index.html` (the app), `questions.js` (topic questions), `practice-exam.js` (past paper), `study.js` (notes), `lucide.min.js` (bundled icons, so they work offline), plus PWA files: `manifest.webmanifest`, `sw.js` (service worker), and `icon-192.png` / `icon-512.png` / `apple-touch-icon.png`.

## Sections
- **Practice** — instant feedback + explanation after each question.
- **Lightning round** — fast, double XP, combo-driven.
- **Exam simulation** — timed, answers hidden until the end, full breakdown.
- **Drill mistakes** — re-tests only the questions you've missed (saved on your device).
- **Professor's practice exam** — the real past paper as a timed mock (add the questions — see below).
- **Study notes** — key concepts, must-knows and a quick-study summary per topic, with links to the textbook chapter. No questions, just learning.
- **Progress** — topic mastery, achievements, stats.

The URL reflects the activity (`#practice`, `#study`, `#progress`…) so the browser/phone back button works. Keyboard in a quiz: `1`–`4` to answer, `Enter` for next.

## Share with the cohort (pick one)
1. **Just send the files.** Zip the `app/` folder and share it. Anyone opens `index.html`. Simplest, zero setup.
2. **GitHub Pages (free hosting, a real URL).**
   ```
   cd nlp-exam-prep
   git init && git add app && git commit -m "NLP quiz"
   gh repo create nlp-exam-prep --public --source=. --push
   # then in the repo: Settings → Pages → deploy from branch (root), point it at /app
   ```
   Or move `app/`'s contents to the repo root and enable Pages → live at `https://<you>.github.io/nlp-exam-prep/`.
3. **Netlify Drop.** Go to app.netlify.com/drop and drag the `app/` folder in. Instant public URL, no account needed to try.

## Install as a phone app (PWA)
The app is a Progressive Web App, so it can be installed to a phone/desktop home screen and run offline like a native app.

**Requirement:** it must be served over **HTTPS** (GitHub Pages or Netlify both qualify). Service workers don't run from a `file://`, so the install prompt won't appear if you just open the file — host it first (options above).

Once it's hosted, open the URL on your phone:
- **iPhone/iPad (Safari):** Share → **Add to Home Screen**.
- **Android (Chrome):** menu (⋮) → **Install app** / **Add to Home screen** (or tap the install banner).

You'll get the NLP Quest icon, a full-screen app (no browser bar), and offline access — all data is cached by the service worker (`sw.js`).

> **Updating a hosted PWA:** the service worker caches the app. After you change any file and redeploy, bump the `CACHE` version in `app/sw.js` (e.g. `nlpquest-v1` → `v2`) so installed users pick up the new version on next launch.

## Add / fix content — one build step
Source data lives in JSON; `build.py` compiles it into the app's `.js` files.
- **Topic questions:** `questions/*.json` (one file per topic) → `app/questions.js`
- **Professor's practice exam:** `questions/practice-exam.json` → `app/practice-exam.js`
- **Study notes:** `study/*.json` → `app/study.js`

A question looks like:
```json
{"id":"vec-1","question":"...","options":["A","B","C","D"],"answer":2,"explanation":"...","difficulty":"medium"}
```
`answer` is the **0-based index** of the correct option. `explanation`/`difficulty` are optional.

After editing any JSON, run:
```
python3 build.py
```

### Adding the professor's practice exam
Open `questions/practice-exam.json` and fill the `questions` array (same shape as above — `explanation` optional). Then `python3 build.py`. The "Professor's practice exam" widget will switch from "not added yet" to a runnable timed mock.

Cohort members can contribute by editing the JSON and sending it back (or via pull requests on GitHub).

## Icons
Icons are [Lucide](https://lucide.dev) (ISC licensed), vendored locally as `app/lucide.min.js` so they render offline and when shared. To update: download a newer `lucide` UMD build into that path.

## A caveat
Questions were generated from the slide text by an assistant. They're solid for drilling, but if an answer looks wrong, trust the slides/book over the quiz — and fix the JSON.
