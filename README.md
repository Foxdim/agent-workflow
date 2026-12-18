# 🤖 Agent Workflow

<p align="center">
  <img src="https://img.shields.io/badge/AGENT-WORKFLOW-7C5CFC?style=for-the-badge&logo=githubactions&logoColor=white" />
  <img src="https://img.shields.io/badge/AI-CODING%20SKILL-00A67E?style=for-the-badge&logo=openai&logoColor=white" />
  <img src="https://img.shields.io/badge/LICENSE-MIT-blue?style=for-the-badge" />
</p>

**A structured engineering protocol for AI coding agents.**

Agent Workflow gives your coding agent a repeatable working protocol: project memory, skill selection, implementation discipline, safety constraints, and verification — so it works like a disciplined engineer, not a chatbot with a terminal.

<p align="center">

🌐 **[FOXDIM](https://www.foxdim.com)** · ⭐ **[GitHub Repository](https://github.com/Foxdim/agent-workflow)**

</p>

---

## 🚀 What is Agent Workflow?

Agent Workflow is a project onboarding and engineering protocol skill for AI coding agents.

When you start working in a project, it checks whether `# WORKING PROTOCOL` is installed in the project root `AGENTS.md`:
- **First-chat onboarding:** Asks once (**Yes / No**) whether to install the fixed workflow into `AGENTS.md`.
- **Remembers "No":** If you decline, it saves `{"declined": true}` in `.agents/agent-workflow.json` and never asks again in future sessions.
- **On-demand trigger:** Whenever you say `"init workflow"` (or `"workflow kur"`), it checks `AGENTS.md` — appending the protocol if missing (even after a previous "No"), or doing nothing if already present.

Once written to `AGENTS.md`, the agent follows a consistent, high-leverage protocol in every session: read project memory before making changes, load the right skill before writing code, reuse existing patterns instead of inventing new ones, verify before replying, and never touch secrets or run destructive commands unasked.

## ✨ Features

| 🧠 Project Memory | 🧩 Skill Selection |
|---|---|
| `.agent-docs/PROJECT.md` + `CHANGE.md` | Check `<available_skills>` before non-trivial work |
| Purpose, stack, module map in ~50 lines | Load the best matching skill automatically |
| One-line changelog per topic | Never combine competing design skills |
| Scope locks always respected | Skip skill calls for tiny edits |

| 🛠️ Working Style | 🔍 Verification |
|---|---|
| Inspect existing code first | Run build/lint/test before replying |
| Reuse installed packages, no bloat | Test one hard edge case |
| Real data when in scope | Revert broken parts after 2–3 attempts |
| Ask only on data-loss risk | Report only what was actually run |

| 🛡️ Safety | 🌍 Language |
|---|---|
| Never commit secrets or credentials | Reply in the user's language |
| No force ops, drops or restarts unasked | Clean ASCII English code identifiers |
| Read-only SSH unless explicitly asked | UI text follows the project language |
| Non-interactive build/test commands | No unsolicited documentation files |

## 📋 What the Protocol Covers

1. **Language** — reply in the user's language; keep code ASCII English.
2. **Project memory** — maintain `.agent-docs/PROJECT.md` and `CHANGE.md` for substantive work.
3. **Skills** — load the best matching skill before non-trivial tasks.
4. **Working style** — inspect first, reuse patterns, scale effort to the request.
5. **Safety** — no secrets, no destructive commands, no unsolicited restarts.
6. **Verification** — build/lint/test before replying; report only observed results.

---

## 📦 Installation

Clone the repository directly into your agent's skill directory.

### Claude Code

**Global installation**

Available across all your projects:

```bash
mkdir -p ~/.claude/skills

git clone https://github.com/Foxdim/agent-workflow.git \
~/.claude/skills/agent-workflow
```

**Project-level installation**

Available only in the current project:

```bash
mkdir -p .claude/skills

git clone https://github.com/Foxdim/agent-workflow.git \
.claude/skills/agent-workflow
```

### Kilo Code / OpenClaw / Compatible Agents

**Global installation**

```bash
mkdir -p ~/.agents/skills

git clone https://github.com/Foxdim/agent-workflow.git \
~/.agents/skills/agent-workflow
```

**Project-level installation**

```bash
mkdir -p .agents/skills

git clone https://github.com/Foxdim/agent-workflow.git \
.agents/skills/agent-workflow
```

> **Note:** Skill discovery directories may vary between coding agents and their versions. Check your agent's documentation if automatic discovery does not work.

### 📁 Directory Structure

After installation, the structure should look like this:

```text
agent-workflow/
├── SKILL.md
├── README.md
├── USAGE.md
└── LICENSE
```

**Important:** `SKILL.md` must be directly inside the skill directory.

### 🔍 Verify Installation

```bash
ls -la ~/.agents/skills/agent-workflow/
```

---

## 💡 Usage

Agent Workflow follows a clean **opt-in once, remember forever** flow per project:

1. **First Session Prompt (Yes / No):** On your first message in a project without `# WORKING PROTOCOL` in `AGENTS.md`, the agent asks once whether to install it:
   - **Yes (`Yes, install` / `Evet, kur`):** Creates or appends `# WORKING PROTOCOL` into `AGENTS.md` (without overwriting existing instructions) and immediately continues with your task.
   - **No (`No, don't ask again` / `Hayır, tekrar sorma`):** Stores `{"declined": true}` in `.agents/agent-workflow.json` so future sessions remember your preference and never ask again.
2. **Automatic in Every Future Session:** Once written into `AGENTS.md`, `AGENTS.md`-aware agents load the protocol automatically in every conversation with zero extra prompting.
3. **Explicit Trigger Anytime:** Even if you previously selected **No**, you can install (or check) the workflow at any time with a trigger phrase — if already present in `AGENTS.md`, it reports that and makes no changes.

**Trigger phrases (English & Turkish)**
```text
init workflow
install workflow
setup agent workflow
workflow kur
protokolü ekle
workflow başlat
```

**Start a feature with project memory**
```text
Implement this feature following the WORKING PROTOCOL.
Update .agent-docs/PROJECT.md and CHANGE.md as required.
```

**Run a safe read-only review (scope lock)**
```text
Review this module (do not edit).
```

Full lifecycle details, manual `AGENTS.md` setup, and troubleshooting: [USAGE.md](USAGE.md).

---

## 🔄 Updating

Already installed Agent Workflow? Update it using Git.

**Claude Code – Global**
```bash
cd ~/.claude/skills/agent-workflow
git pull
```

**Kilo Code – Global**
```bash
cd ~/.agents/skills/agent-workflow
git pull
```

For project-level installations, run `git pull` inside the corresponding project skill directory.

---

## 🎯 Design Philosophy

> Discipline beats improvisation.

Agent Workflow follows a few simple principles:

- 🧠 Memory over amnesia — know the project before touching it.
- 🧩 The right skill before the right guess.
- ♻️ Reuse what exists; add nothing unasked.
- 🛡️ Never surprise the user with destructive actions.
- ✅ Verified beats plausible — run it, don't assume it.
- 🤏 Ask only when data loss or contract break is at risk.

---

## 🤝 Contributing

Contributions, suggestions and improvements are welcome!

If you find a bug, have an idea or want to improve Agent Workflow:

- Open an issue.
- Suggest a new rule or refinement.
- Submit a pull request.

Every contribution helps make Agent Workflow better.

## 📄 License

This project is licensed under the **MIT License**.

See the [LICENSE](LICENSE) file for details.

---

<p align="center">

### ✨ Disciplined agents. Better code.

**Developed by FOXDIM**

🌐 [www.foxdim.com](https://www.foxdim.com)

[![FOXDIM](https://img.shields.io/badge/FOXDIM-Technology%20%26%20Software-6546D8?style=for-the-badge)](https://www.foxdim.com)

</p>