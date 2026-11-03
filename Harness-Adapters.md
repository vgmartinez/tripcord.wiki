<!-- Generated from docs/adapters/README.md by cmd/wikigen. Do not edit the wiki; change docs/adapters/README.md instead. -->

# Harness adapters

An adapter knows where one coding agent (a harness) keeps its
configuration, reads those files without running anything, and
normalizes hooks, MCP servers, skills, permissions, tasks, and setup
commands into the items rules match.

`tripcord scan` autodetects these adapters. `--harness` takes a
comma-separated subset of the same ids. A product that also loads files
another adapter owns pulls that adapter in; an informational note on
stderr says so. For example, `--harness cursor` also runs `claude` and
`generic`.

| Id | Adapter | Page |
| --- | --- | --- |
| `claude` | Claude Code | [Claude Code](Adapter-Claude-Code) |
| `codex` | Codex | [Codex](Adapter-Codex) |
| `cursor` | Cursor | [Cursor](Adapter-Cursor) |
| `copilot` | GitHub Copilot | [GitHub Copilot](Adapter-GitHub-Copilot) |
| `gemini` | Gemini CLI | [Gemini CLI](Adapter-Gemini-CLI) |
| `opencode` | OpenCode | [OpenCode](Adapter-OpenCode) |
| `windsurf` | Windsurf | [Windsurf](Adapter-Windsurf) |
| `devin` | Devin blueprint | [Devin](Adapter-Devin) |
| `devcontainer` | Dev Container configuration | [Dev Container](Adapter-Dev-Container) |
| `generic` | Shared skills, `AGENTS.md`, and `.vscode/` | [Shared files](Adapter-Shared-Files) |

`.vscode/tasks.json` findings use harness `vscode`. That id is not a
`--harness` value (`--harness vscode` exits 3). A harness-limited scan
still reads `.vscode/tasks.json`, because the editor runs its
folder-open tasks whichever agent is in use.

Each adapter page covers its locations per scope (`--scope repo`, the
default, then `user` and `managed`), the normalized payloads rules see,
parsing limits, and what is not scanned in v0. The
[shared-files adapter](Adapter-Shared-Files#ownership) explains which adapter owns
a file several harnesses read.

`init --embed` wires a subset of these harnesses (`claude`, `cursor`,
`copilot`, `devin`, `codex`); see [init](Init#with---embed).
