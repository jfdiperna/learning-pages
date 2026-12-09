# Learning pages

Small HTML pages for learning English. They share one stylesheet and need no build step.

## Pages

| Page | Folder | What it does |
| --- | --- | --- |
| Phrasal verbs | `phrasal-verbs/` | 247 common phrasal verbs: flashcards, a 10-question quiz, a searchable list, and grammar notes on separable and inseparable verbs. |
| Irregular verbs | `irregular-verbs/` | 140 irregular verbs: see what each one means, type the past simple and past participle from the base form, review the ones you got wrong, and a list you can search and group by pattern (A-A-A, A-B-B, A-B-A, A-B-C). |

## Structure

```
index.html                 Landing page that links to every page
assets/site.css            Shared styles: colours, header and tabs, cards, side panel, lists, footer
phrasal-verbs/index.html   Phrasal verb trainer
irregular-verbs/index.html Irregular verb trainer
```

## Add a new page

1. Make a folder, for example `modal-verbs/`, with an `index.html` inside.
   Each page must start with `<!doctype html>`, a `<meta charset="utf-8">` and a
   viewport meta tag.
2. Link the fonts and `../assets/site.css`, then copy the shared structure from an
   existing page: header band (`← Learning pages` link, `h1`, `.sub`, `nav` tabs),
   a `.grid` with the main `.card` and the `.panel` ("Your deck"), an
   "All verbs" tab with `.tools` and `.list`/`.item` rows, and the footer.
   Put only the CSS for the page's own widgets in its `<style>` block.
3. Name `localStorage` keys with a short page prefix, for example `pv-known`, `iv-progress`.
4. Add a card for it in the root `index.html`.
5. Commit and push.

## Notes

- Progress (known cards, best quiz score) is saved in each visitor's own browser
  with `localStorage`.
- Fonts load from Google Fonts. Shared styles are in `assets/site.css`; each page keeps its data and script inside its own HTML file.
