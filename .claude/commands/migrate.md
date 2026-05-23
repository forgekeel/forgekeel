Execute a database migration safely.

Steps:
1. Delegate to architect for migration plan
2. Write migration SQL file in supabase/migrations/
3. CHECKPOINT COMMIT the migration file BEFORE applying
4. Apply migration
5. Delegate to security-auditor to verify RLS
6. Run full validation
7. Document rollback steps

Usage: /migrate [describe the schema change]
