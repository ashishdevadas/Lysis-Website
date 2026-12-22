# lysis-website

Public website for Lysis (company in formation). Static site: `index.html` + `assets/`.

Rules
- Never put engineering data here: no drawings, STEP/STL/meshes, detailed tables, supplier data. The engine repo stays separate and private.
- Every engine value is labelled simulated or predicted until the first stand run.
- Commits authored by the founders only.

Deploy: Netlify, connected to this repo (every push to `main` updates the site).

Unlisted mode (22 Dec 2026): `robots.txt`, the `noindex` meta tag and `_headers` keep search engines out; the site is reachable only by its link.
Remove all three when the founders decide to be found by search.
