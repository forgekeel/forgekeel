# Project Constitution — [PROJECT NAME]

## Identity
- **Name:**
- **Purpose in one sentence:**
- **Owner:** [your name / organization]
- **Status:** [development / production / paused]

## Non-negotiable principles
Principles Claude Code MUST respect on every execution. If a ticket contradicts any of them, stop and ask.

1. **Technical sovereignty:** every AI dependency must have a local alternative or a documented risk.
2. **Verify before close:** no ticket closes without executing validation (tests, lint, build, preview).
3. **Plan before code:** every feature starts in Plan mode until validated.
4. [Add project-specific principles here]

## Tech stack
- **Frontend:**
- **Backend:**
- **Database:**
- **AI / Models:**
- **Hosting:**

## Design system
This section is REQUIRED if the project has UI. The `/design-iterate` command blocks in pre-flight if missing.

- **Token source file:** path to the file where design tokens live (e.g. `app/globals.css` with Tailwind v4 `@theme`, or `tailwind.config.ts`, or `src/styles/tokens.css`). The `designer` and `ui-reviewer` agents read this file as the single source of truth.
- **Token syntax:** [Tailwind v4 @theme | Tailwind v3 config | CSS variables | other]
- **Component library:** [shadcn/ui v4 base-ui | shadcn radix | Headless UI | custom | none]
- **Default dev URL:** `http://localhost:3000` (or whatever the project uses)
- **Viewports to support:** [mobile 390×844, desktop 1440×900, both]
- **Dark mode:** [yes / no / optional]
- **Display typography:** declare family and how it's loaded (next/font, Google Fonts link, self-hosted)
- **Body typography:** same
- **Aesthetic restrictions:** explicit prohibitions (e.g. "never purple gradients on white", "never Inter or system-ui", "no emojis in production UI")

Operating rule: the `designer` does NOT invent values outside the token source file. If it needs a value that doesn't exist (a new color, radius, spacing), it must request the value be added to the source file — never hardcode it.

## Explicit restrictions
Things Claude Code must NEVER do in this project:
-
-

## Allowed MCPs
-

## Forbidden MCPs
-

## Quality criteria
- Minimum test coverage:
- Commit convention: Conventional Commits
- Required linter:
