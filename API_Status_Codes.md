# API Status Codes & Error Reference

> This document describes all possible error cases when calling the 6789TRX API (v1 and v2).
> Most errors returned by the API use a unified JSON structure with an `errorCode`.
> Framework validation errors use `ProblemDetails`; Cloudflare and gateway errors may
> be HTML, and some `404`/`405` responses have an empty body.

---

## Standard API Error Response

Most API-generated errors use this structure:

```json
{
  "success": false,
  "data": null,
  "errorCode": "ERROR_CODE",
  "message": "Detailed error description"
}
```

Exceptions include framework validation errors in the
[`ProblemDetails` format](#-400--bad-request), non-JSON Cloudflare or gateway
responses, and some empty-body `404`/`405` responses. Check the HTTP status and
`Content-Type` before parsing.

---

## HTTP Status Code Summary

| HTTP Code | Meaning | When it occurs |
|-----------|---------|----------------|
| `200` | Success | Request was processed successfully |
| `400` | Bad Request | Request is missing fields or has an invalid format (Balance: invalid `cursor`) |
| `401` | Unauthorized | API Key is missing, invalid, revoked or deactivated, or turned off / suspended (`KEY_DISABLED`). The key does not expire when the contract ends |
| `403` | Forbidden (non-JSON) | Blocked by the network edge (Cloudflare security rules) before reaching the API, returned as an HTML page — see [Non-JSON responses](#non-json-responses-520--530) |
| `404` | Not Found | Reclaim: the wallet has no delegation from your API Key (`WALLET_NOT_FOUND`). Also returned with an **empty body** when the URL does not exist |
| `405` | Method Not Allowed | Wrong HTTP method for the URL (e.g. `GET /api/v1/resources/single`). Empty body |
| `415` | Unsupported Media Type | `Content-Type` is missing or is not `application/json` — [ProblemDetails format](#-400--bad-request) |
| `409` | Conflict | Delegate: the wallet still holds Custom Energy that has not been reclaimed. Reclaim: the wallet is shared with another contract, or a reclaim is already in progress. v2 `custom` (`float`): a request with the same `Idempotency-Key` is still running |
| `422` | Unprocessable Entity | Request is valid but cannot be executed (not enough transfers left for this request, contract expired, not enough Credit wallet balance, Credit wallet payment turned off...) |
| `429` | Too Many Requests | More than 15 requests/second from your IP, or IP blocked |
| `500` | Internal Server Error | Internal system error, or the TRON delegate backend failed |
| `502` / `503` | Service Unavailable | The service is temporarily unavailable (maintenance or failover). `503` `INSUFFICIENT_ENERGY`: Energy is not available at the moment |
| `504` | Gateway Timeout | The service did not answer in time; the request may or may not have been processed |
| `520` – `530` | Network errors (non-JSON) | Returned by the network edge (Cloudflare) in front of the API as an HTML page — see [Non-JSON responses](#non-json-responses-520--530) |

---

## Error Code Details

### 🔴 400 — Bad Request

---

#### `WALLET_REQUIRED`
```json
{
  "success": false,
  "data": null,
  "errorCode": "WALLET_REQUIRED",
  "message": "WalletAddress is required."
}
```
**Cause:** The `walletAddress` field is empty or missing from the request body.  
**Resolution:** Check the request body and ensure `walletAddress` is not empty.

---

#### `INVALID_ENERGY_AMOUNT`
```json
{
  "success": false,
  "data": null,
  "errorCode": "INVALID_ENERGY_AMOUNT",
  "message": "EnergyAmount must be between 64285 and 1690000."
}
```
**Endpoints:** `POST /api/v1/resources/custom-energy`, v2 `POST /api/v2/resources/energy/custom` (both `pricingMode` values).  
**Cause:** `energyAmount` is missing, ≤ 0, or outside the allowed range of **64,285 – 1,690,000** Energy per request (v2: also returned as `customEnergyMin` / `customEnergyMax` by `GET /api/v2/resources/energy/pricing/float`). On v2, a missing or ≤ 0 amount returns the message `"EnergyAmount must be greater than 0."`.  
**Resolution:** Send an `energyAmount` within the limits. No transfer is deducted and nothing is charged.

---

#### `BAD_REQUEST`
```json
{
  "success": false,
  "data": null,
  "errorCode": "BAD_REQUEST",
  "message": "..."
}
```
**Cause:** A value is invalid. The most common cases:

| `message` | Endpoint | Cause |
|-----------|----------|-------|
| `Wallet address is already using another service package.` | All delegations (v1 and v2, contract and Credit wallet) | The **receiving wallet** (`walletAddress`) already belongs to another active energy rental contract. It has nothing to do with your API Key or its contract |
| `Idempotency-Key must be 1-64 characters: letters, digits, '-', '_', ':' or '.'.` | v2 `custom` (`float`) | Invalid `Idempotency-Key` header |
| `pricingMode must be 'fixed', 'float' or omitted.` | v2 `transfer-history` | Invalid `pricingMode` query parameter |
| `pricingMode is required: 'fixed' or 'float'.` | v2 `POST /api/v2/resources/energy/custom` | `pricingMode` missing from the body, or not `fixed` / `float` |

**Resolution:** Fix the request — for the first case, send the Energy to another wallet. No transfer is deducted and nothing is charged.

> ℹ️ **Errors in the standard ProblemDetails format.** A few requests are rejected by the web framework before our code runs, so the body does **not** have `success`/`errorCode`. It uses `Content-Type: application/problem+json` and the fields `type`, `title`, `status`, `errors` and `traceId`:
>
> | HTTP | When | Example `title` |
> |------|------|-----------------|
> | `400` | The body is not valid JSON, is empty, or a field has the wrong type (e.g. `"energyAmount": "abc"`) | `One or more validation errors occurred.` |
> | `415` | `Content-Type` is missing or is not `application/json` | `Unsupported Media Type` |
>
> ```json
> {
>   "type": "https://tools.ietf.org/html/rfc9110#section-15.5.1",
>   "title": "One or more validation errors occurred.",
>   "status": 400,
>   "errors": { "$.energyAmount": ["The JSON value could not be converted to System.Int64. ..."] },
>   "traceId": "00-8f3a1c2b9d4e5f60718293a4b5c6d7e8-1a2b3c4d5e6f7a8b-00"
> }
> ```
>
> **Resolution:** Do not retry. Send `Content-Type: application/json` and a valid JSON body. No transfer is deducted.

---

#### `INVALID_CURSOR`
```json
{
  "success": false,
  "data": null,
  "errorCode": "INVALID_CURSOR",
  "message": "Invalid cursor. Use the nextCursor value from the previous response, or omit it for the first page."
}
```
**Endpoints:** `GET /api/v1/resources/balance`, v2 `GET /api/v2/credit/balance`, `/api/v2/resources/transfer-history`.  
**Cause:** The `cursor` query parameter is not a value returned by this endpoint (changed, truncated or built by hand).  
**Resolution:** Send `data.history.nextCursor` exactly as received, or omit `cursor` to start again from the first page.

---

### 🔴 401 — Unauthorized

---

#### `MISSING_AUTH`
```json
{
  "success": false,
  "data": null,
  "errorCode": "MISSING_AUTH",
  "message": "Authorization header with Bearer token is required"
}
```
**Cause:** The request does not include an `Authorization` or `X-API-Key` header.  
**Resolution:** Add the header `Authorization: Bearer {api_key}` to every request.

---

#### `INVALID_API_KEY`
```json
{
  "success": false,
  "data": null,
  "errorCode": "INVALID_API_KEY",
  "message": "Invalid or expired API key"
}
```
**Cause:** The API Key does not exist in the system, or has been revoked or deactivated.  
**Resolution:**
- Verify the API Key is correct (copy/paste again from the original source)
- The API Key may have been deactivated by an admin — contact support
- The key was revoked (e.g. replaced by a new key) — use the new key
- **Not returned when your contract ends:** the key stays valid, requests paid by contract return 422 [`CONTRACT_NOT_FOUND`](#contract_not_found) and Credit wallet payment keeps working

---

#### `KEY_DISABLED`
```json
{
  "success": false,
  "data": null,
  "errorCode": "KEY_DISABLED",
  "message": "API key is disabled by its owner"
}
```
**Cause:** The key owner turned the API Key off in the bot (`"API key is disabled by its owner"`), or an administrator suspended it (`"API key is suspended"`). Every v1 and v2 request is rejected.  
**Resolution:** Turn the key back on in the bot (**Gói API → Quản lý API key**). If it was suspended by an administrator, contact support. Nothing is charged.

---

### 🔴 404 — Not Found

---

#### `WALLET_NOT_FOUND`
```json
{
  "success": false,
  "data": null,
  "errorCode": "WALLET_NOT_FOUND",
  "message": "This wallet has no delegation from your API key."
}
```
**Endpoints:** `POST /api/v1/resources/reclaim`, `POST /api/v2/resources/reclaim`.

**Cause:** The wallet never received Energy from your API Key (contract or Credit wallet), so you cannot reclaim it.  
**Resolution:** Check the wallet address. Do not retry.

---

### 🔴 409 — Conflict

---

#### `WALLET_SHARED`
```json
{
  "success": false,
  "data": null,
  "errorCode": "WALLET_SHARED",
  "message": "This wallet has active delegations from another contract and cannot be reclaimed via your API key."
}
```
**Endpoints:** `POST /api/v1/resources/reclaim`, `POST /api/v2/resources/reclaim`.

**Cause:** The wallet also has active delegations from another contract. A reclaim takes back all of our Energy on the wallet, so it is refused to protect the other contract.  
**Resolution:** Wait until those delegations finish (at most 3 minutes), or contact support.

---

#### `RECLAIM_IN_PROGRESS`
```json
{
  "success": false,
  "data": null,
  "errorCode": "RECLAIM_IN_PROGRESS",
  "message": "A reclaim for this wallet is already in progress. Please retry in a few seconds."
}
```
**Endpoints:** `POST /api/v1/resources/reclaim`, `POST /api/v2/resources/reclaim`.

**Cause:** Another reclaim of this wallet (for example our automatic reclaim) is running right now.  
**Resolution:** Retry after 2–3 seconds. The next call usually returns `200` with `reclaimedRecords: 0` (already reclaimed).

---

#### `WALLET_HAS_ACTIVE_CUSTOM`
```json
{
  "success": false,
  "data": null,
  "errorCode": "WALLET_HAS_ACTIVE_CUSTOM",
  "message": "This wallet still has custom energy that has not been reclaimed. Reclaim this wallet (POST /api/v1/resources/reclaim or POST /api/v2/resources/reclaim) or wait until it is reclaimed (about 3 minutes), then retry."
}
```
**Endpoint:** `POST /api/v1/resources/single`, `/double`, `/custom-energy`; v2 `POST /api/v2/resources/energy/single`, `/double`, `/custom`.  
**Cause:** The wallet still holds Custom Energy from an earlier request (contract or Credit wallet, from any API key) that has not been reclaimed yet. Custom Energy does not stack, so no new delegation is accepted for that wallet until it is reclaimed. No transfer is deducted and nothing is charged.  
**Resolution:** Use the current Energy, call `POST /api/v1/resources/reclaim` (v2: `POST /api/v2/resources/reclaim`) for the wallet (unused Energy is not refunded), or wait until it is reclaimed automatically (once less than 50,000 Energy remains, or after at most 3 minutes — or `duration` on v2 Credit wallet requests), then retry. If one transaction needs more Energy, request the whole amount in a single Custom call (up to 1,690,000).

---

#### `IDEMPOTENCY_IN_PROGRESS`
```json
{
  "success": false,
  "data": null,
  "errorCode": "IDEMPOTENCY_IN_PROGRESS",
  "message": "A request with this Idempotency-Key is still being processed. Retry later with the same key."
}
```
**Endpoint:** `POST /api/v2/resources/energy/custom` (`pricingMode: "float"`) only.  
**Cause:** An earlier request with the same `Idempotency-Key` has not finished yet.  
**Resolution:** Retry after a few seconds with the **same** key. When the first request has succeeded you get its result (`idempotentReplay: true`); if it failed, your retry is processed normally. Nothing extra is charged.

---

### 🔴 422 — Unprocessable Entity

> These errors occur when the API Key is valid but the delegate request cannot be executed due to business logic constraints.

---

#### `CONTRACT_NOT_FOUND`
```json
{
  "success": false,
  "data": null,
  "errorCode": "CONTRACT_NOT_FOUND",
  "message": "No active contract found for this API key."
}
```
**Cause:** The API Key has no active contract — it never had one (the key only pays by Credit wallet), or its contract has ended while Credit wallet payment is enabled. Returned by requests paid by contract (v1, v2 `single`/`double`/`custom` (`fixed`)) and by `GET /api/v1/resources/balance`, `GET /api/v2/contract/balance`. Reclaim returns it only when the key has no contract and Credit wallet payment is off.  
**Resolution:** Buy or renew a contract, or use v2 `POST /api/v2/resources/energy/custom` (`pricingMode: "float"`) (Credit wallet).

---

#### `CONTRACT_EXPIRED`
```json
{
  "success": false,
  "data": null,
  "errorCode": "CONTRACT_EXPIRED",
  "message": "Contract expired on 2026-12-31."
}
```
**Cause:** The Contract has passed its expiration date (the message shows the date).  
**Resolution:** Contact the admin to renew or create a new Contract.

---

#### `INSUFFICIENT_COMMANDS`
```json
{
  "success": false,
  "data": null,
  "errorCode": "INSUFFICIENT_COMMANDS",
  "message": "Insufficient commands: 1.5 remaining, 2 required (Total=40, Used=38.5)."
}
```
**Cause:** The transfers left in the Contract are fewer than this request needs (remaining transfers can be fractional, e.g. 1.5).
- Single: needs 1 transfer
- Double: needs 2 transfers
- Custom: needs `energyAmount / 65,000` rounded up to 0.01 (e.g. 200,000 Energy = 3.08 transfers)  

**Resolution:** Request a smaller Custom amount that fits the remaining transfers (e.g. 1.5 transfers = up to 97,500 Energy), or contact the admin to top up the Contract.

> ℹ️ You get `INSUFFICIENT_COMMANDS` only while some transfers are still left. Once the transfers left fall below **0.99** (the smallest request: a 64,285 Energy Custom), the contract ends automatically and requests paid by contract return **422 [`CONTRACT_NOT_FOUND`](#contract_not_found)** instead. The key stays valid for Credit wallet.

---

#### `INSUFFICIENT_TRANSFERS`
```json
{
  "success": false,
  "data": null,
  "errorCode": "INSUFFICIENT_TRANSFERS",
  "message": "Insufficient transfers: 1.5 remaining, 2 required (Total=40, Used=38.5)."
}
```
**Endpoints:** v2 `POST /api/v2/resources/energy/single`, `/double`, `/custom` (`pricingMode: "fixed"`).  
**Cause / Resolution:** Same as [`INSUFFICIENT_COMMANDS`](#insufficient_commands) — v2 uses the word *transfer*. You can also pay this request with `custom` (`float`) (Credit wallet).

---

#### `FLOAT_NOT_ENABLED`
```json
{
  "success": false,
  "data": null,
  "errorCode": "FLOAT_NOT_ENABLED",
  "message": "Credit wallet payment is not enabled for this API key. Contact support to enable it, or call /api/v2/resources/energy/custom with pricingMode \"fixed\" to use your contract."
}
```
**Endpoints:** v2 `POST /api/v2/resources/energy/custom` (`pricingMode: "float"`), `GET /api/v2/credit/balance`, `GET /api/v2/resources/energy/pricing/float`.  
**Cause:** Credit wallet payment is turned off for this API Key (it is on for every key by default).  
**Resolution:** Contact support to turn it on, or use `custom` (`fixed`) with your contract. Nothing is charged.

---

#### `FLOAT_KEY_NOT_CONFIGURED`
```json
{
  "success": false,
  "data": null,
  "errorCode": "FLOAT_KEY_NOT_CONFIGURED",
  "message": "This API key has no pricing package. Please contact support."
}
```
**Endpoints:** v2 `POST /api/v2/resources/energy/custom` (`pricingMode: "float"`), `GET /api/v2/resources/energy/pricing/float`.  
**Cause:** Credit wallet payment is on but no pricing package is attached to the key yet.  
**Resolution:** Contact support. Nothing is charged.

---

#### `PRICE_NOT_CONFIGURED`
```json
{
  "success": false,
  "data": null,
  "errorCode": "PRICE_NOT_CONFIGURED",
  "message": "No price is configured for the current time slot. Please contact support."
}
```
**Endpoint:** v2 `POST /api/v2/resources/energy/custom` (`pricingMode: "float"`).  
**Cause:** Your pricing package has no price for the time slot in effect right now.  
**Resolution:** Contact support. Nothing is charged.

---

#### `INSUFFICIENT_CREDIT`
```json
{
  "success": false,
  "data": null,
  "errorCode": "INSUFFICIENT_CREDIT",
  "message": "Insufficient balance in the Credit wallet (USDT: balance 10, required 2.32, must keep 14.5; TRX: balance 52, required 8, must keep 50). Top up any of these currencies."
}
```
**Endpoint:** v2 `POST /api/v2/resources/energy/custom` (`pricingMode: "float"`).  
**Cause:** No payment currency of your Credit wallet can pay this request and still keep the minimum balance. For each currency the message shows the balance, the amount this request costs in that currency and the minimum balance that must stay.  
**Resolution:** Top up any of the listed currencies (see `GET /api/v2/credit/balance` → `availableToSpend`), request less Energy, or use `custom` (`fixed`) with your contract. Nothing is delegated and nothing is charged.

---

#### `IDEMPOTENCY_KEY_REUSED`
```json
{
  "success": false,
  "data": null,
  "errorCode": "IDEMPOTENCY_KEY_REUSED",
  "message": "This Idempotency-Key was already used for a different request (wallet or energy amount). Use a new key."
}
```
**Endpoint:** v2 `POST /api/v2/resources/energy/custom` (`pricingMode: "float"`).  
**Cause:** A successful earlier request used the same `Idempotency-Key` with another `walletAddress` or `energyAmount`.  
**Resolution:** Use a new key for a new request. Nothing is charged.

---

### 🔴 429 — Too Many Requests

---

> There is **no hourly or daily request limit** per API Key — only the per-IP rate below.

---

#### `IP_BLOCKED`
```json
{
  "success": false,
  "data": null,
  "errorCode": "IP_BLOCKED",
  "message": "Your IP has been blocked. Contact support if this is a mistake."
}
```
**Cause:** Your IP was automatically blocked by the system due to abnormal behavior (repeatedly exceeding 15 requests/second, too many failed auth attempts).  
**Response headers included:** `Retry-After: 3600`  
**Resolution:** Contact support with your IP address to get it unblocked.

---

#### `TOO_MANY_REQUESTS`
```json
{
  "success": false,
  "data": null,
  "errorCode": "TOO_MANY_REQUESTS",
  "message": "Too many requests. Your IP will be temporarily blocked."
}
```
**Cause:** The IP exceeded 15 requests/second — the DDoS detection threshold.  
**Response headers included:** `Retry-After: 60`  
**Resolution:** Reduce your API call frequency. The IP is then blocked: **1 minute** for the first violation, **1 hour** for the second, **permanently** from the third (violations are remembered for 30 days).

---

### 🔴 500 — Internal Server Error

---

#### `EXTERNAL_ERROR`
```json
{
  "success": false,
  "data": null,
  "errorCode": "EXTERNAL_ERROR",
  "message": "External delegate failed: ..."
}
```
**Cause:** The backend delegate system (TRON node) rejected or did not respond.  
**Resolution:**
- Retry after a few seconds
- If the error persists (> 5 minutes), contact support with the `requestId`
- **Note:** Transfers are **NOT deducted** when `EXTERNAL_ERROR` occurs

---

#### `RECLAIM_NOT_CONFIRMED`
```json
{
  "success": false,
  "data": null,
  "errorCode": "RECLAIM_NOT_CONFIRMED",
  "message": "Reclaim was sent but not yet confirmed on-chain (65000 Energy still delegated). Please retry."
}
```
**Endpoints:** `POST /api/v1/resources/reclaim`, `POST /api/v2/resources/reclaim`.

**Cause:** The reclaim was sent, but after ~10 seconds the TRON network still shows our Energy delegated to the wallet.  
**Resolution:**
- Retry the same call after a few seconds — it is safe to repeat
- **Do not** delegate from another provider until you receive `200`

---

#### `INTERNAL_ERROR`
```json
{
  "success": false,
  "data": null,
  "errorCode": "INTERNAL_ERROR",
  "message": "An unexpected error occurred"
}
```
**Cause:** An unexpected internal error (database timeout, unhandled exception...).  
**Resolution:**
- Retry after 5–10 seconds
- If the error persists, contact support with the `requestId`
- **Transfers are NOT deducted** when `INTERNAL_ERROR` occurs

---

### 🔴 503 — Insufficient Energy

---

#### `INSUFFICIENT_ENERGY`
```json
{
  "success": false,
  "data": null,
  "errorCode": "INSUFFICIENT_ENERGY",
  "message": "Not enough energy available to delegate at the moment. Please retry later."
}
```
**HTTP status:** `503`  
**Endpoints:** `POST /api/v1/resources/single`, `/double`, `/custom-energy`, and all v2 `POST /api/v2/resources/energy/...`.  
**Cause:** Energy is not available at the moment. Unlike `SERVICE_UNAVAILABLE`, this error comes from the API itself.  
**Resolution:**
- Nothing was delegated and **no transfer is deducted** — retry later. For `custom` (`float`), the held amount is returned to your Credit wallet
- If the error persists, contact support

---

### 🔴 502 / 503 / 504 — Service Unavailable / Gateway Timeout

These errors come from the gateway in front of the API, not from the API itself (except `INSUFFICIENT_ENERGY` above). They use the same JSON structure but have no `data.requestId` — include the `traceId` when contacting support.

---

#### `SERVICE_UNAVAILABLE`
```json
{
  "success": false,
  "data": null,
  "message": "Service temporarily unavailable, please retry shortly",
  "errorCode": "SERVICE_UNAVAILABLE",
  "traceId": "8f3a1c2b9d4e5f60718293a4b5c6d7e8",
  "timestamp": "2026-11-24T09:31:06+00:00"
}
```
**HTTP status:** `502` or `503`, with a `Retry-After: 5` header.  
**Cause:** The API is temporarily unreachable (maintenance, restart or failover between servers). In most cases the request did not reach the API, but if the API stopped while processing it, the request may already have been processed.  
**Resolution:**
- Retry after the `Retry-After` delay (5 seconds), up to 3 times
- For Single/Double, check the wallet's Energy on Tronscan before retrying — a repeated request is charged again
- If the error persists (> 5 minutes), contact support with the `traceId`

---

#### `GATEWAY_TIMEOUT`
```json
{
  "success": false,
  "data": null,
  "message": "Upstream timeout, the request may or may not have been processed",
  "errorCode": "GATEWAY_TIMEOUT",
  "traceId": "8f3a1c2b9d4e5f60718293a4b5c6d7e8",
  "timestamp": "2026-11-24T09:33:06+00:00"
}
```
**HTTP status:** `504`  
**Cause:** The API did not answer within 90 seconds. The request **may or may not** have been processed — Energy may have been delegated and transfers deducted.  
**Resolution:**
- **Do not retry blindly.** Check the wallet's Energy on Tronscan first; retry only if the Energy was not delegated. A repeated Single/Double request is charged again
- A repeated Custom request for a wallet that already received Custom Energy returns 409 `WALLET_HAS_ACTIVE_CUSTOM` (no transfer deducted)
- Contact support with the `traceId` if unsure

---

#### Non-JSON responses (520 – 530)

All API traffic passes through Cloudflare. When Cloudflare cannot get a valid answer from the API, it returns **its own HTML error page** with an HTTP status in the `520`–`530` range, not the JSON structure above. These responses have no `errorCode`, `traceId` or `data` — **use the HTTP status code** to decide what to do, and do not parse the body as JSON.

| HTTP Code | Cloudflare meaning | Was the request processed? | What to do |
|-----------|--------------------|----------------------------|------------|
| `520` | Unknown error — the API closed the connection or returned an empty/invalid response | ⚠️ **Maybe** | Handle as `GATEWAY_TIMEOUT`: check the wallet's Energy on Tronscan before retrying |
| `521` | Web server is down | No | Retry after 5 seconds (max 3 attempts) |
| `522` | Connection timed out | No | Retry after 5 seconds (max 3 attempts) |
| `523` | Origin is unreachable | No | Retry after 5 seconds (max 3 attempts) |
| `524` | A timeout occurred — the API accepted the request but did not answer in time | ⚠️ **Maybe** | Handle as `GATEWAY_TIMEOUT`: check the wallet's Energy on Tronscan before retrying |
| `525` / `526` | SSL handshake failed / invalid SSL certificate | No | Retry after 5 seconds; contact support if it persists |
| `530` | Origin error (usually shown with a Cloudflare `1xxx` error, e.g. `1033` — the tunnel to our server is down) | No | Retry after 5 seconds (max 3 attempts) |
| `403` | Blocked by Cloudflare security rules (firewall / bot protection, often shown with error `1020` *Access denied*) | No | **Do not retry.** Contact support with the `cf-ray` header and your server's public IP so it can be allowed |
| `502` / `503` as an HTML page | Same as `SERVICE_UNAVAILABLE`: the network edge or the gateway could not reach the API | Usually not | Handle as `SERVICE_UNAVAILABLE`: retry after 5s (max 3 attempts); Single/Double: check the wallet's Energy first |
| `504` as an HTML page | Same as `GATEWAY_TIMEOUT` | ⚠️ **Maybe** | Handle as `GATEWAY_TIMEOUT`: check the wallet's Energy on Tronscan before retrying |
| `404` / `405` with an empty body | Wrong URL or wrong HTTP method | No | **Do not retry.** Check the URL and the method |
| `413` | Request body larger than 10 MB | No | **Do not retry.** |
| Other `4xx` non-JSON (e.g. `400`, `414`) | The request was rejected before reaching the API (e.g. headers or URL too large) | No | **Do not retry.** Check the request |
| Other `5xx` non-JSON | — | Unknown | Came back **immediately** → retry after 5s (max 3 attempts) · Came back **after a long wait** → handle as `GATEWAY_TIMEOUT` |

**Notes:**
- **When in doubt, assume the request may have been processed.** A repeated Single/Double request is charged again; a repeated Custom request for a wallet that already received Custom Energy returns 409 `WALLET_HAS_ACTIVE_CUSTOM` (no transfer deducted).
- Check the `Content-Type` response header before parsing: JSON errors from the API use `application/json` (or `application/problem+json` for the [ProblemDetails errors](#-400--bad-request)), Cloudflare and gateway error pages use `text/html`, and `404`/`405` have no body.
- When contacting support, send the **`cf-ray` response header** (also shown as *Ray ID* at the bottom of the HTML page), the time of the request (UTC) and the wallet address.
- If these errors persist for more than 5 minutes, contact support.

---

#### Client-side timeouts and connection errors

The network edge and the gateway wait up to about **100 seconds** for the API to answer. If your HTTP client gives up earlier, or the connection drops after the request was sent, you get **no response at all** — but the API may still process the request (delegate Energy and deduct transfers).

- Set your HTTP client timeout to **at least 120 seconds** for Single, Double, Custom and Reclaim, so that you receive the `504`/`524` instead of timing out yourself.
- **Client timeout, or connection reset after the request was sent** → handle as `GATEWAY_TIMEOUT`: check the wallet's Energy on Tronscan before retrying.
- **Connection failed before the request was sent** (DNS failure, connection refused, TLS handshake error) → the request did not reach the API: retry after 5 seconds (max 3 attempts).

---

## Client-Side Error Handling Flowchart

```
Call API
  │
  ├─ 200 ──→ Execute the TRON transaction within 3 minutes ✅
  │
  ├─ 400/415 ──→ Fix the request, do not retry (incl. INVALID_ENERGY_AMOUNT and ProblemDetails errors)
  │            └─ INVALID_CURSOR → Balance/history: restart from the first page (no cursor)
  │
  ├─ 401 ──→ Check API Key
  │            ├─ MISSING_AUTH     → Add Authorization header
  │            ├─ INVALID_API_KEY  → Check the key / contact admin
  │            └─ KEY_DISABLED     → Turn the key back on in the bot (or contact support)
  │
  ├─ 404 ──→ Reclaim: WALLET_NOT_FOUND → Check the wallet address
  │
  ├─ 409 ──→ Conflict
  │            ├─ WALLET_HAS_ACTIVE_CUSTOM → Call /reclaim or wait (≤ 3 min), then retry
  │            ├─ WALLET_SHARED            → Reclaim: wait or contact support
  │            ├─ RECLAIM_IN_PROGRESS      → Reclaim: retry after 2–3s
  │            └─ IDEMPOTENCY_IN_PROGRESS  → v2 float: retry later with the same Idempotency-Key
  │
  ├─ 422 ──→ Cannot be processed
  │            ├─ CONTRACT_NOT_FOUND      → Buy / renew a contract, or use v2 custom (float)
  │            ├─ CONTRACT_EXPIRED        → Contact admin to renew
  │            ├─ INSUFFICIENT_COMMANDS   → v1: smaller Custom amount or top up
  │            ├─ INSUFFICIENT_TRANSFERS  → v2: smaller Custom amount, top up, or use float
  │            ├─ INSUFFICIENT_CREDIT     → v2 float: top up or request less Energy
  │            ├─ FLOAT_NOT_ENABLED       → v2 float: contact support or use fixed
  │            ├─ FLOAT_KEY_NOT_CONFIGURED / PRICE_NOT_CONFIGURED → Contact support
  │            └─ IDEMPOTENCY_KEY_REUSED  → v2 float: use a new Idempotency-Key
  │
  ├─ 429 ──→ Too many requests
  │            ├─ TOO_MANY_REQUESTS → Slow down, wait per Retry-After header
  │            └─ IP_BLOCKED        → Contact support
  │
  ├─ 500 ──→ Retry, then contact support
  │            ├─ RECLAIM_NOT_CONFIRMED → Retry the reclaim after a few seconds
  │            ├─ EXTERNAL_ERROR        → Retry after 5s (max 3 attempts)
  │            └─ INTERNAL_ERROR        → Retry after 10s (max 3 attempts)
  │
  ├─ 503 INSUFFICIENT_ENERGY ──→ Energy not available: retry later, nothing delegated
  │
  ├─ 502/503/504 ──→ Gateway error (JSON)
  │            ├─ SERVICE_UNAVAILABLE → Retry after Retry-After (5s), max 3 attempts
  │            │                        (Single/Double: check the wallet's Energy first)
  │            └─ GATEWAY_TIMEOUT     → Check the wallet's Energy before retrying
  │
  ├─ Non-JSON (Cloudflare HTML page) ──→ Use the HTTP status, do not parse JSON
  │            ├─ 520, 524                → May have been processed: handle as GATEWAY_TIMEOUT
  │            ├─ 521/522/523/525/526/530 → Not processed: retry after 5s, max 3 attempts
  │            ├─ 502/503 (HTML)          → Handle as SERVICE_UNAVAILABLE
  │            ├─ 504 (HTML)              → Handle as GATEWAY_TIMEOUT
  │            ├─ 403                     → Blocked by Cloudflare: do not retry, contact support with cf-ray
  │            ├─ 404/405 (empty body)    → Wrong URL or method: do not retry
  │            ├─ Other 4xx               → Do not retry, check the request
  │            └─ Other 5xx               → Immediate: retry after 5s · After a long wait: handle as GATEWAY_TIMEOUT
  │
  └─ No response ──→ Client-side error
               ├─ Timeout / connection reset after sending → May have been processed: handle as GATEWAY_TIMEOUT
               └─ Connection failed before sending         → Not processed: retry after 5s, max 3 attempts
```

---

## Retry Notes

| Error Code | Should Retry? | Wait Time |
|------------|--------------|-----------|
| `WALLET_REQUIRED` | ❌ No | — |
| `INVALID_ENERGY_AMOUNT` | ❌ No | — |
| `BAD_REQUEST` | ❌ No | — |
| `400` / `415` ProblemDetails | ❌ No (fix the body / `Content-Type`) | — |
| `INVALID_CURSOR` | ❌ No (restart from the first page) | — |
| `MISSING_AUTH` | ❌ No | — |
| `INVALID_API_KEY` | ❌ No | — |
| `CONTRACT_NOT_FOUND` | ❌ No | — |
| `CONTRACT_EXPIRED` | ❌ No | — |
| `INSUFFICIENT_COMMANDS` / `INSUFFICIENT_TRANSFERS` | ❌ No | — |
| `KEY_DISABLED` | ❌ No (turn the key back on) | — |
| `FLOAT_NOT_ENABLED` / `FLOAT_KEY_NOT_CONFIGURED` / `PRICE_NOT_CONFIGURED` | ❌ No | — |
| `INSUFFICIENT_CREDIT` | ❌ No (top up first) | — |
| `IDEMPOTENCY_KEY_REUSED` | ❌ No (use a new key) | — |
| `IDEMPOTENCY_IN_PROGRESS` | ✅ Yes, with the same `Idempotency-Key` | A few seconds |
| `WALLET_NOT_FOUND` | ❌ No | — |
| `WALLET_SHARED` | ❌ No (wait or contact support) | — |
| `RECLAIM_IN_PROGRESS` | ✅ Yes | 2–3s |
| `WALLET_HAS_ACTIVE_CUSTOM` | ✅ Yes, after `/reclaim` or once the Energy is reclaimed | Up to 3 minutes |
| `RECLAIM_NOT_CONFIRMED` | ✅ Yes | 3–5s, until `200` |
| `EXTERNAL_ERROR` | ✅ Yes | 5s, max 3 attempts |
| `TOO_MANY_REQUESTS` | ✅ Yes | 60s |
| `IP_BLOCKED` | ❌ No (contact support) | — |
| `INTERNAL_ERROR` | ✅ Yes | 10s, max 3 attempts |
| `INSUFFICIENT_ENERGY` (503) | ✅ Yes | Later |
| `SERVICE_UNAVAILABLE` (502/503) | ✅ Yes (Single/Double: check the wallet's Energy first) | `Retry-After` (5s), max 3 attempts |
| `GATEWAY_TIMEOUT` (504) | ⚠️ Only if the wallet's Energy was not delegated | Check Tronscan first |
| Non-JSON `520` / `524` | ⚠️ Only if the wallet's Energy was not delegated | Check Tronscan first |
| Non-JSON `521` / `522` / `523` / `525` / `526` / `530` | ✅ Yes | 5s, max 3 attempts |
| Non-JSON `403` | ❌ No (contact support with `cf-ray`) | — |
| `404` / `405` empty body, `413`, other non-JSON `4xx` | ❌ No (fix the request) | — |
| `502` / `503` / `504` as an HTML page | Same as `SERVICE_UNAVAILABLE` / `GATEWAY_TIMEOUT` | — |
| Client timeout / connection reset after sending | ⚠️ Only if the wallet's Energy was not delegated | Check Tronscan first |
| v2 `custom` (`float`) sent **with** an `Idempotency-Key`: `504`, `520`, `524`, client timeout | ✅ Yes, with the **same** key — you get the first result and are never charged twice | 5s |
| Connection failed before sending | ✅ Yes | 5s, max 3 attempts |

---

## Important Notes on Billing

| Scenario | Transfer deducted? |
|----------|-------------------|
| Successful request (200) | ✅ `data.commandsCharged` transfers deducted (Single 1, Double 2, Custom `energyAmount / 65,000` rounded up to 0.01, e.g. 3.08) |
| `EXTERNAL_ERROR` | ❌ Not deducted |
| `INSUFFICIENT_ENERGY` (503) | ❌ Not deducted |
| `INTERNAL_ERROR` | ❌ Not deducted |
| `CONTRACT_*` / `INSUFFICIENT_COMMANDS` (422) | ❌ Not deducted |
| `TOO_MANY_REQUESTS` / `IP_BLOCKED` | ❌ Not deducted |
| `WALLET_HAS_ACTIVE_CUSTOM` (409) | ❌ Not deducted |
| `401` / `400` / `415` (incl. `INVALID_ENERGY_AMOUNT` and ProblemDetails errors) | ❌ Not deducted |
| `SERVICE_UNAVAILABLE` (502/503) | ❌ Usually not — but if the API stopped while processing, it may have been: check the wallet's Energy |
| ⚠️ `GATEWAY_TIMEOUT` (504), non-JSON `520`/`524`, client timeout | ⚠️ **May have been deducted** — check the wallet's Energy before retrying |
| Non-JSON `521`/`522`/`523`/`525`/`526`/`530`, `403` and other `4xx` | ❌ Not deducted (the request did not reach the API) |
| `POST /reclaim` (any result) | ❌ Not deducted — and transfers already charged for the reclaimed delegations are not refunded |
| `GET /balance` (any result) | ❌ Not deducted |

**Credit wallet (v2 `custom` (`float`))** — the amount is held from your Credit wallet before the delegation:

| Scenario | Credit wallet charged? |
|----------|----------------------|
| Successful request (200) | ✅ `data.charge.amount` in `data.charge.currency` |
| Replay with the same `Idempotency-Key` (200, `idempotentReplay: true`) | ❌ Not charged again |
| `INSUFFICIENT_ENERGY` (503), `EXTERNAL_ERROR`, `INTERNAL_ERROR` | ❌ The held amount is returned (immediately, at the latest within about 5 minutes) |
| `INSUFFICIENT_CREDIT` and other `422`, `409`, `400`, `401` | ❌ Nothing held |
| ⚠️ `GATEWAY_TIMEOUT` (504), non-JSON `520`/`524`, client timeout | ⚠️ May have been charged — retry with the same `Idempotency-Key`, or check `GET /api/v2/resources/transfer-history` |
| Reclaim, `energy/pricing/float`, `contract/balance`, `credit/balance`, `transfer-history` | ❌ Not charged; Energy already paid is not refunded |
