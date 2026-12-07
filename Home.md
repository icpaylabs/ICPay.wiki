# ICPay Wiki

ICPay is a custodial Internet Computer (IC) wallet, token platform, and decentralized cloud ecosystem where a human-readable `@username` serves as the payment address.

---

## Production Endpoints

| Surface | Target | Notes |
|---|---|---|
| Primary Web App | `https://icpay.app` | Next.js static export deployed via Vercel on merge to `main` |
| On-Chain Web App | `https://icpay.cloud` / `https://63dke-waaaa-aaaan-q6mvq-cai.icp0.io` | IC asset canister (`icp_wallet_frontend`) |
| II Derivation Origin | `https://63dke-waaaa-aaaan-q6mvq-cai.icp0.io` | Permanently pinned (`NEXT_PUBLIC_DERIVATION_ORIGIN`) |
| Authentication | Internet Identity | No passwords, seed phrases, or stored private keys |

---

## Repository Structure

| Directory | Purpose |
|---|---|
| `backend/` | Motoko canisters (`src/`, `blob_store/`, `notifier/`), Rust canisters (`rust/`), `dfx.json`, `canister_ids.json`, `icp.yaml`, `mops.toml` |
| `frontend/` | Next.js App Router static-export web application (`app/`, `components/`, `hooks/`, `lib/`, `services/`, `language/`, `public/`, `scripts/`, `test/`) |
| `ci/` | TypeScript operations CLI (`ci/cli.ts`) invoked via `npm run ci <group>:<command>` |
| `cdn/` | Edge CDN worker configuration for `cdn.icpay.cloud` |
| `docs/` | Authoritative project documentation (`docs/roadmap/roadmap.md`, `docs/command/README.md`, `docs/architecture/`, `docs/agents/`) |
| `scripts/` | Repository-level helper scripts |
| `app/` | Expo / React Native mobile workspace |
| `desktop/` | Tauri desktop wallet workspace |

---

## Mainnet Canister Map

| Canister | Mainnet Canister ID | Language | Role |
|---|---|---|---|
| `icp_wallet_backend` | `6vbhm-nqaaa-aaaan-q6muq-cai` | Motoko | Custodial wallet, usernames, multi-token transfers, token launchpad |
| `icp_wallet_frontend` | `63dke-waaaa-aaaan-q6mvq-cai` | Assets | Static export frontend and II derivation origin |
| `icp_blob_store` | `fly6t-piaaa-aaaan-q6oga-cai` | Motoko | On-chain S3-compatible decentralized storage (icBucket) |
| `icpay_trade` | `gomfy-saaaa-aaaan-q6onq-cai` | Rust | ICPSwap routing and on-chain trading canister |
| `cnsmangment` | `6jtj7-4qaaa-aaaan-q6tta-cai` | Rust | Canister management microservice |
| `iccron` | `w2fxo-5qaaa-aaaan-q6zxq-cai` | Rust | On-chain scheduled jobs and webhook automation |
| `icpay_academy` | `wkdfn-yqaaa-aaaan-q6vyq-cai` | Rust | Academy microservice |
| `icpay_notifier` | `2hvuh-xiaaa-aaaan-q6uua-cai` | Motoko | Event/notification microservice |
| `icpay_index` | `geode-2qaaa-aaaan-q6wuq-cai` | Wasm | ICRC-1 index canister for ICPAY (`5fsnk-rqaaa-aaaan-q6m4q-cai`) |
| `icp_ledger` | `ryjl3-tyaaa-aaaaa-aaaba-cai` | Pull | Official ICP ledger canister |
