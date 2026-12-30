# Releasing

Releases cut themselves on merge to main, with no manual tagging.
[release-please](https://github.com/googleapis/release-please) reads the
conventional commits on main and keeps one release PR open while there are
releasable changes. When that PR merges, it tags `vX.Y.Z` and creates a
GitHub Release. The tag is the product: Go fetches the module from it.

## Version bumps

- `fix:` bumps the patch version.
- `feat:` bumps the minor version.
- `feat!:` or a `BREAKING CHANGE:` footer bumps the minor version while the
  module is on 0.x (`bump-minor-pre-major` in `release-please-config.json`).
- `docs:`, `ci:`, `test:`, `chore:` and `refactor:` cut no release.

The module stays on 0.x on purpose. A 2.0.0 would need `/v2` at the end of the
module path, so that change would edit `go.mod` and every import too.

The current version lives in `.release-please-manifest.json`. release-please
owns it and the changelog it writes; don't edit either by hand.

The `version` in `package.json` is not the release version. The npm package is
private and never published, so nothing reads that field.

Squash is the default merge: the PR title becomes the one commit
release-please reads, so the title carries the type. A rebase merge keeps
each commit, and release-please reads each one.

## The release PR

1. A releasable commit merges to main.
2. release-please opens or updates the release PR. It holds the version bump
   and the new changelog entry.
3. The `release-pr-automerge` job turns on auto-merge, so the PR lands once
   `ci-ok` passes. Turning auto-merge off on the PR holds the release until
   the next push to main turns it back on.
4. The merge tags `vX.Y.Z` and creates the GitHub Release.

A tag is for good. The Go module proxy keeps the first copy it sees, so a bad
release is fixed by the next one, never by moving the tag.

## Artifacts

The one artifact is the module at the tag:

```bash
go get github.com/mad01/moon-webkit@vX.Y.Z
```

It holds the committed `dist/`, so a consumer builds with no node toolchain.
There is no tarball, no checksum file and no signature bundle, because there is
no binary.

## Verifying a download

`go` does it. On the first download it checks the module's hash against the
public checksum database (`sum.golang.org`), then writes it to the consumer's
`go.sum`. Later builds must match that line. To check the copies on a machine
again, run this in the consumer:

```sh
go mod verify
```

To check that `dist/` came from the sources, build it from the tag. The last
command must print nothing:

```sh
git clone --branch vX.Y.Z https://github.com/mad01/moon-webkit
cd moon-webkit
npm ci
npm run build
git status --short dist
```

CI runs the same comparison on every pull request.

## Repo settings and secrets

The workflows depend on this repo configuration:

- Auto-merge on: the repo setting "Allow auto-merge" must stay on, or the
  `release-pr-automerge` job fails.
- Squash and rebase merges only: merge commits are off, in the repo
  settings and in the `main` ruleset.
- `ci-ok` is the one required check on `main`. It fails when any CI job
  fails, so the ruleset names it and nothing else.
- Actions are limited to GitHub-owned and verified actions plus
  `golangci/golangci-lint-action` and `googleapis/release-please-action`, each
  pinned to a full commit SHA. A new third-party action needs a new entry in
  that list.
- Two release secrets in the `release` environment (Settings, Environments):
  `RELEASE_APP_ID` and `RELEASE_APP_PRIVATE_KEY`. The environment runs from
  `main` only, so a workflow on another branch cannot read the key.
  release-please runs on a token minted per run from a GitHub App, not on
  `GITHUB_TOKEN`. The default token cannot open PRs without a repo-wide Actions
  toggle, and PRs it opens never run `ci.yml`. The minted token expires within
  the hour.
- Dependabot security updates on. `.github/dependabot.yml` adds weekly version
  updates, one grouped PR per ecosystem, at least three days after a release.
  An npm bump can change `dist/`. CI then fails until `make build` runs on that
  branch and the new `dist/` is committed.
- Private vulnerability reporting on: `SECURITY.md` sends reports there.

To set up the App (again, if it is ever lost):

1. Create a GitHub App under the account that owns the repo. Turn the
   webhook off and limit it to this account.
2. Give it repository permissions Contents, Pull requests and Issues, all
   read-write. Issues is for release-please's labels.
3. Note the App ID and generate a private key (a `.pem` file).
4. Install the App on this repo.
5. Store the App ID as `RELEASE_APP_ID` and the whole `.pem`, `BEGIN` and
   `END` lines included, as `RELEASE_APP_PRIVATE_KEY`. Both are secrets of
   the `release` environment, not of the repo.

## Where release-please starts

The history before this repo's first release came with the code from the
[thismoon](https://github.com/mad01/thismoon) repo, where the kit had no version
of its own. Three settings make the first release `v0.1.0`, with only the
commits made here in it:

- `.release-please-manifest.json` says `0.0.0`, which release-please reads as
  "nothing released yet".
- `initial-version` in `release-please-config.json` is `0.1.0`. Without it the
  first release would be `1.0.0`.
- `bootstrap-sha` names the last commit of the imported history.
  release-please reads only the commits after it.

All three matter only until the first release exists. After that,
release-please starts from the newest release on main.
