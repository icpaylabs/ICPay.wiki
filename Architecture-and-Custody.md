# Architecture and Custody

## System Overview

```mermaid
flowchart LR
  Browser["Browser (icpay.app / icpay.cloud)"] -->|"II Auth + @dfinity/agent"| Backend["icp_wallet_backend (Motoko)"]
  Browser -->|"Trades"| Trade["icpay_trade (Rust)"]
  Browser -->|"Chunked Blobs"| Blob["icp_blob_store (Motoko)"]
  Backend -->|"ICRC-1 / Legacy Ledger"| Ledger["ICP & ICRC-1 Ledgers"]
  Backend -->|"Metadata / Control"| Blob
```

---

## Custody Model

- **Subaccount Derivation:** `icp_wallet_backend` (`6vbhm-nqaaa-aaaan-q6muq-cai`) owns one ledger account and assigns each user a deterministic subaccount derived strictly from their `caller` principal (`backend/src/ledger/Subaccount.mo`).
- **Caller Identity:** Endpoints never accept a `principal` parameter in place of `caller`. Every balance-moving operation authorizes strictly against `msg.caller`.
- **No Stored Secrets:** Private keys, seed phrases, `.pem` files, and passwords are never stored or requested. Internet Identity is the sole authentication mechanism.
- **Pinned Derivation Origin:** `NEXT_PUBLIC_DERIVATION_ORIGIN` is permanently pinned to `https://63dke-waaaa-aaaan-q6mvq-cai.icp0.io`. Changing it alters every user's derived Internet Identity principal and makes existing funds unreachable.

---

## Backend Layering (`backend/src/`)

Motoko code under `backend/src/` enforces strict downward-only dependencies:

| Layer | Directory | Responsibility |
|---|---|---|
| API | `backend/src/api/v1/` | Thin request handlers: receive `caller` and arguments, delegate to services, return `ApiResult` |
| Services | `backend/src/services/` | Business logic, validation orchestration, inter-canister ledger calls |
| Repositories | `backend/src/repositories/` | Lookup, create, and update operations over storage structures |
| Storage | `backend/src/storage/` | Stable data structures only |

Additional Motoko rules:
- Modules target ~300 lines; larger services split into `services/<domain>/` with a re-exporting facade shim.
- The project uses Motoko persistent actor syntax (`persistent actor` / `actor`), without legacy `stable var`, `preupgrade`, or `postupgrade` hooks.
- Reserved Motoko keywords such as `label`, `type`, `object`, `actor`, `query`, `shared`, `switch`, `case`, and `func` must not be used as record field names.

---

## Independent Rust Microservices (`backend/rust/`)

Auxiliary workloads are isolated into dedicated Rust canisters using `ic-stable-structures` rather than added to `icp_wallet_backend`:

- `backend/rust/trade/` (`icpay_trade`)
- `backend/rust/cnsmangment/` (`cnsmangment`)
- `backend/rust/iccron/` (`iccron`)
- `backend/rust/academy/` (`icpay_academy`)
