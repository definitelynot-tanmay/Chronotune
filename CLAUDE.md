# Project: Chronotune
Interactive atlas of music history: spin a globe, pick a place and a decade, listen to real recordings and read sourced notes. (Formerly Periodify; the local folder keeps the old name.)

## Tech Stack
- Plain HTML, CSS and JavaScript (browser ES modules). No framework, no build step, no package manager.
- three.js, vendored in `assets/globe/vendor/`. Other browser libraries come from the import map in `index.html` or a CDN.
- Python 3.12, standard library only, for the data tools and tests.
- Hosted on GitHub Pages from `main`: https://definitelynot-tanmay.github.io/Chronotune/

## Commands
- Dev: `python -m http.server 4174` (launch config `chronotune`), then open http://localhost:4174
- Tests: `python -m unittest discover tests` (takes about a second; run it after every data change)
- Single test: `python -m unittest discover tests -k test_no_song_appears_twice`
- JavaScript syntax: `node --check app.js` (CI also checks `audio.js`, `globe.js`, `reveal.js`, `threshold.js`)
- Add songs to a place: `python tools/add-country.py --new <slug>`
- Rebuild notes: `python tools/build-notes.py`

## Architecture & Map
- `index.html`, `styles.css`: the page; design tokens and all styling
- `404.html`: the "page not found" page; its links must be absolute (`/Chronotune/...`)
- `app.js`: state, atlas, carousel, listening room, comparison, search, saved items, player. `FEATURED` lists the places.
- `audio.js`: audio controller
- `threshold.js`: the scroll-driven opening. `reveal.js`: section fade-ins
- `assets/globe/globe.js`: the Earth used by the site (the root `globe.js` is a separate standalone version)
- `data/songs.json`, `data/notes.json`: the data the page loads
- `tools/countries/<slug>.json`: song picks per place; `tools/`: scripts that build the data
- `tests/test_data.py`: data and page checks, also run by `.github/workflows/checks.yml`

## Conventions
- A song belongs in a decade only if its catalogue release date falls inside it. Reject dates that are plainly wrong, and re-recordings listed under the original year.
- Internet Archive recordings must be dated before 1926.
- Every note cites the article it was written from. If nothing passes the checks, leave the gap.
- Edit notes in `tools/build-notes.py`, never in `data/notes.json`; CI fails if they differ.
- Apple's search API allows about 20 requests a minute. Set `CHRONOTUNE_CACHE` to a folder outside the repo to reuse answers.
- Use a generic User-Agent for outside requests. No personal details.
- One commit per finished piece of work.

## Do Not
- Do not push without the user's OK: a push to `main` publishes the live site. Fetch first, never force-push.
- Do not invent songs, dates, artwork or facts.
- Do not add a framework, build step or package manager.
- Do not commit secrets or API keys. The project uses none.
- Do not run `tools/add-country.py` without `--new` on a place that already has songs: it rebuilds that place's list.
- Do not run `tools/resolve-songs.py` casually: a full rebuild can lose hand-checked songs.
- Do not edit `assets/globe/vendor/` or the old `radiooo-assets/`.
- Do not use copyrighted artwork without permission.

## Deep Docs (Read ONLY when relevant)
- Data pipeline and page sections: `README.md`
- Visual design system: `design.md`
- Product purpose and audience: `PRODUCT.md`
