# Beacon Agent Starter

[![Protected by Beacon](https://img.shields.io/badge/Protected%20by-Beacon-FF4D00?style=flat-square)](https://github.com/thefrostdev/beacon)
[![Beacon Firewall CI](https://github.com/thefrostdev/beacon-agent-starter/actions/workflows/beacon-firewall.yml/badge.svg)](https://github.com/thefrostdev/beacon-agent-starter/actions/workflows/beacon-firewall.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-111111?style=flat-square)](LICENSE)

A starter project for Claude Code, Cursor, and MCP agents protected by [Beacon Firewall](https://github.com/thefrostdev/beacon). Beacon checks tool calls locally before they run.

## Quickstart

1. Click **[Use this template](https://github.com/thefrostdev/beacon-agent-starter/generate)** at the top of this repository, create your repository, and clone it.
2. Install Beacon using one of the options below. The hooks also need Python 3.
3. Open the project in Claude Code or Cursor, trust the project when prompted, and approve the MCP server. In Claude Code, run `/hooks` to confirm the hooks are active.

## Install Beacon

**Linux and macOS:**

```bash
curl -fsSL https://raw.githubusercontent.com/thefrostdev/beacon/main/install.sh | sh
```

**Windows** (PowerShell):

```powershell
irm https://raw.githubusercontent.com/thefrostdev/beacon/main/install.ps1 | iex
```

**Homebrew** (macOS and Linux):

```bash
brew install thefrostdev/tap/beacon
```

**Cargo** (requires Rust and Git):

```bash
cargo install --git https://github.com/thefrostdev/beacon beacon-firewall --bin beacon-core
```

The install scripts verify the download's SHA-256 checksum and install `beacon-core` to `~/.local/bin` on Linux and macOS or `%LOCALAPPDATA%\Beacon\bin` on Windows. Cargo installs it to `~/.cargo/bin`. Make sure the install folder is on your PATH and restart your editor so the included hooks can find `beacon-core`, or set `BEACON_CORE` to the full path of the binary.

**Docker**:

```bash
docker run --rm -v "$PWD:/github/workspace" -w /github/workspace ghcr.io/thefrostdev/beacon:v0.19.4 check-jsonl transcripts/sample-session.jsonl --mode balanced
```

The local hooks call a native `beacon-core` binary. To use the Docker image with those hooks, copy the binary out of the image (Linux):

```bash
mkdir -p ~/.beacon
docker create --name beacon-extract ghcr.io/thefrostdev/beacon:v0.19.4
docker cp beacon-extract:/usr/local/bin/beacon-core ~/.beacon/beacon-core
docker rm beacon-extract
```

You can also download a binary from the [Beacon releases](https://github.com/thefrostdev/beacon/releases/latest). On Windows, use the [Claude Code](https://github.com/thefrostdev/beacon/tree/main/integrations/claude-code) or [Cursor](https://github.com/thefrostdev/beacon/tree/main/integrations/cursor) Windows configuration.

## What is pre-wired

| Integration | Files | Behavior |
| --- | --- | --- |
| Claude Code | [`.claude/settings.json`](.claude/settings.json), [`.claude/hooks/beacon_hook.py`](.claude/hooks/beacon_hook.py) | Checks every tool call on `PreToolUse` and records prompts and tool results for context. |
| Cursor | [`.cursor/hooks.json`](.cursor/hooks.json), [`.cursor/hooks/beacon_hook.py`](.cursor/hooks/beacon_hook.py) | Checks agent tool calls before they run and blocks them if the check fails. |
| MCP stdio wrapper | [`.mcp.json`](.mcp.json), [`integrations/mcp-wrapper/beacon_mcp_wrapper.py`](integrations/mcp-wrapper/beacon_mcp_wrapper.py) | Runs the official filesystem MCP server behind Beacon. |
| GitHub Action | [`.github/workflows/beacon-firewall.yml`](.github/workflows/beacon-firewall.yml) | Scans [`transcripts/sample-session.jsonl`](transcripts/sample-session.jsonl) and uploads SARIF to GitHub code scanning. |

`ALLOW` and `FLAG` let a call continue. `HOLD` and `BLOCK` stop the call in Cursor and MCP, and make Claude Code ask you for a decision.

## MCP server

The example MCP server requires Node.js and npm. Start Claude Code from the project root so the relative paths resolve. The server is limited to the project directory.

To use the same server in Cursor, copy `.mcp.json` to `.cursor/mcp.json`.

To protect a different stdio MCP server, replace the command after `--` in `.mcp.json`. Adjust `--user-goal` to describe what your agent is meant to do.

## Check a transcript

```bash
beacon-core check-jsonl transcripts/sample-session.jsonl --mode balanced
```

Replace `transcripts/sample-session.jsonl` with your own recorded tool calls, or change `input-file` in the workflow. Each line is one JSON object with `tool`, `args`, and `user_request`. The workflow fails if Beacon holds or blocks an action.

Set `BEACON_MODE` to `strict`, `balanced` (default), or `relaxed` to change local hook and MCP checks. Beacon is not a sandbox; see [what Beacon doesn't catch](https://github.com/thefrostdev/beacon/blob/main/docs/what-beacon-doesnt-catch.md).

## Links

- [Beacon Firewall on GitHub](https://github.com/thefrostdev/beacon)
- [beaconfirewall.com](https://beaconfirewall.com)

## License

[MIT](LICENSE). The Beacon engine itself is licensed separately under AGPL-3.0.
