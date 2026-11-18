<!-- Generated from docs/README.md by cmd/wikigen. Do not edit the wiki; change docs/README.md instead. -->

# tripcord

tripcord catches malicious coding-agent configuration before it runs:
hooks, MCP servers, skills, and setup commands in Claude Code, Cursor,
GitHub Copilot, Codex, Gemini CLI, and more.

The [project wiki](https://github.com/vgmartinez/tripcord/wiki) is
generated from the repository's
[`docs/`](https://github.com/vgmartinez/tripcord/tree/main/docs)
directory by `cmd/wikigen` and pushed by the `wiki-sync` workflow when
`main` changes; nobody edits the wiki by hand. To change a page, edit the
matching file under `docs/` and open a pull request.

## What it is

Opening a repository in a coding agent can run code: a SessionStart hook,
a folder-open task, an MCP server launched through a shell, or a setup
step that pipes curl to sh. tripcord reads that configuration statically,
without running the agent, a hook, or a network call, and reports what
would run. It works on a checkout ([`scan`](Scan)), on a repository you
have not cloned yet ([`preopen`](Preopen)), on a pull request in CI
([`pr-context`](PR-Context) and the [GitHub Action](GitHub-Action)),
and before a commit ([pre-commit](Pre-commit)).

## Install

```sh
brew install vgmartinez/tap/tripcord   # macOS and Linux
npx tripcord scan .                    # npm
uvx tripcord scan .                    # PyPI (or: pip install tripcord)
```

All three install the release binary and check it against the
release's `SHA256SUMS` ([Installation](Installation)). You can also
download a release archive from
[Releases](https://github.com/vgmartinez/tripcord/releases) and verify
it yourself, or install from source with Go 1.27.3 or newer:

```sh
go install github.com/vgmartinez/tripcord/cmd/tripcord@main
```

or build a checkout:

```sh
git clone https://github.com/vgmartinez/tripcord.git
cd tripcord
CGO_ENABLED=0 go build -trimpath -o tripcord ./cmd/tripcord
```

In GitHub Actions, use `vgmartinez/tripcord@v0.1.0`, or call the
reusable workflow pinned by commit ([GitHub Action](GitHub-Action)).
Both build tripcord from source.

## 60-second quickstart

1. Scan a repository. Exit 1 means a finding at or above `high`:

   ```sh
   tripcord scan .
   ```

2. Write a repository policy (`.tripcord/policy.yaml`) with
   [`tripcord init`](Init):

   ```sh
   tripcord init .
   ```

   `init --embed` also wires each harness's hooks to a pinned,
   checksum-verified bootstrap that runs [`tripcord hook`](Hook).
   `--embed` is part of v0.1.0. Its limits: bash only, the cache is
   filled locally, and Windows is scan only (no Windows bootstrap
   platforms). Read [Init](Init) before you embed.

3. Run it on every pull request with the
   [GitHub Action](GitHub-Action), or before every commit with the
   [pre-commit hook](Pre-commit).

[Getting started](Getting-Started) walks through a scan with real
output. [Commands](Commands) lists every command, flag, and exit code.

## Pages

- Using tripcord: [Getting started](Getting-Started),
  [Commands](Commands), [FAQ and troubleshooting](FAQ).
- Commands: [`scan`](Scan), [`init` and `init --embed`](Init),
  [`preopen`](Preopen), [`pr-context`](PR-Context),
  [fingerprints](Fingerprints), [output and sinks](Output-and-Sinks),
  [auto-run hook inventory](Auto-Run-Hook-Inventory),
  [privacy and redaction](Privacy-and-Redaction).
- CI and hooks: [GitHub Action](GitHub-Action),
  [badge](Badge), [pre-commit](Pre-commit).
- Configuration: [Policy](Policy),
  [Harness adapters](Harness-Adapters),
  [Rules catalog](Rules-Catalog).
- Project: [Roadmap](Roadmap), [Release notes](Release-Notes),
  [Development](Development).
