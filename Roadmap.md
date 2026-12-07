# Roadmap

Authoritative source: `docs/roadmap/roadmap.md`.

---

## Shipped Phases

| Phase | Name | Status | Summary |
|---|---|---|---|
| Phase 0 | Custody Foundation | Shipped | Per-user caller-derived subaccounts, strict Motoko layering, stable memory migrations |
| Phase 1 | Username as the Address | Shipped | Free 5-8 char handles, paid 1-4 char handles, permanent aliases, public profiles, directory search |
| Phase 2 | Multi-Token Visibility | Shipped | SNS-W discovery, ckBTC/ckETH/ckUSDC/ckUSDT/ICP balances, fiat valuation |
| Phase 3 | Multi-Token Transfers | Shipped | Unified `LedgerService.mo` across any allowlisted ICRC-1 ledger with live `icrc1_fee` lookup |
| Phase 4 | Token Creation | Shipped | `launchToken` factory (5 ICP fee, sealed ICRC-1/ICRC-2 ledger Wasm, `controllers = []`, `TOKEN_MINTING_PRINCIPAL = "aaaaa-aa"`) |
| Phase 5 | Token Swaps and Trading | Shipped | ICPSwap routing, live quotes, on-chain slippage protection (`amountOutMin`), failed-swap recovery |
| Phase 6 | Cloud Storage (icBucket) | Shipped | Decentralized S3-compatible storage tiers, chunked uploads, API keys, renewals, cycle management |
| Phase 6b | Live Streaming Rooms | Shipped | Public/private/invite-only rooms with client-side WebRTC media |
| Phase 6c | Infrastructure and Ecosystem | Shipped | On-chain frontend (`icpay.cloud`), `icpay_trade`, `icp_blob_store`, `iccron`, `cnsmangment`, `cdn.icpay.cloud`, Ecosystem Explorer |

---

## Upcoming Phases (Tracked in GitHub Milestones and Issues)

| Phase | Name | Status | Scope |
|---|---|---|---|
| Phase 7 | Decentralizing Custody | Next Priority | Transfer controller to SNS/NNS canister, reproducible Docker builds with published module hashes, third-party security audit, `SECURITY.md` disclosure channel, incident policy |
| Phase 8 | Merchants and Online Payments | Planned (depends on Phase 3 and 7) | Merchant accounts and verification badges, signed expiring payment requests, checkout page, webhook/polling API, first-class refunds, settlement reports and CSV export |
| Phase 9 | Shopping | Planned (depends on Phase 8) | Merchant directory, product listings, order history, optional escrow |
| Continuous | Continuous Engineering | Ongoing | Replace linear transaction scans (`getById`, `completeTx`, `failTx`) with an ID-keyed map, cycle monitoring, test coverage, and documentation parity |

---

## Deliberately Out of Scope

- **Non-custodial mode:** Incompatible with the existing custodial subaccount architecture.
- **Cross-chain bridges:** Chain-key tokens (`ckBTC`, `ckETH`, `ckUSDC`, `ckUSDT`) provide native multi-chain representation without bridge risk.
- **NFTs:** Outside the core payment and cloud infrastructure scope.
- **Fiat on-ramp:** Deferred until Phase 7 compliance and licensing readiness.
