# Quickstart

Get Forgekeel running in a project in under five minutes.

## Prerequisites

- A project on **Next.js + Supabase + TypeScript** (other stacks need adaptation)
- [Claude Code](https://docs.claude.com/en/docs/claude-code) installed
- Optional: [Playwright MCP](https://github.com/microsoft/playwright-mcp) for `/design-iterate`

## 1. Install

Clone Forgekeel somewhere stable, then drop its `.claude/` folder into your project:

```bash
git clone https://github.com/forgekeel/forgekeel ~/forgekeel
cd YOUR_PROJECT
cp -r ~/forgekeel/.claude .
```

A symlink also works if you want to track upstream:

```bash
ln -s ~/forgekeel/.claude .claude   # macOS/Linux
```

After this, your project has:

```
YOUR_PROJECT/
├── .claude/
│   ├── agents/
│   ├── commands/
│   ├── constitution/
│   └── methodology/
└── ...your project files
```

## 2. Fill in the constitution

Every project Forgekeel touches needs a constitution declaring its identity, principles, stack, and design tokens. The agents read it before acting.

```bash
cp .claude/constitution/template.md .claude/constitution/project.md
```

Open `project.md` and fill in at minimum:

- **Identity** — name, purpose, owner
- **Tech stack** — frontend/backend/DB/AI/hosting versions
- **Design system** — token source file path, syntax, component library, viewports

The `/design-iterate` command refuses to run if the design tokens section is empty. This is on purpose: without declared tokens, the designer agent hallucinates values.

## 3. Verify

Open Claude Code in your project. Run:

```
/status
```

You should see a snapshot of your branch, dirty files, and any open tickets. If `/status` is not recognized, double-check `.claude/commands/status.md` exists.

## 4. First ticket

Write a small ticket. Forgekeel's KERNEL gate expects six dimensions covered. Example:

```
Title: Add "Forgot password?" link to /login

Clarity:    Add a link below the password field on the /login page that
            navigates to /reset-password.
Scope:      Link only. No reset flow logic. No tests in this ticket.
Context:    Affects app/(auth)/login/page.tsx. The /reset-password route
            already exists.
Risk:       None — UI only, no auth, no DB.
Validation: Manual: visit /login, click the link, end up on /reset-password.
Priority:   Unblocks the reset flow that ships next sprint.
```

Then run:

```
/feature [paste ticket]
```

Forgekeel scores it (this one should score 90+), executes via `builder`, runs lint/typecheck/build, and reports.

## 5. Close the ticket

When you're done:

```
/close-ticket [TICKET-ID]
```

This verifies acceptance criteria, runs full validation, and appends a learning entry to `.claude/constitution/learnings.md`. That file compounds across tickets — by ticket 20, your project has a written history of what worked, what didn't, and what not to repeat.

## Where to go next

- **UI work:** `/design-iterate [brief]` for a producer/critic loop. Requires Playwright MCP.
- **DB changes:** `/migrate` — always triggers `security-auditor` for RLS review.
- **Bug hunt:** `/debug [paste error]` — hypothesis-ranked diagnosis.
- **Audit:** `/security-audit` for a full pass before a release.

## Troubleshooting

**Agents don't appear in Claude Code.** Check that `.claude/agents/` exists at the project root and contains the `.md` files with frontmatter.

**`/design-iterate` refuses to run.** The design tokens section in `project.md` is empty. Fill it in — token source file path, syntax, viewports.

**KERNEL keeps rejecting tickets.** That's the feature. Re-read the rubric: Clarity, Scope, Context, Risk, Validation, Priority. Be specific. The first few tickets are calibration.

## Going deeper

The full judgment layer — the *how to think* with Forgekeel, why KERNEL works, how to wire memory across sessions without leaking — ships as a paid companion. [Watch the repo](https://github.com/forgekeel/forgekeel) for the release.
