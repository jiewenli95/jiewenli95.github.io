# jiewenli95.github.io

The home page of the user site at `https://jiewenli95.github.io/`. Plain static HTML and CSS, with no build step.

This repo serves only the root (`/`) and the 404 page. Everything under `/work/` is published by a separate repo, so the "See my work" link and the featured project links resolve only once that site is live.

## Files

- `index.html`: the home page.
- `styles.css`: all styles. Light and dark mode follow the visitor's system setting through `prefers-color-scheme`.
- `404.html`: the page GitHub Pages shows for a missing path. It links home.
- `fonts/`: Spectral and Inter, self-hosted so the page makes no third-party requests. Both are under the SIL Open Font License; the licence texts sit beside them.
- `favicon.svg`: the plumb-bob icon.
- `.nojekyll`: tells GitHub Pages to serve the files as they are.

## Editing the links

- **LinkedIn:** in `index.html`, find the comment `CONFIG: LinkedIn profile URL` and replace `REPLACE-ME` in the link below it with your profile slug. It's the only place the URL appears.
- **CV:** **TODO: add `cv.pdf` at the repo root.** The home page links to `/cv.pdf`, and that link returns a 404 until the file is committed. To replace the CV later, overwrite the same file name.

## Previewing

Serve the folder from its root, because the links are root-relative:

```sh
python3 -m http.server 8000
```

Then open `http://localhost:8000/`. Links into `/work/` 404 locally, as that section comes from the other repo.

## Changes

Every change goes through a pull request into `main`. GitHub Pages publishes `main` once it's merged.
