# 📖 USAGE — Agent Workflow

How to use the Agent Workflow skill after installation.

---

## 🔌 How It Works

Agent Workflow uses an **opt-in once, remember forever** lifecycle per project:

1. **First Message in a Project (Yes / No Prompt)**
   - On the first message of a session, if the project root `AGENTS.md` does not yet contain `<!-- agent-workflow -->` (and you haven't declined before), the agent asks **once** whether to install `# WORKING PROTOCOL` into `AGENTS.md`:
     - **Yes, install (`Evet, kur`):** Creates `AGENTS.md` (or appends to your existing `AGENTS.md` without overwriting anything), activates the protocol, and immediately continues with your original request.
     - **No, don't ask again (`Hayır, tekrar sorma`):** Saves `{"declined": true}` in `.agents/agent-workflow.json` without creating `AGENTS.md`. Future sessions remember this decision and will not prompt again.
2. **Already Installed (`AGENTS.md` Present)**
   - When `AGENTS.md` already contains `<!-- agent-workflow -->` / `# WORKING PROTOCOL`, the agent loads it automatically on every session without asking or duplicating anything.
3. **Explicit Trigger Anytime**
   - You can install (or verify) the workflow at any time — including in projects where you previously selected **No** — by saying one of the trigger phrases:
     - English: `init workflow`, `install workflow`, `setup agent workflow`
     - Turkish: `workflow kur`, `protokolü ekle`, `workflow başlat`, `ajan workflow oluştur`
   - If `AGENTS.md` already has the protocol, the agent simply confirms it is already present and makes no edits.
   - If missing, it appends `# WORKING PROTOCOL` to `AGENTS.md` and clears any previous `declined` state.

## 💬 Example Prompts

**Install on demand (or after previously declining)**
```text
init workflow
```
or in Turkish:
```text
workflow kur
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

If your coding tool reads `AGENTS.md` from the project root on every session but does not use skill directories, copy the `# WORKING PROTOCOL` section from `SKILL.md` (everything between `<!-- BEGIN PROTOCOL -->` and `<!-- END PROTOCOL -->`) into your project root `AGENTS.md`.

## 🧠 Project Memory Files

Once `# WORKING PROTOCOL` is active in `AGENTS.md`, the agent maintains two files in your project (only during substantive file-changing work — never for Q&A, reviews, or tiny fixes):

| File | Purpose |
|---|---|
| `.agent-docs/PROJECT.md` | Purpose, stack, build/test commands, module map, conventions (~50 lines max) |
| `.agent-docs/CHANGE.md` | 1–3 one-line changelog bullets per topic under `## YYYY-MM-DD` / `### [Topic]` |

If you declined the workflow prompt, `.agents/agent-workflow.json` stores `{"declined": true}` so the agent remembers not to ask again. Delete that file or say `init workflow` / `workflow kur` whenever you change your mind.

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
- Check if `.agents/agent-workflow.json` has `"declined": true` from an earlier session, or if `AGENTS.md` already contains `<!-- agent-workflow -->`.
- Smaller/faster models can occasionally skip first-turn skill discovery; say `init workflow` or `workflow kur` once to write `# WORKING PROTOCOL` into `AGENTS.md` permanently.

**Resetting a "No" (`declined`) decision**
- Simply type `init workflow` or `workflow kur` in chat (which overrides `"declined": true`), or delete `.agents/agent-workflow.json`.

**Existing `AGENTS.md` in the project**
- Agent Workflow never overwrites an existing `AGENTS.md`; it appends `# WORKING PROTOCOL` to the end if `<!-- agent-workflow -->` is not already present.