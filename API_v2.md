# API v2 Reference

> **Base URL:** `https://enterprise-api.watchlist.win`  
> **Last Updated:** December 2026  
> ← Back to the [overview](./README.md) · API v1: [API_v1.md](./API_v1.md) · Error codes: [API_Status_Codes.md](./API_Status_Codes.md) · [CHANGELOG.md](./CHANGELOG.md)

API v2 delegates Energy to TRON wallets. Each request is paid with one of **two payment methods**, using the same API Key (see [1.2 Two payment methods](#12-two-payment-methods)):

- **Contract** — `single`, `double`, and `custom` with `"pricingMode": "fixed"`: transfers are deducted from your contract.
- **Credit wallet** — `custom` with `"pricingMode": "float"`: the request is paid from the **balance of your Credit wallet** at the price of the current time slot. No contract is needed.

You choose the payment method **per request**: `single` / `double` always use your contract; for `custom` you choose with the `pricingMode` field. A key can use both: e.g. call `single` while your contract has transfers, and `custom` with `pricingMode: "float"` when it runs out.

Authentication, the response envelope, HTTP status codes, rate limits, common errors and the retry flow are the same for v1 and v2, and are described in the [overview](./README.md):
[Authentication](./README.md#2-authentication) · [Common conventions](./README.md#3-common-conventions) · [Error handling](./README.md#4-error-handling) · [Rate limit](./README.md#5-rate-limit)

## Contents

1. [Overview](#1-overview)
   - [1.1 Endpoint list](#11-endpoint-list)
   - [1.2 Two payment methods](#12-two-payment-methods)
   - [1.3 Quick start — Contract](#13-quick-start--contract)
   - [1.4 Quick start — Credit wallet](#14-quick-start--credit-wallet)
   - [1.5 Differences from v1](#15-differences-from-v1)
2. [Energy requests](#2-energy-requests)
   - [2.1 Single, Double](#21-single-double)
   - [2.2 Custom](#22-custom)
     - [2.2.1 Custom, paid by contract](#221-custom-paid-by-contract)
     - [2.2.2 Custom, paid by Credit wallet](#222-custom-paid-by-credit-wallet)
   - [2.3 Float pricing](#23-float-pricing)
3. [Reclaim](#3-reclaim)
4. [Transfer History](#4-transfer-history)
5. [Balances](#5-balances)
   - [5.1 Contract Balance](#51-contract-balance)
   - [5.2 Credit Balance](#52-credit-balance)
6. [Quota & wallet credit](#6-quota--wallet-credit)
7. [Error codes](#7-error-codes)
8. [Flow examples](#8-flow-examples)
9. [Code samples](#9-code-samples)
10. [Testing](#10-testing)
11. [FAQ](#11-faq)

---

## 1. Overview

### 1.1 Endpoint list

| Method | Endpoint | Payment | Description |
|--------|----------|---------|-------------|
| POST | [`/api/v2/resources/energy/single`](#21-single-double) | Contract | ~65,000 Energy, 1 transfer |
| POST | [`/api/v2/resources/energy/double`](#21-single-double) | Contract | ~135,000 Energy, 2 transfers |
| POST | [`/api/v2/resources/energy/custom`](#221-custom-paid-by-contract) + `"pricingMode": "fixed"` | Contract | `energyAmount` Energy, `energyAmount / 65,000` transfers rounded up to 0.01 |
| POST | [`/api/v2/resources/energy/custom`](#222-custom-paid-by-credit-wallet) + `"pricingMode": "float"` | Credit wallet | `energyAmount` Energy, paid from your Credit wallet |
| POST | [`/api/v2/resources/reclaim`](#3-reclaim) | — | Reclaim the resources delegated to a wallet (both payment methods) |
| GET | [`/api/v2/resources/energy/pricing/float`](#23-float-pricing) | Credit wallet | Price per time slot, payment currencies, allowed `energyAmount` range |
| GET | [`/api/v2/resources/transfer-history`](#4-transfer-history) | Both | Successful requests of both payment methods, newest first |
| GET | [`/api/v2/contract/balance`](#51-contract-balance) | Contract | Transfers purchased, used and left in your contract |
| GET | [`/api/v2/credit/balance`](#52-credit-balance) | Credit wallet | Balance per currency + history of requests paid by Credit wallet |
| GET | [`/api/v2/health`](./README.md#61-health-check) | — | Health check |

> ℹ️ **Transfer** = the billing unit of a contract (1 transfer = 1 Single request = 65,000 Energy). `transfersCharged` and `remainingTransfers` are **decimal numbers** (`1`, `2`, `3.08`, `33.92`) — parse them as decimal/float, **not** integer. v2 numbers have no trailing zeros (`40`, not `40.0000`).

> ⚠️ Energy only exists for **3 minutes** after delegation. If not used within 3 minutes, the Energy is reclaimed and **the request is still charged**.

### 1.2 Two payment methods

| | Contract | Credit wallet |
|---|---|---|
| Paid with | Transfers of your **contract** | Balance of your **Credit wallet** (USDT, TRX) |
| `pricingMode` value | `fixed` | `float` |
| Needs a contract | ✅ Active contract with transfers left | ❌ No |
| Price | Unit price per transfer stated in your contract | Price per Energy of the **current time slot** ([2.3](#23-float-pricing)) |
| Requests | Single, Double, Custom | Custom only |
| Retry protection | — | `Idempotency-Key` header |
| Balance | [`contract/balance`](#51-contract-balance) | [`credit/balance`](#52-credit-balance) |
| Main specific errors | 422 `INSUFFICIENT_TRANSFERS`, 422 `CONTRACT_NOT_FOUND` | 422 `INSUFFICIENT_CREDIT`, 422 `FLOAT_NOT_ENABLED` |

**Which endpoints each payment method uses:**

| Endpoint | Contract | Credit wallet | Note |
|---|:---:|:---:|---|
| [`POST /api/v2/resources/energy/single`](#21-single-double) | ✅ | — | 1 transfer |
| [`POST /api/v2/resources/energy/double`](#21-single-double) | ✅ | — | 2 transfers |
| [`POST /api/v2/resources/energy/custom`](#22-custom) | ✅ `"pricingMode": "fixed"` | ✅ `"pricingMode": "float"` | With `float`, send an `Idempotency-Key` |
| [`GET /api/v2/resources/energy/pricing/float`](#23-float-pricing) | — | ✅ | Price per time slot |
| [`GET /api/v2/contract/balance`](#51-contract-balance) | ✅ | — | Transfers left |
| [`GET /api/v2/credit/balance`](#52-credit-balance) | — | ✅ | Credit wallet balance |
| [`POST /api/v2/resources/reclaim`](#3-reclaim) | ✅ | ✅ | Shared |
| [`GET /api/v2/resources/transfer-history`](#4-transfer-history) | ✅ `?pricingMode=fixed` | ✅ `?pricingMode=float` | Omit the filter for both |

### 1.3 Quick start — Contract

You need an API Key and an active contract.

1. Check the transfers left with [`GET /api/v2/contract/balance`](#51-contract-balance).
2. With the TRON transaction ready, request Energy. This example delegates Single Energy:

   ```bash
   curl -X POST https://enterprise-api.watchlist.win/api/v2/resources/energy/single \
     -H "Authorization: Bearer pas_sk_your_key_here" \
     -H "Content-Type: application/json" \
     -d '{"walletAddress": "TRxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx"}'
   ```

   For Double or a specific Energy amount, see [Single and Double](#21-single-double) or [Custom paid by contract](#221-custom-paid-by-contract).
3. On `200`, execute the transaction **within 3 minutes**. The response includes `transfersCharged` and `remainingTransfers`.
4. If the contract has no usable transfers, see `INSUFFICIENT_TRANSFERS` / `CONTRACT_NOT_FOUND`, or use the Credit wallet path below.

### 1.4 Quick start — Credit wallet

Credit wallet payment must be enabled and the API Key must have a pricing package. Check both the current price and available balance before requesting Energy.

1. Check the price with [`GET /api/v2/resources/energy/pricing/float`](#23-float-pricing) and your `availableToSpend` with [`GET /api/v2/credit/balance`](#52-credit-balance).
2. With the TRON transaction ready, request Custom Energy. Use a unique `Idempotency-Key` for this order and keep it for any retry:

   ```bash
   curl -X POST https://enterprise-api.watchlist.win/api/v2/resources/energy/custom \
     -H "Authorization: Bearer pas_sk_your_key_here" \
     -H "Content-Type: application/json" \
     -H "Idempotency-Key: order-123" \
     -d '{"walletAddress": "TRxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx", "energyAmount": 200000, "pricingMode": "float"}'
   ```

3. On `200`, check `data.charge` for the amount and currency charged, then execute the transaction **within 3 minutes**.
4. If the request times out or the result is uncertain, retry it with the **same** key; do not generate a new key for that retry. See [Credit wallet payment details](#222-custom-paid-by-credit-wallet).

### 1.5 Differences from v1

If you already use [API v1](./API_v1.md), v2 contract endpoints behave the same; only these points change:

| | API v1 | API v2 |
|---|---|---|
| Base path | `/api/v1/resources/...` | `/api/v2/resources/...` for requests and history; `/api/v2/contract/balance`, `/api/v2/credit/balance` for balances |
| Billing unit in field names | `commandsCharged`, `remainingCommands`, `items[].commands` | `transfersCharged`, `remainingTransfers`, `items[].transfers` |
| Not enough transfers | 422 `INSUFFICIENT_COMMANDS` | 422 **`INSUFFICIENT_TRANSFERS`** |
| Decimal numbers | May carry trailing zeros (`40.0000`) | Trailing zeros removed (`40`, `3.08`, `9987.65`) — same value |
| Custom request | `/custom-energy` (contract only) | `/custom` with `pricingMode` = `fixed` (contract) or `float` (Credit wallet) |
| Credit wallet payment | — | `custom` (`float`), `credit/balance`, `energy/pricing/float` |
| Balance | `/balance` = contract figures + history | `contract/balance` = contract figures only; history in `transfer-history` |
| History of both payment methods | — | `transfer-history` |

| v1 endpoint | v2 endpoint |
|---|---|
| `POST /api/v1/resources/single` | `POST /api/v2/resources/energy/single` |
| `POST /api/v1/resources/double` | `POST /api/v2/resources/energy/double` |
| `POST /api/v1/resources/custom-energy` | `POST /api/v2/resources/energy/custom` with `"pricingMode": "fixed"` |
| `POST /api/v1/resources/reclaim` | `POST /api/v2/resources/reclaim` |
| `GET /api/v1/resources/balance` | `GET /api/v2/contract/balance` (contract figures) + `GET /api/v2/resources/transfer-history?pricingMode=fixed` (history) |

API v1 still works unchanged and can be used side by side with v2, but it is **deprecated** and will be retired in the future (the date will be announced in advance in the [CHANGELOG](./CHANGELOG.md)). Plan your move to v2.

---

## 2. Energy requests

```
POST /api/v2/resources/energy/single
POST /api/v2/resources/energy/double
POST /api/v2/resources/energy/custom      body "pricingMode": "fixed" | "float"
```

| Endpoint | Energy delegated | Transfers charged (contract) | Use when |
|----------|------------------|-------------------|----------|
| `single` | ~65,000 | 1 | Transferring USDT/TRC-20 tokens to a **personal wallet with an existing balance > 0** |
| `double` | ~135,000 | 2 | **One** transfer to an **exchange wallet** or a **wallet with a balance of 0** |
| `custom` | exactly `energyAmount` | `fixed`: `ceil(energyAmount × 100 / 65,000) / 100` · `float`: paid from your Credit wallet, no transfer | One transaction that needs a specific amount of Energy (heavy smart contract call, swap) |

> ⚠️ `double` is **not** meant for 2 separate transactions: once the Energy left on the wallet drops below the Double level (after your first transaction), we reclaim the rest automatically, so a second transaction would burn TRX. For 2 transactions, call `single` twice.

**Request Headers:**
```http
Authorization: Bearer {api_key}
Content-Type: application/json
Idempotency-Key: order-20261210-000123     (custom with pricingMode "float" only — optional, recommended)
```

### 2.1 Single, Double

```
POST /api/v2/resources/energy/single
POST /api/v2/resources/energy/double
```

**Description:** Delegates ~65,000 (Single) or ~135,000 (Double) Energy to a wallet and deducts 1 or 2 transfers from your contract. **Paid by contract only** — requires an **active contract** with enough transfers left.

**Request Body:**
```json
{ "walletAddress": "TRxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx" }
```

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `walletAddress` | string | ✅ | TRON wallet address to receive Energy (must start with `T`) |

**Response (200 — `single`):**
```json
{
  "success": true,
  "data": {
    "success": true,
    "data": {
      "requestId": "0HNQ1790C3TET:00000003",
      "externalRequestId": "9e8d7c6b5a4f3e2d1c0b9a8f7e6d5c4b3a2f1e0d9c8b7a6f5e4d3c2b1a0f9e8d",
      "timestamp": "2026-12-10T08:30:12.345Z"
    },
    "errorMessage": null,
    "requestId": "0HNQ1790C3TET:00000003",
    "processingTimeMs": 341,
    "resourceType": 1,
    "transfersCharged": 1,
    "remainingTransfers": 36,
    "txHashes": [
      "9e8d7c6b5a4f3e2d1c0b9a8f7e6d5c4b3a2f1e0d9c8b7a6f5e4d3c2b1a0f9e8d"
    ],
    "unitPrice": {
      "amount": 1.7,
      "currency": "TRX"
    },
    "usageCount": 0
  },
  "message": null,
  "errorCode": null,
  "traceId": "",
  "timestamp": "2026-12-10T08:30:12.678Z"
}
```

| Field | Description |
|-------|-------------|
| `data.requestId` | ID for tracing/debugging the request |
| `data.data.externalRequestId` | Hash of the (first) delegate transaction on TRON — include it when contacting support. In rare cases it is an internal ID (UUID) |
| `data.data.timestamp` | Time the Energy was delegated (UTC, `Z` suffix) |
| `data.processingTimeMs` | Processing time (ms) |
| `data.resourceType` | `1` = Single, `2` = Double, `4` = Custom |
| `data.transfersCharged` | Transfers deducted by **this** request. Number, up to 2 decimals |
| `data.remainingTransfers` | Transfers left in your contract **after** this request |
| `data.txHashes` | Hashes of the delegate transactions on TRON ([Tronscan](https://tronscan.org)). Usually 1; a large request may be split into several. Empty `[]` if the hashes could not be retrieved (the Energy may still have been delegated) |
| `data.unitPrice.amount` / `currency` | Price **per transfer** as stated in your contract (`TRX` or `USDT`, not converted). A request costs `transfersCharged × unitPrice.amount` |

**Errors specific to these endpoints:**

| errorCode | HTTP | Meaning | What to do |
|-----------|------|---------|------------|
| `INSUFFICIENT_TRANSFERS` | 422 | Not enough transfers left for this request | Top up, or use `custom` with `pricingMode: "float"` |
| `CONTRACT_NOT_FOUND` | 422 | The key has no active contract (the key only pays by Credit wallet, or its contract ended) | Use `custom` with [`pricingMode: "float"`](#222-custom-paid-by-credit-wallet), or buy a contract |
| `WALLET_HAS_ACTIVE_CUSTOM` | 409 | The wallet still holds unreclaimed Custom Energy. Nothing is charged | [Reclaim](#3-reclaim) the wallet or wait up to 3 minutes, then retry |
| `BAD_REQUEST` | 400 | The receiving wallet already belongs to another energy rental contract (`"Wallet address is already using another service package."`) | Use another receiving wallet |
| `INSUFFICIENT_ENERGY` | 503 | Energy is not available at the moment. Nothing is delegated or charged | Retry after 5s, then 10s |

```json
{
  "success": false,
  "data": null,
  "errorCode": "INSUFFICIENT_TRANSFERS",
  "message": "Insufficient transfers: 1.5 remaining, 2 required (Total=40, Used=38.5)."
}
```

### 2.2 Custom

```
POST /api/v2/resources/energy/custom
```

**Description:** Delegates **exactly** `energyAmount` Energy for one transaction that needs a specific amount (heavy smart contract call, swap). You choose how to pay with `pricingMode`:

- `"fixed"` — transfers are deducted from your contract ([2.2.1](#221-custom-paid-by-contract)).
- `"float"` — paid from your Credit wallet at the price of the current time slot ([2.2.2](#222-custom-paid-by-credit-wallet)).

**Request Body:**
```json
{
  "walletAddress": "TRxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx",
  "energyAmount": 200000,
  "pricingMode": "fixed"
}
```

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `walletAddress` | string | ✅ | TRON wallet address to receive Energy (must start with `T`) |
| `energyAmount` | integer | ✅ | Energy to delegate, from **64,285** to **1,690,000** |
| `pricingMode` | string | ✅ | `"fixed"` or `"float"`. Missing or any other value → 400 `BAD_REQUEST` |
| `duration` | integer | ❌ | **Only with `"float"`.** Minutes to keep the Energy before it is reclaimed, **1** to **60** (e.g. `60` = 1 hour). Omit for the default (3 minutes). Outside the range, or sent with `"fixed"` → 400 `BAD_REQUEST`. See [Duration](#222-custom-paid-by-credit-wallet) |

**Rules (both payment methods):**
- **Limits:** `energyAmount` from **64,285** to **1,690,000** (65,000 × 26). Outside this range → 400 `INVALID_ENERGY_AMOUNT`, nothing is charged.
- **Reclaim:** reclaimed as soon as less than **50,000** Energy remains in the wallet, or at the latest **3 minutes** after delegation — or after `duration` minutes when you send `duration` (`float` only).
- **One active Custom per wallet:** Custom Energy does not stack. While a wallet still holds Custom Energy that has not been reclaimed (from `custom` with either `pricingMode`, any API key), **any** new delegation to that wallet is rejected with 409 `WALLET_HAS_ACTIVE_CUSTOM` and nothing is charged. Use up the Energy, [reclaim](#3-reclaim) the wallet (unused Energy is not refunded), or wait up to 3 minutes. Requesting the full amount in **one** call is the cheapest option.
- **Bandwidth:** if your contract includes Bandwidth coverage, a Custom request (either `pricingMode`) receives the same Bandwidth as a Single request — enough for **1 USDT (TRC-20) transfer** (~350 Bandwidth). Further transactions, or a transaction larger than a standard USDT transfer, burn TRX for Bandwidth at your own cost.
- **Receiving wallet:** must not belong to another energy rental contract (400 `BAD_REQUEST`).

**Errors for both payment methods:**

| errorCode | HTTP | Meaning | What to do |
|-----------|------|---------|------------|
| `INVALID_ENERGY_AMOUNT` | 400 | `energyAmount` missing, ≤ 0 (`"EnergyAmount must be greater than 0."`) or outside 64,285 – 1,690,000 | Send an amount within the limits |
| `BAD_REQUEST` | 400 | `pricingMode` missing or not `fixed` / `float` (`"pricingMode is required: 'fixed' or 'float'."`) | Send `pricingMode` |
| `BAD_REQUEST` | 400 | The receiving wallet already belongs to another energy rental contract | Use another receiving wallet |
| `WALLET_HAS_ACTIVE_CUSTOM` | 409 | The wallet still holds unreclaimed Custom Energy. Nothing is charged | [Reclaim](#3-reclaim) the wallet or wait up to 3 minutes, then retry |
| `INSUFFICIENT_ENERGY` | 503 | Energy is not available at the moment. Nothing is delegated; for `float` the held amount is returned | Retry after 5s, then 10s |

#### 2.2.1 Custom, paid by contract

```
POST /api/v2/resources/energy/custom      body "pricingMode": "fixed"
```

`"pricingMode": "fixed"` — requires an **active contract** with enough transfers left.

**Transfers charged:** `energyAmount / 65,000` rounded **up** to 2 decimals. You receive **exactly** `energyAmount`.

| `energyAmount` requested | Transfers charged |
|---|---|
| 64,285 (min) | 0.99 |
| 65,000 (same Energy as a Single) | 1 |
| 100,000 | 1.54 |
| 130,000 | 2 |
| 135,000 (same Energy as a Double) | 2.08 |
| 200,000 | 3.08 |
| 1,000,000 | 15.39 |
| 1,690,000 (max) | 26 |

**Remaining transfers:** accepted as long as `remainingTransfers` covers its charge — e.g. with 1.50 transfers left you can still request up to 97,500 Energy, while `double` is rejected with 422 `INSUFFICIENT_TRANSFERS`.

**Response (200):** same as [Single / Double](#21-single-double), with `"resourceType": 4`, plus `data.energyAmount` (Energy delegated). Example: `"transfersCharged": 3.08, "energyAmount": 200000, "remainingTransfers": 33.92`.

**Errors specific to contract payment:** 422 `INSUFFICIENT_TRANSFERS` (smaller amount, top up, or use `"float"`), 422 `CONTRACT_NOT_FOUND` (use `"float"`, or buy a contract).

#### 2.2.2 Custom, paid by Credit wallet

```
POST /api/v2/resources/energy/custom      body "pricingMode": "float"
```

`"pricingMode": "float"` — your contract is not used; the request works with or without a contract.

**Requirements:**
- Credit wallet payment is **enabled** for your API Key — it is on for every key; if support has turned it off, you get 422 `FLOAT_NOT_ENABLED`.
- Your API Key has a pricing package (otherwise 422 `FLOAT_KEY_NOT_CONFIGURED` — contact support).
- Your Credit wallet has enough balance (see **Payment** below).

**Price:**

```
amount (TRX) = energyAmount × sunPerEnergy / 1,000,000   — rounded UP to 4 decimals
amount (USDT) = amount (TRX) × trxToUsdtRate             — rounded UP to 4 decimals
```

`sunPerEnergy` is the price of the **time slot in effect when you call** (see [Float pricing](#23-float-pricing)); `trxToUsdtRate` is returned by the same endpoint.

**Price examples** — with the sample price list of [2.3](#23-float-pricing): `40` SUN/Energy (01:00–17:00 UTC), `35` SUN/Energy (17:00–01:00 UTC), `trxToUsdtRate` = `0.29`:

| `energyAmount` | Comparable to | At 40 SUN — TRX | At 40 SUN — USDT | At 35 SUN — TRX | At 35 SUN — USDT |
|---|---|---|---|---|---|
| 64,285 (min) | — | 2.5714 | 0.7458 | 2.25 | 0.6525 |
| 65,000 | 1 Single | 2.6 | 0.754 | 2.275 | 0.6598 |
| 135,000 | 1 Double | 5.4 | 1.566 | 4.725 | 1.3703 |
| 200,000 | — | 8 | 2.32 | 7 | 2.03 |
| 1,000,000 | — | 40 | 11.6 | 35 | 10.15 |
| 1,690,000 (max) | — | 67.6 | 19.604 | 59.15 | 17.1535 |

How a row is calculated, e.g. 135,000 Energy at 35 SUN/Energy:
- TRX: 135,000 × 35 / 1,000,000 = **4.725 TRX**
- USDT: 4.725 × 0.29 = 1.37025 → rounded **up** to 4 decimals = **1.3703 USDT**

> ℹ️ These prices are examples only. Your own prices and rate come from [`GET /api/v2/resources/energy/pricing/float`](#23-float-pricing). You pay for **exactly** `energyAmount`: unlike Single / Double, there is no rounding to whole transfers.

**Payment (which currency is charged):**

1. The currencies of your Credit wallet are tried **in the order of `paymentCurrencies`** returned by [`/api/v2/resources/energy/pricing/float`](#23-float-pricing) (e.g. `["USDT", "TRX"]`).
2. The **whole** request is charged in the **first currency with enough credit**. The amount is never split between currencies.
3. USDT amount = TRX amount × `trxToUsdtRate`, rounded **up** to 4 decimals (e.g. 8 TRX × 0.29 = 2.32 USDT).
4. **Minimum balance:** after the charge, the wallet must still hold at least the minimum balance (shown as `minBalance` per currency in [`/api/v2/credit/balance`](#52-credit-balance), currently 50 TRX or its USDT equivalent). A currency that would drop below it is skipped.
5. If no currency qualifies → **422 `INSUFFICIENT_CREDIT`**, nothing is delegated and nothing is charged.

**Payment example** — `paymentCurrencies` = `["USDT", "TRX"]`, request of 135,000 Energy at 40 SUN (5.4 TRX = 1.566 USDT):

| Your Credit wallet | Charged | Why |
|---|---|---|
| USDT balance 100 (min 14.5), TRX 500 | **1.566 USDT** | USDT comes first and keeps its minimum after the charge |
| USDT balance 15 (min 14.5), TRX 500 (min 50) | **5.4 TRX** | Only 0.5 USDT available above the minimum → USDT skipped, TRX used |
| USDT balance 15 (min 14.5), TRX 52 (min 50) | Nothing — **422 `INSUFFICIENT_CREDIT`** | Neither currency keeps its minimum after the charge |

**Billing:**
- The amount is **held** before the delegation and **kept only when the delegation succeeds** (HTTP 200).
- If the delegation fails (`INSUFFICIENT_ENERGY`, `EXTERNAL_ERROR`, `INTERNAL_ERROR`...), the held amount is **returned** to your wallet automatically — immediately, or at the latest within about 5 minutes.
- Energy that is not used is **not refunded** (same as requests paid by contract).

**Duration (optional):** send `"duration"` (minutes, **1** to **60**) to keep the Energy longer than the default 3 minutes, e.g. when your transaction is not ready yet:

```json
{
  "walletAddress": "TRxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx",
  "energyAmount": 135000,
  "pricingMode": "float",
  "duration": 60
}
```

- The **price does not change** with `duration`: you pay `energyAmount × sunPerEnergy` as above.
- `duration` is the **latest** reclaim time: the Energy is still reclaimed earlier once less than **50,000** Energy remains in the wallet.
- While the Energy is held, the wallet cannot receive another delegation (409 `WALLET_HAS_ACTIVE_CUSTOM`) — [reclaim](#3-reclaim) it if you finish early.
- Not checked by `Idempotency-Key`: a retry with the same key returns the first result, whatever its `duration`.

**`Idempotency-Key` header (optional, recommended):** protects you from paying twice when you retry after a timeout or a network error.

| You send the same `Idempotency-Key` again and... | Result |
|---|---|
| the first request **succeeded**, same wallet and `energyAmount` | `200` with the **first** request's result and `"idempotentReplay": true`. Nothing new is delegated or charged |
| the first request is **still running** | `409 IDEMPOTENCY_IN_PROGRESS` — retry later with the same key |
| the first request **failed** | The key is free again — the request is processed normally |
| the **wallet or `energyAmount` is different** | `422 IDEMPOTENCY_KEY_REUSED` — use a new key |

- Format: 1–64 characters, letters, digits, `-`, `_`, `:` or `.` (otherwise 400 `BAD_REQUEST`). Use one key per business order (e.g. your order ID).
- The key is checked per API Key and only on `custom` with `pricingMode: "float"` (ignored for `fixed`).
- **Keys do not expire.** A key that once succeeded always returns that first result. Never reuse a key for a new order — even for the same wallet and `energyAmount`, the request would not be processed again.

**Response (200 — Success):**
```jsonc
{
  "success": true,
  "data": {
    "success": true,
    "data": {
      "requestId": "0HNQ1790C3TEU:00000001",
      "externalRequestId": "4f6c3b0e9a1d7c2b8e5f0a3d6c9b2e1f4a7d0c3b6e9f2a5d8c1b4e7f0a3d6c9b",
      "timestamp": "2026-12-10T08:31:05.120Z"
    },
    "errorMessage": null,
    "requestId": "0HNQ1790C3TEU:00000001",
    "processingTimeMs": 356,
    "resourceType": 4,
    "transfersCharged": 3.08,        // informational — nothing is deducted from your contract
    "energyAmount": 200000,
    "charge": {
      "amount": 2.32,
      "currency": "USDT",
      "trxToUsdtRate": 0.29,         // only when charged in USDT
      "unitPriceSun": 40,
      "balanceAfter": 97.68
    },
    "txHashes": [
      "4f6c3b0e9a1d7c2b8e5f0a3d6c9b2e1f4a7d0c3b6e9f2a5d8c1b4e7f0a3d6c9b"
    ],
    "unitPrice": null,
    "usageCount": 0
  },
  "message": null,
  "errorCode": null,
  "traceId": "",
  "timestamp": "2026-12-10T08:31:05.480Z"
}
```

| Field | Description |
|-------|-------------|
| `data.charge.amount` | Amount charged from your Credit wallet for this request |
| `data.charge.currency` | Currency charged: `USDT` or `TRX` |
| `data.charge.trxToUsdtRate` | USDT per 1 TRX used for the conversion — present only when charged in USDT |
| `data.charge.unitPriceSun` | Price (SUN per Energy) of the time slot applied |
| `data.charge.balanceAfter` | Balance of the charged currency after this request; `null` if it could not be read (and on an idempotent replay) |
| `data.transfersCharged` | `energyAmount / 65,000` rounded up to 0.01 — **for reference only**, your contract is not touched |
| `data.remainingTransfers` | Not returned for requests paid by Credit wallet |
| `data.unitPrice` | Always `null` for requests paid by Credit wallet — read `charge` instead |
| `data.idempotentReplay` | `true` only when this is the stored result of an earlier request with the same `Idempotency-Key`; omitted otherwise |
| Other fields | Same as [Single / Double](#21-single-double) |

**Errors specific to Credit wallet payment:**

| errorCode | HTTP | Meaning | What to do |
|-----------|------|---------|------------|
| `FLOAT_NOT_ENABLED` | 422 | Credit wallet payment is turned off for this API Key | Contact support, or use `pricingMode: "fixed"` |
| `FLOAT_KEY_NOT_CONFIGURED` | 422 | The key has no pricing package | Contact support |
| `PRICE_NOT_CONFIGURED` | 422 | No price is set for the current time slot | Contact support |
| `INSUFFICIENT_CREDIT` | 422 | No currency has enough credit above the minimum balance. The message lists each currency's balance, required amount and minimum | Top up your Credit wallet |
| `IDEMPOTENCY_KEY_REUSED` | 422 | Same `Idempotency-Key` with another wallet or `energyAmount` | Use a new key |
| `IDEMPOTENCY_IN_PROGRESS` | 409 | A request with the same `Idempotency-Key` is still running | Retry later with the same key |

### 2.3 Float pricing

```
GET /api/v2/resources/energy/pricing/float
```

**Description:** Price list used for Credit wallet payment (the pricing package of your key). Read-only, free. Requires Credit wallet payment to be enabled (otherwise 422 `FLOAT_NOT_ENABLED`).

**Response (200):**
```json
{
  "success": true,
  "data": {
    "pricingMode": "float",
    "currency": "TRX",
    "paymentCurrencies": ["USDT", "TRX"],
    "trxToUsdtRate": 0.29,
    "customEnergyMin": 64285,
    "customEnergyMax": 1690000,
    "timezone": "UTC+00:00",
    "slots": [
      { "timeFrom": "17:00", "timeTo": "01:00", "sunPerEnergy": 35, "priceInTrx": 2.275, "isCurrent": false },
      { "timeFrom": "01:00", "timeTo": "17:00", "sunPerEnergy": 40, "priceInTrx": 2.6, "isCurrent": true }
    ]
  },
  "message": null,
  "errorCode": null,
  "traceId": "",
  "timestamp": "2026-12-10T08:30:00.000Z"
}
```

| Field | Description |
|-------|-------------|
| `currency` | Currency the prices are expressed in (`TRX`) |
| `paymentCurrencies` | Order in which your Credit wallet currencies are charged — the first one with enough credit is used |
| `trxToUsdtRate` | USDT per 1 TRX used when charging USDT. Omitted when USDT is not available |
| `customEnergyMin` / `customEnergyMax` | Allowed `energyAmount` range for `custom` (`float`) |
| `timezone` | Timezone of `timeFrom` / `timeTo` — always **UTC** |
| `slots[].timeFrom` / `timeTo` | Time slot `HH:mm`, UTC. A slot can cross midnight (`timeFrom` > `timeTo`, e.g. `17:00` → `01:00`) |
| `slots[].sunPerEnergy` | Price in SUN per Energy (1 TRX = 1,000,000 SUN) |
| `slots[].priceInTrx` | Price of 1 transfer (65,000 Energy) in TRX = `65,000 × sunPerEnergy / 1,000,000`, rounded up to 4 decimals |
| `slots[].isCurrent` | `true` for the slot in effect right now |

> 💡 The price is fixed **at the moment you call** `custom` (`float`), by the slot in effect then. Prices may change; read this endpoint again instead of caching it for long.

**Errors:** 422 `FLOAT_NOT_ENABLED`, 422 `FLOAT_KEY_NOT_CONFIGURED`.

---

## 3. Reclaim

```
POST /api/v2/resources/reclaim
```

**Description:** Takes back **right now** all Energy (and Bandwidth, if your contract includes it) that your API Key delegated to a wallet — whether it was paid by contract or by Credit wallet — and **returns only after the reclaim is confirmed**. Normally we reclaim automatically (once the Energy has been used, or at the latest after 3 minutes). Call this endpoint when you need to control the exact moment, e.g. **before delegating Energy to the same wallet from another provider**, or to free a wallet blocked by `WALLET_HAS_ACTIVE_CUSTOM`.

**How it works:**
1. We reclaim all Energy (and Bandwidth) we delegated to the wallet for your API Key.
2. We re-check the TRON network until **none of our Energy remains delegated** (usually 1–5 seconds, up to ~10 seconds).
3. Only then do we respond `200` — when you receive it, it is safe to delegate from another provider.

**Billing:** nothing is charged or refunded. Unused Energy is lost. Call it only after your transaction has been **confirmed on-chain**.

**Request Body:**
```json
{
  "walletAddress": "TRxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx"
}
```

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
| `data.reclaimedRecords` | Number of delegations reclaimed by this call. `0` = nothing left to reclaim — still a success, so the call is safe to repeat |
| `data.delegatedEnergyRemaining` | Energy from us still delegated to the wallet — always `0` on success |
| `data.bandwidthReclaimed` | `true` if Bandwidth was reclaimed in this call |
| `data.reclaimedAt` | Time the reclaim was confirmed (UTC); `null` when there was nothing to reclaim |
| `data.txHashes` | Hashes of the reclaim (UnDelegateResource) transactions on TRON. Empty `[]` when there was nothing to reclaim |

**Errors:**

| errorCode | HTTP | Meaning | What to do |
|-----------|------|---------|------------|
| `WALLET_NOT_FOUND` | 404 | This wallet never received Energy from your API Key | Check the wallet address |
| `WALLET_SHARED` | 409 | The wallet also has active delegations from another contract | Wait for them to finish, or contact support |
| `RECLAIM_IN_PROGRESS` | 409 | A reclaim of this wallet is already running | Retry after 2–3 seconds |
| `CONTRACT_NOT_FOUND` | 422 | Only when the key has no contract, Credit wallet payment is off **and** the wallet has no delegation from the key | Check the key / wallet |
| `RECLAIM_NOT_CONFIRMED` | 500 | Sent but not yet confirmed on-chain | Retry after a few seconds — **do not** delegate from another provider until you get `200` |
| `EXTERNAL_ERROR` | 500 | The reclaim service did not respond | Retry after 5 seconds |

---

## 4. Transfer History

```
GET /api/v2/resources/transfer-history
GET /api/v2/resources/transfer-history?pricingMode=float&cursor={nextCursor}
```

**Description:** Successful requests of your API Key from **both payment methods** in one list, newest first, up to `maxItems` (currently 1,000). Works with or without a contract. Read-only, free.

| Query parameter | Required | Description |
|-----------------|----------|-------------|
| `pricingMode` | ❌ | `fixed` = requests paid by contract, `float` = requests paid by Credit wallet. Omit for both. Any other value → 400 `BAD_REQUEST` |
| `cursor` | ❌ | `nextCursor` from the previous page, exactly as received. Keep the same `pricingMode` while paging |

**Response (200):**
```json
{
  "success": true,
  "data": {
    "items": [
      {
        "time": "2026-12-10T08:31:05Z",
        "pricingMode": "float",
        "walletAddress": "TRxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx",
        "type": "custom",
        "energyAmount": 200000,
        "transfers": 3.08,
        "amount": 2.32,
        "currency": "USDT",
        "txHash": "4f6c3b0e9a1d7c2b8e5f0a3d6c9b2e1f4a7d0c3b6e9f2a5d8c1b4e7f0a3d6c9b"
      },
      {
        "time": "2026-12-10T08:30:12Z",
        "pricingMode": "fixed",
        "walletAddress": "TRxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx",
        "type": "single",
        "energyAmount": null,
        "transfers": 1,
        "txHash": "9e8d7c6b5a4f3e2d1c0b9a8f7e6d5c4b3a2f1e0d9c8b7a6f5e4d3c2b1a0f9e8d"
      }
    ],
    "limit": 50,
    "maxItems": 1000,
    "nextCursor": null,
    "hasMore": false
  },
  "message": null,
  "errorCode": null,
  "traceId": "",
  "timestamp": "2026-12-10T08:32:00.000Z"
}
```

| Field | Description |
|-------|-------------|
| `items[].pricingMode` | `fixed` = transfers deducted from your contract, `float` = paid from your Credit wallet |
| `items[].transfers` | `fixed`: transfers deducted. `float`: for reference only |
| `items[].amount` / `currency` | Amount charged from your Credit wallet — `float` items only (omitted for `fixed`) |
| `items[].time` / `walletAddress` / `type` / `energyAmount` / `txHash` | Time (UTC), receiving wallet, `single` / `double` / `custom`, Energy requested (Custom only, else `null`), delegate transaction hash (`null` if not available) |
| `limit` | Maximum items per page (set by us; may change) |
| `maxItems` | Maximum requests available in the history (set by us; may change) |
| `hasMore` / `nextCursor` | Pass `nextCursor` as `?cursor=` to get the next (older) page; `null` on the last page |

**Paging rules** (same for [Credit Balance](#52-credit-balance)):

```text
cursor = null
do {
  res    = GET /api/v2/resources/transfer-history                 (first page: no cursor)
           GET /api/v2/resources/transfer-history?cursor={cursor} (next pages)
  save(res.data.items)
  cursor = res.data.nextCursor
} while (res.data.hasMore)
```

- **Send the cursor exactly as received.** It is URL-safe; do not build or change it yourself.
- **There is no `limit` query parameter.** Rely on `hasMore` and `nextCursor`, not on the number of items per page.
- Requests made while you are paging appear at the top of a **new** first page; no item is repeated. They count toward `maxItems`, so a few of your oldest requests may drop off the end.
- **No history yet:** `items` is `[]`, `hasMore` is `false` and `nextCursor` is `null`.
- All times are **UTC** (`Z` suffix).

**Errors:** 400 `INVALID_CURSOR`, 400 `BAD_REQUEST` (invalid `pricingMode`).

---

## 5. Balances

### 5.1 Contract Balance

```
GET /api/v2/contract/balance
```

**Description:** Transfers purchased, used and left in your contract. No query parameters and no history; for the list of your requests use [Transfer History](#4-transfer-history) (`?pricingMode=fixed` for requests paid by contract only).

**Response (200):**
```json
{
  "success": true,
  "data": {
    "status": "active",
    "effectiveDate": "2026-11-24T13:06:43Z",
    "purchasedTransfers": 120,
    "usedTransfers": 76,
    "remainingTransfers": 44
  },
  "message": null,
  "errorCode": null,
  "traceId": "",
  "timestamp": "2026-11-25T02:45:10.1234567Z"
}
```

| Field | Description |
|-------|-------------|
| `status` | `active`, or `expired` once your contract's end date has passed |
| `effectiveDate` | Start date of your current contract (UTC) |
| `purchasedTransfers` | Total transfers purchased with this API Key, **all contracts** (current and previous) |
| `usedTransfers` | Total transfers used by successful requests paid by contract with this API Key, **all contracts**. Can be fractional (e.g. `15.39`). Requests paid by Credit wallet are not counted |
| `remainingTransfers` | Transfers left in your **current** contract — the same quota used to accept or reject your requests (see [6](#6-quota--wallet-credit)). Transfers left over from a previous contract are not carried over, so this can be less than `purchasedTransfers − usedTransfers` |

**Errors:**

| errorCode | HTTP | Cause | Action |
|-----------|------|-------|--------|
| `CONTRACT_NOT_FOUND` | 422 | The key has no active contract | Buy a contract, or use `custom` with [`pricingMode: "float"`](#222-custom-paid-by-credit-wallet) |

### 5.2 Credit Balance

```
GET /api/v2/credit/balance
GET /api/v2/credit/balance?cursor={nextCursor}
```

**Description:** Balance of your Credit wallet, and the history of your successful requests paid by Credit wallet (cursor pagination, same [paging rules](#4-transfer-history) as Transfer History). Read-only, free. Requires Credit wallet payment to be enabled.

**Response (200):**
```json
{
  "success": true,
  "data": {
    "pricingMode": "float",
    "credit": {
      "wallets": [
        { "currency": "USDT", "balance": 97.68, "minBalance": 14.5, "availableToSpend": 83.18 },
        { "currency": "TRX", "balance": 9987.65, "minBalance": 50, "availableToSpend": 9937.65 }
      ],
      "trxToUsdtRate": 0.29,
      "currentSunPerEnergy": 40
    },
    "history": {
      "items": [
        {
          "time": "2026-12-10T08:31:05Z",
          "walletAddress": "TRxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx",
          "type": "custom",
          "energyAmount": 200000,
          "transfers": 3.08,
          "amount": 2.32,
          "currency": "USDT",
          "txHash": "4f6c3b0e9a1d7c2b8e5f0a3d6c9b2e1f4a7d0c3b6e9f2a5d8c1b4e7f0a3d6c9b"
        }
      ],
      "limit": 50,
      "maxItems": 1000,
      "nextCursor": null,
      "hasMore": false
    }
  },
  "message": null,
  "errorCode": null,
  "traceId": "",
  "timestamp": "2026-12-10T08:32:00.000Z"
}
```

| Field | Description |
|-------|-------------|
| `credit.wallets` | One entry per payment currency, **in the order they are charged** |
| `wallets[].balance` | Current balance |
| `wallets[].minBalance` | Minimum balance that must stay in the wallet after a request, in this currency |
| `wallets[].availableToSpend` | `balance − minBalance` (never negative) — the most a single request can cost in this currency |
| `credit.trxToUsdtRate` | USDT per 1 TRX. Omitted when USDT is not available |
| `credit.currentSunPerEnergy` | Price of the current time slot (SUN per Energy) |
| `history.items[]` | Successful requests paid by Credit wallet, newest first. `amount` + `currency` = what was charged. `transfers` is for reference only |

> ℹ️ The `history` part is kept for convenience. For a single list of both payment methods use [`/api/v2/resources/transfer-history`](#4-transfer-history).

**Errors:** 400 `INVALID_CURSOR`, 422 `FLOAT_NOT_ENABLED`.

---

## 6. Quota & wallet credit

| Limit | Applies to | When exceeded |
|-------|------------|---------------|
| **Contract Quota** — transfers in your contract (`remainingTransfers`) | `single`, `double`, `custom` (`fixed`) | 422 `INSUFFICIENT_TRANSFERS`; once fully used, the contract ends → 422 `CONTRACT_NOT_FOUND` (Credit wallet payment keeps working) |
| **Credit wallet balance** — balance minus the minimum balance (`availableToSpend` in [`/api/v2/credit/balance`](#52-credit-balance)) | `custom` (`float`) | 422 `INSUFFICIENT_CREDIT` |

- **Contract Quota** — when the transfers left after a request fall below **0.99** (the smallest request: a 64,285 Energy `custom`), the contract **ends automatically** and requests paid by contract return **422 `CONTRACT_NOT_FOUND`**. Your API Key stays valid and `custom` with `pricingMode: "float"` keeps working. Contact [@askemily](https://t.me/askemily) to top up.
- **Credit wallet balance** — each `custom` (`float`) request is charged in the first payment currency that still keeps the minimum balance after the charge (currently 50 TRX, or its USDT equivalent). When none qualifies, nothing is charged. You may also receive a low-balance warning on Telegram before that happens.
- The IP request rate limit (15 requests/second) applies too — see [Rate limit](./README.md#5-rate-limit).

---

## 7. Error codes

Errors that can be returned by any endpoint (authentication, rate limit, 5xx, gateway and network errors) are listed in [Error handling](./README.md#4-error-handling). v2 endpoints can also return:

| errorCode | HTTP | Endpoint | Cause | Resolution |
|-----------|------|----------|-------|------------|
| `INSUFFICIENT_TRANSFERS` | 422 | `single`, `double`, `custom` (`fixed`) | Not enough transfers left (v1: `INSUFFICIENT_COMMANDS`) | Smaller Custom amount, top up, or use `custom` (`float`) |
| `CONTRACT_NOT_FOUND` | 422 | `single`, `double`, `custom` (`fixed`), `contract/balance` | The key has no active contract | Use `custom` (`float`), or buy a contract |
| `FLOAT_NOT_ENABLED` | 422 | `custom` (`float`), `credit/balance`, `energy/pricing/float` | Credit wallet payment is turned off for this key | Contact support |
| `FLOAT_KEY_NOT_CONFIGURED` | 422 | `custom` (`float`), `energy/pricing/float` | The key has no pricing package | Contact support |
| `PRICE_NOT_CONFIGURED` | 422 | `custom` (`float`) | No price for the current time slot | Contact support |
| `INSUFFICIENT_CREDIT` | 422 | `custom` (`float`) | Not enough credit above the minimum balance in any currency | Top up your Credit wallet |
| `IDEMPOTENCY_KEY_REUSED` | 422 | `custom` (`float`) | Same `Idempotency-Key`, different wallet or amount | Use a new key |
| `IDEMPOTENCY_IN_PROGRESS` | 409 | `custom` (`float`) | Same `Idempotency-Key` still running | Retry later with the same key |
| `WALLET_HAS_ACTIVE_CUSTOM` | 409 | all delegations (`single`, `double`, `custom`) | The wallet still holds unreclaimed Custom Energy | Reclaim the wallet or wait up to 3 minutes |
| `WALLET_NOT_FOUND` | 404 | `reclaim` | Wallet has no delegation from your API Key | Check the wallet address |
| `WALLET_SHARED` / `RECLAIM_IN_PROGRESS` | 409 | `reclaim` | Wallet shared with another contract / reclaim already running | Contact support / retry after 2–3s |
| `RECLAIM_NOT_CONFIRMED` | 500 | `reclaim` | Sent but not yet confirmed on-chain | Retry after a few seconds |
| `INVALID_ENERGY_AMOUNT` | 400 | `custom` | `energyAmount` ≤ 0 (`"EnergyAmount must be greater than 0."`) or outside 64,285 – 1,690,000 | Send an amount within the limits |
| `INVALID_CURSOR` | 400 | `credit/balance`, `transfer-history` | `cursor` is not a value returned by the endpoint | Omit it to start from the first page |
| `BAD_REQUEST` | 400 | `custom` | `pricingMode` missing or not `fixed` / `float` | Send `pricingMode` |
| `BAD_REQUEST` | 400 | `custom` (`float`) | Invalid `Idempotency-Key` format | Fix the header |
| `BAD_REQUEST` | 400 | `transfer-history` | `pricingMode` is not `fixed` / `float` | Fix the query |
| `BAD_REQUEST` | 400 | all delegations | The receiving wallet already belongs to another energy rental contract (`"Wallet address is already using another service package."`) | Use another receiving wallet |
| `INSUFFICIENT_ENERGY` | 503 | all delegations | Energy is not available at the moment. Nothing is delegated. JSON body, no `Retry-After` header | Retry after 5s, then 10s. No transfer deducted; for `custom` (`float`) the held amount is returned |

> 📖 Full details for each error code: [API_Status_Codes.md](./API_Status_Codes.md)

---

## 8. Flow examples

### 8.1 Contract — USDT transfer

```
1. Prepare the USDT transaction on wallet TRxxxxxxxx
        ↓
2. Call POST /api/v2/resources/energy/single
   Body: { "walletAddress": "TRxxxxxxxx" }
        ↓
3. 200 → data.transfersCharged = 1, data.remainingTransfers = ...
        ↓
4. Execute the USDT transaction immediately (within 3 minutes) ✅
```

### 8.2 Credit wallet — Custom request

```
1. (Optional) GET /api/v2/resources/energy/pricing/float → current price per Energy, payment currencies
        ↓
2. POST /api/v2/resources/energy/custom
   Headers: Idempotency-Key: {your order ID}
   Body:    { "walletAddress": "TRxxxxxxxx", "energyAmount": 200000, "pricingMode": "float" }
        ↓
3. 200 → data.charge = { amount, currency, unitPriceSun, balanceAfter }
        ↓
4. Execute the TRON transaction immediately (within 3 minutes) ✅

Errors:
  ├─ 422 INSUFFICIENT_CREDIT → Top up the Credit wallet (or pricingMode "fixed" if you have a contract)
  ├─ 422 FLOAT_NOT_ENABLED   → Contact support (or pricingMode "fixed")
  ├─ 409 WALLET_HAS_ACTIVE_CUSTOM → Reclaim the wallet or wait ≤ 3 min, then retry
  ├─ 409 IDEMPOTENCY_IN_PROGRESS → Retry later with the SAME Idempotency-Key
  ├─ 503 INSUFFICIENT_ENERGY → Held amount already returned: retry after 5s, then 10s
  │     (the same Idempotency-Key is fine — a failed request frees the key)
  └─ 504 / 520 / 524 / client timeout → Retry with the SAME Idempotency-Key:
        you get the first result (idempotentReplay: true) and are never charged twice
```

For other errors, follow the [client-side error handling flowchart](./API_Status_Codes.md#client-side-error-handling-flowchart).

---

## 9. Code samples

### 9.1 Node.js / TypeScript

```typescript
const API_KEY = process.env.TRX_API_KEY!;
const BASE_URL = 'https://enterprise-api.watchlist.win';

async function call(path: string, body: object, extraHeaders: Record<string, string> = {}) {
  const response = await fetch(`${BASE_URL}${path}`, {
    method: 'POST',
    headers: {
      'Authorization': `Bearer ${API_KEY}`,
      'Content-Type': 'application/json',
      ...extraHeaders,
    },
    body: JSON.stringify(body),
    // Longer than the ~100s edge/gateway timeout. On a client timeout the request may have been
    // processed: check the wallet's Energy before retrying.
    signal: AbortSignal.timeout(120_000),
  });

  // Cloudflare errors (403, 520–530) are HTML pages, not JSON — check before parsing.
  if (!response.headers.get('content-type')?.includes('application/json')) {
    throw new Error(`[HTTP_${response.status}] Non-JSON response (cf-ray: ${response.headers.get('cf-ray')})`);
  }

  const result = await response.json();
  if (!result.success) {
    throw new Error(`[${result.errorCode}] ${result.message}`);
  }
  return result.data;
}

// Contract: 1 transfer from your contract
async function delegateSingle(walletAddress: string) {
  const data = await call('/api/v2/resources/energy/single', { walletAddress });
  console.log(`Charged ${data.transfersCharged} transfer(s), ${data.remainingTransfers} left`);
  return data;
}

// Credit wallet: paid from your Credit wallet.
// orderId: your own unique ID for this transaction — reused as Idempotency-Key on retries,
// so a retry after a timeout never charges twice.
async function delegateFloat(walletAddress: string, energyAmount: number, orderId: string) {
  const data = await call('/api/v2/resources/energy/custom',
                          { walletAddress, energyAmount, pricingMode: 'float' },
                          { 'Idempotency-Key': orderId });
  const { amount, currency, balanceAfter } = data.charge;
  console.log(`Charged ${amount} ${currency}, balance after: ${balanceAfter}`,
              data.idempotentReplay ? '(replayed, not charged again)' : '');
  return data;
}
```

### 9.2 Python

```python
import os
import requests

API_KEY = os.environ['TRX_API_KEY']
BASE_URL = 'https://enterprise-api.watchlist.win'
TIMEOUT = 120  # longer than the ~100s edge/gateway timeout

def call(path: str, body: dict, extra_headers: dict | None = None) -> dict:
    headers = {
        'Authorization': f'Bearer {API_KEY}',
        'Content-Type': 'application/json',
        **(extra_headers or {}),
    }
    response = requests.post(f'{BASE_URL}{path}', headers=headers, json=body, timeout=TIMEOUT)
    # Cloudflare errors (403, 520–530) are HTML pages, not JSON — check before parsing.
    if 'application/json' not in response.headers.get('Content-Type', ''):
        raise Exception(f"[HTTP_{response.status_code}] Non-JSON response (cf-ray: {response.headers.get('cf-ray')})")
    result = response.json()
    if not result['success']:
        raise Exception(f"[{result['errorCode']}] {result['message']}")
    return result['data']

def delegate_float(wallet_address: str, energy_amount: int, order_id: str) -> dict:
    # Same order_id on every retry → never charged twice
    data = call('/api/v2/resources/energy/custom',
                {'walletAddress': wallet_address, 'energyAmount': energy_amount, 'pricingMode': 'float'},
                {'Idempotency-Key': order_id})
    charge = data['charge']
    print(f"Charged {charge['amount']} {charge['currency']}, balance after: {charge['balanceAfter']}")
    return data
```

---

## 10. Testing

Health check and Postman setup: see [Testing](./README.md#6-testing).
The first contract and Credit wallet POST examples are in [Quick start — Contract](#13-quick-start--contract) and [Quick start — Credit wallet](#14-quick-start--credit-wallet). The commands below cover the pricing endpoint and other operations.

```bash
# Price list for Credit wallet payment
curl https://enterprise-api.watchlist.win/api/v2/resources/energy/pricing/float \
  -H "Authorization: Bearer pas_sk_your_key_here"

# Custom, paid by contract
curl -X POST https://enterprise-api.watchlist.win/api/v2/resources/energy/custom \
  -H "Authorization: Bearer pas_sk_your_key_here" \
  -H "Content-Type: application/json" \
  -d '{"walletAddress": "TRxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx", "energyAmount": 200000, "pricingMode": "fixed"}'

# Contract transfers left
curl https://enterprise-api.watchlist.win/api/v2/contract/balance \
  -H "Authorization: Bearer pas_sk_your_key_here"

# Reclaim
curl -X POST https://enterprise-api.watchlist.win/api/v2/resources/reclaim \
  -H "Authorization: Bearer pas_sk_your_key_here" \
  -H "Content-Type: application/json" \
  -d '{"walletAddress": "TRxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx"}'

# Credit wallet balance
curl https://enterprise-api.watchlist.win/api/v2/credit/balance \
  -H "Authorization: Bearer pas_sk_your_key_here"

# History of both payment methods (only requests paid by Credit wallet: ?pricingMode=float)
curl https://enterprise-api.watchlist.win/api/v2/resources/transfer-history \
  -H "Authorization: Bearer pas_sk_your_key_here"
```

---

## 11. FAQ

General questions (3-minute rule, Single vs Double, another provider, on-chain checks): see [FAQ](./README.md#7-faq).

**Q: What is the difference between paying by contract and by Credit wallet?**  
A: Contract payment uses the transfers you bought in a contract (`single`, `double`, `custom` with `pricingMode: "fixed"`). Credit wallet payment (`custom` with `pricingMode: "float"`) charges each request from the balance of your Credit wallet at the current time-slot price, with no contract. See [Payment methods](./README.md#14-payment-methods).

**Q: How much does a request paid by Credit wallet cost?**  
A: `energyAmount × sunPerEnergy / 1,000,000` TRX, rounded up to 4 decimals, with `sunPerEnergy` of the time slot in effect when you call ([`GET /api/v2/resources/energy/pricing/float`](#23-float-pricing)). If it is charged in USDT, the TRX amount is multiplied by `trxToUsdtRate`. The exact amount is returned in `data.charge`.

**Q: Which currency is charged from my Credit wallet?**  
A: The first currency in `paymentCurrencies` (e.g. USDT, then TRX) that still keeps the minimum balance after the charge. The whole request is charged in one currency.

**Q: My request paid by Credit wallet timed out. Was I charged?**  
A: If the delegation failed, the held amount is returned automatically. If you are not sure whether it succeeded, send the **same** request again with the **same** `Idempotency-Key`: you get the original result (`idempotentReplay: true`) and are not charged twice. Without an `Idempotency-Key`, check the wallet's Energy and `GET /api/v2/resources/transfer-history` before retrying.

**Q: My contract has ended. Can I keep using the same API Key?**  
A: Yes. Requests paid by contract return 422 `CONTRACT_NOT_FOUND`, but `custom` with `pricingMode: "float"` keeps working and is paid from your Credit wallet.

**Q: How do I turn Credit wallet payment off for a key?**  
A: Contact support. While it is off, `custom` (`float`), `credit/balance` and `energy/pricing/float` return 422 `FLOAT_NOT_ENABLED`; requests paid by contract are not affected.

**Q: How do I check how many contract transfers I have left in v2?**  
A: Call [`GET /api/v2/contract/balance`](#51-contract-balance) at any time (purchased, used, remaining). Every successful response to a request paid by contract also returns `data.remainingTransfers`. Your request history is in [`GET /api/v2/resources/transfer-history`](#4-transfer-history).

**Q: Why do I get 409 `WALLET_HAS_ACTIVE_CUSTOM`?**  
A: The wallet still holds Custom Energy (from `custom` with either `pricingMode`, any API key) that has not been reclaimed. No new delegation to that wallet is accepted until it is reclaimed — automatically once less than 50,000 Energy remains or after at most 3 minutes (or `duration`), or immediately via [`POST /api/v2/resources/reclaim`](#3-reclaim). Nothing is charged for the rejected request.
