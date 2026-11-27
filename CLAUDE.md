# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A browser-only PDF/image **imposition** tool for print shops (Lithuanian UI with an EN switch), served as a static site on GitHub Pages at `spauda.online` (see `CNAME`). There is no build step, no package.json, no bundler and no test suite: the files are served as-is.

## Two versions side by side — important

- **Root (`index.html`, `script.js`, `styles.css`, `worker.js`)** is the old stable v2.0, kept intentionally frozen so the live site stays as users know it. Do not modify it unless the user explicitly asks.
- **`beta/`** is the actively developed version (v2.1 beta), live at `spauda.online/beta/`. All new work goes here.

Pushing to `main` deploys immediately, so commit/push only when the user asks.

## Running locally

Serve the repo root over HTTP (a Worker can't load from `file://`), e.g.:

```
python -m http.server 8000
```

then open `http://localhost:8000/beta/`. For the in-app browser preview, a `.claude/launch.json` with such a server can be created temporarily — don't commit it.

There are no automated tests. Imposition logic has been verified by loading `beta/worker.js` in Node with `pdf-lib` installed (strip the `importScripts(...)` line, evaluate the file with a fake `self`, call `self.onmessage({data:{files, params}})` and collect posted messages), then rendering the output PDFs (e.g. with PyMuPDF) to check page order and placement.

## Architecture

**UI thread (`beta/script.js`)** — reads all settings controls, builds a `params` object and posts `{files, params}` to the worker (file buffers are transferred). Rendering is debounced (~250 ms) and guarded by a sequence counter so stale results are dropped. UI conventions:
- i18n: `I18N` dictionaries (lt/en) applied via `data-i18n`, `data-i18n-title`, `data-i18n-label` attributes.
- Conditional visibility: `data-show-if` / `data-hide-if` on elements, syntax `id`, `id=value`, `id^=prefix`, `|` = OR; evaluated in `refreshUi()`. Prefer this over ad-hoc show/hide code.
- Settings are auto-collected from controls by element id (`readSettings`/`writeSettings`); presets and last state live in `localStorage` (`impo:presets`, `impo:last`, `impo:lang`, `theme`) behind a try/catch wrapper.
- Worker replies by `msg.type`: `progress`, `boxDetection`, `fileInfo`, `layout` (cols/rows/perSheet/sheets/usage for the info panel), `success` (`pdfBytes`, `fileName`), `error` (shown as a toast).

**Worker (`beta/worker.js`)** — does all PDF work with **pdf-lib pinned to 1.17.1** (`importScripts` from unpkg; keep it pinned). One `onmessage` handler:
1. Loads PDFs/images; detects TrimBox/BleedBox and bleed on all four sides; reads real image DPI from JPEG/PNG headers.
2. Derives the imposition `type` from `params.profileSelection` (`bc`, `cutstack`, `perfect`, `booklet`, `signatures`, `auto`). `booklet`/`signatures` share the folded-spread path (`isBooklet`); `perfect` is cut-and-stack with forced duplex.
3. Computes the grid (cols×rows, optional 90° rotation via `rotateMode`) inside the usable sheet area = sheet minus margin minus mark reserve.
4. Places pages: embedded with `embedPages` clipped to trim + bleed; rotation through `rotatePoint`. Duplex backs mirror columns (`flipEdge: lr`) or rows + 180° (`tumble`). Booklet spreads are clipped at the spine and shifted by creep per sheet.
5. Draws crop marks/fold marks in **registration CMYK** and slug/numbering in **pure K** — keep print colours CMYK, not RGB.

Standard PDF fonts are WinAnsi-only, so any user/file text drawn on the sheet must go through `winAnsiSafe()`. User-facing worker strings live in the `MESSAGES` (lt/en) table selected by `params.lang`.

When adding a setting: add the control to `beta/index.html` (with i18n keys in both languages), pass it in the `params` built in `beta/script.js`, and read it in `beta/worker.js`.
