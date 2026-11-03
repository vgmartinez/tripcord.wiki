<!-- Generated from docs/roadmap.md by cmd/wikigen. Do not edit the wiki; change docs/roadmap.md instead. -->

# Roadmap

Nothing here is released. There is no tagged release yet; `main` is the
pre-release v0 tree described in [Release notes](Release-Notes).

## In this tree

`scan`, `init` (including `--embed`), [`hook`](Hook), `preopen`, `pr-context`, the
[GitHub Action](GitHub-Action) and its reusable workflows, and the
[pre-commit hook](Pre-commit).

## Coming in v0

- Hook mode wired by `init --embed`: the generated hooks pass
  `--on-failure block`, and `bootstrap.sh` installs without an
  unpublished package and fails closed. Until then `init --embed` is not
  releasable ([init](Init)).
- A custom rule that asks for confirmation. `tripcord hook` already
  renders `ask` in each harness's format ([Hook](Hook#output)).

## Later

- Secrets in transcripts. `--secrets` and `--all` (v1) already parse and
  refuse to scan.
- Live watch.
- Local forensics and blast radius.
- Import from cloud agents.
- Monorepo scoping
  ([#59](https://github.com/vgmartinez/tripcord/issues/59)).
- TC-CFG-013 through zizmor's `agentic-actions` audit, once it is
  released ([#41](https://github.com/vgmartinez/tripcord/issues/41)).
