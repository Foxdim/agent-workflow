# 📖 USAGE — Agent Workflow

How to manage and use the Agent Workflow skill across your projects.

---

## 🔌 How It Works

Agent Workflow uses an **opt-in once, remember forever** lifecycle per project:

1. **First Message in a Project (Yes / No Prompt)**
   - On the first message of a session, if the project root `AGENTS.md` does not yet contain `<!-- agent-workflow:start -->` (and you have not declined before), the agent asks **once** whether to install `# WORKING PROTOCOL` into `AGENTS.md`:
     - **Yes, install:** Creates `AGENTS.md` (or appends to your existing `AGENTS.md` without overwriting anything), activates the protocol, and immediately continues with your original request.
     - **No, don't ask again:** Saves `{"declined": true}` in `.agents/agent-workflow.json` without creating `AGENTS.md`. Future sessions remember this decision and will not prompt again.
2. **Already Installed (`AGENTS.md` Present)**
   - When `AGENTS.md` already contains `# WORKING PROTOCOL`, the agent loads it automatically on every session without asking or duplicating anything.
3. **Project-Level Commands (`install` & `remove`)**
   - **`agent-workflow install`** — Installs `# WORKING PROTOCOL` into `AGENTS.md` at any time (overriding any prior **No** decision). If already present, the agent confirms it is installed and makes no changes.
   - **`agent-workflow remove`** — Removes only the `<!-- agent-workflow:start -->` ... `<!-- agent-workflow:end -->` block from `AGENTS.md` (preserving any other custom project rules, or deleting `AGENTS.md` if nothing else remains) and sets `{"declined": true}` in `.agents/agent-workflow.json` so future sessions do not prompt automatically. Existing `.agent-docs/` files are preserved.

## 💬 Commands & Example Prompts

**Install workflow into the current project**
```text
agent-workflow install
```

**Remove workflow from the current project**
```text
agent-workflow remove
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
*(Scope locks always win: the agent will neither prompt to install nor write to `AGENTS.md` or `.agent-docs/`.)*

## 🗂️ Manual Setup (without skill discovery)

If your coding tool reads `AGENTS.md` from the project root on every session but does not support skill directories, copy the block from `<!-- agent-workflow:start -->` through `<!-- agent-workflow:end -->` in `SKILL.md` directly into your project root `AGENTS.md`.

## 🧠 Project Memory Files

Once `# WORKING PROTOCOL` is active in `AGENTS.md`, the agent maintains two files in your project (only during substantive file-changing work — never for Q&A, reviews, or tiny fixes):

| File | Purpose |
|---|---|
| `.agent-docs/PROJECT.md` | Purpose, stack, build/test commands, module map, conventions (~50 lines max) |
| `.agent-docs/CHANGE.md` | 1–3 one-line changelog bullets per topic under `## YYYY-MM-DD` / `### [Topic]` |

If you declined or removed the workflow, `.agents/agent-workflow.json` stores `{"declined": true}` so the agent remembers not to ask again. Run `agent-workflow install` whenever you want to enable it.

## ✅ What to Expect

With the protocol installed in `AGENTS.md`, the agent will:

- Reply concisely in your language while keeping code identifiers and comments in clean ASCII English.
- Read `.agent-docs/PROJECT.md` and `CHANGE.md` before substantive changes.
- Check `<available_skills>` and load the best domain skill before non-trivial UI/multi-file/specialized work.
- Reuse existing patterns and installed packages without adding unasked bloat.
- Run relevant build/lint/test checks and test a hard edge case before replying.
- Never print/commit secrets or run destructive commands unasked.

## 🩹 Troubleshooting

**The first-turn prompt did not appear**
- Verify `SKILL.md` is directly inside the skill directory (`~/.agents/skills/agent-workflow/SKILL.md` or `~/.claude/skills/agent-workflow/SKILL.md`), not nested in an extra subfolder.
- Check if `.agents/agent-workflow.json` has `"declined": true` from an earlier session, or if `AGENTS.md` already contains `<!-- agent-workflow:start -->`.
- Smaller/faster models can occasionally skip first-turn skill discovery; run `agent-workflow install` once in chat to write `# WORKING PROTOCOL` into `AGENTS.md` permanently.

**Re-enabling after declining or removing**
- Type `agent-workflow install` in chat (which overrides `"declined": true`), or delete `.agents/agent-workflow.json`.

**Existing `AGENTS.md` in the project**
- `agent-workflow install` never overwrites an existing `AGENTS.md`; it appends `# WORKING PROTOCOL` to the end.
- `agent-workflow remove` strips only the `<!-- agent-workflow:start -->` ... `<!-- agent-workflow:end -->` section and leaves the rest of your `AGENTS.md` intact.