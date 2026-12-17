# API v1 Reference (deprecated)

> **Base URL:** `https://enterprise-api.watchlist.win`  
> **Last Updated:** December 2026  
> ← Back to the [overview](./README.md) · API v2: [API_v2.md](./API_v2.md) · Error codes: [API_Status_Codes.md](./API_Status_Codes.md) · [CHANGELOG.md](./CHANGELOG.md)

> ⚠️ **Deprecated.** API v1 keeps working for now but **will be retired in the future**; the retirement date will be announced in advance in the [CHANGELOG](./CHANGELOG.md). It receives no new features. Please use [API v2](./API_v2.md) for new integrations and plan to move existing ones — see [Differences from v1](./API_v2.md#15-differences-from-v1).

API v1 delegates Energy paid by **contract**: each request deducts **transfers** from your contract, so you need an **active contract**. To pay per request from your Credit wallet instead (no contract), use [API v2 Credit wallet payment](./API_v2.md#222-custom-paid-by-credit-wallet).

Authentication, the response envelope, HTTP status codes, rate limits, common errors and the retry flow are the same for v1 and v2, and are described in the [overview](./README.md):
[Authentication](./README.md#2-authentication) · [Common conventions](./README.md#3-common-conventions) · [Error handling](./README.md#4-error-handling) · [Rate limit](./README.md#5-rate-limit)

## Contents

1. [Overview](#1-overview)
2. [Endpoints](#2-endpoints)
   - [2.1 Single Delegate](#21-single-delegate)
   - [2.2 Double Delegate](#22-double-delegate)
   - [2.3 Custom Energy](#23-custom-energy)
   - [2.4 Reclaim (on demand)](#24-reclaim-on-demand)
   - [2.5 Balance & History](#25-balance--history)
3. [Contract Quota](#3-contract-quota)
4. [Error codes](#4-error-codes)
5. [Flow example](#5-flow-example)
6. [Code samples](#6-code-samples)
7. [Testing](#7-testing)
8. [FAQ](#8-faq)

---

## 1. Overview

| Method | Endpoint | Energy delegated | Transfers charged |
|--------|----------|------------------|-------------------|
| POST | [`/api/v1/resources/single`](#21-single-delegate) | ~65,000 | 1 |
| POST | [`/api/v1/resources/double`](#22-double-delegate) | ~135,000 | 2 |
| POST | [`/api/v1/resources/custom-energy`](#23-custom-energy) | exactly `energyAmount` | `energyAmount / 65,000`, rounded **up** to 0.01 |
| POST | [`/api/v1/resources/reclaim`](#24-reclaim-on-demand) | — (takes Energy back) | 0 |
| GET | [`/api/v1/resources/balance`](#25-balance--history) | — | 0 |

> ℹ️ **Transfer** = the billing unit of your contract (1 transfer = 1 Single request = 65,000 Energy). Earlier versions of this document called it a *command*; the JSON field names (`commandsCharged`, `remainingCommands`, `purchasedCommands`, `usedCommands`, `items[].commands`) and the error code `INSUFFICIENT_COMMANDS` are unchanged.

> ⚠️ `commandsCharged` and `remainingCommands` are **decimal numbers** — whole for Single/Double (`1`, `2`), fractional once you use Custom (`3.08`, `33.92`). Parse them as decimal/float, **not** integer.

> ⚠️ Energy only exists for **3 minutes** after delegation. If not used within 3 minutes, the Energy is reclaimed and **the request is still charged**.

---

## 2. Endpoints

### 2.1 Single Delegate

```
POST /api/v1/resources/single
```

**Description:** Delegates Energy for 1 standard TRC-20 transaction. Consumes **1 transfer** from the quota — requires at least **1** transfer remaining.

**Request Headers:**
```http
Authorization: Bearer {api_key}
Content-Type: application/json
```

**Request Body:**
```json
{
  "walletAddress": "TRxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx"
}
```

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `walletAddress` | string | ✅ | TRON wallet address to receive Energy (must start with `T`) |

**Response (200 — Success):**
```jsonc
{
  "success": true,
  "data": {
    "success": true,
    "data": {
      "requestId": "0HNQ1790C3TET:00000001",
      "externalRequestId": "4f6c3b0e9a1d7c2b8e5f0a3d6c9b2e1f4a7d0c3b6e9f2a5d8c1b4e7f0a3d6c9b",
      "timestamp": "2026-11-13T03:57:39.4835705Z"
    },
    "errorMessage": null,
    "requestId": "0HNQ1790C3TET:00000001",
    "processingTimeMs": 312,
    "resourceType": 1,
    "commandsCharged": 1,
    "remainingCommands": 39,
    "txHashes": [
      "4f6c3b0e9a1d7c2b8e5f0a3d6c9b2e1f4a7d0c3b6e9f2a5d8c1b4e7f0a3d6c9b"
    ],
    "unitPrice": {
      "amount": 1.7, // Example
      "currency": "TRX"
    },
    "usageCount": 0
  },
  "message": null,
  "errorCode": null,
  "traceId": "",
  "timestamp": "2026-11-13T03:57:39.7986526Z"
}
```

| Field | Description |
|-------|-------------|
| `data.requestId` | ID for tracing/debugging the request |
| `data.data.externalRequestId` | Hash of the (first) delegate transaction on TRON — include it when contacting support. In rare cases where the hash is unavailable it is an internal ID (UUID) |
| `data.data.timestamp` | Time the Energy was delegated (UTC, `Z` suffix) |
| `data.processingTimeMs` | Processing time (ms) |
| `data.resourceType` | `1` = Single, `2` = Double, `4` = Custom |
| `data.commandsCharged` | Transfers deducted by **this** request (Single = 1, Double = 2, Custom = see [2.3](#23-custom-energy)). Number, up to 2 decimals |
| `data.remainingCommands` | Transfers remaining in your contract **after** this request. Number, up to 2 decimals (e.g. `39`, `33.92`) |
| `data.txHashes` | Hashes of the Energy delegate transactions on TRON — look them up on [Tronscan](https://tronscan.org). Usually **1** hash; a large request may be split into **several** delegate transactions, one hash each. Empty `[]` if the hashes could not be retrieved (the Energy may still have been delegated — check the wallet's resources) |
| `data.unitPrice.amount` | Unit price per transfer as stated in your contract (rounded to 2 decimals) |
| `data.unitPrice.currency` | Currency of the unit price, as stated in your contract (`TRX` or `USDT`) |

> 💡 `unitPrice` is the price **per transfer**. A request costs `commandsCharged × unitPrice.amount` — e.g. a Double request consumes 2 transfers, so it costs `2 × unitPrice.amount`.  
> The price is returned in your contract's own currency — it is **not** converted.

---

### 2.2 Double Delegate

```
POST /api/v1/resources/double
```

**Description:** Delegates double the Energy for **one** transaction that needs more Energy than a standard transfer — e.g. sending USDT to an exchange wallet or to a wallet with a zero balance. Consumes **2 transfers** from the quota — requires at least **2** transfers remaining.

> ⚠️ Double is **not** meant for 2 separate transactions: once the Energy left on the wallet drops below the Double level (after your first transaction), we reclaim the rest automatically, so a second transaction would burn TRX. For 2 transactions, call Single twice — one call per transaction.

**Request Headers:**
```http
Authorization: Bearer {api_key}
Content-Type: application/json
```

**Request Body:**
```json
{
  "walletAddress": "TRxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx"
}
```

**Response (200 — Success):**
```jsonc
{
  "success": true,
  "data": {
    "success": true,
    "data": {
      "requestId": "0HNQ1790C3TET:00000002",
      "externalRequestId": "a1b2c3d4e5f60718293a4b5c6d7e8f90a1b2c3d4e5f60718293a4b5c6d7e8f90",
      "timestamp": "2026-11-13T03:58:12.1020345Z"
    },
    "errorMessage": null,
    "requestId": "0HNQ1790C3TET:00000002",
    "processingTimeMs": 287,
    "resourceType": 2,
    "commandsCharged": 2,
    "remainingCommands": 37,
    "txHashes": [
      "a1b2c3d4e5f60718293a4b5c6d7e8f90a1b2c3d4e5f60718293a4b5c6d7e8f90"
    ],
    "unitPrice": {
      "amount": 1.7, // Example
      "currency": "TRX"
    },
    "usageCount": 0
  },
  "message": null,
  "errorCode": null,
  "traceId": "",
  "timestamp": "2026-11-13T03:58:12.4150218Z"
}
```

The response fields are the same as [Single Delegate](#21-single-delegate).

---

### 2.3 Custom Energy

```
POST /api/v1/resources/custom-energy
```

**Description:** Delegates **exactly the amount of Energy you specify** — for one transaction that needs more (or a specific amount of) Energy than Single/Double, such as a heavy smart contract interaction.

**Transfers charged:** `ceil(energyAmount × 100 / 65,000) / 100` — i.e. `energyAmount / 65,000` rounded **up** to 2 decimals. You pay only for the Energy you request, and you receive **exactly** that `energyAmount`.

| `energyAmount` requested | Energy delegated | Transfers charged |
|---|---|---|
| 64,285 (min) | 64,285 | 0.99 |
| 65,000 (same Energy as a Single) | 65,000 | 1 |
| 100,000 | 100,000 | 1.54 |
| 130,000 | 130,000 | 2 |
| 200,000 | 200,000 | 3.08 |
| 1,000,000 | 1,000,000 | 15.39 |
| 1,690,000 (max) | 1,690,000 | 26 |

**Remaining transfers:** a Custom request is accepted as long as `remainingCommands` covers its charge — e.g. with 1.50 transfers left you can still request up to 97,500 Energy (1.50), while Double is rejected with 422 `INSUFFICIENT_COMMANDS`.

**Reclaim:** a Custom delegation is reclaimed as soon as less than **50,000** Energy remains in the wallet, or at the latest **3 minutes** after delegation.

**One active Custom per wallet:** Custom Energy does not stack. While a wallet still holds Custom Energy that has not been reclaimed, **any** new request for that wallet — Single, Double or Custom, from any API key — is rejected with 409 `WALLET_HAS_ACTIVE_CUSTOM` and **no transfer is deducted**. To send more Energy to the same wallet, either use up the current Energy (it is then reclaimed automatically), call [`POST /api/v1/resources/reclaim`](#24-reclaim-on-demand) for the wallet (unused Energy is not refunded), or wait up to 3 minutes. Requesting the full amount you need in **one** Custom call (up to 1,690,000) is the cheapest option. Single/Double before a Custom request are not affected.

**Limits:** `energyAmount` must be between **64,285** and **1,690,000** (65,000 × 26) Energy per request. Requests outside this range are rejected with 400 `INVALID_ENERGY_AMOUNT` and **no transfer is deducted**.

**Bandwidth:** if your contract includes Bandwidth coverage, a Custom request receives the same Bandwidth as a Single request — enough for **1 USDT (TRC-20) transfer** (~350 Bandwidth). Use the delegated Energy in one transaction. Additional transactions on the same wallet, or a single transaction larger than a standard USDT transfer (batch/multi-send, contract deployment, multi-signature...), will burn TRX for Bandwidth at your own cost.

**Request Headers:**
```http
Authorization: Bearer {api_key}
Content-Type: application/json
```

**Request Body:**
```json
{
  "walletAddress": "TRxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx",
  "energyAmount": 200000
}
```

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `walletAddress` | string | ✅ | TRON wallet address to receive Energy (must start with `T`) |
| `energyAmount` | integer | ✅ | Amount of Energy to delegate, from **64,285** to **1,690,000** |

**Response (200 — Success):**
```jsonc
{
  "success": true,
  "data": {
    "success": true,
    "data": {
      "requestId": "0HNQ1790C3TET:00000003",
      "externalRequestId": "9e8d7c6b5a4f3e2d1c0b9a8f7e6d5c4b3a2f1e0d9c8b7a6f5e4d3c2b1a0f9e8d",
      "timestamp": "2026-11-17T08:30:12.3450000Z"
    },
    "errorMessage": null,
    "requestId": "0HNQ1790C3TET:00000003",
    "processingTimeMs": 341,
    "resourceType": 4,
    "commandsCharged": 3.08,
    "energyAmount": 200000,
    "remainingCommands": 33.92,
    "txHashes": [
      "9e8d7c6b5a4f3e2d1c0b9a8f7e6d5c4b3a2f1e0d9c8b7a6f5e4d3c2b1a0f9e8d",
      "0f1e2d3c4b5a69788796a5b4c3d2e1f00f1e2d3c4b5a69788796a5b4c3d2e1f0"
    ],
    "unitPrice": {
      "amount": 1.7, // Example
      "currency": "TRX"
    },
    "usageCount": 0
  },
  "message": null,
  "errorCode": null,
  "traceId": "",
  "timestamp": "2026-11-17T08:30:12.6780000Z"
}
```

The response fields are the same as [Single Delegate](#21-single-delegate), plus:

| Field | Description |
|-------|-------------|
| `data.energyAmount` | Energy delegated by this request (only present for Custom) |
| `data.commandsCharged` | Transfers deducted — in the example above `ceil(200 000 × 100 / 65 000) / 100 = 3.08`, costing `3.08 × unitPrice.amount` |
| `data.txHashes` | In the example above the 200,000 Energy was delivered in **2** delegate transactions. The total delegated is always `energyAmount`, however many transactions it takes |

---

### 2.4 Reclaim (on demand)

```
POST /api/v1/resources/reclaim
```

**Description:** Takes back **right now** the Energy (and Bandwidth, if your contract includes it) that we delegated to a wallet, and **returns only after the reclaim is confirmed**. Normally we reclaim automatically — as soon as the delegated Energy has been used, or at the latest 3 minutes after delegation. Call this endpoint when you need to control the exact moment, e.g. **before delegating Energy to the same wallet from another provider**, so our reclaim can never collide with your other delegation.

It also reclaims Energy delegated to the wallet by requests paid by Credit wallet ([API v2](./API_v2.md)) of the same API Key.

**How it works:**
1. We reclaim all Energy (and Bandwidth) we delegated to the wallet for your contract.
2. We re-check the TRON network until **none of our Energy remains delegated** to the wallet (usually 1–5 seconds, up to ~10 seconds).
3. Only then do we respond `200` — when you receive it, it is safe to delegate from another provider.

**Billing:**
- This endpoint **does not deduct any transfer**.
- Transfers already charged for the reclaimed delegations are **not refunded**, and any unused Energy is lost. Call it only after your transaction has been **confirmed on-chain** — if the transaction is still pending, it may burn TRX for Energy/Bandwidth.

**Request:**
```http
POST /api/v1/resources/reclaim
Authorization: Bearer pas_sk_your_key_here
Content-Type: application/json

{
  "walletAddress": "TRxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx"
}
```

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `walletAddress` | string | ✅ | Wallet that received Energy from your API Key |

**Response (200 — Reclaimed and confirmed):**
```json
{
  "success": true,
  "data": {
    "walletAddress": "TRxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx",
    "reclaimedRecords": 2,
    "delegatedEnergyRemaining": 0,
    "bandwidthReclaimed": true,
    "reclaimedAt": "2026-11-18T03:15:42.1234567Z",
    "txHashes": [
      "3c2b1a0f9e8d7c6b5a4f3e2d1c0b9a8f7e6d5c4b3a2f1e0d9c8b7a6f5e4d3c2b",
      "7a6f5e4d3c2b1a0f9e8d7c6b5a4f3e2d1c0b9a8f7e6d5c4b3a2f1e0d9c8b7a6f"
    ]
  },
  "message": null,
  "errorCode": null,
  "traceId": "",
  "timestamp": "2026-11-18T03:15:42.2345678Z"
}
```

| Field | Description |
|-------|-------------|
| `data.walletAddress` | The wallet that was reclaimed |
| `data.reclaimedRecords` | Number of delegations reclaimed by this call. `0` = nothing left to reclaim (already reclaimed earlier) — still a success, so the call is safe to repeat |
| `data.delegatedEnergyRemaining` | Energy from us still delegated to the wallet — always `0` on success |
| `data.bandwidthReclaimed` | `true` if Bandwidth was reclaimed in this call |
| `data.reclaimedAt` | Time the reclaim was confirmed (UTC, `Z` suffix); `null` when there was nothing to reclaim |
| `data.txHashes` | Hashes of the reclaim (UnDelegateResource) transactions on TRON — the Energy reclaim first (one per source wallet that delegated to you), then the Bandwidth reclaim if any. Look them up on [Tronscan](https://tronscan.org). Empty array `[]` when there was nothing to reclaim |

**Errors specific to this endpoint:**

| errorCode | HTTP | Meaning | What to do |
|-----------|------|---------|------------|
| `WALLET_NOT_FOUND` | 404 | This wallet never received Energy from your API Key | Check the wallet address |
| `WALLET_SHARED` | 409 | The wallet also has active delegations from another contract, so it cannot be reclaimed with your key | Wait for them to finish, or contact support |
| `RECLAIM_IN_PROGRESS` | 409 | A reclaim of this wallet is already running (e.g. our automatic reclaim) | Retry after 2–3 seconds |
| `RECLAIM_NOT_CONFIRMED` | 500 | The reclaim was sent but not yet confirmed on-chain | Retry the same call after a few seconds — **do not** delegate from another provider until you get `200` |
| `EXTERNAL_ERROR` | 500 | The reclaim service did not respond | Retry after 5 seconds |

---

### 2.5 Balance & History

```
GET /api/v1/resources/balance
```

**Description:** Returns how many transfers your API Key has left, together with the history of your **most recent** successful requests (newest first, up to `data.history.maxItems`, currently 1,000). The history is paginated with a **cursor**. This endpoint is read-only: it **does not deduct any transfer**.

**Request — first page:**
```http
GET /api/v1/resources/balance
Authorization: Bearer pas_sk_your_key_here
```

**Request — next pages:** pass the `data.history.nextCursor` value from the previous response:
```http
GET /api/v1/resources/balance?cursor=NjM5MzExNjE5NjYwMDAwMDAwOmRiYTZhMzUx
Authorization: Bearer pas_sk_your_key_here
```

| Query parameter | Type | Required | Description |
|-----------------|------|----------|-------------|
| `cursor` | string | ❌ | Omit for the first page. For the next page, send `data.history.nextCursor` from the previous response exactly as received. This is the only query parameter |

**Response (200):**
```json
{
  "success": true,
  "data": {
    "contract": {
      "status": "active",
      "effectiveDate": "2026-11-24T13:06:43Z",
      "purchasedCommands": 120,
      "usedCommands": 76,
      "remainingCommands": 44
    },
    "history": {
      "items": [
        {
          "time": "2026-11-25T02:41:08Z",
          "walletAddress": "TRxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx",
          "type": "custom",
          "energyAmount": 200000,
          "commands": 3.08,
          "txHash": "9f8e7d6c5b4a39281706f5e4d3c2b1a09f8e7d6c5b4a39281706f5e4d3c2b1a0"
        },
        {
          "time": "2026-11-24T13:07:12Z",
          "walletAddress": "TRxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx",
          "type": "double",
          "energyAmount": null,
          "commands": 2,
          "txHash": "a1f09485d6dd9fa589841518aa53da87ea908eab4ce8de6bd39c4c4d169ce463"
        }
      ],
      "limit": 50,
      "maxItems": 1000,
      "nextCursor": "NjM5MzExNjE5NjYwMDAwMDAwOmRiYTZhMzUx",
      "hasMore": true
    }
  },
  "message": null,
  "errorCode": null,
  "traceId": "",
  "timestamp": "2026-11-25T02:45:10.1234567Z"
}
```

| Field | Description |
|-------|-------------|
| `data.contract.status` | `active`, or `expired` once your contract's end date has passed |
| `data.contract.effectiveDate` | Start date of your current contract (UTC) |
| `data.contract.purchasedCommands` | Total transfers purchased with this API Key, **all contracts** (current and previous) |
| `data.contract.usedCommands` | Total transfers used by successful requests with this API Key, **all contracts**. Can be fractional (e.g. `15.39`) |
| `data.contract.remainingCommands` | Transfers left in your **current** contract — the same quota used to accept or reject your requests (see [3](#3-contract-quota)). Transfers left over from a previous contract are not carried over, so this can be less than `purchasedCommands − usedCommands` |
| `data.history.items` | Successful Single/Double/Custom requests of this API Key (all contracts), **newest first**, limited to the most recent `maxItems`. Failed requests are not listed (they are not charged) |
| `items[].time` | Time of the request (UTC) |
| `items[].walletAddress` | Wallet that received the Energy |
| `items[].type` | `single`, `double` or `custom` |
| `items[].energyAmount` | Energy requested — Custom only, `null` for Single/Double |
| `items[].commands` | Transfers charged for the request (Custom can be fractional, e.g. `3.08`) |
| `items[].txHash` | Hash of the delegate transaction on TRON (look it up on [Tronscan](https://tronscan.org)); `null` if not available |
| `data.history.limit` | Maximum number of items per page (set by us; may change) |
| `data.history.maxItems` | Maximum number of requests available in the history (set by us; may change). Older requests are not returned, but they are still counted in `usedCommands` |
| `data.history.hasMore` | `true` if there are older items within the most recent `maxItems` |
| `data.history.nextCursor` | Pass it as `?cursor=` to get the next (older) page; `null` on the last page |

> ⏱️ **Times:** all times in this endpoint are **UTC** (`Z` suffix).

**Paging through the whole history:**

```text
cursor = null
do {
  res    = GET /api/v1/resources/balance            (first page: no cursor)
           GET /api/v1/resources/balance?cursor={cursor}   (next pages)
  save(res.data.history.items)
  cursor = res.data.history.nextCursor
} while (res.data.history.hasMore)
```

When the loop ends you have your most recent `maxItems` requests. If you need older ones, contact support.

- **Send the cursor exactly as received.** It is already URL-safe, so no URL-encoding is needed. Do not build or change it yourself; it is an opaque value and its format may change.
- **There is no `limit` query parameter.** The page size (`data.history.limit`) is set by us and may change. Rely on `hasMore` and `nextCursor`, not on the number of items per page.
- **`data.contract` is in every page** and always shows your figures at the moment of that call.
- **New requests while you are paging:** requests you make after fetching the first page do not show up in the pages you are walking through, so no item is ever repeated. They appear at the top of a new first page. They also count toward `maxItems`, so a few of your oldest requests may drop off the end of the history while you page.
- **No history yet:** `items` is `[]`, `hasMore` is `false` and `nextCursor` is `null`.

**Errors specific to this endpoint:**

| errorCode | HTTP | Meaning | What to do |
|-----------|------|---------|------------|
| `INVALID_CURSOR` | 400 | `cursor` is not a value returned by this endpoint | Omit it to start again from the first page |
| `CONTRACT_NOT_FOUND` | 422 | Your API Key has no active contract (never had one, or it has ended) | Buy / renew a contract, or use [v2 Credit wallet payment](./API_v2.md#222-custom-paid-by-credit-wallet) |

---

## 3. Contract Quota

| Limit | When exceeded |
|-------|---------------|
| Transfers in your contract (see `remainingCommands` in the response body) | 422 `INSUFFICIENT_COMMANDS`; once fully used, the contract ends → 422 `CONTRACT_NOT_FOUND` (Credit wallet payment keeps working) |

- **Contract Quota** — total transfers in your contract (counted from `EffectiveDate`). Every successful Single/Double/Custom response returns `data.commandsCharged` and `data.remainingCommands` — the transfers left **after** that request (may be fractional, e.g. `33.92`). You can also check them at any time with [`GET /api/v1/resources/balance`](#25-balance--history). When the transfers left are fewer than a request needs, the API returns 422 `INSUFFICIENT_COMMANDS`. When the transfers left after a request fall below the smallest possible request (**0.99** transfer = a Custom request of 64,285 Energy, the minimum), the contract **ends automatically**: further requests paid by contract return **422 `CONTRACT_NOT_FOUND`**. Contact [@askemily](https://t.me/askemily) to top up.
- Your API Key is **not** deactivated when the contract ends, because the same key can still pay from your Credit wallet ([API v2 Credit wallet payment](./API_v2.md#222-custom-paid-by-credit-wallet)). v1 calls then return **422 `CONTRACT_NOT_FOUND`**.
- The IP request rate limit (15 requests/second) applies too — see [Rate limit](./README.md#5-rate-limit).

---

## 4. Error codes

Errors that can be returned by any endpoint (authentication, rate limit, 5xx, gateway and network errors) are listed in [Error handling](./README.md#4-error-handling). v1 endpoints can also return:

| errorCode | HTTP | Endpoint | Cause | Resolution |
|-----------|------|----------|-------|------------|
| `WALLET_REQUIRED` | 400 | all | `walletAddress` is empty | Check the request |
| `INVALID_ENERGY_AMOUNT` | 400 | Custom | `energyAmount` missing or outside 64,285 – 1,690,000 | Send an amount within the limits |
| `INVALID_CURSOR` | 400 | Balance | `cursor` is not a value returned by `/balance` | Omit it to start from the first page |
| `BAD_REQUEST` | 400 | Single/Double/Custom | The receiving wallet already belongs to another energy rental contract (`"Wallet address is already using another service package."`), or another invalid value | Use another receiving wallet / fix the request |
| `WALLET_NOT_FOUND` | 404 | Reclaim | Wallet has no delegation from your API Key | Check the wallet address |
| `WALLET_SHARED` | 409 | Reclaim | Wallet has active delegations from another contract | Contact support |
| `RECLAIM_IN_PROGRESS` | 409 | Reclaim | A reclaim of this wallet is already running | Retry after 2–3s |
| `WALLET_HAS_ACTIVE_CUSTOM` | 409 | Single/Double/Custom | The wallet still holds Custom Energy that has not been reclaimed | Call `/reclaim` for the wallet, or wait until it is reclaimed (≤ 3 minutes), then retry |
| `CONTRACT_NOT_FOUND` | 422 | Single/Double/Custom, Balance | Key has no active contract (never had one, or it has ended) | Buy / renew a contract, or use v2 Credit wallet payment (`custom` with `pricingMode: "float"`) |
| `CONTRACT_EXPIRED` | 422 | Single/Double/Custom | Contract has expired | Contact to renew |
| `INSUFFICIENT_COMMANDS` | 422 | Single/Double/Custom | Not enough transfers left for this request (Single needs ≥ 1, Double ≥ 2, Custom ≥ its charge) | Request a smaller Custom amount, or top up |
| `RECLAIM_NOT_CONFIRMED` | 500 | Reclaim | Sent but not yet confirmed on-chain | Retry after a few seconds |
| `INSUFFICIENT_ENERGY` | 503 | Single/Double/Custom | Energy is not available at the moment. Nothing is delegated. JSON body, no `Retry-After` header | Retry after a few seconds (e.g. 5s, then 10s). No transfer deducted |

**Error structure:**
```json
{
  "success": false,
  "data": null,
  "errorCode": "INSUFFICIENT_COMMANDS",
  "message": "Insufficient commands: 1.5 remaining, 2 required (Total=40, Used=38.5)."
}
```

> 📖 Full details for each error code: [API_Status_Codes.md](./API_Status_Codes.md)

---

## 5. Flow example

**USDT transfer:**

```
1. Prepare the USDT transaction on wallet TRxxxxxxxx
        ↓
2. Call POST /api/v1/resources/single
   Body: { "walletAddress": "TRxxxxxxxx" }
        ↓
3. Receive response { success: true, requestId: "..." }
        ↓
4. Execute the USDT transaction immediately (within 3 minutes)
        ↓
5. Transaction succeeds at near-zero TRX fee ✅
```

For errors, follow the [client-side error handling flowchart](./API_Status_Codes.md#client-side-error-handling-flowchart).

---

## 6. Code samples

### 6.1 Node.js / TypeScript

```typescript
const API_KEY = process.env.TRX_API_KEY!;
const BASE_URL = 'https://enterprise-api.watchlist.win';

async function delegateSingle(walletAddress: string): Promise<string> {
  const response = await fetch(`${BASE_URL}/api/v1/resources/single`, {
    method: 'POST',
    headers: {
      'Authorization': `Bearer ${API_KEY}`,
      'Content-Type': 'application/json',
    },
    body: JSON.stringify({ walletAddress }),
    // Longer than the ~100s edge/gateway timeout. On a client timeout the request may have been
    // processed: check the wallet's Energy before retrying.
    signal: AbortSignal.timeout(120_000),
  });

  // Cloudflare errors (403, 520–530) are HTML pages, not JSON — check before parsing.
  // On 520/524 the request may have been processed: check the wallet's Energy before retrying.
  if (!response.headers.get('content-type')?.includes('application/json')) {
    const rayId = response.headers.get('cf-ray');
    throw new Error(`[HTTP_${response.status}] Non-JSON response (cf-ray: ${rayId})`);
  }

  const result = await response.json();

  if (!result.success) {
    throw new Error(`[${result.errorCode}] ${result.message}`);
  }

  // Energy has been delegated — execute the TRON transaction within 3 minutes
  return result.data.requestId;
}

// With automatic retry
async function delegateWithRetry(walletAddress: string, maxRetries = 3): Promise<string> {
  // INSUFFICIENT_ENERGY (503): nothing was delegated or charged — safe to retry, waiting a bit longer each time
  const retryableCodes = ['EXTERNAL_ERROR', 'INTERNAL_ERROR', 'INSUFFICIENT_ENERGY'];

  for (let attempt = 1; attempt <= maxRetries; attempt++) {
    try {
      return await delegateSingle(walletAddress);
    } catch (err: any) {
      const code = err.message.match(/\[(\w+)\]/)?.[1];
      if (!retryableCodes.includes(code) || attempt === maxRetries) throw err;
      const delay = code === 'INSUFFICIENT_ENERGY' ? 5000 * attempt
                  : code === 'EXTERNAL_ERROR' ? 5000 : 10000;
      console.log(`Retry ${attempt}/${maxRetries} after ${delay}ms...`);
      await new Promise(res => setTimeout(res, delay));
    }
  }
  throw new Error('Max retries exceeded');
}
```

---

### 6.2 Python

```python
import os
import time
import requests

API_KEY = os.environ['TRX_API_KEY']
BASE_URL = 'https://enterprise-api.watchlist.win'

HEADERS = {
    'Authorization': f'Bearer {API_KEY}',
    'Content-Type': 'application/json',
}

# Longer than the ~100s edge/gateway timeout. On requests.Timeout the request may have
# been processed: check the wallet's Energy before retrying.
TIMEOUT = 120

def _parse(response: requests.Response) -> dict:
    # Cloudflare errors (403, 520–530) are HTML pages, not JSON — check before parsing.
    # On 520/524 the request may have been processed: check the wallet's Energy before retrying.
    if 'application/json' not in response.headers.get('Content-Type', ''):
        ray_id = response.headers.get('cf-ray')
        raise Exception(f'[HTTP_{response.status_code}] Non-JSON response (cf-ray: {ray_id})')
    result = response.json()
    if not result['success']:
        raise Exception(f"[{result['errorCode']}] {result['message']}")
    return result['data']

def delegate_single(wallet_address: str) -> dict:
    response = requests.post(
        f'{BASE_URL}/api/v1/resources/single',
        headers=HEADERS,
        json={'walletAddress': wallet_address},
        timeout=TIMEOUT,
    )
    return _parse(response)

def delegate_double(wallet_address: str) -> dict:
    response = requests.post(
        f'{BASE_URL}/api/v1/resources/double',
        headers=HEADERS,
        json={'walletAddress': wallet_address},
        timeout=TIMEOUT,
    )
    return _parse(response)

def delegate_with_retry(wallet_address: str, max_retries: int = 3) -> dict:
    # INSUFFICIENT_ENERGY (503): nothing was delegated or charged — safe to retry, waiting a bit longer each time
    retryable = {'EXTERNAL_ERROR', 'INTERNAL_ERROR', 'INSUFFICIENT_ENERGY'}
    for attempt in range(1, max_retries + 1):
        try:
            return delegate_single(wallet_address)
        except Exception as e:
            code = str(e).split(']')[0].lstrip('[')
            if code not in retryable or attempt == max_retries:
                raise
            if code == 'INSUFFICIENT_ENERGY':
                delay = 5 * attempt
            else:
                delay = 5 if code == 'EXTERNAL_ERROR' else 10
            print(f'Retry {attempt}/{max_retries} after {delay}s...')
            time.sleep(delay)

# Usage
try:
    data = delegate_with_retry('TRxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx')
    print(f'Energy delegated! RequestId: {data["requestId"]}')
    # → Execute the TRON transaction within 3 minutes
except Exception as e:
    print(f'Failed: {e}')
```

---

### 6.3 PHP

```php
<?php
define('TRX_API_KEY', getenv('TRX_API_KEY'));
define('BASE_URL', 'https://enterprise-api.watchlist.win');

function delegateSingle(string $walletAddress): array {
    $ch = curl_init(BASE_URL . '/api/v1/resources/single');
    curl_setopt_array($ch, [
        CURLOPT_RETURNTRANSFER => true,
        CURLOPT_POST           => true,
        CURLOPT_HTTPHEADER     => [
            'Authorization: Bearer ' . TRX_API_KEY,
            'Content-Type: application/json',
        ],
        CURLOPT_POSTFIELDS     => json_encode(['walletAddress' => $walletAddress]),
        CURLOPT_TIMEOUT        => 120, // longer than the ~100s edge/gateway timeout
    ]);
    $body = curl_exec($ch);
    if ($body === false) {
        $error = curl_error($ch);
        curl_close($ch);
        // Timeout or connection error: the request may have been processed —
        // check the wallet's Energy before retrying.
        throw new Exception("[NETWORK_ERROR] $error");
    }
    $status      = curl_getinfo($ch, CURLINFO_HTTP_CODE);
    $contentType = curl_getinfo($ch, CURLINFO_CONTENT_TYPE) ?? '';
    curl_close($ch);

    // Cloudflare errors (403, 520–530) are HTML pages, not JSON — check before parsing.
    // On 520/524 the request may have been processed: check the wallet's Energy before retrying.
    if (strpos($contentType, 'application/json') === false) {
        throw new Exception("[HTTP_$status] Non-JSON response");
    }
    $result = json_decode($body, true);

    if (!$result['success']) {
        throw new Exception("[{$result['errorCode']}] {$result['message']}");
    }
    return $result['data'];
}

function delegateWithRetry(string $walletAddress, int $maxRetries = 3): array {
    // INSUFFICIENT_ENERGY (503): nothing was delegated or charged — safe to retry, waiting a bit longer each time
    $retryable = ['EXTERNAL_ERROR', 'INTERNAL_ERROR', 'INSUFFICIENT_ENERGY'];
    for ($i = 1; $i <= $maxRetries; $i++) {
        try {
            return delegateSingle($walletAddress);
        } catch (Exception $e) {
            preg_match('/\[(\w+)\]/', $e->getMessage(), $m);
            $code = $m[1] ?? '';
            if (!in_array($code, $retryable) || $i === $maxRetries) throw $e;
            sleep($code === 'INSUFFICIENT_ENERGY' ? 5 * $i : ($code === 'EXTERNAL_ERROR' ? 5 : 10));
        }
    }
}

// Usage
try {
    $data = delegateWithRetry('TRxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx');
    echo "Energy delegated! RequestId: " . $data['requestId'];
    // → Execute the TRON transaction within 3 minutes
} catch (Exception $e) {
    echo "Failed: " . $e->getMessage();
}
```

---

### 6.4 Go

```go
package main

import (
    "bytes"
    "encoding/json"
    "fmt"
    "net/http"
    "os"
    "strings"
    "time"
)

const baseURL = "https://enterprise-api.watchlist.win"

type DelegateRequest struct {
    WalletAddress string `json:"walletAddress"`
}

type DelegateResponse struct {
    Success   bool   `json:"success"`
    ErrorCode string `json:"errorCode"`
    Message   string `json:"message"`
    Data      *struct {
        RequestID         string `json:"requestId"`
        ProcessingTimeMs  int    `json:"processingTimeMs"`
        ResourceType      int    `json:"resourceType"`
        CommandsCharged   float64 `json:"commandsCharged"`   // decimal, e.g. 3.08
        EnergyAmount      *int64  `json:"energyAmount"`      // only present for Custom
        RemainingCommands float64 `json:"remainingCommands"` // decimal, e.g. 33.92
        TxHashes          []string `json:"txHashes"`         // delegate transaction hashes on TRON
        UnitPrice         *struct {
            Amount   float64 `json:"amount"`
            Currency string  `json:"currency"`
        } `json:"unitPrice"`
    } `json:"data"`
}

func delegateSingle(walletAddress string) (*DelegateResponse, error) {
    body, _ := json.Marshal(DelegateRequest{WalletAddress: walletAddress})

    req, _ := http.NewRequest("POST", baseURL+"/api/v1/resources/single", bytes.NewBuffer(body))
    req.Header.Set("Authorization", "Bearer "+os.Getenv("TRX_API_KEY"))
    req.Header.Set("Content-Type", "application/json")

    // Longer than the ~100s edge/gateway timeout
    resp, err := (&http.Client{Timeout: 120 * time.Second}).Do(req)
    if err != nil {
        // Timeout or connection error: the request may have been processed —
        // check the wallet's Energy before retrying.
        return nil, err
    }
    defer resp.Body.Close()

    // Cloudflare errors (403, 520–530) are HTML pages, not JSON — check before parsing.
    // On 520/524 the request may have been processed: check the wallet's Energy before retrying.
    if !strings.Contains(resp.Header.Get("Content-Type"), "application/json") {
        return nil, fmt.Errorf("[HTTP_%d] Non-JSON response (cf-ray: %s)", resp.StatusCode, resp.Header.Get("Cf-Ray"))
    }

    var result DelegateResponse
    if err := json.NewDecoder(resp.Body).Decode(&result); err != nil {
        return nil, fmt.Errorf("[HTTP_%d] invalid JSON response: %w", resp.StatusCode, err)
    }

    if !result.Success {
        return nil, fmt.Errorf("[%s] %s", result.ErrorCode, result.Message)
    }
    return &result, nil
}

func main() {
    result, err := delegateSingle("TRxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx")
    if err != nil {
        fmt.Println("Error:", err)
        return
    }
    fmt.Printf("Energy delegated! RequestId: %s\n", result.Data.RequestID)
    // → Execute the TRON transaction within 3 minutes
}
```

---

## 7. Testing

Health check and Postman setup: see [Testing](./README.md#6-testing).

### 7.1 Single Delegate

```bash
curl -X POST https://enterprise-api.watchlist.win/api/v1/resources/single \
  -H "Authorization: Bearer pas_sk_your_key_here" \
  -H "Content-Type: application/json" \
  -d '{"walletAddress": "TRxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx"}'
```

### 7.2 Custom Energy

```bash
curl -X POST https://enterprise-api.watchlist.win/api/v1/resources/custom-energy \
  -H "Authorization: Bearer pas_sk_your_key_here" \
  -H "Content-Type: application/json" \
  -d '{"walletAddress": "TRxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx", "energyAmount": 200000}'
```

### 7.3 Reclaim

```bash
curl -X POST https://enterprise-api.watchlist.win/api/v1/resources/reclaim \
  -H "Authorization: Bearer pas_sk_your_key_here" \
  -H "Content-Type: application/json" \
  -d '{"walletAddress": "TRxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx"}'
```

### 7.4 Balance

```bash
curl https://enterprise-api.watchlist.win/api/v1/resources/balance \
  -H "Authorization: Bearer pas_sk_your_key_here"

# next page
curl "https://enterprise-api.watchlist.win/api/v1/resources/balance?cursor=NEXT_CURSOR_FROM_PREVIOUS_RESPONSE" \
  -H "Authorization: Bearer pas_sk_your_key_here"
```

---

## 8. FAQ

General questions (3-minute rule, Single vs Double, another provider, on-chain checks): see [FAQ](./README.md#7-faq).

**Q: When should I use Custom instead of Double?**  
A: Use Custom when one transaction needs a specific amount of Energy that Single/Double do not match — e.g. 200,000 Energy for a heavy smart contract call. You are charged `energyAmount / 65,000` transfers rounded up to 0.01 (200,000 Energy = 3.08 transfers), shown in `data.commandsCharged`. For ordinary TRC-20 transfers, Single/Double remain the simplest choice.

**Q: Why do I get 409 `WALLET_HAS_ACTIVE_CUSTOM` when I call the API again for the same wallet?**  
A: The wallet still holds Custom Energy from an earlier request that has not been reclaimed yet. Custom Energy does not stack, so no new request (Single, Double or Custom) is accepted for that wallet until it is reclaimed — automatically once less than 50,000 Energy remains or after at most 3 minutes, or immediately via [`POST /api/v1/resources/reclaim`](#24-reclaim-on-demand). No transfer is deducted for the rejected request. If one transaction needs more Energy, request the whole amount in a single Custom call.

**Q: Is a transfer deducted for `EXTERNAL_ERROR`?**  
A: No. Only successful requests (HTTP 200) result in a transfer being deducted.

**Q: How do I know how many contract quota transfers remain?**  
A: Call [`GET /api/v1/resources/balance`](#25-balance--history) at any time — `data.contract.remainingCommands` is the number of transfers left, and `data.history` lists your past requests. You can also read `data.remainingCommands` from any successful Single/Double/Custom response — it is the number of transfers left **after** that request. It can be fractional (e.g. `33.92`) once you use Custom. When the transfers left are fewer than a request needs, you will receive a 422 `INSUFFICIENT_COMMANDS`. Once they drop below 1, the contract ends and requests paid by contract return 422 `CONTRACT_NOT_FOUND` (your key keeps working for Credit wallet). To top up, contact [@askemily](https://t.me/askemily).

**Q: How much does each transfer cost?**  
A: Read `data.unitPrice` from any successful Single/Double/Custom response. It is the per-transfer price in your contract's currency (`TRX` or `USDT`), exactly as stated in your contract. Each request costs `data.commandsCharged × unitPrice.amount` (Single = 1 transfer, Double = 2, Custom = `energyAmount / 65,000` rounded up to 0.01).

**Q: I have a fractional number of transfers left (e.g. 1.50). Can I still use all of it?**  
A: Yes, as long as at least 0.99 transfer is left — use Single (1 transfer) or a Custom request whose charge fits, e.g. 1.50 transfers = up to 97,500 Energy, 0.99 transfer = 64,285 Energy (the minimum). Double needs 2 transfers. The smallest request is a 64,285 Energy Custom (0.99 transfer), so once less than 0.99 transfer is left nothing can be requested any more and the contract ends automatically.

**Q: Do I have to move to API v2?**  
A: No. API v1 keeps working unchanged. You need [API v2](./API_v2.md) only for Credit wallet payment, the pricing endpoint and the combined history.
