# Operations and CLI

All operational tasks run from the repository root via `npm run ci <group>:<command>`.
Commands target **mainnet** by default. Pass `-- --local` to target a local replica.

---

## Daily Inspection Commands

| Command | Description |
|---|---|
| `npm run ci` | List all available CLI commands |
| `npm run ci cycles:balance [canister]` | Check cycles remaining, idle burn rate, and runway in days |
| `npm run ci canister:status [name]` | Inspect cycles, memory usage, controllers, and live module hash |
| `npm run ci canister:list` | List core canisters and their mainnet IDs |
| `npm run ci backend:hash` | Print the live `icp_wallet_backend` module hash |
| `npm run ci trade:hash` | Print the live `icpay_trade` module hash |
| `npm run ci backend:logs` | Read recent backend canister logs |
| `npm run ci blob:audit` | Audit `icBucket` control plane, `icp_blob_store`, sharding headroom, and notifier |
| `npm run ci bucket:stats` | Print cloud bucket usage and revenue summary |
| `npm run ci users:count` | Query total claimed `@username` count |

---

## Build, Test, and Deploy

| Command | Description |
|---|---|
| `npm run ci backend:test` | Run the Motoko backend test suite (`backend/scripts/run-tests.sh`) |
| `npm run ci backend:build` | Compile `icp_wallet_backend` Wasm without deploying |
| `npm run ci backend:deploy` | Run tests, build, confirm, and upgrade `icp_wallet_backend` |
| `npm run ci trade:test` | Run `icpay_trade` Rust tests |
| `npm run ci trade:deploy` | Test, build, and upgrade `icpay_trade` |
| `npm run ci blob:deploy` | Build and upgrade `icp_blob_store` |
| `npm run ci frontend:build` | Run `tsc --noEmit` and Next.js build |
| `npm run ci frontend:deploy` | Typecheck, build static export, and deploy `icp_wallet_frontend` |
| `npm run ci frontend:deploy --reinstall` | Clean reinstall of the stateless `icp_wallet_frontend` asset canister |

Note: Merging to `main` triggers Vercel production deployment for `icpay.app`, but **never** deploys canisters. Canister upgrades are always manual.

---

## Rollback and Cycles

```bash
npm run ci backend:hash
npm run ci backend:rollback <git-ref> <expected-module-hash>
```

```bash
npm run ci cycles:address
npm run ci cycles:convert <icp-amount>
npm run ci cycles:topup <cycles> [canister]
```

---

## Git and Release Workflow

- **`main`**: Protected production branch (auto-deploys to Vercel). Reached only via PR from `dev` with green `CI/backend`, `CI/frontend`, `PR Quality`, and `CodeQL` checks.
- **`dev`**: Integration branch. Feature/fix branches (`feat/*`, `fix/*`, `chore/*`) target `dev`.
- **Commits**: Conventional Commits (`feat`, `fix`, `docs`, `refactor`, `perf`, `chore`) with SSH commit signing (`ICPay <contact@icpay.app>`).
- **Docs `.gitignore` Rule**: `docs/*` is gitignored with explicit `!` inclusions; new files under `docs/` require a matching negation entry in `.gitignore`.
