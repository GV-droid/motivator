# Agent Instructions

## Project Overview

This is a small static web project for a motivational daily discipline page. The app currently lives in a single file:

- `index.html`: HTML, CSS, and JavaScript for the full page.

There is no package manager, build step, framework, or test suite in this directory.

## Working Guidelines

- Keep changes focused and avoid introducing tooling unless the task clearly needs it.
- Prefer editing `index.html` directly for layout, styling, and behavior changes.
- Preserve the static-file workflow: the page should continue to work by opening `index.html` in a browser.
- Use plain HTML, CSS, and JavaScript unless a requested feature justifies adding dependencies.
- Keep styles responsive across mobile and desktop viewports.
- Avoid unrelated rewrites or broad refactors when making small visual or copy changes.

## Verification

For simple edits, inspect the changed file and, when practical, open `index.html` in a browser.

If a local server is needed for browser testing, run one from the project root, for example:

```sh
python3 -m http.server 8000
```

Then visit `http://localhost:8000/`.
