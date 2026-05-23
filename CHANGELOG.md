# Changelog

All notable changes to Forgekeel are documented here.
Format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/); versioning follows [SemVer](https://semver.org/).

## [0.1.0] — 2026-05-23

First public release. Open-core of the Forgekeel methodology.

### Added
- **7 specialized subagents**: `architect`, `builder`, `tester`, `security-auditor`, `designer`, `ui-reviewer`, `researcher`. Read-only and write roles enforced.
- **10 slash commands**: `/feature`, `/debug`, `/migrate`, `/audit-rls`, `/security-audit`, `/scan-repo`, `/design-iterate`, `/review`, `/status`, `/close-ticket`.
- **KERNEL quality gate**: 6-dimension scored rubric (Clarity / Scope / Context / Risk / Validation / Priority, 100 points total). Minimum 80 to execute, 60–79 triggers `architect` review, < 60 rejects.
- **Per-project constitution template**: declares stack, principles, design tokens, MCPs, restrictions.
- **Learnings loop**: `/close-ticket` appends ticket close logs to `.claude/constitution/learnings.md` so the project remembers what worked and what didn't.
- **`/design-iterate` producer/critic loop**: `designer` ↔ `ui-reviewer`, max 3 cycles, refuses to run without declared design tokens.
- README with positioning, KERNEL example, install steps; `docs/quickstart.md` end-to-end walkthrough.

### Notes
- Forgekeel is opinionated and stack-locked to **Next.js + Supabase + TypeScript + Tailwind v4 + shadcn/ui + pnpm**. Adapting to other stacks requires editing the agents directly. There is no plan to make Forgekeel stack-agnostic — opinions are the point.
- Used internally to ship real projects since April 2026 before this public release.
