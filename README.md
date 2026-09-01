# Pray the Land

[![Validate site](https://github.com/amitaielon-max/pray-the-land/actions/workflows/validate.yml/badge.svg)](https://github.com/amitaielon-max/pray-the-land/actions/workflows/validate.yml)

The public companion repository for Pray the Land: selected pages, film-publishing tools, and Scripture storytelling from Havat HaChaim in Israel's Golan Heights.

[Visit Pray the Land](https://pray-the-land-golan.netlify.app)

![Pray the Land — Films from the Land](assets/og-films.png)

## About the project

Pray the Land connects a worldwide wall of watchmen with the places where the biblical story unfolded. This repository holds selected public pages and reusable film, letter, and book tooling. The current production website is maintained separately and is linked above.

## How it is built

The project is intentionally lightweight: static HTML, CSS, JavaScript, and images. Film metadata lives in `data/films.json`; a small Node.js generator keeps the film index and individual share pages consistent. The included Netlify configuration can build and publish this static companion project, but this repository is not the production source of record.

## Local preview

```sh
npm run build:films
python3 -m http.server 8000
```

Then open `http://localhost:8000`.

## Adding a film

Edit `data/films.json` and add one entry:

```json
{
  "num": "II",
  "slug": "short-name-of-the-film",
  "title": "The Film Title",
  "place": "Where it was filmed",
  "youtube_id": "the id after watch?v= on YouTube",
  "desc": "Description line one.\nDescription line two.",
  "date": "2026-07-09"
}
```

Run `npm run build:films` after editing. It regenerates the film cards on `films.html` (newest first) and writes a share page at `/f/<slug>.html` for every film. The automated repository check confirms those generated pages stay current.

Video is never hosted in this repository. Films are unlisted YouTube embeds.

## Writing the letter for a film

```sh
npm run letter -- <slug>
```

This writes `letters-out/<slug>.letter.txt` and `letters-out/<slug>.letter.html`, a paste-ready email pair for that film. Fill in the opening lines before sending. The generated `letters-out/` directory is ignored and never deployed.

A film entry may optionally include `verse`, `verse_ref`, and `verse_heb`; the generated letter will then use that Scripture in its highlighted panel.
