# Changelog

All notable changes to the 6789TRX API and its documentation. Start with the overview in [README.md](./README.md); the API reference is split into [API_v1.md](./API_v1.md) (contract payment) and [API_v2.md](./API_v2.md) (contract and Credit wallet payment); error codes are in [API_Status_Codes.md](./API_Status_Codes.md).

**Legend:** ⚠️ = may require a change in your integration.

---

## 1.7.1 — December 2026

- New optional field **`duration`** on [`POST /api/v2/resources/energy/custom`](./API_v2.md#222-custom-paid-by-credit-wallet) with `"pricingMode": "float"`: minutes to keep the Energy before it is reclaimed, **1** to **60** (e.g. `60` = 1 hour). Omit it for the default 3 minutes. Same price; the Energy is still reclaimed earlier once 90% has been used. Not accepted with `"pricingMode": "fixed"` (400 `BAD_REQUEST`).
- Custom reclaim: a Custom delegation is now reclaimed early once **less than 50,000 Energy** remains in the wallet (previously: once 90% of it had been used), so a large request keeps leftover Energy that is still usable for another transaction. You can always reclaim earlier with the reclaim endpoint.

---

## 1.7.0 — December 2026

- ⚠️ **API v1 is deprecated.** It keeps working for now, but it will be retired in the future; the date will be announced here in advance. New features are added to v2 only — please move to [API v2](./API_v2.md).
- ⚠️ **Custom minimum lowered to 64,285 Energy** (was 65,000) on v1 `custom-energy` and v2 `custom` (both `pricingMode` values); the maximum stays 1,690,000. A 64,285 Energy request costs **0.99** transfer when paid by contract, or e.g. **2.25 TRX** at 35 SUN/Energy when paid by Credit wallet. The contract now ends automatically when fewer than **0.99** transfers are left (previously 1). If you check `energyAmount` on your side, update the lower limit — or read `customEnergyMin` from [`/api/v2/resources/energy/pricing/float`](./API_v2.md#23-float-pricing).
- New health check on v2: `GET /api/v2/health`. `GET /api/v1/health` still works until v1 is retired.
- New **API v2** (`/api/v2/...`) with a second payment method, **Credit wallet**. The same API Key works for both payment methods; you choose per request. See [API_v2.md](./API_v2.md) and [1.4 Payment Methods](./README.md#14-payment-methods).
  - [`POST /api/v2/resources/energy/custom`](./API_v2.md#222-custom-paid-by-credit-wallet) with `"pricingMode": "float"`: delegates `energyAmount` Energy and charges your **Credit wallet** at the price of the current time slot (`energyAmount × sunPerEnergy / 1,000,000` TRX, rounded up to 4 decimals). No contract needed. Charged in the first currency of `paymentCurrencies` (e.g. USDT, then TRX) that keeps the minimum balance; the amount is held and returned if the delegation fails. Optional **`Idempotency-Key`** header so a retry is never charged twice.
  - [`GET /api/v2/resources/energy/pricing/float`](./API_v2.md#23-float-pricing): price per time slot (times in UTC), payment currencies, USDT rate, allowed `energyAmount` range.
  - [`GET /api/v2/credit/balance`](./API_v2.md#52-credit-balance): Credit wallet balance, minimum balance and `availableToSpend` per currency, plus the Credit wallet history.
  - [`GET /api/v2/contract/balance`](./API_v2.md#51-contract-balance): transfers purchased, used and left in your contract (no history).
  - [`GET /api/v2/resources/transfer-history`](./API_v2.md#4-transfer-history): successful requests of both payment methods in one list (`pricingMode` = `fixed` / `float`), filter with `?pricingMode=`.
  - Contract on v2: [`/api/v2/resources/energy/single`, `/double` and `/custom` with `"pricingMode": "fixed"`](./API_v2.md#2-energy-requests) and [`/api/v2/resources/reclaim`](./API_v2.md#3-reclaim) behave like v1 but use the word *transfer* in field names (`transfersCharged`, `remainingTransfers`, `purchasedTransfers`, `usedTransfers`, `items[].transfers`) and return **422 `INSUFFICIENT_TRANSFERS`** instead of `INSUFFICIENT_COMMANDS`. v2 numbers have no trailing zeros (`40`, not `40.0000`). `pricingMode` is required on `custom` (400 `BAD_REQUEST` if missing). Unlike v1 `/balance`, v2 `contract/balance` returns the contract figures only; the history is in `resources/transfer-history`.
  - New error codes: `FLOAT_NOT_ENABLED`, `FLOAT_KEY_NOT_CONFIGURED`, `PRICE_NOT_CONFIGURED`, `INSUFFICIENT_CREDIT`, `IDEMPOTENCY_KEY_REUSED` (422), `IDEMPOTENCY_IN_PROGRESS` (409). See [API_Status_Codes.md](./API_Status_Codes.md).
- **API v1 requests and responses are unchanged.** Credit wallet payment is **enabled for every API Key** (to turn it off, contact support), which changes two v1 cases:
  - ⚠️ When the contract ends (expiry date reached or all transfers used), the key is **not** deactivated any more: requests paid by contract (v1 and v2) return **422 `CONTRACT_NOT_FOUND`** instead of 401 `INVALID_API_KEY`, and Credit wallet payment keeps working.
  - ⚠️ A key turned off by its owner in the bot (or suspended by support) returns **401 `KEY_DISABLED`** instead of `INVALID_API_KEY`.
- **409 `WALLET_HAS_ACTIVE_CUSTOM`** also applies to v2 (`single`, `double`, `custom`): no new delegation to a wallet that still holds unreclaimed Custom Energy from any request, contract or Credit wallet. The message now names both reclaim endpoints (`/api/v1/resources/reclaim`, `/api/v2/resources/reclaim`).
- Fixed the `CONTRACT_EXPIRED` example message (`"Contract expired on <date>."`) and documented the v2 `INVALID_ENERGY_AMOUNT` message `"EnergyAmount must be greater than 0."`.
- Documented the **400 `BAD_REQUEST`** `"Wallet address is already using another service package."`: the receiving wallet already belongs to another energy rental contract (v1 and v2).
- Reclaim (v1 and v2) also reclaims Energy delegated by requests paid by Credit wallet of the same key.
- Documentation split into one file per API version: [README.md](./README.md) is now an overview (payment methods, authentication, common conventions and errors, rate limit, support) and links to [API_v1.md](./API_v1.md) and [API_v2.md](./API_v2.md). Each version file is self-contained, with its own endpoints, error codes, code samples, tests and FAQ. Section numbers changed — update any bookmarked links.
- Clarified **503**: a JSON body with `INSUFFICIENT_ENERGY` (no `Retry-After` header) means Energy is not available at the moment — also on Credit wallet (`custom` with `pricingMode: "float"`), where the held amount is returned. Check `errorCode` to tell it apart from `SERVICE_UNAVAILABLE`. The retry flows and code samples now retry `INSUFFICIENT_ENERGY`.

## 1.6.5 — December 2026

- ⚠️ New error **503 `INSUFFICIENT_ENERGY`** on [Single](./API_v1.md#21-single-delegate)/[Double](./API_v1.md#22-double-delegate)/[Custom](./API_v1.md#23-custom-energy): Energy is not available at the moment. Previously this case returned 500 `EXTERNAL_ERROR`. Nothing is delegated and no transfer is deducted — retry later. If your code retries only on `EXTERNAL_ERROR` or treats every `503` as `SERVICE_UNAVAILABLE`, check `errorCode` first. See [API_Status_Codes.md](./API_Status_Codes.md#insufficient_energy).

## 1.6.4 — November 2026

- The billing unit is now called a **transfer** instead of a **command** throughout the documentation (1 transfer = 1 Single request = 65,000 Energy). Only the wording changed: the JSON field names (`commandsCharged`, `remainingCommands`, `purchasedCommands`, `usedCommands`, `items[].commands`), the error code `INSUFFICIENT_COMMANDS` and the API behaviour stay the same — no change is needed in your integration.

## 1.6.3 — November 2026

- Documented the **Cloudflare network errors `520`–`530`**. They are returned as an **HTML page, not JSON** (no `errorCode`/`traceId`), so use the HTTP status code and check `Content-Type` before parsing. On `520` and `524` the request **may** have been processed — check the wallet's Energy before retrying; on `521`, `522`, `523`, `525`, `526`, `530` it did not reach the API — retry after 5 seconds. Send the `cf-ray` header to support. See [API_Status_Codes.md](./API_Status_Codes.md#non-json-responses-520--530). The [Node.js sample](./API_v1.md#61-nodejs--typescript) now checks for non-JSON responses.
- Documented non-JSON **`403`** (blocked by Cloudflare security rules — do not retry, send the `cf-ray` header and your server IP to support), `502`/`503`/`504` returned as an HTML page (handle as `SERVICE_UNAVAILABLE` / `GATEWAY_TIMEOUT`), `404`/`405` with an empty body (wrong URL or method) and other non-JSON **`4xx`** (do not retry).
- Documented the **ProblemDetails** errors (`application/problem+json`, no `errorCode`): `400` for an invalid JSON body or a field of the wrong type, `415` for a missing `Content-Type: application/json`. See [API_Status_Codes.md](./API_Status_Codes.md#-400--bad-request).
- ⚠️ Documented **client-side timeouts**: set your HTTP client timeout to **at least 120 seconds** (the network edge and gateway wait up to about 100 seconds). If your client times out or the connection drops after sending, the request may have been processed — handle it as `GATEWAY_TIMEOUT`. See [Client-side timeouts](./API_Status_Codes.md#client-side-timeouts-and-connection-errors).
- The [Python](./API_v1.md#62-python), [PHP](./API_v1.md#63-php) and [Go](./API_v1.md#64-go) samples now check `Content-Type` before parsing, and all samples use a 120-second timeout.
- The Retry Notes and Billing tables in [API_Status_Codes.md](./API_Status_Codes.md#retry-notes) now cover `502`/`503`/`504`, the non-JSON responses and client timeouts. Fixed the `INVALID_ENERGY_AMOUNT` example message (minimum is 65,000).

## 1.6.2 — November 2026

- ⚠️ `data.data.timestamp` in [Single](./API_v1.md#21-single-delegate)/[Double](./API_v1.md#22-double-delegate)/[Custom](./API_v1.md#23-custom-energy) responses and `data.reclaimedAt` in [Reclaim](./API_v1.md#24-reclaim-on-demand) responses are now in **UTC** with a `Z` suffix (e.g. `2026-11-13T03:57:39.4835705Z`) instead of UTC+7 without an offset. If you parse or display these times as UTC+7, update your code. All times returned by the API are now UTC.

## 1.6.1 — November 2026

- New endpoint [`GET /api/v1/resources/balance`](./API_v1.md#25-balance--history): transfers left in your current contract, total transfers purchased and used by your API Key, and the history of your most recent successful requests (newest first, up to 1,000) with **cursor pagination** (`?cursor=` + `nextCursor`). Times in this endpoint are UTC. No transfer is deducted. New error `400` `INVALID_CURSOR`.

## 1.6 — November 2026

- When the service is temporarily unavailable, the API now returns a **JSON error** instead of an HTML page: `502`/`503` `SERVICE_UNAVAILABLE` (with `Retry-After: 5`) and `504` `GATEWAY_TIMEOUT`. On `504` the request may or may not have been processed — check the wallet's Energy before retrying. See [API_Status_Codes.md](./API_Status_Codes.md#-502--503--504--service-unavailable--gateway-timeout).

## 1.5 — November 2026

- ⚠️ **Custom Energy is billed in fractional transfers**, rounded up to 0.01: 200,000 Energy now costs **3.08** transfers instead of 4. See [4.3 Custom Energy](./API_v1.md#23-custom-energy).
- ⚠️ `commandsCharged` and `remainingCommands` can be **decimal numbers** (up to 2 decimals, e.g. `3.08`, `33.92`). If your code parses them as integers, switch to a decimal/float type — see the [Go sample](./API_v1.md#64-go).
- ⚠️ **One active Custom delegation per wallet.** While a wallet still holds Custom Energy that has not been reclaimed, every new Single/Double/Custom request for that wallet is rejected with **409 `WALLET_HAS_ACTIVE_CUSTOM`** (no transfer deducted). Call [`/reclaim`](./API_v1.md#24-reclaim-on-demand) or wait until it is reclaimed, then retry.
- Delegated Energy is reclaimed **3 minutes** after delegation at the latest (previously 5). A Custom delegation is reclaimed as soon as **90%** of its Energy has been used.
- Double delegates **~135,000 Energy**, for one transaction.
- New field `data.txHashes`: hashes of the delegate transactions on TRON (look them up on Tronscan). [Reclaim](./API_v1.md#24-reclaim-on-demand) also returns it, with the reclaim transaction hashes. `data.data.externalRequestId` is now the delegate transaction hash too.
- When all transfers are used (less than 1 transfer left), the contract ends automatically and further calls return **401 `INVALID_API_KEY`** instead of 422.

## 1.4.1 — November 2026

- Clarified Custom Energy billing: you receive exactly the `energyAmount` requested, and transfers are rounded up.

## 1.4 — November 2026

- New endpoint [`POST /api/v1/resources/reclaim`](./API_v1.md#24-reclaim-on-demand): reclaim the Energy delegated to a wallet on demand.
- Custom Energy maximum raised to **1,690,000** Energy per request.

## 1.3 — November 2026

- Added [Custom Energy](./API_v1.md#23-custom-energy) details, clarified error codes and the response structure.

## 1.2 — November 2026

- More detail on API responses and the contract quota.
