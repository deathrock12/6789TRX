# API Integration Guide — TRON Network Fee Reduction Service

> **Version:** 1.7.0 
> **Base URL:** `https://enterprise-api.watchlist.win`  
> **Last Updated:** December 2026

> 🆕 **What's new in 1.7.0:** **API v2** with a second payment method, **Credit wallet**: `POST /api/v2/resources/energy/custom` with `"pricingMode": "float"` pays each request from the balance of your **Credit wallet** at the price of the current time slot — no contract needed. API v1 is unchanged and keeps working. ⚠️ Credit wallet payment is **enabled for every API Key**, and the key no longer expires with your contract: after your contract ends, requests paid by contract (v1 too) return **422 `CONTRACT_NOT_FOUND`** instead of 401 `INVALID_API_KEY`. A key you turned off in the bot (or suspended by support) returns **401 `KEY_DISABLED`**. The documentation is now split into one file per API version.  
> 📋 Full version history: [CHANGELOG.md](./CHANGELOG.md)

## Documents

| Document | Content |
|----------|---------|
| **README.md** (this page) | Introduction, payment methods, authentication, common conventions, common errors, rate limit, support |
| [**API_v1.md**](./API_v1.md) | API v1 — contract payment only: Single, Double, Custom, Reclaim, Balance, code samples. ⚠️ **Deprecated** — will be retired in the future |
| [**API_v2.md**](./API_v2.md) | API v2 — contract **and** Credit wallet payment: delegations, pricing, credit & contract balance, transfer history, code samples |
| [**API_Status_Codes.md**](./API_Status_Codes.md) | Every HTTP status and `errorCode`, with examples and what to do |
| [**CHANGELOG.md**](./CHANGELOG.md) | Version history |

---

## 1. Introduction

### 1.1 System Overview

We offer an **Energy rental service on the TRON network** — significantly reducing TRC-20 transaction costs.

**Our service** acts as a liquidity pool that holds a large amount of frozen TRX, generating Energy that is delegated to your wallet on demand. You only pay a small service fee per transaction instead of burning TRX yourself.

#### Why do you need Energy?

The TRON network charges transaction fees based on 2 types of resources:

| Resource | Used for | If insufficient |
|----------|----------|-----------------|
| **Bandwidth** | All transactions | 600 free per account per day; beyond that ~0.35 TRX per USDT transfer |
| **Energy** | Smart contracts (TRC-20 transfer, swap...) | ~6.5 TRX per USDT transfer (~65,000 Energy), ~13 TRX if the recipient holds no USDT (~130,000 Energy); heavier smart contract calls cost more |

> Approximate, at the current network rate of 100 sun per Energy and 1,000 sun per Bandwidth byte. TRON governance can change these rates.

To obtain Energy, users typically need to **freeze TRX** (lock capital) or **burn TRX** directly. Both approaches are costly.

#### Our solution

Instead of acquiring Energy yourself, you **rent it temporarily from our pool**:

```
You call the API
    ↓
The system delegates Energy to your wallet (~0.3s)
    ↓
You execute the TRON transaction at near-zero cost
    ↓
Once used, or at the latest after 3 minutes → Energy is automatically reclaimed to the pool
```

**Savings:** Instead of burning ~6.5–13 TRX per USDT transfer (more for heavier smart contract calls), you pay a much lower service fee.

---

### 1.2 Order Types

| Type | Energy delegated | Use when | API v1 | API v2 |
|------|------------------|----------|--------|--------|
| **Single** | ~65,000 | Transferring USDT/TRC-20 tokens to a **personal wallet with an existing balance > 0** | [`/api/v1/resources/single`](./API_v1.md#21-single-delegate) | [`/api/v2/resources/energy/single`](./API_v2.md#21-single-double) |
| **Double** | ~135,000 | **One** transfer to an **exchange wallet** or any **wallet with a balance of 0** (first-time activation requires more Energy) | [`/api/v1/resources/double`](./API_v1.md#22-double-delegate) | [`/api/v2/resources/energy/double`](./API_v2.md#21-single-double) |
| **Custom** | **Exactly the amount you request** (64,285 – 1,690,000) | A single transaction that needs a specific amount of Energy (e.g. a heavy smart contract call, swap) | [`/api/v1/resources/custom-energy`](./API_v1.md#23-custom-energy) | [`/api/v2/resources/energy/custom`](./API_v2.md#22-custom) — `pricingMode` [`fixed`](./API_v2.md#221-custom-paid-by-contract) (contract) or [`float`](./API_v2.md#222-custom-paid-by-credit-wallet) (Credit wallet) |

> ⚠️ **Important:** Energy only exists for **3 minutes** after delegation.  
> If not used within 3 minutes, the Energy is reclaimed and **the order is still charged**.

---

### 1.3 Base URL

```
https://enterprise-api.watchlist.win
```

---

### 1.4 Payment Methods

One API Key can pay for Energy in two ways:

| | **Contract** | **Credit wallet** |
|---|---|---|
| How you pay | Buy a contract with a number of **transfers** in advance; each request deducts transfers (1 transfer = 1 Single request = 65,000 Energy) | Each request is charged from the **balance of your Credit wallet** (USDT or TRX) |
| Price | Unit price per transfer stated in your contract | Price per Energy of the **current time slot** — see [`GET /api/v2/resources/energy/pricing/float`](./API_v2.md#23-float-pricing) |
| Requests | Single, Double, Custom — [API v1](./API_v1.md) or [API v2](./API_v2.md#12-two-payment-methods) `single`, `double`, `custom` with `pricingMode: "fixed"` | Custom only — [API v2 `custom` with `pricingMode: "float"`](./API_v2.md#222-custom-paid-by-credit-wallet) |
| Needs | An active contract | A pricing package on the key (assigned automatically — no action needed) and enough wallet credit |
| Balance | v1 `GET /api/v1/resources/balance` or [v2 `GET /api/v2/contract/balance`](./API_v2.md#51-contract-balance) | [`GET /api/v2/credit/balance`](./API_v2.md#52-credit-balance) |

You choose the payment method **per request**: `single` / `double` always use your contract; for `custom` you choose with `pricingMode`. A key can use both: e.g. call `single` while your contract has transfers, and `custom` with `pricingMode: "float"` when it runs out.

> ℹ️ Credit wallet payment is enabled for every API Key. Your key does not expire when your contract ends: requests paid by contract then return 422 `CONTRACT_NOT_FOUND`, while Credit wallet payment keeps working. To turn Credit wallet payment off for a key, contact support.

### 1.5 Which API version should I use?

| You want to... | Use |
|---|---|
| Start a new integration | [API v2](./API_v2.md) — covers both payment methods |
| Keep an existing integration that pays with a contract | [API v1](./API_v1.md) for now — it still works, but plan your move to v2 |
| Pay for each request from your Credit wallet, without a contract | [API v2 `custom` with `pricingMode: "float"`](./API_v2.md#222-custom-paid-by-credit-wallet) |
| See the history of both payment methods in one list | [API v2 `transfer-history`](./API_v2.md#4-transfer-history) |

v1 and v2 can be used side by side with the same API Key. Moving from v1 to v2: see [Differences from v1](./API_v2.md#15-differences-from-v1).

> ⚠️ **API v1 is deprecated.** It keeps working for now, but it will be **retired in the future** and will then stop responding. It receives no new features — new features (such as Credit wallet payment) are added to v2 only. We will announce the retirement date in the [CHANGELOG](./CHANGELOG.md) and on our support channel in advance. Please build new integrations on [API v2](./API_v2.md) and move existing v1 integrations to v2.

---

## 2. Authentication

### Authentication Type
The API uses an API Key — passed via HTTP header. The same key works for API v1 and API v2.

### Obtaining an API Key
To obtain an API Key, you need to purchase an API integration package. If you are unsure where to purchase it, please contact via Telegram: [@askemily](https://t.me/askemily) for support.

API Key format:
```
pas_sk_xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
```

### How to Pass the API Key
Method 1 — Bearer Token (recommended):
```http
Authorization: Bearer pas_sk_your_key_here
```

### Security Notes

- ❌ **Do not** embed the API Key in client-side code (browser, mobile app)
- ❌ **Do not** commit the API Key to Git
- ✅ Only call the API from a **server** (backend)
- ✅ Store the API Key in an **environment variable** or secret manager

---

## 3. Common Conventions

### 3.1 Request

```http
Content-Type: application/json
Accept: application/json
Authorization: Bearer {api_key}
```

### 3.2 Response Format

Most responses from the API return JSON in this structure:

```json
{
  "success": true | false,
  "data": { ... } | null,
  "errorCode": null | "ERROR_CODE",
  "message": null | "Error description"
}
```

There are exceptions: framework validation errors use the
[`ProblemDetails` format](./API_Status_Codes.md#-400--bad-request), Cloudflare or
gateway errors may return an HTML page, and some `404`/`405` responses have an
empty body. Check the HTTP status and `Content-Type` before parsing a response.

All times returned by the API are **UTC** (`Z` suffix).

### 3.3 HTTP Status Codes

| Code | Meaning |
|------|---------|
| `200` | Success |
| `400` | Malformed request or missing field (Balance: invalid `cursor`). Invalid JSON or a field of the wrong type returns the standard [ProblemDetails](./API_Status_Codes.md#-400--bad-request) format (`application/problem+json`, no `errorCode`) |
| `401` | Missing or invalid API Key, or the key is turned off (`KEY_DISABLED`) |
| `403` | Blocked by Cloudflare security rules (HTML page, **not JSON**) — do not retry, contact support with the `cf-ray` header. See [Non-JSON responses](./API_Status_Codes.md#non-json-responses-520--530) |
| `404` | Reclaim: the wallet has no delegation from your API Key. Also returned with an empty body for a URL that does not exist |
| `405` | Wrong HTTP method for the URL (empty body) |
| `415` | `Content-Type` missing or not `application/json` ([ProblemDetails](./API_Status_Codes.md#-400--bad-request) format) |
| `409` | Delegate: the wallet still holds Custom Energy that has not been reclaimed (`WALLET_HAS_ACTIVE_CUSTOM`). v2 Credit wallet payment: a request with the same `Idempotency-Key` is still running (`IDEMPOTENCY_IN_PROGRESS`). Reclaim: the wallet cannot be reclaimed right now (shared with another contract, or a reclaim is already in progress) |
| `422` | Valid request but cannot be processed (not enough transfers left for this request, contract expired, not enough Credit wallet balance, Credit wallet payment turned off...) |
| `429` | Too many requests from your IP (> 15 requests/second) or IP blocked |
| `500` | Internal server error |
| `502` / `503` | Service temporarily unavailable (`SERVICE_UNAVAILABLE`, or an HTML page) — retry after `Retry-After` seconds |
| `503` + `INSUFFICIENT_ENERGY` | Delegate: Energy is not available at the moment (JSON body, **no** `Retry-After` header). Nothing is delegated or charged — retry after a few seconds. **Always check `errorCode`** to tell it apart from `SERVICE_UNAVAILABLE` |
| `504` | Gateway timeout (`GATEWAY_TIMEOUT`) — the request **may or may not** have been processed |
| `520` – `530` | Network error from Cloudflare (HTML page, **not JSON**). `520` and `524` — the request **may** have been processed; `521`, `522`, `523`, `525`, `526`, `530` — it did not reach the API, retry after 5s. See [Non-JSON responses](./API_Status_Codes.md#non-json-responses-520--530) |

---

## 4. Error Handling

### 4.1 Common error codes

These can be returned by **any** endpoint of v1 and v2. Errors specific to an endpoint are listed in [API_v1.md](./API_v1.md#4-error-codes) and [API_v2.md](./API_v2.md#7-error-codes).

**Error structure:**
```json
{
  "success": false,
  "data": null,
  "errorCode": "INVALID_API_KEY",
  "message": "Invalid or expired API key"
}
```

| errorCode | HTTP | Cause | Resolution |
|-----------|------|-------|------------|
| `MISSING_AUTH` | 401 | No Authorization header | Add the header |
| `INVALID_API_KEY` | 401 | Wrong, revoked or deactivated API Key. When your contract ends the key stays valid (requests paid by contract return 422 `CONTRACT_NOT_FOUND`) | Check the key, or contact support |
| `KEY_DISABLED` | 401 | You turned the key off in the bot, or support suspended it | Turn it back on in the bot (**Gói API → Quản lý API key**), or contact support if it was suspended |
| `TOO_MANY_REQUESTS` | 429 | More than 15 requests/second from your IP | Slow down, wait per `Retry-After` |
| `IP_BLOCKED` | 429 | IP blocked after repeated violations | Contact support |
| `EXTERNAL_ERROR` | 500 | Temporary TRON backend error | Retry after 5s |
| `INTERNAL_ERROR` | 500 | System error | Retry after 10s |
| `INSUFFICIENT_ENERGY` | 503 | Delegations (v1 and v2, including Credit wallet payment): Energy is not available at the moment. Nothing is delegated. JSON body, no `Retry-After` header | Retry after a few seconds (e.g. 5s, then 10s). No transfer deducted; for Credit wallet the held amount is returned to your Credit wallet |
| `SERVICE_UNAVAILABLE` | 502 / 503 | The service is temporarily unavailable (maintenance or failover); usually the request did not reach the API | Retry after `Retry-After` seconds (5s); for Single/Double, check the wallet's Energy first |
| `GATEWAY_TIMEOUT` | 504 | The service did not answer in time; the request **may or may not** have been processed | Check the wallet's Energy on Tronscan before retrying — a repeated Single/Double request is charged again |
| *(none — HTML page)* | 520 – 530 | Cloudflare could not get a valid answer from the API (e.g. `520` connection closed, `524` timeout). No JSON body | `520`/`524`: handle as `GATEWAY_TIMEOUT`. Others: retry after 5s. Send the `cf-ray` header to support |
| *(none — HTML page)* | 502 / 503 / 504 | The gateway error came back as an HTML page instead of JSON | Handle by status: `502`/`503` as `SERVICE_UNAVAILABLE`, `504` as `GATEWAY_TIMEOUT` |
| *(none — HTML page)* | 403 / other 4xx | `403`: blocked by Cloudflare security rules. Other 4xx: rejected before reaching the API (request too large) | Do not retry. `403`: contact support with the `cf-ray` header and your server IP |
| *(none — empty body)* | 404 / 405 | Wrong URL or wrong HTTP method | Do not retry, check the URL and method |
| *(ProblemDetails)* | 400 / 415 | Invalid JSON body, field of the wrong type, or missing `Content-Type: application/json` | Do not retry, fix the request. See [ProblemDetails](./API_Status_Codes.md#-400--bad-request) |
| *(no response)* | — | Your HTTP client timed out or the connection dropped after sending | Handle as `GATEWAY_TIMEOUT` — check the wallet's Energy first. Use a client timeout of at least 120 seconds |

> 📖 Full details for each error code: [API_Status_Codes.md](./API_Status_Codes.md)

### 4.2 Retry flow

```
Call API
  ├─ 200 → Execute the transaction immediately ✅
  ├─ 429 TOO_MANY_REQUESTS → Slow down, wait per Retry-After header
  ├─ 429 IP_BLOCKED → Contact support
  ├─ 500 EXTERNAL_ERROR → Retry after 5s (max 3 attempts)
  ├─ 500 INTERNAL_ERROR → Retry after 10s (max 3 attempts)
  ├─ 503 INSUFFICIENT_ENERGY → Nothing delegated, nothing charged: retry after 5s, then 10s (no Retry-After header)
  ├─ 502/503 SERVICE_UNAVAILABLE → Retry after Retry-After seconds (max 3 attempts); Single/Double: check the wallet's Energy first
  ├─ 504 GATEWAY_TIMEOUT → Check the wallet's Energy first, retry only if it was not delegated
  ├─ 520–530 / Non-JSON response (Cloudflare HTML error page) — use the HTTP status, do not parse JSON
  │     ├─ 520, 524 → May have been processed: treat as GATEWAY_TIMEOUT, check the wallet's Energy first
  │     ├─ 521, 522, 523, 525, 526, 530 → Did not reach the API: retry after 5s (max 3 attempts)
  │     ├─ 403 → Blocked by Cloudflare: do not retry, contact support with the cf-ray header
  │     ├─ 502/503 → Treat as SERVICE_UNAVAILABLE · 504 → Treat as GATEWAY_TIMEOUT
  │     ├─ 404/405 (empty body), other 4xx → Do not retry, check the URL, method and request
  │     └─ other 5xx → returned immediately: retry after 5s · after a long wait: treat as GATEWAY_TIMEOUT
  ├─ No response (client timeout / connection reset after sending) → Treat as GATEWAY_TIMEOUT, check the wallet's Energy first
  └─ 401/400/415/422 (other) → Do not retry, review your config
```

> 💡 With v2 Credit wallet payment (`pricingMode: "float"`), send an `Idempotency-Key` and retry timeouts with the **same** key — you are never charged twice. See [API v2 Credit wallet flow](./API_v2.md#82-credit-wallet--custom-request).

---

## 5. Rate Limit

There is **no hourly or daily request limit** per API Key. The system has these independent limits:

| Type | Limit | When exceeded |
|------|-------|---------------|
| **IP request rate** | **15 requests/second** per IP (v1 and v2 together) | 429 `TOO_MANY_REQUESTS`, then the IP is temporarily blocked |
| **Contract Quota** | Transfers in your contract | 422 `INSUFFICIENT_COMMANDS` (v1) / `INSUFFICIENT_TRANSFERS` (v2) — see [v1](./API_v1.md#3-contract-quota), [v2](./API_v2.md#6-quota--wallet-credit) |
| **Credit wallet balance** | Balance of your Credit wallet minus the minimum balance | 422 `INSUFFICIENT_CREDIT` — see [v2](./API_v2.md#6-quota--wallet-credit) |

- **IP request rate** — exceeding 15 requests/second blocks your IP: **1 minute** for the first violation, **1 hour** for the second, and **permanently** from the third (violation history is kept for 30 days). While blocked, every request returns 429 `IP_BLOCKED`. Both 429 responses include a `Retry-After` header (seconds). If you need a high request rate, queue your calls on your side.

---

## 6. Testing

### 6.1 Health Check

```bash
curl https://enterprise-api.watchlist.win/api/v2/health
```

### 6.2 Test requests

- API v1: [API_v1.md — Testing](./API_v1.md#7-testing)
- API v2: [API_v2.md — Testing](./API_v2.md#10-testing)

### 6.3 Postman

Import the collection by creating an environment with:

| Variable | Value |
|----------|-------|
| `base_url` | `https://enterprise-api.watchlist.win` |
| `api_key` | `pas_sk_your_key_here` |

Then use `{{base_url}}` and the header `Authorization: Bearer {{api_key}}` in all requests.

---

## 7. FAQ

**Q: What happens if I call the API but don't use the Energy within 3 minutes?**  
A: The Energy is reclaimed to the pool and the request is still charged. Make sure your TRON transaction is ready before calling the API.

**Q: Should I use Single or Double?**  
A: Use Single for standard TRC-20 transfers (USDT, USDC...) to a wallet that already holds the token. Use Double for one transfer to an exchange wallet or to a wallet with a zero balance (it needs more Energy). Each call covers **one** transaction — for 2 transactions, call the API twice.

**Q: I also use another Energy provider for the same wallet. How do I avoid conflicts?**  
A: Before delegating from the other provider, call Reclaim for that wallet ([v1](./API_v1.md#24-reclaim-on-demand) or [v2](./API_v2.md#3-reclaim)) and wait for the `200` response — it is returned only after our Energy has been confirmed reclaimed on-chain. Our automatic reclaim will not touch the wallet while your reclaim call is running.

**Q: How can I verify on-chain that the Energy was delegated?**  
A: Look up each hash in `data.txHashes` on [Tronscan](https://tronscan.org) — each is a delegate (DelegateResource) transaction to your wallet. A large request may be split into several transactions; together they add up to the Energy requested.

**Q: Am I charged when a request fails?**  
A: No. Only successful requests (HTTP 200) are charged. For Credit wallet payment, the amount held for a failed request is returned to your Credit wallet.

**Q: Do I have to move to API v2?**  
A: No. API v1 keeps working unchanged. You need v2 only for Credit wallet payment, the pricing endpoint and the combined history. See [Which API version should I use?](#15-which-api-version-should-i-use)

**Q: My IP is blocked — what should I do?**  
A: Contact support via Telegram with your IP address to get it unblocked.

More questions: [API v1 FAQ](./API_v1.md#8-faq) · [API v2 FAQ](./API_v2.md#11-faq)

---

## 8. Support

For any questions about integration, errors, or to obtain an API Key:

**Telegram:** [@askemily](https://t.me/askemily)

When contacting us, please provide:
- `requestId` from the response (if there is an error)
- `txHashes` / `externalRequestId` from the response (if Energy was not received)
- The error code encountered
- The time the error occurred (UTC)

---
