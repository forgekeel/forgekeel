Audit Row Level Security policies on all Supabase tables.

Steps:
1. List all tables in supabase/migrations/
2. For each table, check: SELECT, INSERT, UPDATE, DELETE policies
3. Verify auth.uid() usage is correct
4. Check for tables WITHOUT any RLS policy (CRITICAL)
5. Verify service_role is not exposed in client code
6. Report: table, policy, status (OK/MISSING/WEAK)

Usage: /audit-rls
