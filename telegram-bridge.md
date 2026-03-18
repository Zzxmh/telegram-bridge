# Telegram-Claude Code Bridge

Create a complete Telegram ↔ Claude Code bridge in the **current working directory** under a `telegram-claude-bridge/` subfolder.

Features: chat with Claude Code from Telegram, session management, model switching, filesystem navigation, shell execution, task monitoring via hooks.

## Files to create

Create exactly these 6 files with the exact content below.

---

### `telegram-claude-bridge/claude_runner.py`

```python
"""
Wraps the `claude` CLI for non-interactive use.
Runs: claude -p "<message>" --output-format stream-json [--resume <session_id>]
"""
import json
import shutil
import subprocess
import sys
from dataclasses import dataclass
from typing import Iterator


def _resolve_claude() -> list[str]:
    """Return the command prefix to invoke the claude CLI.
    On Windows, npm installs claude as a .cmd batch file which requires
    cmd.exe /c to run from subprocess without shell=True.
    """
    path = shutil.which("claude")
    if not path:
        import os
        fallback = os.path.expanduser(r"~\AppData\Roaming\npm\claude.cmd")
        if os.path.exists(fallback):
            path = fallback
    if path and sys.platform == "win32" and path.lower().endswith(".cmd"):
        return ["cmd", "/c", path]
    return [path or "claude"]


_CLAUDE_CMD = _resolve_claude()


@dataclass
class ClaudeChunk:
    text: str = ""
    session_id: str = ""
    is_final: bool = False


def stream_claude(
    message: str,
    session_id: str | None = None,
    allowed_tools: list[str] | None = None,
    skip_permissions: bool = False,
    model: str | None = None,
) -> Iterator[ClaudeChunk]:
    """
    Stream response chunks from Claude Code CLI.
    Yields ClaudeChunk objects; the last one has is_final=True and session_id set.
    """
    cmd = _CLAUDE_CMD + [
        "-p", message,
        "--output-format", "stream-json",
        "--verbose",
    ]
    if model:
        cmd += ["--model", model]
    if session_id:
        cmd += ["--resume", session_id]
    if allowed_tools:
        cmd += ["--allowedTools", ",".join(allowed_tools)]
    if skip_permissions:
        cmd += ["--dangerouslySkipPermissions"]

    try:
        proc = subprocess.Popen(
            cmd,
            stdout=subprocess.PIPE,
            stderr=subprocess.PIPE,
            text=True,
            encoding="utf-8",
            bufsize=1,
        )
    except FileNotFoundError:
        yield ClaudeChunk(
            text="❌ `claude` CLI not found. Make sure Claude Code is installed and on PATH.",
            is_final=True,
        )
        return

    new_session_id = session_id or ""

    for raw_line in proc.stdout:
        line = raw_line.strip()
        if not line:
            continue
        try:
            event = json.loads(line)
        except json.JSONDecodeError:
            continue

        etype = event.get("type", "")

        if etype == "assistant":
            content = event.get("message", {}).get("content", [])
            for block in content:
                if block.get("type") == "text":
                    text = block.get("text", "")
                    if text:
                        yield ClaudeChunk(text=text)

        elif etype == "tool_use":
            tool_name = event.get("name", "tool")
            tool_input = event.get("input", {})
            summary = _summarise_tool(tool_name, tool_input)
            yield ClaudeChunk(text=f"\n⚙️ `{tool_name}`: {summary}\n")

        elif etype == "result":
            new_session_id = event.get("session_id", new_session_id)
            yield ClaudeChunk(text="", session_id=new_session_id, is_final=True)
            break

        elif etype == "error":
            error_msg = event.get("error", {}).get("message", str(event))
            yield ClaudeChunk(
                text=f"❌ Claude error: {error_msg}",
                session_id=new_session_id,
                is_final=True,
            )
            break

    proc.wait()

    if proc.returncode not in (0, None):
        stderr = proc.stderr.read().strip()
        yield ClaudeChunk(
            text=f"\n⚠️ stderr: {stderr}" if stderr else "",
            session_id=new_session_id,
            is_final=True,
        )


def run_claude(
    message: str,
    session_id: str | None = None,
    allowed_tools: list[str] | None = None,
    skip_permissions: bool = False,
    model: str | None = None,
) -> tuple[str, str]:
    """Blocking wrapper. Returns (full_response_text, new_session_id)."""
    parts = []
    final_session_id = session_id or ""
    for chunk in stream_claude(message, session_id, allowed_tools, skip_permissions, model):
        if chunk.text:
            parts.append(chunk.text)
        if chunk.is_final:
            final_session_id = chunk.session_id or final_session_id
    return "".join(parts), final_session_id


def _summarise_tool(name: str, inp: dict) -> str:
    if name == "Bash":
        return f"`{inp.get('command', '')[:80]}`"
    if name in ("Read", "Write", "Edit"):
        return inp.get("file_path", "")[:80]
    if name == "Glob":
        return inp.get("pattern", "")[:80]
    if name == "Grep":
        return f"`{inp.get('pattern', '')}` in {inp.get('path', '.')}"
    return str(inp)[:80]
```

---

### `telegram-claude-bridge/session_store.py`

```python
"""
Persists per-chat state: session_id, model preference, working directory.
Storage format: { "<chat_id>": {"session_id": "...", "model": "...", "workdir": "..."} }
"""
import json
import os
from pathlib import Path

_STORE_PATH = Path(os.getenv("SESSION_STORE_PATH", "sessions.json"))

DEFAULT_MODEL = os.getenv("CLAUDE_MODEL", "claude-sonnet-4-6")

AVAILABLE_MODELS = [
    "claude-opus-4-6",
    "claude-sonnet-4-6",
    "claude-haiku-4-5-20251001",
]


def _load() -> dict:
    if _STORE_PATH.exists():
        try:
            return json.loads(_STORE_PATH.read_text())
        except Exception:
            return {}
    return {}


def _save(data: dict) -> None:
    _STORE_PATH.write_text(json.dumps(data, indent=2))


def _entry(data: dict, chat_id: int) -> dict:
    """Return the mutable entry for a chat, migrating flat string values."""
    key = str(chat_id)
    val = data.get(key, {})
    if isinstance(val, str):          # migrate old flat format
        val = {"session_id": val}
    data[key] = val
    return val


def get_session(chat_id: int) -> str | None:
    return _entry(_load(), chat_id).get("session_id")


def set_session(chat_id: int, session_id: str) -> None:
    data = _load()
    _entry(data, chat_id)["session_id"] = session_id
    _save(data)


def clear_session(chat_id: int) -> None:
    data = _load()
    entry = _entry(data, chat_id)
    entry.pop("session_id", None)
    _save(data)


def get_model(chat_id: int) -> str:
    return _entry(_load(), chat_id).get("model", DEFAULT_MODEL)


def set_model(chat_id: int, model: str) -> None:
    data = _load()
    _entry(data, chat_id)["model"] = model
    _save(data)


def get_workdir(chat_id: int) -> str:
    return _entry(_load(), chat_id).get("workdir", os.getcwd())


def set_workdir(chat_id: int, path: str) -> None:
    data = _load()
    _entry(data, chat_id)["workdir"] = path
    _save(data)


def all_sessions() -> dict:
    """Return {chat_id: session_id} for all chats that have a session."""
    data = _load()
    return {
        cid: (_entry(data, int(cid)).get("session_id", ""))
        for cid in data
        if _entry(data, int(cid)).get("session_id")
    }
```

---

### `telegram-claude-bridge/notify.py`

```python
"""
Claude Code hook notification script.
Called by Claude Code hooks (configured in settings.json).
Reads hook payload from stdin, POSTs it to the bot's HTTP server.
"""
import json
import os
import sys
import urllib.request
import urllib.error

HOOK_URL = os.getenv("HOOK_URL", "http://127.0.0.1:8765/hook")


def main() -> None:
    try:
        raw = sys.stdin.read()
        payload = json.loads(raw) if raw.strip() else {}
    except Exception:
        payload = {}

    event_name = os.getenv("HOOK_EVENT_NAME", "UnknownEvent")
    session_id = payload.get("session_id", os.getenv("SESSION_ID", ""))
    tool_name = payload.get("tool_name", "")
    tool_input = payload.get("tool_input", {})

    if tool_name:
        cmd_preview = ""
        if tool_name == "Bash":
            cmd_preview = str(tool_input.get("command", ""))[:100]
        elif tool_name in ("Read", "Write", "Edit"):
            cmd_preview = str(tool_input.get("file_path", ""))[:100]
        message = f"{tool_name}: {cmd_preview}" if cmd_preview else tool_name
    else:
        message = ""

    body = json.dumps({
        "event": event_name,
        "session_id": session_id,
        "message": message,
    }).encode()

    try:
        req = urllib.request.Request(
            HOOK_URL,
            data=body,
            headers={"Content-Type": "application/json"},
            method="POST",
        )
        urllib.request.urlopen(req, timeout=5)
    except urllib.error.URLError:
        pass


if __name__ == "__main__":
    main()
```

---

### `telegram-claude-bridge/bot.py`

```python
"""
Telegram ↔ Claude Code bridge bot.

Commands:
  /help      — list all commands
  /new       — fresh Claude session
  /session   — current session ID
  /sessions  — all sessions with stats
  /resume    — switch to session by ID
  /compact   — summarise + restart (saves tokens)
  /model     — view/switch model
  /pwd       — working directory
  /cd        — change directory
  /ls        — list directory
  /read      — read a file
  /bash      — run shell command
  /git       — run git command
  /grep      — search files
  /settings  — show all config
  /status    — bot health

Any other message is forwarded to Claude Code and the response is streamed back.
"""
import asyncio
import glob
import json
import logging
import os
import shlex
import sys
from datetime import datetime, timezone

from dotenv import load_dotenv
from telegram import Update, BotCommand
from telegram.constants import ChatAction, ParseMode
from telegram.ext import (
    Application,
    CommandHandler,
    MessageHandler,
    ContextTypes,
    filters,
)

from claude_runner import stream_claude, run_claude, ClaudeChunk
from session_store import (
    get_session, set_session, clear_session,
    get_model, set_model, AVAILABLE_MODELS, DEFAULT_MODEL,
    get_workdir, set_workdir,
)

load_dotenv()

logging.basicConfig(
    format="%(asctime)s [%(levelname)s] %(name)s: %(message)s",
    level=logging.INFO,
)
log = logging.getLogger("bot")

TELEGRAM_TOKEN = os.environ["TELEGRAM_TOKEN"]

_RAW_WHITELIST = os.getenv("ALLOWED_CHAT_IDS", "")
ALLOWED_CHAT_IDS: set[int] = (
    {int(x.strip()) for x in _RAW_WHITELIST.split(",") if x.strip()}
    if _RAW_WHITELIST else set()
)

SKIP_PERMISSIONS: bool = os.getenv("SKIP_PERMISSIONS", "false").lower() == "true"
ALLOWED_TOOLS: list[str] | None = (
    [t.strip() for t in os.getenv("ALLOWED_TOOLS", "").split(",") if t.strip()] or None
)

TG_MAX_LEN = 4096


# ─── Access guard ─────────────────────────────────────────────────────────────

def _is_allowed(chat_id: int) -> bool:
    return not ALLOWED_CHAT_IDS or chat_id in ALLOWED_CHAT_IDS


# ─── Helpers ──────────────────────────────────────────────────────────────────

def _split(text: str, max_len: int = TG_MAX_LEN) -> list[str]:
    if not text:
        return []
    if len(text) <= max_len:
        return [text]
    parts = []
    while text:
        parts.append(text[:max_len])
        text = text[max_len:]
    return parts


async def _send_chunks(update: Update, text: str) -> None:
    text = text.strip() or "(no response)"
    for chunk in _split(text):
        await update.message.reply_text(chunk)


async def _send_code(update: Update, header: str, body: str) -> None:
    text = f"{header}\n```\n{body}\n```"
    await _send_chunks(update, text)


# ─── Session & model commands ─────────────────────────────────────────────────

async def cmd_start(update: Update, ctx: ContextTypes.DEFAULT_TYPE) -> None:
    chat_id = update.effective_chat.id
    if not _is_allowed(chat_id):
        return
    await update.message.reply_text(
        "👋 *Claude Code bridge*\n\n"
        "Any plain message → forwarded to Claude Code.\n\n"
        "*Session*\n"
        "• /new — fresh session\n"
        "• /session — current session ID\n"
        "• /sessions — all sessions with stats\n"
        "• /resume `<id>` — switch to session by ID\n"
        "• /compact — summarise + restart (saves tokens)\n\n"
        "*Model*\n"
        "• /model — view/switch model\n\n"
        "*Filesystem*\n"
        "• /pwd — working directory\n"
        "• /cd `<path>` — change directory\n"
        "• /ls `[path]` — list directory\n"
        "• /read `<path>` — read file\n\n"
        "*Execution*\n"
        "• /bash `<cmd>` — run shell command\n"
        "• /git `<args>` — run git command\n"
        "• /grep `<pattern> [path]` — search files\n\n"
        "*Info*\n"
        "• /settings — show all config\n"
        "• /status — bot health\n"
        "• /help — this message",
        parse_mode=ParseMode.MARKDOWN,
    )


async def cmd_help(update: Update, ctx: ContextTypes.DEFAULT_TYPE) -> None:
    await cmd_start(update, ctx)


async def cmd_new(update: Update, ctx: ContextTypes.DEFAULT_TYPE) -> None:
    chat_id = update.effective_chat.id
    if not _is_allowed(chat_id):
        return
    clear_session(chat_id)
    await update.message.reply_text("🆕 Session cleared. Next message starts fresh.")


async def cmd_session(update: Update, ctx: ContextTypes.DEFAULT_TYPE) -> None:
    chat_id = update.effective_chat.id
    if not _is_allowed(chat_id):
        return
    sid = get_session(chat_id)
    if sid:
        await update.message.reply_text(f"📎 Session ID:\n`{sid}`", parse_mode=ParseMode.MARKDOWN)
    else:
        await update.message.reply_text("No active session. Send a message to start one.")


async def cmd_status(update: Update, ctx: ContextTypes.DEFAULT_TYPE) -> None:
    chat_id = update.effective_chat.id
    if not _is_allowed(chat_id):
        return
    now = datetime.now().strftime("%Y-%m-%d %H:%M:%S")
    await update.message.reply_text(f"✅ Bot alive at `{now}`", parse_mode=ParseMode.MARKDOWN)


def _read_session_info(session_id: str) -> dict:
    projects_dir = os.path.expanduser("~/.claude/projects")
    pattern = os.path.join(projects_dir, "**", f"{session_id}.jsonl")
    matches = glob.glob(pattern, recursive=True)
    if not matches:
        return {"found": False}
    info = {"found": True, "turns": 0, "first_ts": None, "last_ts": None, "last_prompt": ""}
    try:
        with open(matches[0], encoding="utf-8") as f:
            for raw in f:
                raw = raw.strip()
                if not raw:
                    continue
                try:
                    entry = json.loads(raw)
                except json.JSONDecodeError:
                    continue
                etype = entry.get("type", "")
                if etype == "queue-operation":
                    ts = entry.get("timestamp")
                    if ts:
                        if not info["first_ts"]:
                            info["first_ts"] = ts
                        info["last_ts"] = ts
                    content = entry.get("content", {})
                    if isinstance(content, dict) and content.get("role") == "user":
                        info["turns"] += 1
                elif etype == "last-prompt":
                    lp = entry.get("lastPrompt", "")
                    info["last_prompt"] = (lp[:80] + "…") if len(lp) > 80 else lp
    except Exception as e:
        info["error"] = str(e)
    return info


async def cmd_sessions(update: Update, ctx: ContextTypes.DEFAULT_TYPE) -> None:
    chat_id = update.effective_chat.id
    if not _is_allowed(chat_id):
        return
    from session_store import all_sessions
    store = all_sessions()
    if not store:
        await update.message.reply_text("No active sessions.")
        return
    lines = ["📋 *Active sessions:*\n"]
    for cid, sid in store.items():
        info = _read_session_info(sid)
        lines.append(f"*Chat* `{cid}`")
        lines.append(f"  ID: `{sid}`")
        if info["found"]:
            lines.append(f"  Turns: {info['turns']}")
            if info["first_ts"]:
                lines.append(f"  Started: {info['first_ts'][:19].replace('T', ' ')} UTC")
            if info["last_ts"]:
                lines.append(f"  Last active: {info['last_ts'][:19].replace('T', ' ')} UTC")
            if info["last_prompt"]:
                lines.append(f"  Last prompt: _{info['last_prompt']}_")
        else:
            lines.append("  _(transcript not found)_")
        lines.append("")
    await update.message.reply_text("\n".join(lines), parse_mode=ParseMode.MARKDOWN)


async def cmd_resume(update: Update, ctx: ContextTypes.DEFAULT_TYPE) -> None:
    chat_id = update.effective_chat.id
    if not _is_allowed(chat_id):
        return
    if not ctx.args:
        sid = get_session(chat_id)
        await update.message.reply_text(
            f"Current session: `{sid or 'none'}`\n\nUsage: `/resume <session-id>`\nUse /sessions to list all known IDs.",
            parse_mode=ParseMode.MARKDOWN,
        )
        return
    sid = ctx.args[0].strip()
    set_session(chat_id, sid)
    await update.message.reply_text(f"✅ Switched to session `{sid}`", parse_mode=ParseMode.MARKDOWN)


async def cmd_compact(update: Update, ctx: ContextTypes.DEFAULT_TYPE) -> None:
    chat_id = update.effective_chat.id
    if not _is_allowed(chat_id):
        return
    session_id = get_session(chat_id)
    if not session_id:
        await update.message.reply_text("No active session to compact.")
        return
    model = get_model(chat_id)
    await ctx.bot.send_chat_action(chat_id=chat_id, action=ChatAction.TYPING)
    status_msg = await update.message.reply_text("⏳ Compacting session…")
    COMPACT_PROMPT = (
        "Please write a concise but complete summary of our entire conversation so far. "
        "Include: the main goal, key decisions made, important file paths or code snippets "
        "referenced, current task state, and any pending items. "
        "Output ONLY the summary — no preamble."
    )
    loop = asyncio.get_event_loop()
    try:
        summary, _ = await loop.run_in_executor(
            None, lambda: run_claude(COMPACT_PROMPT, session_id=session_id, model=model)
        )
    except Exception as exc:
        await status_msg.edit_text(f"❌ Failed to generate summary: {exc}")
        return
    SEED_PROMPT = (
        f"Here is a summary of our previous conversation:\n\n{summary}\n\n"
        "Please acknowledge this context briefly so we can continue."
    )
    try:
        _, new_session_id = await loop.run_in_executor(
            None, lambda: run_claude(SEED_PROMPT, session_id=None, model=model)
        )
    except Exception as exc:
        await status_msg.edit_text(f"❌ Failed to seed new session: {exc}")
        return
    set_session(chat_id, new_session_id)
    await status_msg.edit_text(
        f"✅ *Session compacted.*\n\n"
        f"*Summary:*\n{summary[:800]}{'…' if len(summary) > 800 else ''}\n\n"
        f"New session `{new_session_id}` is ready.",
        parse_mode=ParseMode.MARKDOWN,
    )


async def cmd_model(update: Update, ctx: ContextTypes.DEFAULT_TYPE) -> None:
    chat_id = update.effective_chat.id
    if not _is_allowed(chat_id):
        return
    args = ctx.args
    current = get_model(chat_id)
    if not args:
        lines = [f"🤖 Current model: `{current}`\n", "Available models:"]
        for m in AVAILABLE_MODELS:
            marker = " ✅" if m == current else ""
            lines.append(f"  • `{m}`{marker}")
        lines.append("\nUse `/model <name>` to switch.")
        await update.message.reply_text("\n".join(lines), parse_mode=ParseMode.MARKDOWN)
        return
    requested = args[0].strip()
    aliases = {"opus": "claude-opus-4-6", "sonnet": "claude-sonnet-4-6", "haiku": "claude-haiku-4-5-20251001"}
    resolved = aliases.get(requested.lower(), requested)
    if resolved not in AVAILABLE_MODELS:
        await update.message.reply_text(
            f"❌ Unknown model `{requested}`.\n\nAvailable:\n" +
            "\n".join(f"  • `{m}`" for m in AVAILABLE_MODELS),
            parse_mode=ParseMode.MARKDOWN,
        )
        return
    set_model(chat_id, resolved)
    clear_session(chat_id)
    await update.message.reply_text(
        f"✅ Switched to `{resolved}`.\nSession cleared — next message starts fresh.",
        parse_mode=ParseMode.MARKDOWN,
    )


# ─── Direct operation helpers ─────────────────────────────────────────────────

async def _run_subprocess(cmd: str, cwd: str, timeout: int = 30) -> str:
    try:
        proc = await asyncio.create_subprocess_shell(
            cmd,
            stdout=asyncio.subprocess.PIPE,
            stderr=asyncio.subprocess.STDOUT,
            cwd=cwd,
        )
        stdout, _ = await asyncio.wait_for(proc.communicate(), timeout=timeout)
        output = stdout.decode("utf-8", errors="replace").strip()
    except asyncio.TimeoutError:
        return f"⏱ Timed out after {timeout}s"
    except Exception as exc:
        return f"❌ {exc}"
    if not output:
        return "(no output)"
    if len(output) > 3500:
        output = output[:3500] + "\n… (truncated)"
    return output


# ─── Filesystem & shell commands ──────────────────────────────────────────────

async def cmd_pwd(update: Update, ctx: ContextTypes.DEFAULT_TYPE) -> None:
    chat_id = update.effective_chat.id
    if not _is_allowed(chat_id):
        return
    await update.message.reply_text(f"📁 `{get_workdir(chat_id)}`", parse_mode=ParseMode.MARKDOWN)


async def cmd_cd(update: Update, ctx: ContextTypes.DEFAULT_TYPE) -> None:
    chat_id = update.effective_chat.id
    if not _is_allowed(chat_id):
        return
    if not ctx.args:
        await update.message.reply_text("Usage: `/cd <path>`", parse_mode=ParseMode.MARKDOWN)
        return
    current = get_workdir(chat_id)
    new_path = os.path.normpath(os.path.join(current, " ".join(ctx.args)))
    if not os.path.isdir(new_path):
        await update.message.reply_text(f"❌ Not a directory: `{new_path}`", parse_mode=ParseMode.MARKDOWN)
        return
    set_workdir(chat_id, new_path)
    await update.message.reply_text(f"📁 `{new_path}`", parse_mode=ParseMode.MARKDOWN)


async def cmd_ls(update: Update, ctx: ContextTypes.DEFAULT_TYPE) -> None:
    chat_id = update.effective_chat.id
    if not _is_allowed(chat_id):
        return
    workdir = get_workdir(chat_id)
    raw = " ".join(ctx.args) if ctx.args else ""
    target = os.path.normpath(os.path.join(workdir, raw)) if raw else workdir
    try:
        entries = sorted(os.scandir(target), key=lambda e: (not e.is_dir(), e.name.lower()))
        lines = [f"{'📁' if e.is_dir() else '📄'} {e.name}" for e in entries]
        body = "\n".join(lines) if lines else "(empty)"
    except Exception as exc:
        await update.message.reply_text(f"❌ {exc}")
        return
    await update.message.reply_text(f"`{target}`\n\n{body}", parse_mode=ParseMode.MARKDOWN)


async def cmd_read(update: Update, ctx: ContextTypes.DEFAULT_TYPE) -> None:
    chat_id = update.effective_chat.id
    if not _is_allowed(chat_id):
        return
    if not ctx.args:
        await update.message.reply_text("Usage: `/read <path>`", parse_mode=ParseMode.MARKDOWN)
        return
    path = os.path.normpath(os.path.join(get_workdir(chat_id), " ".join(ctx.args)))
    try:
        with open(path, encoding="utf-8", errors="replace") as f:
            content = f.read(6000)
        if len(content) >= 6000:
            content += "\n… (truncated)"
    except Exception as exc:
        await update.message.reply_text(f"❌ {exc}")
        return
    await _send_code(update, f"`{path}`", content)


async def cmd_bash(update: Update, ctx: ContextTypes.DEFAULT_TYPE) -> None:
    chat_id = update.effective_chat.id
    if not _is_allowed(chat_id):
        return
    if not ctx.args:
        await update.message.reply_text("Usage: `/bash <command>`", parse_mode=ParseMode.MARKDOWN)
        return
    cmd = " ".join(ctx.args)
    await ctx.bot.send_chat_action(chat_id=chat_id, action=ChatAction.TYPING)
    output = await _run_subprocess(cmd, get_workdir(chat_id))
    await _send_code(update, f"$ `{cmd}`", output)


async def cmd_git(update: Update, ctx: ContextTypes.DEFAULT_TYPE) -> None:
    chat_id = update.effective_chat.id
    if not _is_allowed(chat_id):
        return
    if not ctx.args:
        await update.message.reply_text("Usage: `/git <subcommand> [args]`", parse_mode=ParseMode.MARKDOWN)
        return
    git_args = " ".join(ctx.args)
    await ctx.bot.send_chat_action(chat_id=chat_id, action=ChatAction.TYPING)
    output = await _run_subprocess(f"git {git_args}", get_workdir(chat_id))
    await _send_code(update, f"$ `git {git_args}`", output)


async def cmd_grep(update: Update, ctx: ContextTypes.DEFAULT_TYPE) -> None:
    chat_id = update.effective_chat.id
    if not _is_allowed(chat_id):
        return
    if not ctx.args:
        await update.message.reply_text("Usage: `/grep <pattern> [path]`", parse_mode=ParseMode.MARKDOWN)
        return
    pattern = ctx.args[0]
    rel_path = ctx.args[1] if len(ctx.args) > 1 else "."
    target = os.path.normpath(os.path.join(get_workdir(chat_id), rel_path))
    grep_cmd = f"grep -rn -I {shlex.quote(pattern)} {shlex.quote(target)} 2>&1 | head -60"
    await ctx.bot.send_chat_action(chat_id=chat_id, action=ChatAction.TYPING)
    output = await _run_subprocess(grep_cmd, get_workdir(chat_id))
    await _send_code(update, f"$ `grep -rn {pattern} {rel_path}`", output)


# ─── Settings command ──────────────────────────────────────────────────────────

async def cmd_settings(update: Update, ctx: ContextTypes.DEFAULT_TYPE) -> None:
    chat_id = update.effective_chat.id
    if not _is_allowed(chat_id):
        return
    tools = ", ".join(ALLOWED_TOOLS) if ALLOWED_TOOLS else "all"
    lines = [
        "⚙️ *Current settings*\n",
        f"Model: `{get_model(chat_id)}`",
        f"Working dir: `{get_workdir(chat_id)}`",
        f"Session: `{get_session(chat_id) or 'none'}`",
        f"Skip permissions: `{SKIP_PERMISSIONS}`",
        f"Allowed tools: `{tools}`",
        f"\n_/model · /cd · /new_",
    ]
    await update.message.reply_text("\n".join(lines), parse_mode=ParseMode.MARKDOWN)


# ─── Main message handler ──────────────────────────────────────────────────────

async def handle_message(update: Update, ctx: ContextTypes.DEFAULT_TYPE) -> None:
    chat_id = update.effective_chat.id
    if not _is_allowed(chat_id):
        await update.message.reply_text("⛔ Access denied.")
        return
    user_text = update.message.text or ""
    if not user_text.strip():
        return
    session_id = get_session(chat_id)
    model = get_model(chat_id)
    log.info("chat=%s session=%s model=%s message=%r", chat_id, session_id, model, user_text[:80])
    await ctx.bot.send_chat_action(chat_id=chat_id, action=ChatAction.TYPING)
    accumulated = ""
    new_session_id = session_id or ""
    sent_message = None
    try:
        for chunk in stream_claude(
            message=user_text,
            session_id=session_id,
            allowed_tools=ALLOWED_TOOLS,
            skip_permissions=SKIP_PERMISSIONS,
            model=model,
        ):
            if chunk.text:
                accumulated += chunk.text
                if sent_message is None and len(accumulated) > 50:
                    sent_message = await update.message.reply_text(
                        accumulated[:TG_MAX_LEN] + ("…" if len(accumulated) > TG_MAX_LEN else "")
                    )
                elif sent_message is not None and len(accumulated) % 200 < 20:
                    try:
                        await sent_message.edit_text(
                            accumulated[:TG_MAX_LEN] + ("…" if len(accumulated) > TG_MAX_LEN else "")
                        )
                    except Exception:
                        pass
            if chunk.is_final:
                new_session_id = chunk.session_id or new_session_id
        if new_session_id:
            set_session(chat_id, new_session_id)
        final_text = accumulated.strip() or "(no response)"
        if sent_message is not None:
            try:
                await sent_message.edit_text(final_text[:TG_MAX_LEN])
            except Exception:
                pass
            for overflow in _split(final_text[TG_MAX_LEN:]):
                await update.message.reply_text(overflow)
        else:
            await _send_chunks(update, final_text)
    except Exception as exc:
        log.exception("Error handling message")
        await update.message.reply_text(f"❌ Error: {exc}")


# ─── Hook HTTP server ──────────────────────────────────────────────────────────

async def _http_notify_server(app: Application) -> None:
    from aiohttp import web

    async def handle_hook(request: web.Request) -> web.Response:
        try:
            data = await request.json()
        except Exception:
            return web.Response(status=400, text="invalid json")
        event = data.get("event", "event")
        message = data.get("message", "")
        session_id = data.get("session_id", "")
        text = f"🔔 *Hook: {event}*"
        if message:
            text += f"\n{message}"
        if session_id:
            text += f"\n`session: {session_id}`"
        from session_store import all_sessions
        for chat_id_str in all_sessions():
            try:
                await app.bot.send_message(
                    chat_id=int(chat_id_str), text=text, parse_mode=ParseMode.MARKDOWN,
                )
            except Exception as e:
                log.warning("Could not notify chat %s: %s", chat_id_str, e)
        return web.Response(text="ok")

    hook_app = web.Application()
    hook_app.router.add_post("/hook", handle_hook)
    runner = web.AppRunner(hook_app)
    await runner.setup()
    site = web.TCPSite(runner, "127.0.0.1", 8765)
    await site.start()
    log.info("Hook HTTP server on http://127.0.0.1:8765/hook")


# ─── Entry point ──────────────────────────────────────────────────────────────

async def post_init(app: Application) -> None:
    await app.bot.set_my_commands([
        BotCommand("help",     "List all commands"),
        BotCommand("new",      "Start a fresh Claude session"),
        BotCommand("session",  "Show current session ID"),
        BotCommand("sessions", "List all sessions with stats"),
        BotCommand("resume",   "Switch to a session by ID"),
        BotCommand("compact",  "Summarise + restart session (saves tokens)"),
        BotCommand("model",    "View or switch Claude model"),
        BotCommand("pwd",      "Show working directory"),
        BotCommand("cd",       "Change working directory"),
        BotCommand("ls",       "List directory contents"),
        BotCommand("read",     "Read a file"),
        BotCommand("bash",     "Run a shell command"),
        BotCommand("git",      "Run a git command"),
        BotCommand("grep",     "Search files"),
        BotCommand("settings", "Show all current config"),
        BotCommand("status",   "Check bot health"),
    ])
    try:
        import aiohttp  # noqa: F401
        asyncio.create_task(_http_notify_server(app))
    except ImportError:
        log.warning("aiohttp not installed — hook server disabled. pip install aiohttp")


def main() -> None:
    app = (
        Application.builder()
        .token(TELEGRAM_TOKEN)
        .post_init(post_init)
        .build()
    )
    app.add_handler(CommandHandler("start",    cmd_start))
    app.add_handler(CommandHandler("help",     cmd_help))
    app.add_handler(CommandHandler("new",      cmd_new))
    app.add_handler(CommandHandler("session",  cmd_session))
    app.add_handler(CommandHandler("sessions", cmd_sessions))
    app.add_handler(CommandHandler("resume",   cmd_resume))
    app.add_handler(CommandHandler("compact",  cmd_compact))
    app.add_handler(CommandHandler("model",    cmd_model))
    app.add_handler(CommandHandler("pwd",      cmd_pwd))
    app.add_handler(CommandHandler("cd",       cmd_cd))
    app.add_handler(CommandHandler("ls",       cmd_ls))
    app.add_handler(CommandHandler("read",     cmd_read))
    app.add_handler(CommandHandler("bash",     cmd_bash))
    app.add_handler(CommandHandler("git",      cmd_git))
    app.add_handler(CommandHandler("grep",     cmd_grep))
    app.add_handler(CommandHandler("settings", cmd_settings))
    app.add_handler(CommandHandler("status",   cmd_status))
    app.add_handler(MessageHandler(filters.TEXT & ~filters.COMMAND, handle_message))
    log.info("Bot starting… (polling)")
    app.run_polling(drop_pending_updates=True)


if __name__ == "__main__":
    main()
```

---

### `telegram-claude-bridge/requirements.txt`

```
python-telegram-bot==21.*
python-dotenv>=1.0
aiohttp>=3.9
```

---

### `telegram-claude-bridge/.env.example`

```
# Required — get from @BotFather on Telegram
TELEGRAM_TOKEN=your_telegram_bot_token_here

# Comma-separated Telegram chat IDs allowed to use the bot.
# Leave empty to allow everyone. Find your ID via @userinfobot.
ALLOWED_CHAT_IDS=123456789

# Default Claude model for all chats (can be overridden per chat with /model)
# Options: claude-opus-4-6 | claude-sonnet-4-6 | claude-haiku-4-5-20251001
CLAUDE_MODEL=claude-sonnet-4-6

# Set true to skip Claude Code permission prompts (use with caution)
SKIP_PERMISSIONS=false

# Restrict tools (comma-separated). Leave empty to allow all.
# Example: ALLOWED_TOOLS=Read,Glob,Grep,Bash
ALLOWED_TOOLS=

# Hook server URL (must match bot's listening address)
HOOK_URL=http://127.0.0.1:8765/hook

# Path to session persistence file
SESSION_STORE_PATH=sessions.json
```

---

## After creating files, tell the user

After writing all 6 files, print this setup summary:

```
✅ Telegram-Claude Code bridge created in ./telegram-claude-bridge/

Setup:
  1. cd telegram-claude-bridge
  2. pip install -r requirements.txt
  3. cp .env.example .env  →  fill in TELEGRAM_TOKEN and ALLOWED_CHAT_IDS
  4. python bot.py

Optional task monitoring hooks — add to ~/.claude/settings.json:
  {
    "hooks": {
      "Stop":       [{"matcher": "", "hooks": [{"type": "command", "command": "python FULL_PATH/notify.py"}]}],
      "PreToolUse": [{"matcher": "Bash", "hooks": [{"type": "command", "command": "python FULL_PATH/notify.py"}]}]
    }
  }

Find your Telegram chat ID: message @userinfobot on Telegram.
```

Replace FULL_PATH with the absolute path of the current working directory.
