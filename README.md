# telegram-bridge

> A [Claude Code](https://docs.anthropic.com/en/docs/claude-code) skill that scaffolds a full-featured Telegram bot bridging your local Claude Code instance to any Telegram chat.

Chat with Claude Code, navigate your filesystem, run commands, and monitor tasks — all from Telegram, without touching a local terminal.

---

## Overview

Invoking `/telegram-bridge` in any Claude Code session creates a ready-to-run Python bot under `./telegram-claude-bridge/`. The bot connects your running Claude Code CLI to Telegram, preserving sessions, streaming responses live, and exposing filesystem and shell commands as slash commands.

```
You (Telegram) ──► Bot ──► claude CLI subprocess ──► Your machine
                    │
                    └──► Hook HTTP server ◄── Claude Code hooks
```

---

## Requirements

| Dependency | Version |
|---|---|
| Python | 3.11+ |
| [Claude Code CLI](https://docs.anthropic.com/en/docs/claude-code) | latest |
| Node.js / npm | for Claude Code |

---

## Installation

Copy the skill file to your global Claude Code skills directory:

```bash
# macOS / Linux
cp telegram-bridge.md ~/.claude/skills/

# Windows
copy telegram-bridge.md %USERPROFILE%\.claude\skills\
```

The skill is now available in every Claude Code session on this machine.

---

## Usage

In any Claude Code session, invoke the skill:

```
/telegram-bridge
```

or naturally in a prompt:

```
set up a telegram bridge in this project
```

Claude will create `./telegram-claude-bridge/` with all required files, then print setup instructions.

### First-time setup

```bash
cd telegram-claude-bridge

# 1. Install dependencies
pip install -r requirements.txt

# 2. Configure
cp .env.example .env
# Edit .env — set TELEGRAM_TOKEN and ALLOWED_CHAT_IDS

# 3. Run
python bot.py
```

**Get a bot token:** message `@BotFather` on Telegram → `/newbot`

**Get your chat ID:** message `@userinfobot` on Telegram

---

## Telegram Commands

### Session management

| Command | Description |
|---|---|
| `/new` | Start a fresh Claude Code session |
| `/session` | Show current session ID |
| `/sessions` | List all sessions with turn count and timestamps |
| `/resume <id>` | Switch to a specific session by ID |
| `/compact` | Summarise current session → restart with context (reduces token cost) |

### Model

| Command | Description |
|---|---|
| `/model` | Show current model |
| `/model sonnet` | Switch to claude-sonnet-4-6 |
| `/model opus` | Switch to claude-opus-4-6 |
| `/model haiku` | Switch to claude-haiku-4-5-20251001 |

### Filesystem

| Command | Description |
|---|---|
| `/pwd` | Show working directory |
| `/cd <path>` | Change working directory |
| `/ls [path]` | List directory contents |
| `/read <path>` | Read a file (first 6 000 chars) |

### Execution

| Command | Description |
|---|---|
| `/bash <cmd>` | Run any shell command |
| `/git <args>` | Run a git command |
| `/grep <pattern> [path]` | Search files recursively |

### Info

| Command | Description |
|---|---|
| `/settings` | Show model, workdir, session, tool config |
| `/status` | Confirm bot is alive |
| `/help` | Full command reference |

---

## Configuration (`.env`)

| Variable | Default | Description |
|---|---|---|
| `TELEGRAM_TOKEN` | — | **Required.** From `@BotFather` |
| `ALLOWED_CHAT_IDS` | _(open)_ | Comma-separated chat IDs. Leave empty to allow all. |
| `CLAUDE_MODEL` | `claude-sonnet-4-6` | Default model for all chats |
| `SKIP_PERMISSIONS` | `false` | Skip Claude Code permission prompts |
| `ALLOWED_TOOLS` | _(all)_ | Restrict Claude Code tools, e.g. `Read,Bash,Glob` |
| `HOOK_URL` | `http://127.0.0.1:8765/hook` | Where `notify.py` posts hook events |
| `SESSION_STORE_PATH` | `sessions.json` | Path to session persistence file |

---

## Task monitoring (optional)

To receive Telegram notifications when Claude Code starts tools or finishes tasks, add hooks to `~/.claude/settings.json`:

```json
{
  "hooks": {
    "Stop": [
      {
        "matcher": "",
        "hooks": [{"type": "command", "command": "python /absolute/path/to/telegram-claude-bridge/notify.py"}]
      }
    ],
    "PreToolUse": [
      {
        "matcher": "Bash",
        "hooks": [{"type": "command", "command": "python /absolute/path/to/telegram-claude-bridge/notify.py"}]
      }
    ]
  }
}
```

---

## Generated file structure

```
telegram-claude-bridge/
├── bot.py            # Telegram bot (python-telegram-bot 21)
├── claude_runner.py  # claude CLI subprocess wrapper
├── session_store.py  # Per-chat state persistence
├── notify.py         # Claude Code hook → Telegram notification
├── requirements.txt
└── .env.example
```

---

## How it works

1. **`bot.py`** receives a Telegram message and looks up the chat's current session ID and model from `sessions.json`.
2. **`claude_runner.py`** spawns `claude -p "<message>" --output-format stream-json --resume <session_id>` as a subprocess.
3. Streaming JSON events are parsed and forwarded to Telegram as live-edited messages.
4. The resulting session ID is saved back to `sessions.json` for the next message.
5. **`notify.py`** is called by Claude Code hooks and POSTs structured events to the bot's aiohttp server, which forwards them to all active Telegram chats.

---

## Security considerations

- Set `ALLOWED_CHAT_IDS` to your own chat ID — otherwise anyone who finds your bot can run commands on your machine.
- `SKIP_PERMISSIONS=false` (default) preserves Claude Code's built-in permission prompts for destructive operations.
- The bot token and PAT should never be committed. `.env` is excluded from the generated project by default.

---

## Contributing

Issues and PRs are welcome. When adding commands, follow the existing pattern:

1. Add handler function in `bot.py`
2. Register in `post_init` (`BotCommand`) and `main` (`CommandHandler`)
3. Update the skill file (`~/.claude/skills/telegram-bridge.md`) to reflect the change

---

## License

MIT
