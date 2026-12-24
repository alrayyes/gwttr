# Contributing

The [README](README.md) is for whoever runs `gwttr`. This is for whoever
changes it.

## What you need

- **Go 1.27 or newer** for actually working on the code — your editor's
  language server, `go generate`, running the binary directly. The hooks
  don't need it: `go build`, `go test`, and `go mod edit`/`go mod tidy` all
  run through a pinned `golang:1.27.1-bookworm` image, the same as
  golangci-lint below, so a commit or push works on a clean checkout that
  has Docker but no host Go at all. CI still needs a host Go —
  `actions/setup-go` installs the version `go.mod` names.
- **[bun](https://bun.sh/)** for the git hooks and the Markdown, YAML and JSON
  tooling. Not npm, yarn or pnpm. The lockfile is `bun.lock`.
- **[Docker](https://docs.docker.com/get-docker/)**, for every Go command the
  hooks run: `go build`/`go test`/`go mod edit`/`go mod tidy` through
  `golang:1.27.1-bookworm`, pinned to the `go` directive in `go.mod`, and
  [golangci-lint](https://golangci-lint.run/) through its own image, pinned
  to 2.14.0, the same version CI runs. Both stop a locally installed copy
  from quietly drifting apart from what CI runs, which is the reason a hook
  can pass and the pipeline still fail.
- **[Vale](https://vale.sh/)** for prose style needs nothing installed beyond
  Docker: `scripts/vale.sh` runs it from a
  [container image](https://github.com/alrayyes/vale) that carries its style
  packages. `.github/vale/Dockerfile` is the one place the image is pinned, and
  Dependabot bumps it there.
- **[gitleaks](https://github.com/gitleaks/gitleaks)**, from the image
  `.github/gitleaks/Dockerfile` pins, through `scripts/hook-tool.sh`. The
  pre-commit hook scans the staged changes and the pre-push hook scans the whole
  history; CI scans the whole history again on every pull request. Findings are
  redacted in the output. The rules are gitleaks's defaults, extended from
  `.gitleaks.toml`.
- **[GoReleaser](https://goreleaser.com/)**, for `goreleaser check` in the
  pre-push hook, which validates `.goreleaser.yaml` on every push. The hook
  runs it from the image `.github/goreleaser/Dockerfile` pins, so it needs
  nothing beyond Docker.

## Getting set up

```shell
bun install
```

That installs the git hooks too. `bun install` runs `lefthook install` through
the `prepare` script, so there's no separate setup step to forget.

## Layout

```text
cmd/gwttr/           the command, and nothing but wiring
internal/weather/    what a report is and where it gets written
internal/wttrclient/ the client for wttr.in
```

`internal/` is deliberate. Nothing here is meant to be imported from another
module, and the compiler enforcing that is worth more than a paragraph asking
politely. It also leaves both packages free to change shape without breaking
someone.

`weather` declares the `Source` interface it consumes rather than importing
`wttrclient`, so the dependency points inwards. Swapping wttr.in for another
service means writing another `Source`, not touching `Report`.

## The hooks

- **pre-commit** judges only what the commit contains. Every job is handed the
  staged files, so a half-finished file elsewhere in the tree can't fail, or be
  rewritten by, a commit. It formats what it can and stages the result: Biome
  writes JSON, Biome writes Markdown and YAML, and `golangci-lint fmt`
  writes Go. Tools that can't take a file list (`golangci-lint run`, builds,
  `docker build`) run in pre-push and CI instead.
- **commit-msg** runs [commitlint](https://commitlint.js.org/). Commits follow
  [Conventional Commits](https://www.conventionalcommits.org/), which is also
  how the next version number gets decided. `feat:` and `fix:` are load bearing,
  not decoration.
- **pre-push** checks everything again in report-only mode, scans the whole
  history with gitleaks, and runs the tests.
  Nothing at this stage writes to your files, so what you push is what you
  reviewed.

CI runs the same commands, so a green hook should mean a green pipeline. The one
check that isn't in a hook is LTeX, the grammar tier, which runs in
[`prose.yml`](.github/workflows/prose.yml).

Every workflow fires on a pull request and on a push to `main`, and nowhere
else, so each check runs once rather than once per event. A branch pushed with
no pull request open gets nothing from CI. By then the hooks have run everything
but LTeX, and nothing merges without a pull request anyway.

You can run any of them by hand:

```shell
bun run lint          # Biome
bun run format:check  # Biome, report only
bun run md:lint       # markdownlint
go test ./...
```

The tests never reach the network. Everything that speaks HTTP points at a local
`httptest` server instead, so the suite passes on a train.

## Pull requests

Work lands through a pull request. Please keep it to one change per pull
request. That's the difference between a review and a rubber stamp.

Label it, and label the issue it closes. Two labels answer it: a kind, and the
area it touches. The kind falls out of the commit prefix. `fix:` is `bug`,
`feat:` is `enhancement`, `docs:` is `documentation`, `refactor:` is `refactor`.
The area is usually `go` or `github_actions`. `gh label list` is the whole set,
and `gh pr edit <number> -l <label>` puts one on something already open.

Only add a new label when nothing in the set fits. Say so on the pull request,
and make it one you'd reach for again. A taxonomy invented per ticket is a
filter nobody can use. Leave `dependencies`, `autorelease: pending` and
`autorelease: tagged` alone. Dependabot and release-please own those.

## Dependency advisories

The `Dependency audit` workflow runs `govulncheck` and `bun audit`, and fails a
pull request only for advisories that pull request adds over its base. What is
already on `main` is tracked by `advisory-scan.yml`, which keeps one open
`Dependency advisories` issue (labelled `bug`) and closes it when both
audits are clean. Nothing is ignored.

## Releases

Nobody picks a version number here.
[release-please](https://github.com/googleapis/release-please) reads the
Conventional Commits that land on `main` and keeps a release pull request open
carrying the next version and the changelog entry. Merging it tags the release.
[GoReleaser](https://goreleaser.com/) then builds that tag, cross-compiles, and
attaches the archives.

Both steps live in `.github/workflows/release-please.yml`, and they're in the
same workflow on purpose. A tag pushed from inside a workflow can't be relied on
to trigger another one, so a separate on-tag workflow fails silently. The first
symptom is a release with no binaries on it.

`.release-please-manifest.json` holds the current version. If a release ever
goes wrong, correct that file rather than the tag.

## Dead code

[`deadcode`](https://pkg.go.dev/golang.org/x/tools/cmd/deadcode) reports
functions no `main` can reach, including exported ones. Tests don't count as
callers. It's pinned as a tool in `go.mod` and is report-only: CI runs
`scripts/deadcode-report`, which prints what's new and passes either way. It
runs once for each of `linux`, `darwin` and `windows`, and reports a function
only if it's dead in all of them.

```sh
scripts/deadcode-report        # what's new, report-only
scripts/test-deadcode-report   # the report's own cases
```

`.deadcode-allow` lists the findings to keep quiet about, one `<package>
<function>` per line. Rewrite it with `scripts/deadcode-report --list`,
redirected into the file.
