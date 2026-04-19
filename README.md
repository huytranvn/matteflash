# Matteflash

Flashcards for math terminology in **English · Svenska · Tiếng Việt**, built for
preparing for math exams in Sweden (gymnasium Ma1–Ma5, högskoleprovet, university).

▶ **Live app:** https://huytranvn.github.io/matteflash/

## Features

- Pick any source/target language — 6 directions available
- Filter by topic (numbers, algebra, geometry, trig, calculus, stats, sets, exam phrases)
- Self-graded flip cards with "known / review again" tracking
- Progress saved locally (per-device, no account)
- Keyboard shortcuts: `Space` flip · `→` / `1` known · `←` previous · `2` review · `S` shuffle
- Works offline once loaded, zero dependencies

## Run locally

Just open `index.html` in a browser. There is no build step.

```sh
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Data

Terms live in [`data.js`](./data.js) as a flat `{topic, en, sv, vi}` array.
Source: a Vietnamese-authored PDF glossary (`Tu_dien_toan_EN_SV_VI.pdf`).
