# Four-Party Payment Platform Merchant Open API Documentation

| Item | Description |
| --- | --- |
| API version | v1 |
| Document version | 2026-10-28 |
| Scope | Merchants call payment (collection), payout, order query, and balance query APIs via API Key, and receive platform asynchronous notifications |

---

## Table of Contents

1. [Getting Started](#1-getting-started)
2. [Authentication and Signing](#2-authentication-and-signing)
3. [Response Structure and Error Codes](#3-response-structure-and-error-codes)
4. [API Details](#4-api-details)
   - [4.1 Create Payment Order](#41-create-payment-order)
   - [4.2 Query Payment Order](#42-query-payment-order)
   - [4.3 Create Payout Order](#43-create-payout-order)
   - [4.4 Query Payout Order](#44-query-payout-order)
   - [4.5 Query Balance](#45-query-balance)
   - [4.6 Replenishment](#46-replenishment)
5. [Order Status](#5-order-status)
6. [Merchant Asynchronous Notification (Callback)](#6-merchant-asynchronous-notification-callback)
7. [Appendix A: Summary of Error Messages and Error Codes](#appendix-a-summary-of-error-messages-and-error-codes)
8. [Appendix B: Integration Self-Check Checklist](#appendix-b-integration-self-check-checklist)

---

## 1. Getting Started

### 1.1 Integration Information

| Item | Description |
| --- | --- |
| API base URL | Provided by operations |
| Request method | All APIs use `POST` |
| Request type | `Content-Type: application/json; charset=utf-8` |
| Response type | `application/json; charset=utf-8` |
| Character encoding | UTF-8 |
| Request compression | Supports `Content-Encoding: gzip`; uncompressed request bodies are also supported |
| Time reference | Based on platform server time; `timestamp` tolerance is **±5 minutes** |
| Transport security | HTTPS is recommended for the entire site. The platform only applies an **MD5 signature** to the message (for tamper prevention and identity verification) and **does not encrypt** the message; the message content is plaintext JSON |

> Business results returned by the platform are always determined by `code` in the response body (see Section 3). For normal requests that pass authentication, the HTTP status code is always `200`; do not use the HTTP status code to determine business success.

### 1.2 API List

| API | Method | Path | Description |
| --- | --- | --- | --- |
| Create Payment Order | POST | `/api/open/payment/create` | Payment (collection) order creation; returns the platform order number and payment URL |
| Query Payment Order | POST | `/api/open/payment/query` | Query payment result by merchant order number (read-only) |
| Create Payout Order | POST | `/api/open/payout/create` | Payout order creation; returns the platform order number and fee |
| Query Payout Order | POST | `/api/open/payout/query` | Query payout result by merchant order number (read-only) |
| Query Balance | POST | `/api/open/balance/query` | Query merchant balance and frozen amount by currency (read-only) |
| Replenishment | POST | `/api/open/payment/replenish` | Submit order number and UTR to the upstream channel for replenishment |
| Merchant asynchronous notification | POST | Merchant-defined `notify_url` | Platform actively pushes the final order state, see Section 6 |

---

## 2. Authentication and Signing

### 2.1 API Key

The platform generates an API Key (`apiKey` / `apiSecret` pair) for each merchant in the merchant console. When calling any open API, you must include the following in the request header:

```
X-API-KEY: your apiKey
```

`apiSecret` **is only used to compute signatures; never transmit it through the API under any circumstances**.

- Merchant identity is determined entirely by `X-API-KEY`; `merchant_no` in the request body is only used for verification and must match the merchant that owns the API Key.
- When notifying a merchant about an order, the platform signs with the `apiSecret` of the API Key used when the order was placed; adding or replacing API Keys later does not affect signature verification of existing orders.

### 2.2 IP Whitelist

The platform has two layers of source IP validation; both must pass before calls are allowed:

1. **API Key whitelist** (recommended): Configure `whiteIp` on the API Key. Separate multiple IPs with English commas. **Exact match; whitespace is not trimmed automatically**, so write `1.1.1.1,2.2.2.2` (no space after the comma). Leaving it unconfigured means no restriction.
   - On validation failure returns: `[实际IP] not in white ips, please add it`
2. **Merchant account API IP whitelist**: The IP list configured on the merchant account. Empty means unrestricted; `*` means any IP.
   - On validation failure returns: `IP 实际IP is not allowed to use the API`

Platform rule for obtaining the client IP: prefer the **first** address in `X-Forwarded-For`; if unavailable, use the remote address of the connection.

### 2.3 Signature Rules

Signing uses an **MD5 digest**. The algorithm is fixed and independent of the order of parameters in the JSON or whitespace characters (the signature is based on the parsed key-value pairs, not the raw request body).

#### Calculation Steps

1. Take **all fields** in the request body JSON (including extension fields not defined by the platform), excluding `sign` and `sign_type`;
2. Remove fields whose value is `null`, an empty string, or entirely whitespace;
3. Sort by **parameter name in ascending ASCII order** (i.e., lexicographical order);
4. Concatenate as `k1=v1&k2=v2&...` (`=` between key and value, `&` between fields, **no trailing `&`**);
5. Append `apiSecret` **directly to the end** of the concatenated string (with no separator);
6. Compute `MD5` of the result (UTF-8 encoded) and output **32-character uppercase hexadecimal**.

#### Value Handling Rules

| Value Type | String Used in Signature |
| --- | --- |
| String | Original value (the platform does not trim leading/trailing whitespace, but business validation does; do not add spaces around values) |
| Number | The string form of that number in JSON (**`100` and `100.00` are different strings**) |
| Boolean | `true` / `false` |
| Object / Array | JSON serialization of the value (not recommended for business fields) |

> **It is strongly recommended that all business fields be passed as strings** (especially `amount` and `timestamp`). When passed as numbers, `100`, `100.0`, and `100.00` are restored as different strings, causing signature mismatches.

#### Where to Put the Signature

Use **either** of the following; if both are provided, the `X-SIGN` request header takes precedence:

| Location | Example |
| --- | --- |
| Request header (recommended) | `X-SIGN: D1C6508DE002D01D2B030B218FED5E28` |
| Request body field | `"sign": "D1C6508DE002D01D2B030B218FED5E28"` |

When comparing signatures, the platform **ignores case** (`equalsIgnoreCase`), so both uppercase and lowercase signatures are accepted, but this document uses uppercase consistently.

> Note: The signature must cover all fields in the request body. If you add extra fields not defined by the platform to the request body, those fields also participate in the signature.

### 2.4 Signature Examples

The following examples all use the example secret `testsecret123456` (**for demonstration only; in practice use the apiSecret issued by the platform**). The `timestamp` in the examples is a fixed value; actual calls must pass the current time.

#### Example 1: Query Balance

Request body (the `sign` field itself does not participate in signing):

```json
{
  "merchant_no": "100353972",
  "currency": "VND",
  "timestamp": "1788888888",
  "sign": "764AA60F19B6E9228B561A99B07ED28A"
}
```

String to sign:

```
currency=VND&merchant_no=100353972&timestamp=1788888888testsecret123456
```

Signature result:

```
764AA60F19B6E9228B561A99B07ED28A
```

#### Example 2: Create Payment Order

String to sign (sorted by key name ascending, `sign` excluded):

```
amount=100.00&currency=VND&extra=uid=u1001&identity_no=012345678901&member_name=u1001&merchant_no=100353972&notify_url=https://merchant.example.com/notify&product_no=P1001&return_url=https://merchant.example.com/return&timestamp=1788888888&trade_no=test20260101001&version=v1testsecret123456
```

Signature result (placed in the `sign` field or the `X-SIGN` request header):

```
D1C6508DE002D01D2B030B218FED5E28
```

#### Example 3: Create Payout Order

String to sign:

```
account=1234567890&account_type=Bank&amount=500.00&bank=Vietcombank&bank_branch=Hanoi&bank_code=VCB&currency=VND&extra=uid=u1001&merchant_no=100353972&notify_url=https://merchant.example.com/notify&payee=NGUYEN VAN A&product_no=PO1001&remark=salary&timestamp=1788888888&trade_no=test20260101002&version=v1testsecret123456
```

Signature result:

```
3D6C8FCF9C4F8742B3E14C9E332CCA93
```

### 2.5 Signature Calculation Code Reference (Java)

```java
public static String sign(Map<String, Object> params, String apiSecret) throws Exception {
    // 1. 排除 sign / sign_type, 按键名 ASCII 升序排序
    TreeMap<String, Object> sorted = new TreeMap<>();
    for (Map.Entry<String, Object> e : params.entrySet()) {
        if ("sign".equals(e.getKey()) || "sign_type".equals(e.getKey())) {
            continue;
        }
        sorted.put(e.getKey(), e.getValue());
    }
    // 2. 拼 k=v&k=v, 跳过 null / 空 / 全空白
    StringBuilder sb = new StringBuilder();
    for (Map.Entry<String, Object> e : sorted.entrySet()) {
        Object v = e.getValue();
        String value = v == null ? "" : String.valueOf(v);
        if (value.trim().isEmpty()) {
            continue;
        }
        if (sb.length() > 0) {
            sb.append('&');
        }
        sb.append(e.getKey()).append('=').append(value);
    }
    // 3. 末尾直接拼 apiSecret, MD5 后转大写
    byte[] digest = MessageDigest.getInstance("MD5")
            .digest((sb + apiSecret).getBytes(StandardCharsets.UTF_8));
    StringBuilder hex = new StringBuilder();
    for (byte b : digest) {
        hex.append(String.format("%02X", b));
    }
    return hex.toString();
}
```

### 2.6 Call Example (curl)

```bash
curl -X POST '/api/open/balance/query' \
  -H 'Content-Type: application/json' \
  -H 'X-API-KEY: your_api_key' \
  -H 'X-SIGN: 764AA60F19B6E9228B561A99B07ED28A' \
  -d '{"merchant_no":"100353972","currency":"VND","timestamp":"1788888888"}'
```

### 2.7 Authentication Failure Messages (code = 401)

Authentication is completed before entering business logic. On failure, an English message is returned (to help merchants in any language locate issues). For the full list, see [Appendix A.1](#a1-authentication-and-signature-401).

---

## 3. Response Structure and Error Codes

### 3.1 Unified Response Structure

Success:

```json
{
  "code": 200,
  "message": "success",
  "tm": 1788888888,
  "data": {
    "result": {
      "merchant_no": "100353972",
      "mch_name": "aaa",
      "currency": "VND",
      "balance": "99653.1183",
      "freeze": "1400.0000"
    }
  }
}
```

Failure:

```json
{
  "code": 400,
  "message": "amount only supports integers, current: 100.5, please use a format like 100.00",
  "tm": 1788888888
}
```

| Field | Type | Description |
| --- | --- | --- |
| `code` | int | Business status code; `200` means success, all others mean failure |
| `message` | String | Always `success` on success; an English error message on failure |
| `tm` | long | Platform server time, second-level timestamp |
| `data` | Object | Returned only on success; business data is in `data.result`; on failure, the entire `data` is omitted |
| `data.result` | Object | Specific return data for each API, see Section 4 |

Additional notes:

- Fields with a `null` value in `data.result` **do not appear in the message** (for example, when the channel does not return a payment address, the create payment order response has no `url` field). When parsing, treat fields as optional.
- In query APIs, `success_time` is always returned as `0` for orders that have not succeeded (rather than omitting the field).
- All amounts are **strings** to avoid floating-point precision issues; order amounts have 2 decimal places, balance and frozen amounts have 4 decimal places, and fees have trailing zeros removed.

### 3.2 Error Codes

| code | message | Meaning | Recommended Merchant Action |
| --- | --- | --- | --- |
| `200` | `success` | Success | Parse `data.result` |
| `400` | Specific reason | Parameter validation failure or business validation failure | Correct based on `message` and retry; for order-creation errors, resubmitting before correcting will not create a new order |
| `401` | Specific reason | API Key, IP whitelist, or signature validation failure | Check `X-API-KEY`, IP whitelist, signature algorithm, and secret |
| `500` | `System busy, please try again later` | Platform internal error | Retry later; **for order-creation APIs, first use the query API to confirm whether the order exists** to avoid duplicate orders |

`400` includes a few mappings of internal platform exceptions, for example:

| message | Trigger Scenario |
| --- | --- |
| `Invalid request body, please pass valid JSON` | Request body is not valid JSON (e.g., extra comma, single quotes used) |
| `Data already exists` | Concurrent duplicate submission of the same `trade_no`, blocked by a database unique index; use the query API to confirm the order result |
| `Request parameters cannot be empty` | Request body is empty (no parameters carried) |

---

## 4. API Details

### 4.0 Common Conventions

- All APIs require `merchant_no`, `timestamp`, and `sign` (the signature may also be placed in the `X-SIGN` request header).
- All string fields have **leading and trailing whitespace trimmed** before business validation; `merchant_no` must **exactly match** the merchant that owns the API Key (case-sensitive).
- `currency` must **exactly match** a code in the platform currency configuration (case-sensitive; for example, if configured as `VND`, passing `vnd` returns `Currency not found: vnd`).
- `trade_no` is unique within the same merchant; **payment and payout share the same uniqueness constraint**, so the same `trade_no` cannot be used for both payment and payout.
- The validation order for order-creation APIs is: `merchant_no` → `version` → `trade_no` → `amount` → `currency` → `product_no` → `notify_url` → other business fields → `timestamp` → order number duplicate check → product/channel matching → create order → call channel. Errors always report the **first** failed validation; after fixing it, the next issue may surface.

### 4.1 Create Payment Order

`POST /api/open/payment/create`

#### Request Parameters

| Parameter | Required | Type/Length | Description |
| --- | --- | --- | --- |
| `merchant_no` | Yes | String ≤64 | Merchant number (i.e., merchant userID), must match the merchant that owns the API Key |
| `trade_no` | Yes | String ≤64 | Merchant order number, unique within the same merchant |
| `amount` | Yes | String | Order amount, **integers only** (may be written as `100.00`, but the fractional part must be 0), must be greater than 0 |
| `currency` | Yes | String ≤16 | Currency code, must be an **existing and enabled** currency, e.g., `VND` |
| `product_no` | No | String ≤32 | Payment product number; only letters, digits, underscores, and hyphens are allowed; if omitted, the platform automatically selects a product and channel matching the currency and amount |
| `notify_url` | No | String ≤512 | Asynchronous notification URL, must start with `http://` or `https://`; if omitted, uses the **deposit callback URL** configured on the API Key used for this call (that address column width is 255); if neither is present, order creation fails |
| `return_url` | No | String ≤512 | Page redirect URL after successful payment, must start with `http://` or `https://` |
| `extra` | No | String ≤255 | Merchant pass-through parameter, returned as-is in notifications |
| `member_name` | Yes | String ≤64 | Unique identifier of the paying user (e.g., user ID) |
| `identity_no` | No | String ≤64 | Payer ID number, required by some channels |
| `version` | No | String | API version; currently only `v1` is supported; defaults to `v1` if omitted |
| `timestamp` | Yes | String | 10-digit second-level or 13-digit millisecond-level timestamp, within 5 minutes of server time |
| `sign` | No | String | Signature; may also be placed in the `X-SIGN` request header |

#### Request Example

```json
{
  "merchant_no": "100353972",
  "trade_no": "test20260101001",
  "amount": "100.00",
  "currency": "VND",
  "product_no": "P1001",
  "notify_url": "https://merchant.example.com/notify",
  "return_url": "https://merchant.example.com/return",
  "extra": "uid=u1001",
  "version": "v1",
  "member_name": "u1001",
  "identity_no": "012345678901",
  "timestamp": "1788888888",
  "sign": "D1C6508DE002D01D2B030B218FED5E28"
}
```

#### Response Parameters (`data.result`)

| Field | Type | Description |
| --- | --- | --- |
| `platform_trace_no` | String | Platform order number (globally unique); used for reconciliation, order queries, and notifications |
| `trade_no` | String | Merchant order number, returned as-is |
| `merchant_no` | String | Merchant number |
| `product_no` | String | Payment product number actually used |
| `currency` | String | Currency code (code in platform configuration) |
| `amount` | String | Order amount, 2 decimal places |
| `order_time` | long | Order creation time, **second-level timestamp** |
| `url` | String | Payment/cashier URL returned by the channel; field is absent if the channel does not return one |
| `upi_link` | String | UPI link returned by the upstream channel (e.g. `upi://pay?pa=...&pn=...&am=...&cu=...`); empty string `""` if none |
| `status` | String | Order status; `pending` on successful order creation, see Section 5 |

#### Response Example

```json
{
  "code": 200,
  "message": "success",
  "tm": 1788888888,
  "data": {
    "result": {
      "platform_trace_no": "ORD202601011200001234",
      "trade_no": "test20260101001",
      "merchant_no": "100353972",
      "product_no": "P1001",
      "currency": "VND",
      "amount": "100.00",
      "order_time": 1788888888,
      "url": "https://pay.example.com/cashier?token=abc123",
      "upi_link": "",
      "status": "pending"
    }
  }
}
```

> Note: The fee for a payment order is not returned by this API. After successful payment, the amount credited to the merchant is the order amount minus the platform fee; the fee rate is configured by the platform and can be viewed in the merchant console.

### 4.2 Query Payment Order

`POST /api/open/payment/query`

Read-only API: does not change order status and does not trigger any notification. Use it to actively pull results when no asynchronous notification has been received.

#### Request Parameters

| Parameter | Required | Type/Length | Description |
| --- | --- | --- | --- |
| `merchant_no` | Yes | String ≤64 | Merchant number, must match the merchant that owns the API Key |
| `trade_no` | Yes | String ≤64 | Merchant order number passed when placing the order |
| `currency` | Yes | String ≤16 | Currency used when placing the order; compared case-insensitively with the order currency; a mismatch returns an error directly |
| `timestamp` | Yes | String | 10-digit or 13-digit timestamp, within a 5-minute tolerance |
| `sign` | No | String | Signature; may also be placed in the `X-SIGN` request header |

#### Request Example

```json
{
  "merchant_no": "100353972",
  "trade_no": "test20260101001",
  "currency": "VND",
  "timestamp": "1788888888",
  "sign": "95A4B9D816599C8B5470CE9AE077A571"
}
```

#### Response Parameters (`data.result`)

| Field | Type | Description |
| --- | --- | --- |
| `platform_trace_no` | String | Platform order number |
| `merchant_no` | String | Merchant number |
| `trade_no` | String | Merchant order number |
| `amount` | String | Order amount, 2 decimal places |
| `currency` | String | Currency |
| `status` | String | Order status: `pending` / `success` / `failed` |
| `success_time` | long | Order success time, second-level timestamp; **`0` when not successful** |
| `utr` | String | Payment UTR; empty string `""` if the order has no UTR |

#### Response Example

```json
{
  "code": 200,
  "message": "success",
  "tm": 1788888888,
  "data": {
    "result": {
      "platform_trace_no": "ORD202601011200001234",
      "merchant_no": "100353972",
      "trade_no": "test20260101001",
      "amount": "100.00",
      "currency": "VND",
      "status": "success",
      "success_time": 1788889999,
      "utr": "635079115799"
    }
  }
}
```

### 4.3 Create Payout Order

`POST /api/open/payout/create`

#### Request Parameters

| Parameter | Required | Type/Length | Description |
| --- | --- | --- | --- |
| `merchant_no` | Yes | String ≤64 | Merchant number, must match the merchant that owns the API Key |
| `trade_no` | Yes | String ≤64 | Merchant payout order number, unique within the same merchant (shares the uniqueness constraint with payment orders) |
| `amount` | Yes | String | Payout amount, **at most 2 decimal places**, must be greater than 0 |
| `currency` | Yes | String ≤16 | Currency code, must be an existing and enabled currency |
| `product_no` | No | String ≤32 | Payout product number, same rules as payment |
| `notify_url` | No | String ≤512 | Asynchronous notification URL; if omitted, uses the **payout callback URL** configured on the API Key used for this call (that address column width is 255); if neither is present, order creation fails |
| `account` | Yes | String ≤64 | Payee bank account |
| `account_type` | Yes | String | Account type; currently only `Bank` (bank account) is supported |
| `payee` | Yes | String ≤128 | Payee name |
| `bank` | Yes | String ≤128 | Bank name; required when `account_type=Bank` |
| `bank_branch` | No | String ≤128 | Bank branch name |
| `bank_code` | Conditionally required | String ≤32 | Bank code; **required when the currency is VND**; contact operations to obtain bank codes |
| `extra` | No | String ≤255 | Merchant pass-through parameter, returned as-is in notifications |
| `remark` | No | String ≤255 | Remark |
| `version` | No | String | API version; currently only `v1` is supported |
| `timestamp` | Yes | String | 10-digit or 13-digit timestamp, within a 5-minute tolerance |
| `sign` | No | String | Signature; may also be placed in the `X-SIGN` request header |

#### Request Example

```json
{
  "merchant_no": "100353972",
  "trade_no": "test20260101002",
  "amount": "500.00",
  "currency": "VND",
  "product_no": "PO1001",
  "notify_url": "https://merchant.example.com/notify",
  "account": "1234567890",
  "account_type": "Bank",
  "payee": "NGUYEN VAN A",
  "bank": "Vietcombank",
  "bank_branch": "Hanoi",
  "bank_code": "VCB",
  "extra": "uid=u1001",
  "remark": "salary",
  "version": "v1",
  "timestamp": "1788888888",
  "sign": "3D6C8FCF9C4F8742B3E14C9E332CCA93"
}
```

#### Response Parameters (`data.result`)

| Field | Type | Description |
| --- | --- | --- |
| `platform_trace_no` | String | Platform order number |
| `trade_no` | String | Merchant order number, returned as-is |
| `merchant_no` | String | Merchant number |
| `product_no` | String | Payout product number actually used |
| `currency` | String | Currency |
| `amount` | String | Payout amount, 2 decimal places |
| `order_time` | long | Order creation time, second-level timestamp |
| `fee` | String | Fee, at most 4 decimal places with trailing zeros removed (e.g., `6`, `0.635`) |
| `status` | String | Order status; `pending` on successful order creation |

#### Response Example

```json
{
  "code": 200,
  "message": "success",
  "tm": 1788888888,
  "data": {
    "result": {
      "platform_trace_no": "ORD202601011200005678",
      "trade_no": "test20260101002",
      "merchant_no": "100353972",
      "product_no": "PO1001",
      "currency": "VND",
      "amount": "500.00",
      "order_time": 1788888888,
      "fee": "0.6",
      "status": "pending"
    }
  }
}
```

> Funds notes:
> - Fee = payout amount × fee rate ÷ 100, rounded to 2 decimal places (half-up).
> - When the order is placed, the platform freezes `payout amount + fee` from the merchant's **available balance**; if the available balance is insufficient, order creation fails immediately.
> - If the payout fails, the frozen amount is automatically unfrozen; if the payout succeeds, the account is debited by "payout amount + fee".

### 4.4 Query Payout Order

`POST /api/open/payout/query`

Read-only API; the response structure is the same as [4.2](#42-query-payment-order), except the order type validated is payout.

#### Request Parameters

| Parameter | Required | Type/Length | Description |
| --- | --- | --- | --- |
| `merchant_no` | Yes | String ≤64 | Merchant number, must match the merchant that owns the API Key |
| `trade_no` | Yes | String ≤64 | Merchant payout order number passed when placing the order |
| `currency` | Yes | String ≤16 | Currency used when placing the order; compared case-insensitively with the order currency |
| `timestamp` | Yes | String | 10-digit or 13-digit timestamp, within a 5-minute tolerance |
| `sign` | No | String | Signature; may also be placed in the `X-SIGN` request header |

#### Response Parameters (`data.result`)

| Field | Type | Description |
| --- | --- | --- |
| `platform_trace_no` | String | Platform order number |
| `merchant_no` | String | Merchant number |
| `trade_no` | String | Merchant order number |
| `amount` | String | Payout amount, 2 decimal places (**excluding fee**) |
| `currency` | String | Currency |
| `status` | String | Order status: `pending` / `success` / `failed` |
| `success_time` | long | Payout success time, second-level timestamp; `0` when not successful |
| `utr` | String | Payment UTR; empty string `""` if the order has no UTR |

#### Response Example

```json
{
  "code": 200,
  "message": "success",
  "tm": 1788888888,
  "data": {
    "result": {
      "platform_trace_no": "ORD202601011200005678",
      "merchant_no": "100353972",
      "trade_no": "test20260101002",
      "amount": "500.00",
      "currency": "VND",
      "status": "failed",
      "success_time": 0,
      "utr": ""
    }
  }
}
```

> The fee is returned when creating the payout order and is not repeated in the query API; for reconciliation, use the `fee` returned at order creation and the merchant console's fund ledger.

### 4.5 Query Balance

`POST /api/open/balance/query`

Query the balance and frozen amount of the merchant that owns the current API Key by currency. Read-only API.

#### Request Parameters

| Parameter | Required | Type/Length | Description |
| --- | --- | --- | --- |
| `merchant_no` | Yes | String ≤64 | Merchant number, must match the merchant that owns the API Key |
| `currency` | Yes | String ≤16 | Currency code; must exist in the platform currency configuration (**disabled currencies can still be queried**, for historical reconciliation) |
| `timestamp` | Yes | String | 10-digit or 13-digit timestamp, within a 5-minute tolerance |
| `sign` | No | String | Signature; may also be placed in the `X-SIGN` request header |

#### Response Parameters (`data.result`)

| Field | Type | Description |
| --- | --- | --- |
| `merchant_no` | String | Merchant number |
| `mch_name` | String | Merchant name |
| `currency` | String | Currency (based on the code in platform configuration) |
| `balance` | String | Account balance, string with 4 decimal places |
| `freeze` | String | Frozen amount (includes amounts frozen for payout orders and withdrawals under review), string with 4 decimal places |

#### Response Example

```json
{
  "code": 200,
  "message": "success",
  "tm": 1788888888,
  "data": {
    "result": {
      "merchant_no": "100353972",
      "mch_name": "aaa",
      "currency": "VND",
      "balance": "99653.1183",
      "freeze": "1400.0000"
    }
  }
}
```

> Notes:
> - **Available balance = `balance` − `freeze`**; the platform does not return it separately.
> - If the merchant has no balance record for that currency yet, both `balance` and `freeze` return `"0.0000"` without error.
> - Balances are isolated by currency; querying another currency requires a separate call.

### 4.6 Replenishment

`POST /api/open/payment/replenish`

Submit the order number and UTR; the platform forwards the replenishment request to the upstream channel associated with the order. Only payment orders are supported; if the upstream channel does not support replenishment, an explicit unsupported message is returned.

#### Request Parameters

| Parameter | Required | Type/Length | Description |
| --- | --- | --- | --- |
| `merchant_no` | Yes | String ≤64 | Merchant number, must match the merchant that owns the API Key |
| `trade_no` | Conditionally required | String ≤64 | Merchant order number; provide either this or `platform_trace_no` |
| `platform_trace_no` | Conditionally required | String | Platform order number; provide either this or `trade_no` |
| `utr` | Yes | String | Payment UTR |
| `timestamp` | Yes | String | 10-digit or 13-digit timestamp, within a 5-minute tolerance |
| `sign` | No | String | Signature; may also be placed in the `X-SIGN` request header |

#### Request Example

```json
{
  "merchant_no": "100353972",
  "trade_no": "test20260101001",
  "utr": "635079115799",
  "timestamp": "1788888888",
  "sign": "..."
}
```

#### Response Parameters (`data.result`)

| Field | Type | Description |
| --- | --- | --- |
| `platform_trace_no` | String | Platform order number |
| `trade_no` | String | Merchant order number |
| `utr` | String | The submitted payment UTR |
| `replenished` | Boolean | Whether replenishment succeeded; always `true` on success |

#### Response Example

```json
{
  "code": 200,
  "message": "success",
  "tm": 1788888888,
  "data": {
    "result": {
      "platform_trace_no": "ORD202601011200001234",
      "trade_no": "test20260101001",
      "utr": "635079115799",
      "replenished": true
    }
  }
}
```

---

## 5. Order Status

| `status` | Meaning | Final State | Description |
| --- | --- | --- | --- |
| `pending` | Processing | No | Order created, waiting for user payment or channel processing |
| `success` | Success | Yes | Payment succeeded or payout succeeded; `success_time` has a value |
| `failed` | Failed | Yes | Payment failed/closed, or payout rejected by the channel |

- Status values are **lowercase English strings**; compare them as strings.
- The platform pushes asynchronous notifications to the merchant only after the order enters a final state (`success` / `failed`).
- Once an order succeeds, a later failure callback **will not** change the status back to failed; duplicate success callbacks will not credit the account again.

---

## 6. Merchant Asynchronous Notification (Callback)

After an order enters a final state, the platform actively pushes the result to the `notify_url` passed when placing the order (or the callback URL configured on the API Key).

### 6.1 Notification Request

| Item | Description |
| --- | --- |
| Method | `POST` |
| Content-Type | `application/json; charset=utf-8` |
| Request body | Single-level JSON object, **all field values are strings** |
| Connect/read timeout | 10 seconds each |
| Overall call timeout | 15 seconds |

### 6.2 Notification Message Fields

| Field | Type | Description |
| --- | --- | --- |
| `platform_trace_no` | String | Platform order number |
| `trade_no` | String | Merchant order number |
| `merchant_no` | String | Merchant number |
| `product_no` | String | Product number; empty string if none |
| `currency` | String | Currency |
| `amount` | String | Order amount, 2 decimal places |
| `order_time` | String | Order creation time, **second-level timestamp string** (note this differs from the number type in API responses) |
| `extra` | String | Pass-through parameter; empty string if not provided |
| `status` | String | `success` or `failed` |
| `utr` | String | Payment UTR; empty string `""` if the order has none; participates in signing when non-empty |
| `fee` | String | **Payout orders only**: fee, with trailing zeros removed |
| `msg` | String | **Payout orders only**: failure reason; empty string on success |
| `sign` | String | Signature |

Empty values are always returned as the empty string `""`, never `null`.

#### Payment Notification Example

```json
{
  "platform_trace_no": "ORD202601011200001234",
  "trade_no": "test20260101001",
  "merchant_no": "100353972",
  "product_no": "P1001",
  "currency": "VND",
  "amount": "100.00",
  "order_time": "1788888888",
  "extra": "uid=u1001",
  "status": "success",
  "utr": "635079115799",
  "sign": "B448A07126DD433C842531E6B3A38B26"
}
```

(The signature in this example is computed from the fields above using the rules in Section 2.3 and the example secret `testsecret123456`.)

#### Payout Notification Example

```json
{
  "platform_trace_no": "ORD202601011200005678",
  "trade_no": "test20260101002",
  "merchant_no": "100353972",
  "product_no": "PO1001",
  "currency": "VND",
  "amount": "500.00",
  "order_time": "1788888888",
  "extra": "uid=u1001",
  "status": "failed",
  "utr": "",
  "fee": "0.6",
  "msg": "bank account not found",
  "sign": "..."
}
```

### 6.3 Signature Verification

Exactly the same as the request signing rules:

1. Take all fields of the notification JSON and remove `sign`;
2. Remove empty values;
3. Sort by key name in ascending ASCII order and concatenate `k=v&k=v`;
4. Append directly the `apiSecret` of the API Key used when the order was placed;
5. Compute MD5, convert to uppercase, and compare with `sign` in the message **case-insensitively**.

After signature verification passes and `status` is a final state, perform idempotent processing by `platform_trace_no` (or `trade_no`).

### 6.4 Merchant Response Requirements

- The platform **only checks the HTTP status code**: returning **2xx (200–299)** is considered a successful notification; the response body is not validated (only logged).
- Non-2xx responses, timeouts, and connection failures are all treated as failures and retried according to the retry policy.
- Complete processing and respond within 15 seconds; if long processing is needed, it is recommended to persist the notification and respond first, then process asynchronously.

### 6.5 Retry Policy

| Attempt | Interval Since Last Send |
| --- | --- |
| 1st | Sent immediately after the order enters a final state |
| 2nd | 1 minute |
| 3rd | 5 minutes |
| 4th | 10 minutes |
| 5th | 30 minutes |

- 5 attempts in total; after the last attempt still fails, automatic retries stop, the notification record is marked as failed, and it can be manually resent from the order list in the merchant console.
- Failures that are **unrecoverable** due to invalid URL, non-existent order, deleted API Key, etc., stop retries immediately.
- If a notification record exists but the order has not yet reached a final state, the platform delays sending until the order enters a final state or the retry window expires.
- Retries send **a copy of the same message**; the same order may be notified multiple times, so be sure to implement idempotency by `platform_trace_no`.

---

## Appendix A: Summary of Error Messages and Error Codes

> The following messages are the actual text returned by the platform; `{...}` represents actual values. Messages include field names and specific values to help locate issues directly.

### A.1 Authentication and Signature (401)

| Message | Trigger Condition |
| --- | --- |
| `API Key is required` | The request header does not include `X-API-KEY` |
| `API Key is invalid` | `X-API-KEY` does not exist or has been deleted |
| `[{ip}] not in white ips, please add it` | Source IP is not in the API Key whitelist |
| `Request body is required` | Request body is empty or is not a valid JSON object |
| `Sign is required` | Neither the `X-SIGN` request header nor `sign` in the request body is present |
| `Sign is invalid` | Signature does not match the platform's computed result |
| `IP {ip} is not allowed to use the API` | The merchant account has an API IP whitelist configured and the current IP is not in it |
| `User does not exist or is disabled` | Failed to establish a call session (not called via API Key) |

### A.2 Common Parameters (400)

| Message | Trigger Condition |
| --- | --- |
| `Request parameters cannot be empty` | Request body is empty |
| `Unauthorized, please call with an API Key` | Session was not established via API Key |
| `This endpoint only supports API Key calls` | Open API called with a non-API-Key session |
| `Merchant {x} does not exist or is disabled` | The merchant that owns the API Key has been disabled or deleted |
| `Merchant {x} has no available settlement rule configured (current: {y}), cannot place order; please configure a settlement rule for this merchant in the merchant list first, available values: {options}` | The merchant has no available settlement rule configured and cannot place orders |
| `merchant_no is required` | `merchant_no` not provided |
| `merchant_no {x} does not match the merchant {y} bound to the API Key` | Another merchant's number was passed |
| `Invalid version: {x}, only v1 is supported` | `version` is not `v1` |
| `trade_no is required` | `trade_no` not provided |
| `trade_no length must not exceed 64 characters, current length is {n}` | `trade_no` is too long |
| `amount is required` | `amount` not provided |
| `Invalid amount: {x}, please use a format like 100.00` | Amount is not a valid number |
| `amount must be greater than 0, current: {x}` | Amount ≤ 0 |
| `amount only supports integers, current: {x}, please use a format like 100.00` | Payment amount has a fractional part (e.g., `100.5`) |
| `amount supports at most 2 decimal places, current: {x}` | Payout amount has more than 2 decimal places |
| `currency is required` | `currency` not provided |
| `currency code length must not exceed 16 characters, current length is {n}` | Currency code is too long |
| `Currency not found: {x}` | Currency code does not match platform configuration (case-sensitive) |
| `Currency {x} is disabled and unavailable` | Currency is disabled (validated by order-creation APIs) |
| `product_no length must not exceed 32 characters, current length is {n}` | `product_no` is too long |
| `product_no can only contain letters, digits, underscores and hyphens, current: {x}` | `product_no` contains invalid characters |
| `notify_url is required and the API Key used in this call has no depositCallbackUrl configured, please configure it in API Key settings before ordering` | `notify_url` not provided and the API Key has no deposit callback URL configured |
| `notify_url is required and the API Key used in this call has no payoutCallbackUrl configured, please configure it in API Key settings before ordering` | Same as above, payout scenario |
| `notify_url length must not exceed 512 characters, current length is {n}` | Merchant-provided `notify_url` is too long |
| `notify_url must start with http:// or https://, current: {x}` | Scheme is not http/https |
| `Invalid notify_url: {x}` | URL cannot be parsed or has no host |
| `return_url length must not exceed 512 characters, current length is {n}` | `return_url` is too long |
| `return_url must start with http:// or https://, current: {x}` | Same as above |
| `Invalid return_url: {x}` | `return_url` cannot be parsed or has no host |
| `extra length must not exceed 255 characters, current length is {n}` | `extra` is too long |
| `member_name is required` | `member_name` not provided |
| `member_name length must not exceed 64 characters, current length is {n}` | `member_name` is too long |
| `identity_no length must not exceed 64 characters, current length is {n}` | `identity_no` is too long |
| `timestamp is required` | `timestamp` not provided |
| `Invalid timestamp: {x}, please pass a 10-digit (seconds) or 13-digit (milliseconds) timestamp` | Timestamp has the wrong number of digits |
| `Timestamp expired: {x}, differs from server time by {n} seconds, allowed tolerance is 5 minutes` | Differs from server time by more than 5 minutes |

> When `notify_url` is omitted and the URL configured on the API Key is used, the field name in validation failure messages changes to `API Key configured depositCallbackUrl` / `API Key configured payoutCallbackUrl`, and the length limit is **255** (database column width); the message is then `{label} length must not exceed 255 characters, current length is {n}`.
>
> In the payout scenario, `payment` in the above messages changes to `payout` accordingly.

### A.3 Payout-Specific Parameters (400)

| Message | Trigger Condition |
| --- | --- |
| `account is required` | `account` not provided |
| `account length must not exceed 64 characters, current length is {n}` | `account` is too long |
| `account_type is required, currently only Bank (bank account) is supported` | `account_type` not provided |
| `Invalid account_type: {x}, currently only Bank (bank account) is supported` | `account_type` is not `Bank` |
| `payee is required` | `payee` not provided |
| `payee length must not exceed 128 characters, current length is {n}` | `payee` is too long |
| `bank is required when account_type is Bank` | `account_type=Bank` but `bank` not provided |
| `bank length must not exceed 128 characters, current length is {n}` | `bank` is too long |
| `bank_branch length must not exceed 128 characters, current length is {n}` | `bank_branch` is too long |
| `bank_code is required for currency VND, please contact operations to get the bank code` | Currency is VND but `bank_code` not provided |
| `bank_code length must not exceed 32 characters, current length is {n}` | `bank_code` is too long |
| `remark length must not exceed 255 characters, current length is {n}` | `remark` is too long |

### A.4 Order-Creation Business Validation (400)

| Message | Trigger Condition |
| --- | --- |
| `Duplicate trade_no {x}, existing platform order is {y}, status: {z}; please use a different trade_no to place a new order` | Duplicate `trade_no` (shared by payment and payout) |
| `Failed to generate platform order number, please try again later` | Multiple platform order number collisions; simply retry |
| `product_no {x} not found, please check the product number` | A non-existent product was specified |
| `product_no {x} is a payout product, cannot be used for payment business` | A payout product was used for a payment order |
| `product_no {x} is a payment product, cannot be used for payout business` | A payment product was used for a payout order |
| `product_no {x} is disabled and unavailable` | Product is disabled |
| `product_no {x} currency is {a}, which does not match requested currency {b}` | Product currency does not match the requested currency |
| `Merchant {m} has no fee rate configured for product {产品名}({产品编号}), please contact administrator` | The merchant has not been enabled for this product's fee rate |
| `Product {产品名}({产品编号}) has no available payment channel (payment channel disabled or payment range does not cover amount {amt}), please contact administrator` | No available channel under the product, or the amount is outside the channel range |
| `Currency {x} has no available payment product configured, please contact administrator` | No available product for the currency (`payout product` for payout) |
| `Merchant {m} has no payment product configured under currency {c}; cannot match without product_no, please contact administrator` | No product specified and the merchant has no available product configured under the currency |
| `{reason}` (e.g., `997:param wrong invalid ifsc`) | Channel explicitly returned a failure: only the error code and error message are returned, in the format `<error code>:<error message>`; channel name, platform order number, raw message, etc. are only written to logs. The order has been set to `failed` |
| `{err}` | Channel call threw an exception; the exception reason is returned; channel name and platform order number are only written to logs. The order has been set to `failed` |
| `{err}` (payout scenario) | Same as above, payout scenario; also unfreezes the balance frozen at order creation |
| `Merchant {m} insufficient balance: currency {c} current balance {b}, frozen {f}, available {av}, this payout requires freezing {need} (payout amount {a} + fee {fee})` | Insufficient available balance for payout; the order has been set to failed |
| `Payout order {no} freeze amount must be greater than 0, current: {x}` | Abnormal payout freeze amount |
| `Payout balance freeze failed: {err}` | Failed to freeze payout balance |

> When a channel call fails, the order has already been set to `failed`. After receiving such an error, use the query API to confirm the final status; do not retry directly with the same `trade_no` (it will return `Duplicate trade_no`).

### A.5 Query Business Validation (400)

| Message | Trigger Condition |
| --- | --- |
| `Order not found: merchant {m} has no order with trade_no {no}` | No order with this order number found under the merchant |
| `Order {no} is a payout order, cannot be queried through payment query API` | Payout order queried via the payment query API |
| `Order {no} is a payment order, cannot be queried through payout query API` | Payment order queried via the payout query API |
| `currency {x} does not match order {no} currency {y}` | Query currency does not match the order currency |
| `Currency not found: {x}` | Currency not in configuration during balance query |

### A.6 Replenishment Business Validation (400)

| Message | Trigger Condition |
| --- | --- |
| `utr is required` | `utr` not provided |
| `trade_no or platform_trace_no is required` | Neither `trade_no` nor `platform_trace_no` provided |
| `Order not found: merchant {m} has no order {no}` | Order not found under the merchant |
| `Order {no} is a payout order, replenishment is only supported for payment orders` | Replenishment called on a payout order |
| `Order {no} has no channel information` | Order has no associated channel |
| `Channel {name} does not support replenishment` | Upstream channel does not implement replenishment |
| `MoclickPay order not found` | Upstream returned order not found |
| `MoclickPay utr has already been used` | Upstream returned UTR already used |
| `MoclickPay order has not been paid` | Upstream returned order not paid |
| `MoclickPay payment amount does not match order amount` | Upstream returned amount mismatch |
| `MoclickPay replenishment failed, status: {status}` | Upstream returned another replenishment failure status |

### A.7 System and Framework Exceptions

| code | Message | Trigger Condition |
| --- | --- | --- |
| 400 | `Invalid request body, please pass valid JSON` | Request body JSON syntax error |
| 400 | `Data already exists` | Concurrent insert triggered the unique index (usually concurrent submission of the same `trade_no`) |
| 400 | `error` | Internal state exception |
| 500 | `System busy, please try again later` | Unexpected internal exception |

---

## Appendix B: Integration Self-Check Checklist

**Signature-related**

- [ ] All fields are passed as strings (especially `amount` and `timestamp`), not JSON numbers.
- [ ] The string to sign is sorted by key name in **ascending ASCII order**, with **no** trailing `&`.
- [ ] `apiSecret` is appended directly at the end with no separator in between.
- [ ] MD5 uses UTF-8 and outputs uppercase; comparison is case-insensitive.
- [ ] Custom fields added to the request body also participate in signing.
- [ ] There are no extra spaces around values (signing uses the original value while business validation trims whitespace; a mismatch will cause signature verification failure).

**Authentication-related**

- [ ] The request header includes `X-API-KEY`.
- [ ] The egress IP has been added to the API Key's `whiteIp` (comma-separated, no spaces).
- [ ] `merchant_no` exactly matches the merchant that owns the API Key.

**Order-creation-related**

- [ ] Payment `amount` is an integer; payout `amount` has at most 2 decimal places.
- [ ] `currency` case matches the backend currency configuration, and the currency is enabled.
- [ ] `trade_no` has not been used under the same merchant (including payout orders).
- [ ] When `notify_url` is not provided, the corresponding callback URL is configured on the API Key.
- [ ] `timestamp` uses the current time (10-digit seconds or 13-digit milliseconds).

**Notification-related**

- [ ] `notify_url` is publicly accessible, returns HTTP 2xx, and responds within 15 seconds.
- [ ] Idempotency is implemented by `platform_trace_no` (the platform retries, so the same order may receive multiple notifications).
- [ ] All values in the notification message are strings, and `order_time` is a second-level timestamp string.
- [ ] Verify the signature before processing business logic; discard notifications that fail verification and log them.

**Fallback**

- [ ] When order creation times out or returns `500`, first confirm the order via the query API before deciding whether to retry.
- [ ] If no notification is received for a long time, actively call the query API to pull the final state.
