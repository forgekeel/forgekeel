Close a ticket with proper documentation.

Steps:
1. Verify all acceptance criteria are met
2. Run full validation: lint + typecheck + build + tests
3. Generate close log:
   - Ticket ID
   - What was done
   - What problem it solved
   - What went wrong (if anything)
   - How it was resolved
   - What should not be repeated
   - Context to keep for future tickets
4. Append the close log to `.claude/constitution/learnings.md` in the project (create the file if it doesn't exist). One entry per ticket, most recent at top. Format each entry with heading `## [TICKET-ID] — YYYY-MM-DD` followed by the fields from step 3.
5. Final commit: `feat(TICKET-ID): description`
6. Report summary

Usage: /close-ticket [TICKET-ID]
