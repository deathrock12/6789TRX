# Changelog

All notable changes to the 6789TRX API and its documentation. The full API reference is in [README.md](./README.md); error codes are in [API_Status_Codes.md](./API_Status_Codes.md).

**Legend:** ⚠️ = may require a change in your integration.

---

## 1.6.5 — December 2026

- ⚠️ New error **503 `INSUFFICIENT_ENERGY`** on [Single](./README.md#41-single-delegate)/[Double](./README.md#42-double-delegate)/[Custom](./README.md#43-custom-energy): Energy is not available at the moment. Previously this case returned 500 `EXTERNAL_ERROR`. Nothing is delegated and no transfer is deducted — retry later. If your code retries only on `EXTERNAL_ERROR` or treats every `503` as `SERVICE_UNAVAILABLE`, check `errorCode` first. See [API_Status_Codes.md](./API_Status_Codes.md#insufficient_energy).

## 1.6.4 — November 2026

- The billing unit is now called a **transfer** instead of a **command** throughout the documentation (1 transfer = 1 Single request = 65,000 Energy). Only the wording changed: the JSON field names (`commandsCharged`, `remainingCommands`, `purchasedCommands`, `usedCommands`, `items[].commands`), the error code `INSUFFICIENT_COMMANDS` and the API behaviour stay the same — no change is needed in your integration.

## 1.6.3 — November 2026

- Documented the **Cloudflare network errors `520`–`530`**. They are returned as an **HTML page, not JSON** (no `errorCode`/`traceId`), so use the HTTP status code and check `Content-Type` before parsing. On `520` and `524` the request **may** have been processed — check the wallet's Energy before retrying; on `521`, `522`, `523`, `525`, `526`, `530` it did not reach the API — retry after 5 seconds. Send the `cf-ray` header to support. See [API_Status_Codes.md](./API_Status_Codes.md#non-json-responses-520--530). The [Node.js sample](./README.md#81-nodejs--typescript) now checks for non-JSON responses.
- Documented non-JSON **`403`** (blocked by Cloudflare security rules — do not retry, send the `cf-ray` header and your server IP to support), `502`/`503`/`504` returned as an HTML page (handle as `SERVICE_UNAVAILABLE` / `GATEWAY_TIMEOUT`), `404`/`405` with an empty body (wrong URL or method) and other non-JSON **`4xx`** (do not retry).
- Documented the **ProblemDetails** errors (`application/problem+json`, no `errorCode`): `400` for an invalid JSON body or a field of the wrong type, `415` for a missing `Content-Type: application/json`. See [API_Status_Codes.md](./API_Status_Codes.md#-400--bad-request).
- ⚠️ Documented **client-side timeouts**: set your HTTP client timeout to **at least 120 seconds** (the network edge and gateway wait up to about 100 seconds). If your client times out or the connection drops after sending, the request may have been processed — handle it as `GATEWAY_TIMEOUT`. See [Client-side timeouts](./API_Status_Codes.md#client-side-timeouts-and-connection-errors).
- The [Python](./README.md#82-python), [PHP](./README.md#83-php) and [Go](./README.md#84-go) samples now check `Content-Type` before parsing, and all samples use a 120-second timeout.
- The Retry Notes and Billing tables in [API_Status_Codes.md](./API_Status_Codes.md#retry-notes) now cover `502`/`503`/`504`, the non-JSON responses and client timeouts. Fixed the `INVALID_ENERGY_AMOUNT` example message (minimum is 65,000).

## 1.6.2 — November 2026

- ⚠️ `data.data.timestamp` in [Single](./README.md#41-single-delegate)/[Double](./README.md#42-double-delegate)/[Custom](./README.md#43-custom-energy) responses and `data.reclaimedAt` in [Reclaim](./README.md#44-reclaim-on-demand) responses are now in **UTC** with a `Z` suffix (e.g. `2026-11-13T03:57:39.4835705Z`) instead of UTC+7 without an offset. If you parse or display these times as UTC+7, update your code. All times returned by the API are now UTC.

## 1.6.1 — November 2026

- New endpoint [`GET /api/v1/resources/balance`](./README.md#45-balance--history): transfers left in your current contract, total transfers purchased and used by your API Key, and the history of your most recent successful requests (newest first, up to 1,000) with **cursor pagination** (`?cursor=` + `nextCursor`). Times in this endpoint are UTC. No transfer is deducted. New error `400` `INVALID_CURSOR`.

## 1.6 — November 2026

- When the service is temporarily unavailable, the API now returns a **JSON error** instead of an HTML page: `502`/`503` `SERVICE_UNAVAILABLE` (with `Retry-After: 5`) and `504` `GATEWAY_TIMEOUT`. On `504` the request may or may not have been processed — check the wallet's Energy before retrying. See [API_Status_Codes.md](./API_Status_Codes.md#-502--503--504--service-unavailable--gateway-timeout).

## 1.5 — November 2026

- ⚠️ **Custom Energy is billed in fractional transfers**, rounded up to 0.01: 200,000 Energy now costs **3.08** transfers instead of 4. See [4.3 Custom Energy](./README.md#43-custom-energy).
- ⚠️ `commandsCharged` and `remainingCommands` can be **decimal numbers** (up to 2 decimals, e.g. `3.08`, `33.92`). If your code parses them as integers, switch to a decimal/float type — see the [Go sample](./README.md#84-go).
- ⚠️ **One active Custom delegation per wallet.** While a wallet still holds Custom Energy that has not been reclaimed, every new Single/Double/Custom request for that wallet is rejected with **409 `WALLET_HAS_ACTIVE_CUSTOM`** (no transfer deducted). Call [`/reclaim`](./README.md#44-reclaim-on-demand) or wait until it is reclaimed, then retry.
- Delegated Energy is reclaimed **3 minutes** after delegation at the latest (previously 5). A Custom delegation is reclaimed as soon as **90%** of its Energy has been used.
- Double delegates **~135,000 Energy**, for one transaction.
- New field `data.txHashes`: hashes of the delegate transactions on TRON (look them up on Tronscan). [Reclaim](./README.md#44-reclaim-on-demand) also returns it, with the reclaim transaction hashes. `data.data.externalRequestId` is now the delegate transaction hash too.
- When all transfers are used (less than 1 transfer left), the contract ends automatically and further calls return **401 `INVALID_API_KEY`** instead of 422.

## 1.4.1 — November 2026

- Clarified Custom Energy billing: you receive exactly the `energyAmount` requested, and transfers are rounded up.

## 1.4 — November 2026

- New endpoint [`POST /api/v1/resources/reclaim`](./README.md#44-reclaim-on-demand): reclaim the Energy delegated to a wallet on demand.
- Custom Energy maximum raised to **1,690,000** Energy per request.

## 1.3 — November 2026

- Added [Custom Energy](./README.md#43-custom-energy) details, clarified error codes and the response structure.

## 1.2 — November 2026

- More detail on API responses and the contract quota.
