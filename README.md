# yang-yihang.github.io

Source for my personal site: **https://yang-yihang.github.io/**

A single static page served by GitHub Pages from `main`. There is no build step; anything pushed to `main` is live within a minute or so.

## Layout

```
index.html              the page
favicon.ico             tab icon (kept at the root, where browsers look for it)
assets/
  css/site.css          all styles
  img/                  images the page shows
  icons/                PNG tab and home-screen icons
design/                 full-size originals, not loaded by the page
```

New images go in `assets/img/`; keep their full-size originals in `design/`.

## Preview locally

```sh
python3 -m http.server 4000
```

then open http://localhost:4000.
