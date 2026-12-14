# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

Personal portfolio for a Linux sysadmin, built with **Hugo (extended)** and the **Blowfish** theme. Site content and UI text are in **Spanish** (`defaultContentLanguage = "es"`, single language). Deployed to GitHub Pages at `https://alejandro-sysadmin.github.io/portfolio/`.

## Commands

```bash
git submodule update --init --recursive   # theme lives in a submodule (themes/blowfish)
hugo server -D                            # local dev server with drafts, live reload
hugo --minify                             # production build into ./public (same as CI)
hugo new content/blog/<slug>/index.md     # new page from archetypes/default.md (draft = true)
```

There are no tests or linters; a successful `hugo --minify` build is the check.

## Deployment

`.github/workflows/hugo.yaml` builds and deploys on every push to `main`. Hugo extended is pinned via the `HUGO_VERSION` env var in the workflow; keep it in sync with the local `hugo version`. Pushing to `main` publishes immediately.

## Architecture

- **Config** is split under `config/_default/` (not a root `hugo.toml`): `hugo.toml` (baseURL, theme), `params.toml` (Blowfish options: forced dark mode, theme toggle and search disabled, `profile` homepage layout, author block/links), `menus.es.toml` (top menu — entries are styled as shell paths like `./certificados`, `/var/log/blog`), `markup.toml` (`goldmark.renderer.unsafe = true`, so raw HTML in Markdown is rendered).
- **Theme customisation** is done without touching `themes/blowfish`: `assets/css/custom.css` (Blowfish auto-loads it) overrides list thumbnails to a transparent 80×80 logo layout. `layouts/` exists for overrides but is currently empty. Never edit files inside the submodule.
- **Content sections**:
  - `content/certificados/<cert>/index.md` — page bundles. `_index.md` cascades `type: article` and hides date/author. Each bundle has `featured.png` (logo, used as list thumbnail via `featureImage`) and `<cert>-1.png` (certificate image). Cert pages hide the theme's `#single_header` with an inline `<style>` and render their own logo+title header in raw HTML, followed by a status/dates/credential-ID/verification-link bullet list — copy an existing cert (e.g. `rhcsa/index.md`) when adding a new one.
  - `content/blog/` — currently only `_index.md`.
- **`static/`** holds favicons (multi-resolution set + `apple-touch-icon.png`). The author image `img/avatar.png` (referenced from `params.toml`) exists both in `static/img/` and `assets/img/`; the theme loads it with `resources.Get`, so the **`assets/` copy is the one actually rendered** — update both.
- **`_recursos_raw/`** holds source PDFs of certificates; it is not part of the Hugo build (images in the cert bundles are derived from these).

## Conventions

- Commit messages are in Spanish with a type prefix, e.g. `Fix: ...`, `UI: ...`, `UI Fix: ...`.
- The repo is edited from WSL; `*:Zone.Identifier` files are Windows download artefacts and should not be added.
