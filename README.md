# Cold-Weather Concreting – Core +23.60 m, Tower 2

Online flipbook of the CONTEST Laboratory technical report (ACI 306R-10 assessment).

- `index.html` – the flipbook viewer (static, no build step)
- `pages/en`, `pages/sq` – English and Albanian page images rendered from the PDFs at 150 dpi
- `thumbs/en`, `thumbs/sq` – page thumbnails
- `vendor/page-flip.browser.js` – [StPageFlip](https://github.com/Nodlik/StPageFlip) v2.0.7 (MIT)

The viewer has an EN | SQ language switch (also `?lang=en` / `?lang=sq` in the link) and a
synthesised page-turn sound with a mute button. The PDFs themselves are not published.

To update with a new PDF, re-render the pages for each language, e.g.
`pdftoppm -r 150 -jpeg report-sq.pdf pages/sq/page` and `pdftoppm -r 24 -jpeg report-sq.pdf thumbs/sq/thumb`.
and set `N` in `index.html` to the new page count.
