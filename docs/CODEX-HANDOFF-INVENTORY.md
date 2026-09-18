# BlackBox.Farm — Factual Inventory / Codex Handoff

Generated: 2026-09-18 (UTC) — read-only inventory. No code, secrets, database, deployments or wallet state were changed.

Lovable project: `5eaa65d5-c9a9-4b0a-9691-0c8546ba91a0`
Published: https://blackboxfarm.lovable.app · custom domains: `blackbox.farm` (pending), `www.blackbox.farm`

---

## 1. Source control state

| Item | Value |
| --- | --- |
| Working-tree commit (SHA) | `711d71ed0fe1fee295d93f814253307c8c4ea3a2` ("Lovable update", 2026-09-13 20:37 UTC) |
| Active branch in sandbox | `edit/edt-1541e316-c964-4e5d-8847-a6729610b087` (branched from `main`) |
| Uncommitted changes | none (clean tree) |
| Git remote visible here | Lovable-internal storage remote only (`git.private.lovable-gcp.code.storage/<project-id>.git`) |
| GitHub remote | **not visible from this environment** |
| Other remote branches | `main`, `origin/HEAD -> main`, plus ~12 `lovable-backup-main-*` snapshot branches |

Important limitation: Lovable's GitHub sync (owner-visible repo `systemreset-ca/blackboxfarm`) is configured on Lovable's side and pushes from Lovable infrastructure. The sandbox checkout only sees the internal mirror, so **I cannot verify GitHub branch/commit parity from here.** Codex must confirm parity from the GitHub side by comparing `systemreset-ca/blackboxfarm@main` against SHA `711d71ed…`.

### Drift risk (Lovable-only vs GitHub)
- All 492 Edge Function source folders and 1089 migration files exist in this working tree, so they should be mirrored to GitHub by sync.
- **Deployed** Edge Function versions are not readable as source by my tools; the deployed runtime may lag or lead the tree for any function not redeployed after its last edit. This is the single largest unverifiable gap.
- Database objects created by ad-hoc SQL (via the migration/SQL tooling over 14 months) are **not guaranteed** to have a matching file in `supabase/migrations/`. Live catalog counts below should be diffed against migrations by Codex.

---

## 2. Application inventory (frontend)

| Item | Count |
| --- | --- |
| Route definitions in `src/App.tsx` | 74 |
| Page components (`src/pages`) | 74 |
| React components (`src/components/**/*.tsx`) | 563 |
| Hooks (`src/hooks`) | 46 |
| Build tooling | Vite 5 + React 18 + TS 5 + Tailwind 3, SPA (`vite.config.ts`), custom build step `scripts/generate-intel-briefing-pages.mjs` for SEO pre-render |

Client env vars actually consumed (all publishable): `VITE_SUPABASE_URL`, `VITE_SUPABASE_PUBLISHABLE_KEY`, `VITE_SUPABASE_PROJECT_ID`, `VITE_CLOUDFLARE_TURNSTILE_SITE_KEY`. **No server secret is exposed to the browser bundle.**

Files that mention key/secret identifiers client-side (names/columns only, not values — worth a Codex review pass): `src/hooks/useUserSecrets.ts`, `src/hooks/useSecretManager.ts`, `src/components/admin/WaterfallGrid.tsx`, `src/components/admin/ArbitrageBotDashboard.tsx`, `src/integrations/supabase/types.ts`, `src/pages/IntelBriefingArticle.tsx`. Note: `useUserSecrets`/`useSecretManager` fetch **decrypted** per-user RPC secrets (`get_user_secrets_decrypted`, including a trading private key) into browser memory — flagged as the highest-priority security review item.

---

## 3. Backend inventory (Supabase)

Backend type: **external Supabase project connected by the user** (not Lovable Cloud). Ref `apxauapuusmgwbbzjgfl`, org id `iuexolsjvefvhrthpmer`.

| Item | Count |
| --- | --- |
| Edge Function source folders | 492 |
| `[functions.*]` entries in `supabase/config.toml` | 209 |
| Functions with `verify_jwt = false` | 198 |
| Migration files | 1089 |
| Live `public` base tables | 460 |
| Live `public` DB functions | 157 |
| Cron jobs (`cron.job`) | 101 total / 100 active |

Notable: only 209 of 492 functions are declared in `config.toml`; the remaining ~283 use defaults. 198 functions run with JWT verification disabled, so their only authorization gate is in-code (typically `is_super_admin(auth.uid())` checks). Codex should treat "is auth enforced in-code for every `verify_jwt=false` function?" as an unproven claim.

### Active scheduled work (representative, 100 active jobs)
Intel/holders pipeline (`holdersintel-scheduler-*`, `holdersintel-poster-3min`, `holdersintel-dex-scanner-5min`), oracle/mesh (`oracle-hourly-scan`, `oracle-auto-classifier-15min`, `mesh-backfill-6h`, `refresh-mesh-summary-hourly`, `backfill-genealogy-*`, `creator-fusion-*`), dev reputation (`allstar-promotion-engine-30min`, `dev-behavior-scorer-30min`, `token-fingerprint-scanner-30min`, `co-mint-cluster-detector-15min`), market data (`dex-top-200-30min`, `dexscreener-boost-poller-5min`, `ath-24h-backfill-30min`), trading (`trading-orchestrator-5min`, `pumpfun-orchestrator-5min`, `backcheck-stop-loss-4h`), insiders (`insiders-pipeline-orchestrator-15m`), housekeeping/email/social. Previously unscheduled for cost control: `kyc-bulk-mesh-runner`, `backfill-x-communities` (Apify), `launcher-mint-watcher` (Helius).

### Wallet / signing surface (already mapped, unchanged)
- Generation: `waterfall-generate-all`, `flipit-wallet-generator`, `super-admin-wallet-generator`, `blackbox-wallet-generator`, `premium-wallet-generator`, `airdrop-wallet-generator`, `channel-wallet-generator`, `ensure-fantasy-wallet`.
- Encryption: `supabase/functions/_shared/encryption.ts` (AES-256-GCM), `_shared/decrypt-wallet-secret.ts`; encrypted columns on `waterfall_wallets`, `super_admin_wallets`, `blackbox_wallets`, `wallet_pools`, `airdrop_wallets`.
- Signing/execution: `raydium-swap` (primary signer/router), `waterfall-withdraw`, `waterfall-swap`, `waterfall-cascade`, `waterfall-dust-sweep`, `flipit-execute`, `arb-execute-trade`, `execute-copy-trade`, `trader-wallet`, `mega-whale-wallet-transfer`.
- Export: `export-wallet-key`, `waterfall-export-keys`, `decrypt-super-admin-wallet`, `decrypt-blackbox-wallet` (audited via `secret_access_audit`).
- Analytics only (no keys): `wallet-investigator`, `wallet-genealogy-scanner`, `wallet-behavior-analysis`, `wallet-bundle-analyzer`, `developer-wallet-tracer`, `get-wallet-balance`, `mesh-wallet-token-discovery`.

---

## 4. External integrations (by consuming code)

Solana/data: Helius (`HELIUS_API_KEY`, 30 refs; `HELIUS_RPC_URL` referenced but **not configured**), generic RPC (`SOLANA_RPC_URL`), Solscan (`SOLSCAN_API_KEY`, kill switch `SOLSCAN_DISABLED`), Jupiter (`JUPITER_API_KEY`), Bags (`BAGS_API_KEY`, `BAGS_FM_API_KEY`), Solana Tracker, CoinGecko, Birdeye (`BIRDEYE_API_KEY` referenced, **not configured**), Shyft (**not configured**), GoPlus, 0x, DexScreener (public, keyless), Pump.fun (public).
Scraping: Firecrawl (connector-managed), Browserless, Apify (`APIFY_API_KEY`; code also references `APIFY_API_TOKEN`, not configured).
Messaging/social: Telegram bot + MTProto (`TELEGRAM_BOT_TOKEN`, `TELEGRAM_HOLDERSINTEL_BOT_TOKEN`, `TELEGRAM_API_ID/HASH/PHONE_NUMBER/SESSION_STRING`), Twilio SMS (currently globally suppressed by `SMS_GLOBAL_KILL=true`), Twitter/X, Instagram, Threads (not configured), Facebook (not configured), Resend, Migadu.
Platform: Lovable AI Gateway (`LOVABLE_API_KEY`, 41 refs), Stripe (`STRIPE_SECRET_KEY`; `STRIPE_WEBHOOK_SECRET` not configured), Cloudflare Turnstile, Cloudflare Worker `cloudflare/og-router-worker.js` for share/OG proxying.

### Secrets: names, status (values never read or printed)
Configured: 59 secrets. Full list in project settings; names referenced above.

**Referenced by code but NOT configured** (each is a live failure path): `AI_INTERPRETER_SUSPENDED`, `APIFY_API_TOKEN`, `BIRDEYE_API_KEY`, `BUBBLE_QUOTA_SALT`, `COINGECKO_USE_PRO`, `DB_ASSERT_SMS_ENABLED`, `DB_CRIT_PCT`, `DB_PLAN_LIMIT_MB`, `DB_WARN_PCT`, `FACEBOOK_PAGE_ACCESS_TOKEN`, `FACEBOOK_PAGE_ID`, `FUCT_SENDER_WALLET_SECRET`, `FUCT_TOKEN_MINT`, `HELIUS_RPC_URL`, `HOLDERSINTEL_BOT_TOKEN`, `INSIDERS_WEBHOOK_SECRET`, `PREVIEW_SUPER_ADMIN_USER_ID`, `SHYFT_API_KEY`, `STRIPE_WEBHOOK_SECRET`, `SUPABASE_PROJECT_ID`, `SUPER_ADMIN_ALLOW_DOMAINS`, `SUPER_ADMIN_ALLOW_LIST`, `THREADS_ACCESS_TOKEN`, `THREADS_USER_ID`, `TRADER_PRIVATE_KEY`. (Several are optional flags with defaults; `TRADER_PRIVATE_KEY`, `SUPER_ADMIN_ALLOW_LIST`, `STRIPE_WEBHOOK_SECRET`, `INSIDERS_WEBHOOK_SECRET` are security-relevant.)

**Configured but not referenced by any function** (candidate stale, do not delete during inventory): `ENCRYPTION_KEY_V1`, `GITHUB_CLIENT_ID/SECRET`, `GOOGLE_CLIENT_ID/SECRET`, `LUNARCRUSH_API_KEY`, `NO_LUBE_BOT_API_KEY`, `TWILIO_PHONE_NUMBER`, `TWITTER_CLIENT_ID/SECRET` (OAuth pairs are likely consumed by Supabase Auth providers, not function code).

Duplicate listing anomaly: `STRIPE_SECRET_KEY` appears twice (one entry immutable via tooling). `HELIOS_API_KEY` looks like a typo variant of `HELIUS_API_KEY` and is referenced nowhere.

---

## 5. Current build / lint / type / runtime status

| Check | Result |
| --- | --- |
| TypeScript (`tsgo --noEmit -p tsconfig.app.json`) | **0 errors** |
| ESLint (whole repo, incl. `supabase/functions`) | **5133 problems — 4892 errors, 241 warnings** (dominated by `@typescript-eslint/no-explicit-any`; 59 auto-fixable) |
| Vite build | no errors recorded in this session's build log |
| Runtime/console errors captured from preview | none in this session |

Lint is effectively unenforced today; Codex should decide whether Deno function code stays inside the ESLint project or moves to a separate Deno lint config.

---

## 6. Health flags for the audit (facts, not fixes)

1. **Function sprawl**: 492 functions against a platform ceiling near 500. Consolidation is a prerequisite for the Autonomous Trader module, which needs new function slots.
2. **Auth gate concentration**: 198 functions with `verify_jwt = false`; several wallet-adjacent tables carry broad `anon` ACLs with RLS as the only barrier, and some policies target `public` rather than `authenticated`.
3. **Decrypted key material reaching the browser** via `get_user_secrets_decrypted` in `useUserSecrets`/`useSecretManager`.
4. **Migration/catalog drift**: 1089 migrations vs 460 live tables / 157 live DB functions; parity unproven.
5. **Missing secrets** listed above cause silent degradation in scrapers, Birdeye/Shyft paths, Stripe webhooks and the insiders webhook signature check.
6. **Cost-sensitive crons**: 100 active jobs; Helius/Apify/Solscan spend previously required manual unscheduling. Any Codex re-enable must be cost-reviewed.
7. **Known destructive-history area**: `waterfall-dust-sweep` previously burned SPL balances; burn logic has been removed and only fully empty accounts may be closed. Treat this file as high-risk on any refactor.
8. **SMS globally suppressed**: `SMS_GLOBAL_KILL=true` guards `alpha-dev-detector`, `alpha-paper-monitor`, `_shared/alpha-buy.ts`. Alerts are silent until this is flipped.

---

## 7. Module separation readiness

**A. BlackBox Core** — already the bulk of the codebase (holders/oracle/mesh/autopsy/insiders/bubble-map/Telegram). Cleanly identifiable by function-name prefixes: `holders*`, `oracle*`, `mesh*`, `autopsy*`, `insiders*`, `dev*`, `kyc*`, `creator*`, `x-*`, `telegram-*`.

**B. BlackBox Autonomous Trader** — no isolated module exists today. The nearest existing pieces are the alpha paper/live stack (`alpha-dev-detector`, `alpha-buy`, `alpha-paper-monitor`, `alpha-watch-monitor`, tables `alpha_paper_trades`, `alpha_watch_queue`, `alpha_config`) plus `flipit-execute`/`raydium-swap` for signing. These currently sign from `super_admin_wallets`/FlipIt wallets — i.e. **not** an isolated $100 experimental wallet. Building Module B as specified requires: a new dedicated wallet row + key, a single signing chokepoint, backend-enforced activation/ceiling/stop-loss, and an owner emergency stop. None of that isolation exists yet.

---

## 8. Explicitly unverified

- GitHub repo/branch/commit parity with SHA `711d71ed…` (no GitHub remote readable here).
- Deployed Edge Function versions vs source in tree.
- Whether each of the 198 `verify_jwt=false` functions performs an equivalent in-code auth check.
- Whether every live DB object has a corresponding migration file.
- Actual population/validity of configured secret values (values never read).
- Reachability/usage of individual routes and components (no per-route analytics reviewed in this pass).
