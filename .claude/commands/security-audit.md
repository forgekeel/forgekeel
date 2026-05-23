Run a full security audit of the codebase.

Steps:
1. Delegate to security-auditor agent
2. Check: RLS policies, auth flows, env var exposure, input validation
3. Check: Server Actions authorization, middleware protection, CORS
4. Check: secrets in code, console.log of sensitive data, .env in git
5. Report all findings by severity: CRITICAL / HIGH / MEDIUM / LOW
6. Generate fix recommendations

Usage: /security-audit
