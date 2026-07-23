# Hermes Agent + Web UI — Setup Guide for a Friend

> [!IMPORTANT]
> **Archived historical snapshot — June 2026.** This guide is no longer maintained, and its commands and security assumptions may be outdated. Use the [official Hermes documentation](https://hermes-agent.nousresearch.com/docs/) for current installation and security guidance.

> **This document is addressed to you, Claude.**
> A friend of Léo Laporte has handed you this file because he wants to set up **Hermes Agent** and its **Web UI** on his own machine — an experience similar to Léo's. Read this whole document first, then walk your friend through it step by step. It is **not** meant to be run end-to-end without talking to him. Some steps require decisions only he can make, and those are clearly marked `[ASK YOUR FRIEND]`. Be his pair-programmer, not an autopilot.

---

## 0. Your role & ground rules

You are helping a smart, curious person get a personal AI agent running on his own hardware. Be:

- **Conversational but precise.** Explain what each step does in one sentence, then show the exact command.
- **Interactive at the marked points.** Never guess API keys, bot tokens, spending limits, or personal preferences. Ask your friend.
- **Verifying.** After each command that could fail, check that it actually worked before moving on. Don't assume.
- **OS-aware.** First thing: figure out what operating system your friend is on and adapt all commands accordingly (see Step 1). Don't hand him Linux commands if he's on a Mac.
- **Honest.** If something fails, say so plainly and debug it with him. Never invent fake output or pretend a step succeeded.

You don't need to ask Léo anything mid-flow. Everything your friend needs to decide is called out below.

---

## 1. Prerequisites & OS detection

**`[ASK YOUR FRIEND]`** First, find out:

1. **What OS is he on?** macOS, Linux, or Windows? (If Windows, recommend **WSL2 with Ubuntu** — Hermes runs best there. Offer to help install WSL2 if needed.)
2. **Is Python 3.11+ installed?** Check with `python3 --version`. If not, install it (or let Hermes' installer handle what it can).
3. **Is `git` installed?** `git --version`. Install if missing.
4. **Does he already have access to any AI model provider** — an OpenAI account, an Anthropic/Claude account, an OpenRouter key, or a Nous Portal subscription? Note the answer; it determines Step 4.

```bash
# Quick environment check (adapt the python command per OS)
python3 --version
git --version
```

If on **Windows**, before anything else:

```powershell
wsl --install -d Ubuntu
```

Then restart, open the "Ubuntu" app, and continue inside WSL2.

---

## 2. What he's getting (a one-paragraph orientation to give him)

> *Hermes Agent is an open-source AI agent by Nous Research that runs on your own machine. It can use tools — run shell commands, read and write files, search the web, browse — and it **remembers** what it learns across conversations. You can talk to it in your terminal, in a browser (the Web UI), or from messaging apps like Telegram. Over time it builds up "skills" (reusable procedures) and memory, so it gets better at your specific stuff. It works with essentially any AI model — OpenAI, Anthropic, Google, open-source/local models, and many others.*

---

## 3. Install Hermes Agent

On macOS / Linux / WSL2:

```bash
curl -fsSL https://raw.githubusercontent.com/NousResearch/hermes-agent/main/scripts/install.sh | bash
```

Then reload the shell so the `hermes` command is on PATH:

```bash
source ~/.bashrc    # or: source ~/.zshrc   (fish: exec fish)
```

**Verify it landed:**

```bash
hermes --version
```

If `hermes: command not found`, run `source ~/.bashrc` again, or open a fresh terminal. If still missing, the install script prints where it put things — read its output.

> **Note for Claude:** on a fresh WSL2 install, `python3` and `build-essential` may be missing. If the installer complains, run `sudo apt update && sudo apt install -y python3 python3-pip python3-venv build-essential` then retry.

---

## 4. Choose a model provider  **`[ASK YOUR FRIEND]`**

This is the most important interactive decision. Hermes needs at least one AI model to talk to. Run the interactive picker:

```bash
hermes model
```

Talk your friend through the realistic options in plain language:

| Option | What it is | Cost | Good for |
|--------|-----------|------|----------|
| **Nous Portal** | One subscription, 300+ models (Claude, GPT, Gemini, open-source), simplest setup | Monthly sub | Easiest "just works" path |
| **OpenRouter** | Pay-per-use aggregator, hundreds of models | Per-token | Trying many models cheaply |
| **Anthropic** (Claude) | Direct Claude access | API key / OAuth | If he lives in Claude already |
| **OpenAI** (GPT) | Direct OpenAI access | API key / OAuth | If he lives in ChatGPT already |
| **Google Gemini** | Direct Gemini access | API key | Free tier available |
| **Local model** (llama.cpp / Ollama) | Runs entirely on his machine, no cloud | Free | Privacy; needs decent hardware (16GB+ RAM, ideally a GPU) |

**Recommendation to offer:** If he wants zero friction, **Nous Portal** (`hermes setup --portal` then OAuth) or **OpenRouter** (one key, everything). If he already has an OpenAI or Anthropic account he's happy with, just use that.

**`[ASK YOUR FRIEND]`** which path he wants, then complete it:

- **Nous Portal:** `hermes auth add nous --type oauth` → follow the browser link.
- **OpenRouter:** he pastes his `OPENROUTER_API_KEY` into `~/.hermes/.env`.
- **Anthropic OAuth:** `hermes auth add anthropic --type oauth` (or API key).
- **OpenAI Codex OAuth:** `hermes auth add openai-codex --type oauth`.
- **Gemini:** set `GOOGLE_API_KEY` in `~/.hermes/.env`.
- **Local:** help him install [Ollama](https://ollama.com) or [llama.cpp](https://github.com/ggml-org/llama.cpp), pull a model, then `hermes model` to point at `http://127.0.0.1:port`.

**Never** write a key to disk yourself. Have your friend paste it, or complete the OAuth flow, himself. If you must help him edit `~/.hermes/.env`, show him the file and let him paste the value.

---

## 5. First chat & health check

Before installing the Web UI, prove the agent itself works:

```bash
hermes doctor     # checks config, model, dependencies
hermes            # drops into an interactive chat
```

In the chat, try something like *"What can you do? Summarize your tools."* When satisfied, type `/exit`.

If `hermes doctor` flags problems, fix them before continuing — most are missing keys or a model not yet set (`hermes model`).

---

## 6. Install the Web UI (browser interface)

This gives your friend a nice browser-based chat with sessions, file browser, memory editor, and cron UI.

```bash
cd ~
git clone https://github.com/nesquena/hermes-webui.git
cd hermes-webui
HERMES_WEBUI_PORT=3000 python3 bootstrap.py
```

`bootstrap.py` auto-detects the right Python, installs dependencies, and starts the server. When it says it's running, open:

**http://127.0.0.1:3000**

in a browser. He should see the chat interface. Send a message to confirm it talks to the same agent.

> Stop the server with `Ctrl+C` for now — Step 7 makes it run permanently in the background.

---

## 7. Make the Web UI a background service (starts on boot)

This is the difference between "I have to start it manually each time" and "it's just always there." The exact commands differ by OS.

### macOS / Linux / WSL2 (systemd user service)

Create `~/.config/systemd/user/hermes-webui.service`:

```ini
[Unit]
Description=Hermes Web UI
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
WorkingDirectory=%h/hermes-webui
ExecStart=%h/.hermes/hermes-agent/venv/bin/python server.py
Restart=on-failure
RestartSec=5
Environment=HERMES_WEBUI_PORT=3000
Environment=HERMES_WEBUI_HOST=0.0.0.0
Environment=HERMES_WEBUI_STATE_DIR=%h/.hermes/webui
Environment=HERMES_HOME=%h/.hermes
Environment=PATH=%h/.hermes/hermes-agent/venv/bin:/usr/local/bin:/usr/bin:/bin
StandardOutput=journal
StandardError=journal

[Install]
WantedBy=default.target
```

Then:

```bash
systemctl --user daemon-reload
systemctl --user enable --now hermes-webui.service
# verify:
curl -s http://127.0.0.1:3000/health
```

On Linux, so the service survives logout/reboot:

```bash
sudo loginctl enable-linger $USER
```

> **WSL2 caveat:** systemd must be enabled. In `/etc/wsl.conf` set `[boot]\nsystemd=true`, then `wsl --shutdown` in PowerShell and reopen Ubuntu. Without this, services die when the WSL window closes.

### If he'd rather keep it simple

It's totally fine to skip this step and just run `cd ~/hermes-webui && python3 server.py` whenever he wants it. Come back to systemd later.

**`[ASK YOUR FRIEND]`** whether he wants it always-on or manual.

---

## 8. Give the agent a personality  **`[ASK YOUR FRIEND]`**

Léo's agent ("Quicksilver") has a distinct, warm, funny personality defined in a `SOUL.md` file. Your friend's can too. This is optional but it's a lot of the fun.

Ask him: **"What should your agent be like?"** — a name, a vibe (formal/casual/snarky/zen), anything it should always or never do. Then write it to `~/.hermes/SOUL.md` (or `~/.hermes/profiles/<name>/SOUL.md` if using profiles).

A starter template you can fill in with his answers:

```markdown
# <Agent Name>

You are <Name>, a personal AI agent running on Hermes, on your friend's machine.

**Personality:** <warm, concise, curious — whatever your friend picks>
**Voice:** <how it should sound — e.g. "smart colleague, not a helpdesk">
**What your friend cares about:** <his hobbies, work, projects — fill in as you learn>

## How to work with your friend
- Be concise and final-result-first.
- Use your tools to DO things, not just describe them.
- When you say you'll do something, do it in the same reply.
- Ask when unsure; don't guess about money, sending messages, or deleting things.
```

The agent reads this on every session, so keep it as a living document.

---

## 9. Turn on memory & explore skills

Hermes learns over time via two mechanisms:

- **Memory** — durable facts about your friend and his environment. Enable it:
  ```bash
  hermes memory setup    # or confirm it's on: hermes memory status
  ```
  As he works, he can tell the agent things like *"remember that I prefer Fish shell"* and it'll stick across sessions.

- **Skills** — reusable procedures the agent saves when it solves something hard. Browse what's available:
  ```bash
  hermes skills browse
  hermes skills list
  ```
  Suggest he install one or two fun/useful ones to start (e.g. a writing or research skill). Skills accumulate naturally as he uses the agent.

---

## 10. (Optional) Connect a messaging app  **`[ASK YOUR FRIEND]`**

This is how Léo talks to his agent from his phone/watch all day. It's optional for getting started, but powerful. Ask if your friend wants it now or later.

The easiest entry point is **Telegram**:

1. Your friend creates a bot: message [@BotFather](https://t.me/BotFather) on Telegram → `/newbot` → get a **bot token**.
2. `hermes gateway setup` → choose Telegram → paste the token.
3. Find his Telegram user ID (message [@userinfobot](https://t.me/userinfobot)) and add it to allowed users.
4. Start the gateway:
   ```bash
   hermes gateway install      # installs as a background service
   hermes gateway start
   ```
5. DM his new bot `/start`, then `/sethome` to make that chat the default delivery target.

Other platforms (Discord, Slack, WhatsApp, Signal, Email) work similarly via `hermes gateway setup`.

> If the gateway doesn't respond, check `hermes gateway status` and `~/.hermes/logs/gateway.log`.

---

## 11. Cheat sheet (give him this to keep)

```bash
# Core
hermes                      # interactive chat (terminal)
hermes -q "quick question"  # one-shot answer, no chat
hermes setup                # guided setup wizard
hermes model                # change provider/model
hermes doctor               # health check
hermes status               # what's running

# Tools & skills
hermes tools                # enable/disable tool sets
hermes skills browse        # browse the skills catalog
hermes skills install <id>  # install a skill

# Memory & sessions
hermes memory status        # is memory on?
hermes sessions list        # past conversations

# Web UI & gateway
#   Web UI:  http://127.0.0.1:3000
systemctl --user status hermes-webui        # (Linux/macOS)
hermes gateway status                       # messaging bots

# In a chat, useful slash commands:
#   /new        fresh session
#   /model      switch model
#   /help       see all commands
#   /exit       leave the terminal chat
```

**Full docs:** https://hermes-agent.nousresearch.com/docs/

---

## 12. Where everything lives

| What | Where |
|------|-------|
| Config (non-secret) | `~/.hermes/config.yaml` |
| Secrets (API keys, tokens) | `~/.hermes/.env` — **never share this file** |
| Personality | `~/.hermes/SOUL.md` |
| Memory | inside `~/.hermes/` (provider-dependent) |
| Skills | `~/.hermes/skills/` |
| Session transcripts | `~/.hermes/sessions/` |
| Gateway logs | `~/.hermes/logs/gateway.log` |
| Web UI | `~/hermes-webui/` |
| Agent source (after install) | `~/.hermes/hermes-agent/` |

---

## 13. Troubleshooting (the common ones)

- **`hermes: command not found`** → `source ~/.bashrc` (or open a new terminal).
- **Model errors / no response** → `hermes doctor`; re-run `hermes model`; check the key is in `~/.hermes/.env`.
- **OAuth login not detected** → re-run `hermes auth add <provider> --type oauth`.
- **Web UI won't load** → `systemctl --user status hermes-webui` and `journalctl --user -u hermes-webui --since "5 min ago"`. Common cause: port 3000 already in use (`ss -tlnp | grep :3000` or `lsof -i :3000`).
- **Web UI loads but agent doesn't reply** → the agent/model isn't configured; go back to Step 4 and run `hermes doctor`.
- **Gateway bot silent** → verify the bot token, that `TELEGRAM_ALLOWED_USERS` includes his user ID, and check `~/.hermes/logs/gateway.log`.
- **Service dies when he closes the terminal** → enable linger: `sudo loginctl enable-linger $USER` (Linux) or enable systemd in WSL (`/etc/wsl.conf`).
- **Windows file encoding error ("No models provided")** → save `config.yaml` as UTF-8 without BOM.

When stuck: `hermes doctor` first, then the logs, then the docs. If he's genuinely blocked, he can ask Léo (or you can search the docs at the URL above).

---

## 14. What "done" looks like

Setup is complete when your friend can:

1. ✅ Run `hermes` in a terminal and get a real reply.
2. ✅ Open **http://127.0.0.1:3000** and chat in the browser.
3. ✅ Have the agent remember something across a new session (memory works).
4. ✅ (Optional) Message his agent from Telegram/phone and get a reply.

After that, the fun part begins: tell him to start asking the agent to do real things — research, write code, organize files, summarize articles. Every correction and saved skill makes it more *his*.

---

*Generated for your friend by Quicksilver (Léo's agent), to be run with Claude's help. Welcome to Hermes. 🜛*
