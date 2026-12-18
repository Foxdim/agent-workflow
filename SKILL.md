---
name: agent-workflow
description: "Project workflow bootstrapper and WORKING PROTOCOL installer. Load on the FIRST turn of every new session (unless AGENTS.md containing '<!-- agent-workflow -->' is already loaded in context), AND whenever the user explicitly asks to set up the workflow with phrases like 'init workflow', 'install workflow', 'setup agent workflow', 'workflow kur', 'workflow başlat', 'ajan workflow oluştur', or 'protokolü ekle'."
metadata:
  version: "1.1.0"
---

# AGENT WORKFLOW BOOTSTRAP

Execute this state machine before handling the user's task:

## Case 1: Explicit Install Trigger ("init workflow", "install workflow", "setup agent workflow", "workflow kur", "protokolü ekle", "workflow başlat")
An explicit trigger always overrides any previous "No" (`declined`) decision.

1. Read `AGENTS.md` in the project root (if it exists).
2. **Already installed:** If `AGENTS.md` already contains `<!-- agent-workflow -->` or `# WORKING PROTOCOL`, do **not** modify `AGENTS.md`. Reply in one concise line (in the user's language) that the working protocol is already present in `AGENTS.md` and no changes were made.
3. **Not installed:**
   - Respect any active scope lock ("review only", "do not edit"); if locked, report it and stop.
   - If `AGENTS.md` exists, append a blank line followed by the protocol block between `BEGIN PROTOCOL` and `END PROTOCOL` below (excluding the `BEGIN PROTOCOL` / `END PROTOCOL` lines, keeping `<!-- agent-workflow -->`) to the end of `AGENTS.md`. Never overwrite existing `AGENTS.md` content.
   - If `AGENTS.md` does not exist, create `AGENTS.md` with that protocol block.
   - If `.agents/agent-workflow.json` exists, update it to `{"declined": false, "installed": true}`.
   - Reply in one concise line (in the user's language) that `# WORKING PROTOCOL` was added to `AGENTS.md` and is now active for this project.

## Case 2: Automatic First-Turn Check (any other first message in a session)
1. **Check `AGENTS.md`:** Check whether `AGENTS.md` in context (or by reading `AGENTS.md` in the project root) already contains `<!-- agent-workflow -->` or `# WORKING PROTOCOL`.
   - **If present:** Do **not** ask anything and do **not** edit `AGENTS.md`. Follow the protocol and handle the user's request directly.
2. **Check remembered "No" decision:** Try reading `.agents/agent-workflow.json` in the project root.
   - **If it exists and `"declined": true`:** Do **not** ask again (neither in this session nor in future sessions). Proceed directly with the user's request.
3. **Respect scope locks:** If the user's message forbids file changes ("review only", "do not edit", "sadece incele"), do not prompt or write files; handle their request directly.
4. **Prompt Yes / No once:** Ask the user in their language using the `question` tool (or a 1-line Yes/No prompt if no structured question tool is available):
   - **Header:** `Agent Workflow`
   - **Question (match user's language):**
     - EN: `Install the fixed WORKING PROTOCOL into this project's AGENTS.md?`
     - TR: `Bu projeye sabit çalışma protokolü (AGENTS.md workflow) kurulsun mu?`
   - **Option 1 — Yes (`Yes, install` / `Evet, kur`):** Create or append the protocol block (between `BEGIN PROTOCOL` and `END PROTOCOL`, keeping `<!-- agent-workflow -->`) into project root `AGENTS.md`. Then immediately follow the protocol and fulfill the user's original message.
   - **Option 2 — No (`No, don't ask again` / `Hayır, tekrar sorma`):** Write `{"declined": true}` to `.agents/agent-workflow.json` in the project root so this choice is remembered across sessions (until the user explicitly triggers installation). Do not create or modify `AGENTS.md`, never ask again, and immediately fulfill the user's original message.

<!-- BEGIN PROTOCOL -->
<!-- agent-workflow -->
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
<!-- END PROTOCOL -->