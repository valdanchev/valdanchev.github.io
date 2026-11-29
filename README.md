# valdanchev.github.io — Quarto source

Personal academic website of Valentin Danchev, built with [Quarto](https://quarto.org).

## Editing

| What | Where |
|---|---|
| Bio, interests, education | `index.qmd` |
| Publications | `publications.yml` (one entry per paper; newest first by `date`) |
| News | `news.yml` (homepage shows the five newest) |
| Talks | `talks.yml` |
| Teaching | `teaching.qmd` |
| Contact | `contact.qmd` |
| Look and feel | `styles.scss` (light), `styles-dark.scss` (dark) |

Preview locally with `quarto preview`; build with `quarto render` (output in `_site/`, not committed).

Old Hugo URLs (`/publication/...`, `/talk/...`, `/courses/...`, `/news/`) redirect to the new pages via `aliases:` in each page.

## Deploying

`.github/workflows/publish.yml` renders the site and deploys it to GitHub Pages on every push to `master`.
One-time setup when switching from the old Hugo site: in the repository's Settings → Pages, set Source to **GitHub Actions**.
