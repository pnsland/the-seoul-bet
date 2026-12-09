# The Seoul Bet — official book site

Official author and title page for **The Seoul Bet: Billionaire Siblings, $20 Thrills**
(Complete Season One · Episodes 1–8) by **Daniel Bach** (pen name of Park Nae Suk).

Served with GitHub Pages: **https://pnsland.github.io/the-seoul-bet/**

| File | Purpose |
| --- | --- |
| `index.html` | Landing page: the book, publication details, episode guide, opening sample, Season Two, Korean summary |
| `sample.html` | Full Episode One (“The Penthouse Bet”) — reading sample |
| `verification.html` | Authorship, pen-name and rights verification (case `9-5551000041623`, book `GGKEY:0YA7ADZGRR1`) |
| `styles.css` | Shared editorial stylesheet |
| `assets/cover.jpg` | Cover art (900×1440, from the 1600×2560 print master) |

## Editing

The site is plain static HTML — no build step. The episode list in `index.html`
(`section#episodes`) and the Season Two list (`section#season-two`) are the places
that change as the series continues.

Text of the sample comes from `work/kdp_novel/season1_ch01_en.md`; if the manuscript
is revised, regenerate `fragments/episode1.html` and paste it into `sample.html`.

## Copyright

© 2026 Daniel Bach (Park Nae Suk). All rights reserved. The reading sample may not be
reproduced or redistributed without permission.
