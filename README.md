# Sicilian villa — landing page

A one-page website for a luxury villa in Sicily, with an inquiry form at the bottom.
Plain HTML and CSS: no build step, no dependencies.

> **Prototype.** This is a work-in-progress preview, not the villa's live site. Pages carry a `noindex` tag, so search engines skip them.

## Preview

The site is published with GitHub Pages from `main` (repo root). The URL is under **Settings → Pages**. To show it on the repo's front page as well, tick "Use your GitHub Pages website" in the About box.

Every push to `main` republishes the site in about a minute.

## Run locally

Open `index.html` in a browser, or serve the folder, which is closer to how Pages behaves:

```bash
python3 -m http.server 8000 --bind 127.0.0.1
```

Then open http://localhost:8000/. `--bind 127.0.0.1` keeps the server off your local network.

On GitHub Pages the site lives under `/sicilian-villa/`, so every link must be relative: `img/hero.jpg`, not `/img/hero.jpg`. A root-relative link works locally but breaks there.

## Layout (planned)

| Path | Contents |
| --- | --- |
| `index.html` | the page |
| `css/` | styles |
| `img/` | web-sized photos only; the originals stay outside git |
| `fonts/` | self-hosted web fonts, if any (no Google Fonts CDN) |
| `.nojekyll` | tells Pages to serve the files as they are, without Jekyll |

## Contact form

Not wired up yet. GitHub Pages only serves static files, so the form will post to an external endpoint. The options are listed in [CLAUDE.md](CLAUDE.md#contact-form-open).

## Decisions and open questions

See [CLAUDE.md](CLAUDE.md): what has been decided (with dates), the conventions, what was set aside and why, and what is still open.

## Rights

All rights reserved: this repository has no open-source license (see [LICENSE](LICENSE)). Please don't reuse the photos or texts.
