# Course website (Quarto + GitHub Pages)

Pages: Home (hero, logistics, announcements) · Syllabus · Schedule · Assignments · Tutorials (Colab) · Resources. Same theme as the faculty site, with a link back to it in the navbar and footer.

## Publish

1. Create a GitHub repo named after the course slug (e.g. `production-ai-engineering`). It will be served at `https://YOUR-GITHUB-USERNAME.github.io/<repo-name>/`.
2. Push this folder to `main`.
3. **Settings → Pages → Source: GitHub Actions.** Each push to `main` redeploys.

## Weekly upkeep — edit only these

| What | File |
|---|---|
| Course facts (code, term, room, times, office hours, TA, links) | `_variables.yml` — used on every page |
| Title, site URL, navbar links (Canvas, Google Chat) | `_quarto.yml` |
| Weekly schedule | `schedule.yml` — one entry per week; `kind: break` greys a row |
| Assignments | `assignments/hwNN.qmd` — `date:` is the due date; they list themselves |
| Colab tutorials | `tutorials/tutorials.yml` — paste each notebook's Colab link |
| Announcements | add `announcements/YYYY-MM-DD-slug.qmd`; newest 4 show on the home page |

## New semester

Copy the repo (or make a branch for the archive), update `_variables.yml` and `schedule.yml`, clear `announcements/`, and push. Add the old offering to `courses/past.yml` on the faculty site.
