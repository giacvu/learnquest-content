# LearnQuest content

Questions for the Leia Super Smart app, served with GitHub Pages.
Only questions live here: no app code, no keys, no personal data.

The app has its own questions built in. A grown-up can turn on **"Load questions from GitHub"**
in the Grown-up area. The app then downloads these files and **merges** them with the built-in questions:

- A story with the same `id`, or a quiz question with the same `prompt`, as a built-in one **replaces** the built-in one.
  Use this to fix a mistake without an app update.
- Everything else is **added**.
- Math questions are added to the questions the app already makes by itself, about 3 in 10 in a quest.

The app checks every question and quietly drops any that are wrong, so one typo never breaks a file.
Each file is separate: if one is missing or broken the others still load.

## Files (`v1/`)

### `math.json` (fixed math questions)

```json
{ "version": 1, "questions": [
  { "skill": "fractions", "prompt": "What is 1/4 of 20?", "answer": 5, "wrong": [4, 10, 16],
    "why": "20 split into 4 equal groups is 5 in each group." } ] }
```

- `skill` (optional) is one of: `place-value`, `rounding`, `add-sub`, `fractions`, `time-money`, `perimeter-area`,
  `word-problems`, `missing-factor`, `div-facts`, `mult-easy`, `mult-mid`, `mult-hard`, `arrays`.
  It decides which Math Mountain topic uses the question. No `skill` means a word problem.
- `answer` and the 3 `wrong` numbers are whole numbers from 0 to 99999, all different.
- Do not use 1, 2 or 3 times tables: the app starts at 4.
- Put the unit in the prompt (for example "in cm"). The answer is just a number.

### `booster.json` (Hot Potato quiz questions)

```json
{ "version": 1, "questions": [
  { "prompt": "Which planet is known as the Red Planet?",
    "choices": ["Mars", "Venus", "Jupiter"],
    "why": "Mars looks red because its soil has a lot of rust in it." } ] }
```

The FIRST choice must be the right one. The app shuffles them.

### `reading.json` (a story with questions)

```json
{ "version": 1, "passages": [
  { "id": "unique-id", "title": "Title", "emoji": "🪁", "isMystery": false, "text": "The story...",
    "questions": [
      { "skill": "detail", "prompt": "Question?", "choices": ["Right", "Wrong", "Wrong"], "answer": 0,
        "explanation": "A kind sentence that points back to the story." } ] } ] }
```

- `skill` is one of: `main-idea`, `detail`, `inference`, `vocabulary`, `sequence`
- `answer` is the position of the right choice: 0, 1 or 2
- Exactly 3 different choices per question, 1 to 12 questions per story
- Limits: story text up to 4000 characters, whole file under 2 MB

## Where the app reads from

`https://giacvu.github.io/learnquest-content/v1/reading.json`, `.../booster.json` and `.../math.json`
(GitHub Pages must be on: Settings, Pages, Deploy from branch `main`, folder `/ (root)`).
The app refreshes at most every 12 hours, or when a grown-up taps "Update now".
