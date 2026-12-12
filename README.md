# C1 HTML + CSS — web basics coursework (Domein C Level 1)

Codecademy-style HTML/CSS exercises plus a personal site:

- `HTML\` — numbered lessons (00–26): comments, lists, tables, links,
  images, forms, inputs, sub/sup, title/alt, audio/video, iframes
- `CSS\` — numbered lessons (01–13): selectors, classes/ID, inheritance,
  fonts, backgrounds, inline/external stylesheets; `EE\site.html` and the
  `index.html` internship report
- `HTML Website\` — the personal site (Home, Over Mij, Hobbies, Motivatie,
  Youtube, Favorieten, CV) with `style.css` / `style1.css`

## What the assignment was

Domein C Level 1 (HTML/CSS prerequisite for everything after): numbered
Codecademy-style lessons — `HTML\` 00–26 (comments/whitespace, lists,
tables, links, images, forms and inputs, media elements, iframes) and
`CSS\` 01–13 (selectors, classes/ID, inheritance, fonts, backgrounds,
external/inline stylesheets) — ending in a personal website in
`HTML Website\` (Home, Over Mij, Hobbies, Motivatie, Youtube,
Favorieten, CV) styled by the stylesheets built across the lessons.

## Stack after modernization

- Static HTML5 + CSS (no build step, no JavaScript framework)
- All pages: `<!DOCTYPE html>`, `lang`, UTF-8 charset, responsive
  viewport meta, and a real `<title>`; deprecated `<center>` replaced by a
  `.center` CSS utility class; invalid CSS in `style1.css` fixed
  (`linear-gradient(red, blue)`, `font-weight`)

## Run

```powershell
php -S 127.0.0.1:8001 -t .
```

No server needed — this is pure static HTML/CSS. Just open the file in
your browser, e.g. `HTML Website\Home.html` or any lesson page in
`HTML\` / `CSS\`. (A static server such as `php -S 127.0.0.1:8001 -t .`
or `python -m http.server 8001` works too, but is optional.)

## Verify

Pages serve HTTP 200; no `<center>` tags remain. Some `Hobbies.html`
images point at a `../content/images/website/` folder that isn't in this
project and will 404 — the images that ship in `HTML Website\` work.
