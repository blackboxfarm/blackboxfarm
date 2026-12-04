# Blackboxfarm backend export — read-only findings (no changes)

No implementation. Answer only.

## Verified
- Backend: external, user-connected Supabase project (not Lovable Cloud).
- Project ref: `apxauapuusmgwbbzjgfl`
- Organization ID: `iuexolsjvefvhrthpmer`
- Lovable does not hold this project's service role key or database password.

## Unknown (no access from here)
- Organization name, owner email, member list, sign-in method (email / GitHub / Google SSO).

## Owner sign-in path
1. Sign in at supabase.com/dashboard with each candidate account (email, GitHub, Google).
2. Open https://supabase.com/dashboard/org/iuexolsjvefvhrthpmer — a 404 or "no access" means wrong account.
3. Project: https://supabase.com/dashboard/project/apxauapuusmgwbbzjgfl
4. If no account works: Supabase support (dashboard Help / supabase.com/support) with project ref + org ID.

## Official export paths (Supabase side, owner only)
- Database: Project → Database → Backups (download if plan allows), or Project Settings → Database → connection string, then `supabase db dump` / `pg_dump` (schema + data; include `auth` schema for users and password hashes).
- Auth users: contained in the `auth` schema of that dump; Authentication → Users shows them but has no bulk export button.
- Private Storage: no dashboard bulk export; download per bucket in Storage UI, or copy via the S3-compatible endpoint (Project Settings → Storage → S3 access keys) or Storage API with the service role key. Note: object metadata is in `storage` schema of the dump; file bytes are not.
- Exact menu labels can vary by Supabase dashboard version — unverified from here.

## Can Lovable export it?
- No. Lovable's export (Cloud → Database backups) applies only to Lovable Cloud projects. For an external connection, Lovable docs state data, users and files are managed in the Supabase dashboard. Disconnecting does not alter the data.
