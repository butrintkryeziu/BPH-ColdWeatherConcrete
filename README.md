# Cold-Weather Concreting – Core +23.60 m, Tower 2

Online flipbook of the CONTEST Laboratory technical report (ACI 306R-10 assessment).

- `index.html` – the flipbook viewer (static, no build step)
- `pages/` – page images rendered from the PDF at 150 dpi
- `thumbs/` – page thumbnails
- `report.pdf` – original PDF (download button)
- `vendor/page-flip.browser.js` – [StPageFlip](https://github.com/Nodlik/StPageFlip) v2.0.7 (MIT)

To update with a new PDF: replace `report.pdf`, re-render the pages
(`pdftoppm -r 150 -jpeg report.pdf pages/page` and `pdftoppm -r 24 -jpeg report.pdf thumbs/thumb`)
and set `N` in `index.html` to the new page count.
