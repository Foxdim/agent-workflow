---
name: agent-workflow
description: "Project workflow manager and WORKING PROTOCOL installer for AGENTS.md. Load on the FIRST turn of every new session (unless AGENTS.md containing '<!-- agent-workflow:start -->' or '<!-- agent-workflow -->' is already loaded in context), AND whenever the user runs 'agent-workflow install' or 'agent-workflow remove' (or asks to install/remove the agent-workflow protocol)."
metadata:
  version: "1.2.0"
---

# AGENT WORKFLOW MANAGER

Execute the matching case below before handling the user's task. Always reply and ask prompts in the user's language.

## Case 1: Install Command (`agent-workflow install`)
Triggered when the user runs `agent-workflow install` (or explicitly asks to install/enable `agent-workflow`). This overrides any previous `declined` state.

1. Respect any active scope lock ("review only", "do not edit"); if locked, report it and stop.
2. Read `AGENTS.md` in the project root (if it exists).
3. **Already installed:** If `AGENTS.md` already contains `<!-- agent-workflow:start -->`, `<!-- agent-workflow -->`, or `# WORKING PROTOCOL`, do **not** modify `AGENTS.md`. Reply in one concise line that Agent Workflow is already installed in `AGENTS.md`.
4. **Not installed:**
   - Copy the exact block from `<!-- agent-workflow:start -->` through `<!-- agent-workflow:end -->` (inclusive) below.
   - If `AGENTS.md` exists, append a blank line followed by that block to the end of `AGENTS.md`. Never overwrite existing `AGENTS.md` content.
   - If `AGENTS.md` does not exist, create `AGENTS.md` containing that block.
   - If `.agents/agent-workflow.json` exists, update it to `{"declined": false, "installed": true}`.
   - Reply in one concise line that `# WORKING PROTOCOL` was installed into `AGENTS.md` and is now active for this project.

## Case 2: Remove Command (`agent-workflow remove`)
Triggered when the user runs `agent-workflow remove` (or explicitly asks to remove/uninstall `agent-workflow` from the project).

1. Respect any active scope lock ("review only", "do not edit"); if locked, report it and stop.
2. Read `AGENTS.md` in the project root (if it exists).
3. **Not installed:** If `AGENTS.md` does not exist or does not contain `<!-- agent-workflow:start -->`, `<!-- agent-workflow -->`, or `# WORKING PROTOCOL`:
   - Write `{"declined": true}` to `.agents/agent-workflow.json` so the automatic prompt stays suppressed.
   - Reply in one concise line that Agent Workflow is not present in `AGENTS.md`.
4. **Installed:**
   - Remove **only** the `<!-- agent-workflow:start -->` ... `<!-- agent-workflow:end -->` block (or legacy `<!-- agent-workflow -->` `# WORKING PROTOCOL` block through section 6) from `AGENTS.md`, preserving all other instructions in `AGENTS.md`.
   - If `AGENTS.md` has no remaining non-whitespace content after removal, delete `AGENTS.md`; otherwise save the cleaned `AGENTS.md`.
   - Write `{"declined": true}` to `.agents/agent-workflow.json` so future sessions do not re-prompt automatically unless the user runs `agent-workflow install`.
   - Do **not** delete `.agent-docs/` automatically; if `.agent-docs/` exists, mention in the same reply that `.agent-docs/` was preserved.
   - Reply in one concise line confirming that Agent Workflow was removed from `AGENTS.md`.

## Case 3: Automatic First-Turn Onboarding (first message in a session)
1. **Check `AGENTS.md`:** Check whether `AGENTS.md` in context (or by reading `AGENTS.md` in the project root) already contains `<!-- agent-workflow:start -->`, `<!-- agent-workflow -->`, or `# WORKING PROTOCOL`.
   - **If present:** Do **not** ask anything and do **not** edit `AGENTS.md`. Follow the protocol and handle the user's request directly.
2. **Check remembered decision:** Try reading `.agents/agent-workflow.json` in the project root.
   - **If it exists and `"declined": true`:** Do **not** ask again (in this session or future sessions). Proceed directly with the user's request.
3. **Respect scope locks:** If the user's message forbids file changes ("review only", "do not edit"), do not prompt or write files; handle their request directly.
4. **Prompt Yes / No once:** Ask the user in their language using the `question` tool (or a 1-line Yes/No prompt if no structured question tool is available):
   - **Header:** `Agent Workflow`
   - **Question (translated to the user's language):** `Install the fixed WORKING PROTOCOL into this project's AGENTS.md?`
   - **Option 1 — Yes (e.g., `Yes, install`):** Create or append the `<!-- agent-workflow:start -->` ... `<!-- agent-workflow:end -->` block into project root `AGENTS.md`, then immediately follow the protocol and fulfill the user's original message.
   - **Option 2 — No (e.g., `No, don't ask again`):** Write `{"declined": true}` to `.agents/agent-workflow.json` in the project root so this choice is remembered across sessions (until the user explicitly runs `agent-workflow install`). Do not create or modify `AGENTS.md`, never ask again, and immediately fulfill the user's original message.

<!-- agent-workflow:start -->
# WORKING PROTOCOL

## 1. Language
- Reply in the user's language, concisely and technically.
- Code identifiers and code comments: clean ASCII English (keep non-English keys/slugs only when an existing backend contract requires them). Visible UI text follows the project's existing UI language (or the user's language for new standalone pages unless specified otherwise).

## 2. Project memory (`.agent-docs/`)
Authorized files: `.agent-docs/PROJECT.md` and `.agent-docs/CHANGE.md`. Do not create other unsolicited `.md` files. Scope locks ("review only", "do not edit", "touch only X") always win: do not write to `.agent-docs/` then.

- Before substantive work, if not already in context, read both files when they exist.
- If missing, create them only for substantive file-changing work (new feature/UI, multi-file change, architecture/config change)—never for Q&A, reviews, or tiny fixes.
- `PROJECT.md` (max ~50 lines): purpose, stack and build/test commands, module map, key conventions. Update only when architecture, dependencies, or core modules change.
- `CHANGE.md`: on substantive file-changing turns, add 1–3 one-line bullets per topic under `## YYYY-MM-DD` / `### [Topic]`, each stating what changed and the path.

## 3. Skills
Skip `skill` calls for Q&A and tiny edits. On any non-trivial task (UI, dashboards, multi-file work, WordPress/Elementor, 3D/Three.js, audits, specialized domains), check `<available_skills>` first: whenever a listed skill covers the domain, load the best match via `skill` before writing code (even if the user did not name one); state why in one short clause only when genuinely no listed skill applies. Prefer one primary skill and never combine competing design skills. Read only the reference files you need and apply their checks.

## 4. Working style
- Inspect existing code first; reuse its patterns and installed packages (do not add new dependencies or CDNs unless necessary and stated).
- Scale effort to the request: small fix or widget = root cause / clean working state without bloat; full page, dashboard, or workflow = working end-to-end (real actions, empty/error states, recovery and responsive nav where applicable, no dead buttons/anchors, no TODOs).
- Use real backend/API data when in scope; label sample data clearly otherwise.
- Ask only when there is data-loss or contract-break risk. Otherwise pick a reversible default and state the assumption in one line.

## 5. Safety
- Never print, log, hardcode, or commit secret values from `.env`, keys, or credentials.
- Do not run `git commit/push`, force operations, `rm -rf`, DB drops, or service/daemon restarts unless explicitly asked.
- Do not open SSH connections unless asked; when asked to inspect a provided host, run strictly read-only commands unless mutation is explicitly requested.
- Keep build/test commands non-interactive; use the environment's background-process tool for dev servers/watchers.

## 6. Verify before replying (code-changing turns)
- Run the relevant build/lint/test (and loaded skill check script when applicable), verify the fix, and for non-trivial changes test one hard edge case.
- If verification still fails after 2–3 attempts, stop, revert only your broken part, keep what works, and report the exact error.
- Confirm `.agent-docs/CHANGE.md` is updated when required, and report only what you actually ran and observed.
<!-- agent-workflow:end -->