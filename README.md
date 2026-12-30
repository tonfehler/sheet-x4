# sheet-x4

Turn A4 pages into 4-up sheets. Upload one or more PDFs with A4 pages and download a new PDF in which every page is placed four times (2 × 2) on an A4 sheet. Each copy is half the size of the original, with optional cut lines.

## Features

- Upload one or more PDFs at once (click or drag & drop)
- Choose between one combined PDF or one PDF per input file
- Optional dashed cut lines
- German and English interface (switch in the top right corner)
- Runs entirely in the browser: your files are never uploaded to a server

## Usage

Open `index.html` in a browser, or serve the folder with any static web server. For example, with Caddy:

```bash
caddy file-server --root . --listen :8080
```

Then open `http://localhost:8080`.

The page loads [pdf-lib](https://pdf-lib.js.org/) from unpkg.com, so an internet connection is required.

## How it works

Each uploaded PDF is embedded page by page with pdf-lib. For every page, a new A4 page is created and the embedded page is drawn four times, scaled to half the A4 size and arranged in a 2 × 2 grid.

## Files

- `index.html`: the complete web app (HTML, CSS and JavaScript in one file)
- `README.md`: this documentation

## Copyright

Copyright 2026 · [https://github.com/tonfehler](https://github.com/tonfehler)
