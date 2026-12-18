# 📖 USAGE — Agent Workflow

How to use the Agent Workflow skill after installation.

---

## 🔌 How It Works

A skill is loaded by the agent, not by you. Once the skill is installed in a skill directory, the agent sees it in its available skills list and loads `SKILL.md` automatically before non-trivial tasks.

**You do not need to do anything per-session.** The protocol applies whenever the agent picks it up.

## 💬 Prompting Tips

The skill works best when it is active. If a session feels off-topic or sloppy, nudge it:

```text
Load your agent-workflow skill and follow it for this task.
```

For projects where you want the protocol enforced without any skill system, copy the protocol into your project's `AGENTS.md` instead — see below.

## 🗂️ Alternative: Project AGENTS.md (no skill system required)

Some agents (Kilo, Codex CLI, and other AGENTS.md-aware tools) automatically read `AGENTS.md` from the project root on every session. If your agent does not support skill directories, use this method instead:

```bash
# from your project root
mkdir -p .agent-docs
curl -o AGENTS.md https://raw.githubusercontent.com/Foxdim/agent-workflow/main/SKILL.md
```

This makes the protocol part of the project context: the agent reads it every session, so the rules persist across conversations without any skill discovery.

> **Note:** `AGENTS.md` is auto-loaded into context, so keep it lean. `SKILL.md` is already compact (~35 lines) and suitable for direct use.

## 🧠 Project Memory Files

When the protocol is active, the agent maintains two files in your project (only for substantive work):

| File | Purpose |
|---|---|
| `.agent-docs/PROJECT.md` | Purpose, stack, commands, module map (~50 lines) |
| `.agent-docs/CHANGE.md` | One-line changelog bullets per topic per day |

These are created and updated by the agent per the protocol. Review them occasionally to catch drift.

## ✅ What to Expect

With the protocol active, the agent should:

- Read `.agent-docs/` before substantive changes.
- Check available skills before UI/multi-file/domain work.
- Reuse existing patterns and dependencies.
- Run build/lint/test before claiming success.
- Never commit secrets or run destructive commands unasked.

## 🩹 Troubleshooting

**The skill is not picked up**
- Verify `SKILL.md` is directly inside the skill directory (not nested in a subfolder).
- Check your agent's skill discovery path and restart the agent/session.

**The protocol is ignored in a session**
- Explicitly ask: *"Follow your agent-workflow protocol."*
- Or use the `AGENTS.md` method above for always-on enforcement.

**Conflicting rules with the project's own AGENTS.md**
- Project `AGENTS.md` and user-level instructions take precedence; merge the protocol into your `AGENTS.md` rather than running both.