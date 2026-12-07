# Canisters and Memory

## Canister Configuration

Canister definitions live in `backend/dfx.json` and mainnet IDs in `backend/canister_ids.json`.

| Canister | Source Entry | Mainnet ID |
|---|---|---|
| `icp_wallet_backend` | `backend/src/main.mo` | `6vbhm-nqaaa-aaaan-q6muq-cai` |
| `icp_wallet_frontend` | `backend/dist` (built by `backend/scripts/build-frontend.sh`) | `63dke-waaaa-aaaan-q6mvq-cai` |
| `icp_blob_store` | `backend/blob_store/src/main.mo` | `fly6t-piaaa-aaaan-q6oga-cai` |
| `icpay_notifier` | `backend/notifier/src/main.mo` | `2hvuh-xiaaa-aaaan-q6uua-cai` |
| `icpay_trade` | `backend/rust/trade/icpay_trade.did` | `gomfy-saaaa-aaaan-q6onq-cai` |
| `cnsmangment` | `backend/rust/cnsmangment/cnsmangment.did` | `6jtj7-4qaaa-aaaan-q6tta-cai` |
| `iccron` | `backend/rust/iccron/iccron.did` | `w2fxo-5qaaa-aaaan-q6zxq-cai` |
| `icpay_academy` | `backend/rust/academy/icpay_academy.did` | `wkdfn-yqaaa-aaaan-q6vyq-cai` |
| `icpay_index` | `backend/deps/index/ic-icrc1-index-ng.wasm.gz` | `geode-2qaaa-aaaan-q6wuq-cai` |

---

## Memory and Upgrade Safety Rules

- **High-Water Mark:** IC canisters are billed at their permanent 64 KB Wasm page allocation high-water mark. Normal code upgrades reuse already-allocated pages without increasing memory footprint.
- **No Binary Blobs in Custodial Backend:** Raw binary payloads must never be stored in `icp_wallet_backend`. All binary storage belongs in `icp_blob_store` (`fly6t-piaaa-aaaan-q6oga-cai`), which supports chunked session uploads (`beginSession`, `putChunk`, `commitSession`, `getBlobChunk`).
- **In-Place Migrations:** Data migrations in `backend/src/migrations/` must perform in-place transformations and avoid duplicating large arrays, as memory peaks exceeding the Wasm memory ceiling trap upgrades.
- **Upgrade-Only Production Deploys:** Custodial and stateful canisters (`icp_wallet_backend`, `icp_blob_store`, `icpay_trade`, `iccron`) are deployed in `upgrade` mode only. `--mode=reinstall` is reserved strictly for the stateless `icp_wallet_frontend` asset canister.
- **Freezing Threshold and Runway:** Monitor `npm run ci cycles:balance` regularly to maintain a healthy 30+ day cycle runway well above the freezing threshold.
