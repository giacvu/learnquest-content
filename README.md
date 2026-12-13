# LearnQuest content

Optional extra questions for the Leia Super Smart app, served with GitHub Pages.
Only questions live here: no app code, no keys, no personal data.

The app already has its own questions built in. A grown-up can turn on
"Load extra questions from the internet" in the Grown-up area, and the app then
**adds** whatever is in these files. Put only NEW questions here. A story with the same
`id`, or a quiz question with the same `prompt`, as one built into the app is skipped.

The app checks every question and quietly drops any that are wrong, so one typo never breaks a file.

## Files (`v1/`)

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

`https://giacvu.github.io/learnquest-content/v1/booster.json` and `.../reading.json`
(GitHub Pages must be turned on for this repo: Settings, Pages, Deploy from branch `main`, folder `/ (root)`).
