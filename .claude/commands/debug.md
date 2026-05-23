Diagnose and fix a bug following Forgekeel block protocol.

Steps:
1. Reproduce or understand the error
2. Classify: context issue / real bug / broken dep / architecture / env / ticket too big
3. Generate 3 hypotheses ordered by probability
4. Create minimal validation plan
5. Implement lowest-impact fix
6. Run validation: pnpm lint && pnpm typecheck && pnpm build
7. Verify fix actually resolves the issue
8. Checkpoint commit with fix description

Usage: /debug [describe the bug or paste error]
