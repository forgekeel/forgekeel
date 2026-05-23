Iterate a UI component or screen with independent visual review.

This command orchestrates the `designer` and `ui-reviewer` agents in a producer/critic loop. Use it whenever the deliverable is a piece of UI where visual quality matters and code-only review is not enough.

## Pre-flight
1. Confirm the brief includes: target route or component path, viewports to support (desktop/mobile/both), and any reference (screenshot, Figma node, existing page to match).
2. Confirm `.claude/constitution/project.md` exists in the project and declares design tokens (palette, typography, spacing). If missing, STOP and ask the user to populate it before iterating — without tokens the designer will hallucinate values.
3. Confirm the dev server is running on a known URL. If not, start it and capture the URL.
4. Confirm Playwright MCP is connected: `claude mcp list` should show `playwright: ✓ Connected`.

## Loop
Maximum 3 full cycles. Each cycle:

1. **DESIGN** — delegate to `designer` with the brief, the rendered URL, and (if cycle > 1) the previous reviewer verdict.
2. Wait for designer handoff (status CONVERGED or ESCALATED).
3. **REVIEW** — delegate to `ui-reviewer` with the rendered URL and the list of files the designer modified.
4. Read the verdict.
5. Decision:
   - **APPROVED** → exit loop, go to Close
   - **APPROVED WITH NOTES** → exit loop, log SHOULD FIX and NICE TO HAVE as follow-up tickets, go to Close
   - **REJECTED** → if cycle < 3, feed MUST FIX list back to `designer` and start next cycle. If cycle = 3, escalate to user.

## Escalation
If after 3 cycles the verdict is still REJECTED, do NOT continue. Output:
- All screenshots from the final cycle (desktop + mobile)
- Full list of MUST FIX items still open
- Designer's hypothesis for why convergence failed
- Recommended next action (split the component, revise the brief, add missing tokens, etc.)

## Close
On exit (approved or escalated):
1. Make a checkpoint commit: `feat(design): <component> — <approved|escalated after N cycles>`
2. Append a learning entry to `.claude/constitution/learnings.md`:
   - Component / route
   - Cycles used
   - Final verdict
   - Tokens consumed
   - What converged it (or what blocked it)
3. Report summary: cycles used, files modified, final verdict, screenshot paths, follow-up tickets created.

## Hard rules
- The `designer` NEVER closes its own work. Always handoff to `ui-reviewer`.
- The `ui-reviewer` NEVER edits files. Verdict only.
- If the project has no constitution with design tokens, refuse to iterate — generic output is the failure mode this command exists to prevent.
- Maximum 3 full design→review cycles. No exceptions.

Usage: /design-iterate [brief]
