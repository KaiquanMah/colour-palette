# Colour Palette

A fast, private, ad-free colour blending tool. Pick two colours, choose the
number of steps, and export the palette to CSS, SCSS, Tailwind, JSON, SVG or
plain text.

The whole palette lives in the URL, so copying the address bar shares it
exactly. There is no backend, no account, no analytics, no cookies and no
third-party request of any kind — the site's Content-Security-Policy sets
`connect-src 'self'`, which makes that a browser-enforced guarantee rather
than a promise.

## What is in this repository

This repository holds the **built site only** — `index.html` and the hashed
asset files. The source code is kept in a private repository and is not
published here.

The site is a static bundle: it is rebuilt from source and committed on each
release, so there is no build step, no dependency install and no workflow
required to serve it. GitHub Pages serves the `main` branch from the root.

## Copyright

Copyright © 2027 Kaiquan Mah. All rights reserved.

The two-colour blend concept originates from
[Eric Meyer's Color Blender](https://meyerweb.com/eric/tools/color-blend)
(2003). This implementation is original and written from scratch.
