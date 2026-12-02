# Learning pages

Small, self-contained HTML pages for learning English.

## Pages

| Page | Folder | What it does |
| --- | --- | --- |
| Phrasal verbs | `phrasal-verbs/` | 230+ common phrasal verbs: flashcards, a 10-question quiz, a searchable list, and grammar notes on separable and inseparable verbs. |

## Structure

```
index.html               Landing page that links to every page
phrasal-verbs/index.html Phrasal verb trainer
```

## Add a new page

1. Make a folder, for example `irregular-verbs/`, with an `index.html` inside.
   Each page must start with `<!doctype html>`, a `<meta charset="utf-8">` and a
   viewport meta tag.
2. Add a card for it in the root `index.html`.
3. Commit and push.

## Notes

- Progress (known cards, best quiz score) is saved in each visitor's own browser
  with `localStorage`.
- Fonts load from Google Fonts. Everything else is inside each HTML file.
