# Contributing

This file is for whoever changes this template. The [README](README.md) is
for whoever generates a project from it.

## Getting set up

- **[bun](https://bun.sh)** for the tooling — commitlint, Biome,
  markdownlint, and the [lefthook](https://lefthook.dev) that runs the git
  hooks. There's a `package.json`, but nothing here is JavaScript; it exists
  only so those tools resolve and stay pinned.
- **[Docker](https://docs.docker.com/get-docker/)**. The hooks run
  [ShellCheck](https://www.shellcheck.net),
  [gitleaks](https://github.com/gitleaks/gitleaks) and `makepkg` (the
  `.SRCINFO` check) from pinned images, through `scripts/hook-tool.sh`.
  [`namcap`](https://gitlab.archlinux.org/pacman/namcap) only runs in CI's
  pinned `archlinux` container via `.ci/build-and-lint.sh`, which you can run
  by hand the same way, given Arch or Docker.

One command installs the JS-side linters and the git hooks:

```sh
bun install
```

An uninstalled hook silently does nothing, which is worse than not having
one, so the `prepare` script runs `lefthook install` for you. You find out at
the pipeline otherwise, not at the commit.

## Everyday commands

Every one of these is what a hook or CI runs — see `lefthook.yml` and
`.github/workflows/*.yml` for exactly which.

```sh
./scripts/hook-tool.sh shellcheck .ci/*.sh
./scripts/hook-tool.sh gitleaks git --redact --no-banner
sh scripts/test-check-image-pins.sh && sh scripts/check-image-pins.sh  # one image, one version, in every file that pins it
namcap PKGBUILD
namcap example-git/PKGBUILD

# Regenerate .SRCINFO after any PKGBUILD change — commit both together.
makepkg --printsrcinfo > .SRCINFO
(cd example-git && makepkg --printsrcinfo > .SRCINFO)
./.ci/check-srcinfo.sh          # fails if either drifted

bun run format:check            # biome format, add --write to fix
bun run lint:md
```

## How it fits together

Two PKGBUILDs, one repo, same convention the AUR itself uses for a
stable/rolling pair:

- `PKGBUILD` at the repo root — the **stable** package, `pkgname=example`,
  building from a tagged release tarball.
- `example-git/PKGBUILD` — the **rolling** `-git` package, always building
  off `main`.

Both currently package this template repository's own trivial demo
(`example.sh` + `Makefile`) rather than a real project, so CI has something
real to build and lint on every push instead of a PKGBUILD nothing ever
exercises. See the comment at the top of each `PKGBUILD` and of
`example.sh` for what to replace when adapting this template. `README.md`
covers the two-channel design itself and how to publish to the AUR.

## Dependency overrides

`overrides` in `package.json` forces patched versions of transitive packages
that `bun audit` flagged. `katex` is the odd one: `micromark-extension-math`
asks for `^0.16.0`, and the advisory is only fixed from 0.18.2, so no version
satisfies both. It works because markdownlint only uses the parser.

Drop an override once every dependent's range allows a patched version. Run
`bun why <package>` to see them, remove the override, then run `bun install`
and `bun audit`.

## Commit messages

[Conventional Commits](https://www.conventionalcommits.org/):
`type(scope): description`, types `feat`/`fix`/`docs`/`style`/`refactor`/
`perf`/`test`/`build`/`ci`/`chore`/`revert`. Subject under 50 characters,
lowercase, no trailing full stop. commitlint enforces the shape at
commit-msg and again in CI; the length and case rules are tighter than what
it checks, so hold to them anyway.

## Branching, review, and release

Every change goes through a pull request — nothing is pushed straight to
`main`, including the bootstrapping that built this repo. Branch protection
on `main` requires a pull request before merging.

Once a pull request's checks are green, squash-merge it and delete the
branch. [release-please](https://github.com/googleapis/release-please) reads
the Conventional Commits on `main` and, when there's something to release,
opens (or updates) a release pull request of its own proposing the next
version. Merging that pull request is what actually cuts the tag and the
GitHub release — see `README.md`'s "Two release channels" section for what
that tag means for the stable `PKGBUILD`.

**A release-please pull request's own checks start stuck on "action
required"** — every push GitHub's `github-actions[bot]` makes to it needs a
manual "Approve and run workflows" click (or `gh api -X POST
repos/<owner>/<repo>/actions/runs/<id>/approve` for each queued run) before
its `ci`/`gitleaks`/`pr-title` runs actually start. This is GitHub's own
anti-privilege-escalation gate on any workflow-opened pull request, not a
bug in this template — nothing here can turn it off from this side, since
disabling it would mean any workflow with `pull-requests: write` could
silently approve its own CI.
