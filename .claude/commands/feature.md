Execute a feature ticket following Forgekeel methodology.

Steps:
1. Read the ticket completely before starting
2. Verify KERNEL score per `.claude/methodology/KERNEL.md` (>= 80 required; 60-79 requires architect first; < 60 reject)
3. Identify delegation chain based on ticket type
4. If > 5 files affected: delegate to architect FIRST
5. Execute with builder
6. Run validation: pnpm lint && pnpm typecheck && pnpm build
7. If UI change: delegate to ui-reviewer
8. If DB/auth change: delegate to security-auditor
9. Make checkpoint commits at each substantial step
10. Final commit with ticket ID
11. Report: summary, files modified, commands run, validation status, risks

Usage: /feature [paste ticket here]
