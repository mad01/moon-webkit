# why moon-webkit

## The problem

A handful of small Go web tools run side by side on one machine. Each has a few
pages: a list, a detail view, some filters. Without a shared kit, every tool
grows its own header, its own dark mode and its own idea of a card. The same
helpers get written again in each one, and a fix in one never reaches the rest.

The reader pays for that too. A theme or a font size picked in one tool means
nothing in the next.

## Why its own repo

The kit started as a folder in the
[thismoon](https://github.com/mad01/thismoon) monorepo, next to the services
that use it. Then a consumer moved to a repo of its own:
[csl](https://github.com/mad01/code-search-local). It had to depend on the whole
monorepo to get one stylesheet and one script.

Here the kit has its own version. A consumer pins `vX.Y.Z`, reads what changed,
and upgrades when it suits.

## Why this shape

- **A Go package, not an npm package.** The consumers are Go binaries. They
  import the kit, mount one route, and the assets are inside the binary.
- **`dist/` is committed.** A consumer builds with the Go toolchain alone. Only
  a change to the kit itself needs node, and CI checks that `dist/` matches its
  sources.
- **Web components in light DOM.** A page writes `<wk-card>` in plain HTML, with
  no framework. With no Shadow DOM, the palette variables and the page's own
  CSS reach everything.
- **Mostly CSS.** Most elements are a tag name with styles. JavaScript is there
  for behavior only: the header controls, read-aloud, the site picker.
- **A theme is a file.** One JSON file per family holds the authored colors,
  and the build derives the rest. A new palette touches no component rule.

## Non-goals

- It isn't a rendering framework. It has small helpers (`el`, `poll`,
  `escapeHtml`), and each page writes its own rendering.
- It isn't a general design system. A component lands here when the tools need
  it, and it looks the way they look.
- It isn't published to npm. The package name in `package.json` is private.
- It doesn't ship a server or a binary. A consumer brings its own.
