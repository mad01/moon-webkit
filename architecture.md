# architecture moon-webkit

## Overview

moon-webkit is a library in two halves. TypeScript, CSS and theme files under
`src/` compile to six files in `dist/`. The Go package `webkit`, at the repo
root, embeds those six files and serves them under `/webkit/`. A consumer
imports the Go half and never runs the TypeScript build.

There is no binary and no background process. The Go side is one
`http.Handler` and a parsed theme collection. The rest runs in the browser.

## Structure

```
moon-webkit/
  embed.go              embeds dist/; Handler, Mount, FS, BootScript, NoCacheHTML
  themes.go             Themes, Roles, IsRole, parsed from dist/themes.json
  *_test.go             the served assets, the token values, the palette and its contrast
  build.mjs             the build: src/ to dist/, with esbuild
  src/
    webkit.ts           the custom elements, the theme API, the version poll, the site picker
    webkit.css          the component rules; they read palette roles only
    themes/*.json       one theme family per file
    themes.mjs          validates the families, derives the roles, emits CSS and JSON
    themes.html, themes-page.ts   the palette picker page
    boot.snippet.js     the script that applies stored settings before first paint
    read-aloud.ts, sentences.ts, prepare.ts   <wk-read-aloud>
    settings-sync.ts    settings that follow the reader between .this hosts
    format.ts, url-state.ts, render.ts        helpers on the Webkit global
  dist/                 the committed build output the Go package embeds
  test/                 node tests; test/dom/ renders the elements in happy-dom
  examples/gallery.html every component on one page
  Dockerfile.build      the container build behind make build and make test
```

The Go code imports the standard library only.

## Data flow

Build: `npm run build` typechecks with `tsc`, then `build.mjs` reads every
family in `src/themes/`. It derives the full role set, writes a palette block
per variant at the top of `dist/webkit.css`, and writes the collection to
`dist/themes.json`. esbuild bundles `webkit.ts` into one script with the global
`Webkit`. The boot snippet and the themes page get the same family list, so
every file agrees on which palettes exist.

Start of a consumer: at package init the Go side hashes the embedded `dist/`
bytes and parses `themes.json`. A missing or broken file panics there, because
it can only be a build defect.

Page load: `/webkit/boot.js` runs first, in `<head>`. It reads the stored
theme, palette and font size and sets them on `<html>` before first paint.
`webkit.css` styles the page. `webkit.js` registers the elements and fills in
the header's controls.

Theme change: a control or the themes page writes `localStorage`, updates
`<html>`, and fires `wk-themechange` on `document`. A page with a graph or a
chart listens and recolors it. Other tabs of the same origin follow through the
`storage` event.

Redeploy: `webkit.js` asks `/webkit/version` every 5 seconds or so. When the
hash changes, it reloads the page. The same hash is the `ETag` on every asset,
so the reload fetches the new files.

## Storage

The Go side stores nothing. In the browser, `localStorage` holds the reader's
settings per origin: `webkit-theme`, `webkit-palette-light`,
`webkit-palette-dark`, `webkit-font`, `webkit-size`, `webkit-fixation`,
`webkit-audio` and `webkit-ra-speed`.

On a hostname that ends in `.this`, the first six also sync with a document that
[d-man](https://github.com/mad01/d-man) serves at `/__this/settings.json`.
Anywhere else no settings request is sent. The rules are in
[`docs/components.md`](docs/components.md#theming).

## Interfaces

Consumers in other repos rely on all of these, so a change to one is a breaking
change:

- **Go**: import path `github.com/mad01/moon-webkit`, package `webkit`:
  `Mount`, `Handler`, `FS`, `BootScript`, `NoCacheHTML`, `Themes`, `Roles`,
  `IsRole`, and the types `Theme` and `Variant`.
- **HTTP**: `GET /webkit/<file>` for each file in `dist/`, plus
  `/webkit/themes` (the picker page) and `/webkit/version` (module path and
  asset hash).
- **HTML and CSS**: the `wk-` elements with their attributes, the palette roles
  and the `--wk-` tokens.
- **JavaScript**: the `Webkit` global and the `wk-themechange` event.

The kit calls out to four things, all optional: `/webkit/version` on its own
host, d-man's `/__this/sites.json` for the site picker and
`/__this/settings.json` for synced settings, and a speech service for
`<wk-read-aloud>` (default `http://speak.this`). When the page's own host has no
site list, the picker asks `http://present.this/__this/sites.json` instead, a
cross-origin request. When a service doesn't answer, its feature goes quiet and
the page still works.

Consumers serve data as JSON and render it in the browser. The decision behind
that, and behind the helpers this kit ships for it, is
[thismoon ADR-0005](https://github.com/mad01/thismoon/blob/main/docs/adr/0005-webkit-client-side-rendering.md).
