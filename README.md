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

Agent Workflow is a behavior skill for AI coding agents.

It defines how the agent should approach real work: read project memory before making changes, load the right skill before writing code, reuse existing patterns instead of inventing new ones, verify before replying, and never touch secrets or run destructive commands unasked.

Instead of ad-hoc, inconsistent agent behavior, Agent Workflow enforces a small set of high-leverage rules that apply to every task, in every project.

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

This skill works passively: once installed, the agent follows the protocol on every task automatically. No special prompt required.

Full details, prompting tips and troubleshooting: [USAGE.md](USAGE.md).

### 🗂️ Alternative: Project AGENTS.md (no skill system required)

Agents that read `AGENTS.md` from the project root (Kilo, Codex CLI, and other AGENTS.md-aware tools) load it automatically in every session. To enforce the protocol without a skill directory, copy it into your project:

```bash
curl -o AGENTS.md https://raw.githubusercontent.com/Foxdim/agent-workflow/main/SKILL.md
```

The protocol persists across all conversations in that project — no skill discovery needed.

You can also invoke it explicitly to reset behavior on a messy session:

**Enforce the protocol**
```text
Follow your agent-workflow protocol:
read .agent-docs/ before changing anything,
and verify the build before replying.
```

**Start a feature with project memory**
```text
Implement this feature following the agent-workflow skill.
Create .agent-docs/PROJECT.md and CHANGE.md if missing.
```

**Run a safe review**
```text
Review this module (do not edit).
Follow the agent-workflow safety and scope rules.
```

**Verify before merge**
```text
Before we finish, run the relevant build and tests
as the agent-workflow verification step requires.
```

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