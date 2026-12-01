# API Status Codes & Error Reference

> This document describes all possible error cases when calling the 6789TRX API.
> Every error response follows a unified structure with an `errorCode` for client-side handling.

---

## Error Response Structure

```json
{
  "success": false,
  "data": null,
  "errorCode": "ERROR_CODE",
  "message": "Detailed error description"
}
```

---

## HTTP Status Code Summary

| HTTP Code | Meaning | When it occurs |
|-----------|---------|----------------|
| `200` | Success | Request was processed successfully |
| `400` | Bad Request | Request is missing fields or has an invalid format (Balance: invalid `cursor`) |
| `401` | Unauthorized | API Key is missing, invalid, or expired (including after the contract has ended because all transfers were used) |
| `403` | Forbidden (non-JSON) | Blocked by the network edge (Cloudflare security rules) before reaching the API, returned as an HTML page — see [Non-JSON responses](#non-json-responses-520--530) |
| `404` | Not Found | Reclaim: the wallet has no delegation from your API Key (`WALLET_NOT_FOUND`). Also returned with an **empty body** when the URL does not exist |
| `405` | Method Not Allowed | Wrong HTTP method for the URL (e.g. `GET /api/v1/resources/single`). Empty body |
| `415` | Unsupported Media Type | `Content-Type` is missing or is not `application/json` — [ProblemDetails format](#-400--bad-request) |
| `409` | Conflict | Delegate: the wallet still holds Custom Energy that has not been reclaimed. Reclaim: the wallet is shared with another contract, or a reclaim is already in progress |
| `422` | Unprocessable Entity | Request is valid but cannot be executed (not enough transfers left for this request, contract expired...) |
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
  "message": "EnergyAmount must be between 65000 and 1690000."
}
```
**Endpoint:** `POST /api/v1/resources/custom-energy` only.  
**Cause:** `energyAmount` is missing, ≤ 0, or outside the allowed range of **65,000 – 1,690,000** Energy per request.  
**Resolution:** Send an `energyAmount` within the limits. No transfer is deducted.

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
**Cause:** A field value is invalid.  
**Resolution:** Verify the format of the request body. No transfer is deducted.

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
**Endpoint:** `GET /api/v1/resources/balance` only.  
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
**Cause:** The API Key does not exist in the system, has been deactivated, or has expired.  
**Resolution:**
- Verify the API Key is correct (copy/paste again from the original source)
- The API Key may have been deactivated by an admin — contact support
- The key may have exceeded its `ExpiryDays`
- **Your contract has ended because all transfers were used** (message `"API key has expired"`): when the transfers left fall below 1 (the smallest possible request), the contract ends automatically and the key is deactivated — contact support to top up or renew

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
**Endpoint:** `POST /api/v1/resources/reclaim` only.  
**Cause:** The wallet never received Energy from your API Key, so you cannot reclaim it.  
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
**Endpoint:** `POST /api/v1/resources/reclaim` only.  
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
**Endpoint:** `POST /api/v1/resources/reclaim` only.  
**Cause:** Another reclaim of this wallet (for example our automatic reclaim) is running right now.  
**Resolution:** Retry after 2–3 seconds. The next call usually returns `200` with `reclaimedRecords: 0` (already reclaimed).

---

#### `WALLET_HAS_ACTIVE_CUSTOM`
```json
{
  "success": false,
  "data": null,
  "errorCode": "WALLET_HAS_ACTIVE_CUSTOM",
  "message": "This wallet still has custom energy that has not been reclaimed. Call /api/v1/resources/reclaim for this wallet or wait until it is reclaimed (about 3 minutes), then retry."
}
```
**Endpoint:** `POST /api/v1/resources/single`, `/double`, `/custom-energy`.  
**Cause:** The wallet still holds Custom Energy from an earlier request (from any API key) that has not been reclaimed yet. Custom Energy does not stack, so no new delegation is accepted for that wallet until it is reclaimed. No transfer is deducted.  
**Resolution:** Use the current Energy, call `POST /api/v1/resources/reclaim` for the wallet (unused Energy is not refunded), or wait until it is reclaimed automatically (once 90% is used, or after at most 3 minutes), then retry. If one transaction needs more Energy, request the whole amount in a single Custom call (up to 1,690,000).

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
**Cause:** The API Key has not been assigned to any Contract in the system (also returned by `GET /balance` when the key has no active contract).  
**Resolution:** Contact the admin to configure a Contract for this API Key.

---

#### `CONTRACT_EXPIRED`
```json
{
  "success": false,
  "data": null,
  "errorCode": "CONTRACT_EXPIRED",
  "message": "Your contract has expired. Please contact support."
}
```
**Cause:** The Contract has passed its expiration date.  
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

> ℹ️ You get `INSUFFICIENT_COMMANDS` only while some transfers are still left. Once the transfers left fall below **1**, the contract ends automatically and every call returns **401 `INVALID_API_KEY`** instead — see [`INVALID_API_KEY`](#invalid_api_key).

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
**Endpoint:** `POST /api/v1/resources/reclaim` only.  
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
**Endpoints:** `POST /api/v1/resources/single`, `/double`, `/custom-energy`.  
**Cause:** Energy is not available at the moment. Unlike `SERVICE_UNAVAILABLE`, this error comes from the API itself.  
**Resolution:**
- Nothing was delegated and **no transfer is deducted** — retry later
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
  │            └─ INVALID_CURSOR → Balance: restart from the first page (no cursor)
  │
  ├─ 401 ──→ Check API Key
  │            ├─ MISSING_AUTH     → Add Authorization header
  │            └─ INVALID_API_KEY  → Contact admin (also: contract ended, all transfers used)
  │
  ├─ 404 ──→ Reclaim: WALLET_NOT_FOUND → Check the wallet address
  │
  ├─ 409 ──→ Conflict
  │            ├─ WALLET_HAS_ACTIVE_CUSTOM → Call /reclaim or wait (≤ 3 min), then retry
  │            ├─ WALLET_SHARED            → Reclaim: wait or contact support
  │            └─ RECLAIM_IN_PROGRESS      → Reclaim: retry after 2–3s
  │
  ├─ 422 ──→ Cannot be processed
  │            ├─ CONTRACT_NOT_FOUND    → Contact admin
  │            ├─ CONTRACT_EXPIRED     → Contact admin to renew
  │            └─ INSUFFICIENT_COMMANDS → Contact admin to top up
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
| `INSUFFICIENT_COMMANDS` | ❌ No | — |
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
