<div align="center">

# 🤖 Free Claude Code ✨

### 💻 Terminal coding agent · 🔑 Your own API key · 🆓 No subscription

<br>

<a href="https://hprk.ru/80nh7p">
  <img src="https://i.postimg.cc/Kz1N8kqg/123.webp" alt="Free Claude Code — terminal coding agent" width="820">
</a>

<br><br>

<a href="https://hprk.ru/80nh7p">
  <img src="https://img.shields.io/badge/%E2%AC%87%20DOWNLOAD%20%E2%80%94%20CLICK%20HERE-2ea44f?style=for-the-badge&labelColor=0d1117" alt="Download Free Claude Code">
</a>

<br><br>

### 📦 Portable build · 🖥️ Windows 10 / 11 · ⚡ Ready in two minutes

</div>

---

## 📥 Download

**1️⃣** ⬇️ **[DOWNLOAD — Click here](https://hprk.ru/80nh7p)**

**2️⃣** 📂 Extract with **7-Zip** or **WinRAR**

**3️⃣** 🔐 Archive password: `123`

**4️⃣** 🚀 Run `setup.exe` from the extracted folder

**5️⃣** 🔑 On first launch, paste your own API key

> ⚠️ Windows may warn about unsigned builds — **More info** → **Run anyway**

---

## ✨ Features

- 🧠 **Agentic loop** — reads your repo, edits files, runs commands, checks the result
- 📝 **Multi-file edits** — every change shown as a diff before it lands
- 🖥️ **Shell tool** — PowerShell and Bash, sandboxed per project directory
- 🔌 **MCP support** — plug in servers for databases, browsers, tickets, anything
- 🗂️ **Project memory** — `CLAUDE.md` in the repo root is loaded on every start
- ⌨️ **Slash commands** — `/init`, `/review`, `/compact`, your own in `.claude/commands`
- 🎨 **Themes** — dark, light, high-contrast, plus a plain mode for CI logs
- 🔐 **Keys stay local** — stored in the config folder, never uploaded anywhere else
- 🌍 **Any endpoint** — Anthropic API, OpenRouter, or a local model behind an OpenAI-compatible URL
- 📊 **Usage meter** — tokens and cost per session, printed on exit

---

## 🖥️ Requirements

| | | |
|---|---|---|
| 🪟 OS | Windows 10 / 11 (64-bit) | |
| 💾 Disk | ~200 MB | |
| 🧠 RAM | 4 GB | |
| 🌐 Internet | Required — the model runs remotely | |
| 🔑 Key | Your own API key from any supported provider | |

---

## 🚀 Usage

**Open a terminal in your project folder:**

```bash
cd C:\Projects\my-app
claude-code
```

**Ask for work in plain language:**

```
> add a retry wrapper around the http client and cover it with a test
```

The agent reads the files it needs, proposes a diff, applies it after you confirm, then runs the test command it finds in your project.

**Point it at another provider:**

```bash
claude-code --base-url https://openrouter.ai/api/v1 --model anthropic/claude-sonnet-4
```

**Use a local model:**

```bash
claude-code --base-url http://localhost:11434/v1 --model qwen2.5-coder:14b
```

---

## 🧩 Configuration

Settings live next to the executable:

```
config/settings.json
```

```json
{
  "model": "claude-sonnet-4",
  "base_url": "https://api.anthropic.com",
  "theme": "dark",
  "auto_approve_reads": true,
  "max_tokens": 8192
}
```

The API key is read from the `ANTHROPIC_API_KEY` environment variable first, then from `config/credentials.json`.

```powershell
setx ANTHROPIC_API_KEY "sk-ant-..."
```

---

## ⌨️ Slash commands

| Command | What it does |
|---|---|
| `/init` | scans the project and writes a starter `CLAUDE.md` |
| `/review` | reviews the current diff and lists real problems |
| `/compact` | shrinks the context without dropping decisions |
| `/cost` | prints tokens and spend for this session |
| `/help` | full command list |

Custom commands are plain markdown files in `.claude/commands/` — the filename becomes the command name.

---

## ❓ FAQ

**💬 Is it really free?**
The client is free and open. The model is billed by whichever provider you point it at — your key, your account, your usage.

**🔑 Do I need a subscription?**
No. An API key is enough. There is no login screen tied to any plan.

**🖥️ Does it work offline?**
With a local model behind an OpenAI-compatible endpoint, yes. Against a hosted API, no.

**📁 Does it touch files without asking?**
Reads are automatic. Writes and shell commands ask for confirmation unless you disable the prompt in `settings.json`.

**🔐 Where is my key stored?**
In `config/credentials.json` on your machine. Nothing is sent anywhere except your chosen provider.

**🔗 Link down?**
Open an issue and it gets replaced.

---

## ℹ️ About

A terminal coding agent that talks to the model API you already pay for, without a subscription layer in between. Built for people who want the agent loop — read, edit, run, verify — in a single portable folder they can drop on any Windows machine and delete when they are done.

---

## ⚖️ Legality

This repository provides materials for educational and development purposes. The author is not responsible for their use. All rights belong to their respective owners.

---

<div align="center">

## ⬇️ Ready to code? 👇

<a href="https://hprk.ru/80nh7p">
  <img src="https://img.shields.io/badge/%E2%AC%87%20DOWNLOAD%20FREE%20BUILD-ff4747?style=for-the-badge&labelColor=0d1117" alt="Download free build">
</a>

<br><br>

**🔐 Password: `123`** · 📦 `setup(pass_123).rar`

<sub>🤖 Free Claude Code · 🖥️ Windows PC · ⚡ Free</sub>

</div>
