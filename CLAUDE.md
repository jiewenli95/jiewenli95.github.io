# jiewenli95.github.io

## Identity
The hand-written home page at `https://jiewenli95.github.io/`: plain HTML and CSS with no build step. This repo serves only `/` and the 404 page. Everything under `/work/` is published by a separate repo, so links into `/work/` are fine to keep even though nothing here serves them. The files and how to edit the links are in [README.md](README.md).

## Commands
- `python3 -m http.server 8000`: preview at `http://localhost:8000/`. Links are root-relative, so serve the repo root.

## Conventions
- This repo and its site are public, and GitHub Pages serves every committed file, this one included. Never commit secrets, employer or client names, home-directory paths, or links to private repos.
- Never add a top-level folder named after another Pages site, such as `work/`: that path belongs to the other repo.
- Fonts are self-hosted, so the page makes no third-party requests. Don't add CDN links, analytics or trackers.
- Light and dark mode both come from `prefers-color-scheme` in `styles.css`. Check both after a style change.
- Every change goes on a `<type>/<description>` branch and through a pull request, merged only after the owner approves. Pages publishes `main` once it's merged.

## Gotchas
- The LinkedIn link is still a placeholder: see the `CONFIG` comment in `index.html`.
- `/cv.pdf` 404s until that file is committed at the repo root.
