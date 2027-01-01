# Working on moon-webkit

The build, the dev loop, adding a component, and getting a change to the
consumers.

## Prerequisites

- [apple/container](https://github.com/apple/container/releases): the default build and tests run inside a throwaway Linux VM. Run `container system start` once before `make build`.
- Node.js 26, the version CI uses, for `make build-local`, `npm test` and `make typecheck`.
- Go, at the version in `go.mod`, for `go test ./...`.

## Build

```bash
make build        # sandboxed: npm ci + npm run build inside a throwaway VM
make build-local  # fallback on the host; run `npm ci` there first
```

The sandboxed build is the default. `npm ci` runs arbitrary install-time code (postinstall scripts, esbuild, tsc, Prism and transitive deps), so the VM keeps those off the host. Only the six files in `dist/` come out, byte-identical to a host build.

`dist/` is **committed**. Go consumers embed it via `//go:embed` and need it present without a node toolchain.

After building, always check the diff before committing:

```bash
git diff dist/
```

## Tests

```bash
make test         # sandboxed: dist/ must match a fresh build, then the node tests; go test on the host
make test-local   # the same tests on the host, without the dist/ comparison
npm test          # node --test: the pure functions, no dependencies needed
npm run test:dom  # the elements rendered in happy-dom; needs `npm ci`
go test ./...     # the served assets, the token values, the palette and its contrast
make typecheck    # tsc --noEmit typecheck only (host, no build); needs `npm ci`
make lint         # golangci-lint run ./...
make llms         # check the links in llms.txt
make check        # the gate: make test, make lint, make llms
```

CI (`.github/workflows/ci.yml`) runs the same checks on every pull request. It also checks one thing `make check` does not: that the committed `dist/` matches the sources (`make check` reads `dist/` from the working tree, and says in its last line when it has uncommitted changes).

## Dev loop

1. Edit `src/webkit.css` (component styles), `src/webkit.ts` (behaviour), or a
   theme file under `src/themes/` (colours; rules read roles only).
2. Rebuild: `make build` (sandboxed) or `make build-local` (host).
3. Review `git diff dist/`: the bundle rides into every consumer binary via `go:embed`.
4. Open `examples/gallery.html` directly in a browser (no server needed) to see all components.
5. To see the change in a consumer before a release, point that repo at your
   checkout, then rebuild and restart it:

   ```bash
   go mod edit -replace github.com/mad01/moon-webkit=/path/to/moon-webkit
   ```

   Drop it again before you commit there:
   `go mod edit -dropreplace github.com/mad01/moon-webkit`.

## Adding a component

1. Add CSS rules to `src/webkit.css`: tag and attribute selectors only, no Shadow DOM.
2. Register the element as a no-op in `src/webkit.ts` by adding its tag to the `NOOP_ELEMENTS` array. The loop below it gives each tag its own class, so each element stays independently removable.
3. Add an example to `examples/gallery.html`.
4. Document it in `COMPONENTS.md` and `docs/components.md`.
5. Add an assertion in `embed_test.go` that the new token appears in `webkit.css`.
6. Rebuild and review `git diff dist/`.

## The `go:embed` contract

`embed.go` and `themes.go` expose:

- `webkit.Mount(mux)`: mounts the handler at `GET /webkit/`
- `webkit.Handler() http.Handler`: the handler itself, for a consumer that mounts it by hand
- `webkit.FS() fs.FS`: for direct file access
- `webkit.BootScript()`: the `<script>` tag for `/webkit/boot.js`
- `webkit.NoCacheHTML(w)`: sets `Cache-Control: no-cache` on a consumer's own HTML, so a webkit bump shows up on the next navigation rather than after a force-refresh
- `webkit.Themes()`, `webkit.Roles()`, `webkit.IsRole(name)`: the theme collection and its role vocabulary in Go

The handler serves:

- `GET /webkit/webkit.css` and `GET /webkit/webkit.js`: the compiled assets
- `GET /webkit/boot.js`: the pre-paint theme and size guard
- `GET /webkit/themes`: the palette picker page; `GET /webkit/themes.json` is the resolved theme collection it reads
- `GET /webkit/version`: JSON `{"module":"github.com/mad01/moon-webkit","version":"<hash>"}`, where `<hash>` is a short SHA-256 over the embedded `dist/` bytes, served `no-store`; the same hash is the asset `ETag`

`webkit.js` polls `/webkit/version` every ~5s and reloads the page when the hash changes, so open pages pick up a redeploy without a manual refresh.

## Getting a change to the consumers

1. Merge here with a `fix:` or `feat:` title. The release PR merges itself and cuts `vX.Y.Z` ([releasing.md](releasing.md)).
2. In each consumer, run `go get github.com/mad01/moon-webkit@vX.Y.Z` and `go mod tidy`.
3. Build, install and restart the consumer the way its own docs say.
4. Check the assets are live:

   ```bash
   curl http://<tool>.this/webkit/version
   ```

Consumers that pin the same version report the same hash.

## Flash of Unstyled Content (FOUC) guard

Every consumer page loads `/webkit/boot.js` in `<head>`, before any stylesheet and before `webkit.js`. It applies the stored theme, palette and font size before first paint. Go templates inject it with `webkit.BootScript()`; static pages write the tag by hand:

```html
<script src="/webkit/boot.js"></script>
```

The same code is available at runtime as `Webkit.bootSnippet`. Don't paste a copy of it into a page: a copy drifts from `src/boot.snippet.js`.
