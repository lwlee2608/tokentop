# Tokentop

[![CI](https://github.com/lwlee2608/tokentop/actions/workflows/ci.yml/badge.svg)](https://github.com/lwlee2608/tokentop/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/lwlee2608/tokentop?sort=semver)](https://github.com/lwlee2608/tokentop/releases/latest)
[![Go Report Card](https://goreportcard.com/badge/github.com/lwlee2608/tokentop)](https://goreportcard.com/report/github.com/lwlee2608/tokentop)
[![Go Version](https://img.shields.io/github/go-mod/go-version/lwlee2608/tokentop)](https://github.com/lwlee2608/tokentop/blob/main/go.mod)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

A terminal dashboard for monitoring your API usage in real time. Supports [Claude Code](https://claude.com/claude-code), [OpenAI Codex](https://chatgpt.com/codex), [OpenRouter](https://openrouter.ai/), and [VelociRouter](https://velocirouter.site/).

![tokentop](img/tokentop4.jpg)

## Are you on pace?

Each limit bar compares your usage with the time passed in its window, so you can see if your quota will last until the reset.

![Under pace: 39% used, 57% of time passed. Over pace: 80% used, 71% of time passed.](img/pace.png)

- **Light gray**: you use quota slower than time passes. You have room to use more.
- **Warning color** (yellow, red, or dark red): you use quota faster than time passes. At this rate, you hit the limit before the reset.
- **Neither**: you are on pace to use the full quota right at the reset.

This works for Claude, Codex, and VelociRouter. To turn it off, set [`pace_tick`](docs/configuration.md) to `false`.

## Install

```sh
curl -fsSL https://raw.githubusercontent.com/lwlee2608/tokentop/main/install.sh | sh
```

Or with Homebrew (macOS):

```sh
brew install lwlee2608/tap/tokentop
```

Or build from source:

```sh
git clone https://github.com/lwlee2608/tokentop.git
cd tokentop
make install
```

The script and source methods install the binary to `~/.local/bin/tokentop`. Override with `PREFIX=/usr/local`.

## Prerequisites

- **Claude**: An active Claude Code session — credentials are picked up automatically from the macOS Keychain (`Claude Code-credentials`) or `~/.claude/.credentials.json` after you sign in with [Claude Code](https://claude.com/claude-code).
- **Codex**: An active Codex session with auth credentials at `~/.codex/auth.json` (created automatically when you use [Codex CLI](https://github.com/openai/codex)).
- **OpenRouter**: Set `OPENROUTER_API_KEY` environment variable. A management key is required for activity and credit details.
- **VelociRouter**: Set `VELOCIROUTER_API_KEY` environment variable. Create a key from the [VelociRouter](https://velocirouter.site/) console.

## Documentation

- [Configuration](docs/configuration.md) — every config field, defaults, and examples
- [Providers](docs/providers.md) — how Codex, OpenRouter, VelociRouter, and Claude credentials are detected
- [Keybindings & CLI flags](docs/keybindings.md)
- [Troubleshooting](docs/troubleshooting.md)

## License

MIT
