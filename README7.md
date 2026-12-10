# PayPal 开放接口文档

本文档面向对接商家，说明平台开放接口的接入方式、签名规则、防重放要求、返回结构与各接口的字段定义。

- 接口版本：`v1`
- 请求方式：全部为 `POST`，`Content-Type: application/json`
- 基础路径：`/api/open`
- 响应结构：统一为 `code` / `message` / `tm` / `data`，业务数据在 `data.result` 中
- **重点：签名算法与防重放规则见第 2、3 节，签名不通过是接入初期最常见的问题**

---

## 目录

1. [接入准备](#1-接入准备)
2. [签名规则](#2-签名规则)
3. [防重放与重试](#3-防重放与重试)
4. [统一响应结构](#4-统一响应结构)
5. [接口总览](#5-接口总览)
6. [创建支付订单](#6-创建支付订单)
7. [查询支付订单](#7-查询支付订单)
8. [创建订阅订单](#8-创建订阅订单)
9. [查询订阅订单](#9-查询订阅订单)
10. [取消订阅](#10-取消订阅)
11. [Vault 订阅](#11-vault-订阅)
12. [查询余额](#12-查询余额)
13. [异步通知](#13-异步通知)
14. [状态枚举与格式约定](#14-状态枚举与格式约定)
15. [常见问题排查](#15-常见问题排查)

---

## 1. 接入准备

平台为每个商户分配以下参数，请妥善保管，**apiSecret 只用于本地签名，不要在客户端（App/浏览器）中暴露**。

| 参数 | 说明 |
|------|------|
| `merchant_no` | 商户编号，即商户的 `userID`，所有接口都必须传，且必须与 API Key 所属商户一致 |
| `X-API-KEY` | 调用凭据，放在请求头中 |
| `apiSecret` | 签名密钥，只用于计算签名，不随请求传输 |
| IP 白名单 | 在平台后台的 API Key 上配置，支持 IPv4/IPv6 地址与网段（如 `1.2.3.4`、`10.0.0.0/8`、`2606:4700::/32`），多个用英文逗号分隔 |
| 代收回调地址 | 在 API Key 上配置；创建支付订单或订阅订单未传 `notify_url` 时，平台使用该地址通知商户 |

### 1.1 调用来源限制

开放接口只接受**公网地址**发起的调用，请务必注意：

- 商户服务器需要以公网出口 IP 调用平台接口，平台不接受来自内网/局域网地址的请求（返回 `401`）。
- 若商户服务器位于 NAT/反向代理之后，请确认平台侧能看到的是公网出口 IP，并把它加入 IP 白名单。
- IP 白名单留空或配置为 `*` 表示不限制来源 IP；配置了具体地址后，不在名单内的请求会被拒绝。

### 1.2 频率限制

- 按来源 IP 限流：令牌桶容量 500，每秒补充 100 个令牌，即允许短时突发，长期平均不超过 **100 次/秒**。
- 超限时返回 **HTTP 429**，响应体是纯文本 `Too many requests, please slow down.`（不是 JSON），请做退避重试。

---

## 2. 签名规则

所有接口都必须签名。签名算法为 **HMAC-SHA256**：把拼好的待签串当作待签名消息，**apiSecret 当作 HMAC 密钥**，结果输出 **64 位大写十六进制**。

> **与旧版算法的差异：** 旧版是「待签串末尾追加 apiSecret 后取 MD5」，输出 32 位大写十六进制。新版改为 HMAC-SHA256：
> 待签串**不再追加 apiSecret**，apiSecret 只作为密钥，签名长度变为 **64 位**。升级时只需替换加密这一段，参数筛选、排序与拼接规则完全不变。
> 平台只认 HMAC-SHA256，继续用旧算法会返回 `Sign is invalid`。

### 2.1 计算步骤

1. 取请求体中的**全部参数**，剔除 `sign` 与 `sign_type`（平台不使用 `sign_type`，传了也不参与签名）。
2. 剔除值为 `null`、空串、纯空白的参数（`"0"`、`"0.00"` 这类值不剔除）。
3. 参数名按 **ASCII 字典序升序**排列（参数名均为英文小写加下划线）。
4. 拼接成 `k1=v1&k2=v2&...` 的形式，**不做 URL 编码**，参数之间用 `&` 连接。**这个拼接结果后面不再追加 apiSecret。**
5. 以 **apiSecret 为密钥**，对上一步的字符串按 UTF-8 做 **HMAC-SHA256**。
6. 输出 **64 位大写十六进制**。

### 2.2 传递方式

签名可以放在请求体的 `sign` 字段中（本文档示例均用这种方式），也可以放在请求头 `X-SIGN` 中：

- 两者都传时，以请求头 `X-SIGN` 为准。
- 平台在校验时忽略大小写，但请统一使用大写。

> 签名只覆盖**请求体参数**，不包含 URL、请求头中的 `X-API-KEY` 等。因此修改请求体任何一个字段都必须重新签名。

### 2.3 完整算例

请求体（创建支付订单）：

```json
{
  "merchant_no": "M10001",
  "trade_no": "PO20261106001",
  "amount": "100.00",
  "currency": "USD",
  "notify_url": "https://merchant.example.com/paypal/notify",
  "member_name": "user_8899",
  "timestamp": "1762339200"
}
```

假设 apiSecret 为 `sk_live_5f3b9c2d7e1a4b6f`（示例值）：

```text
# 第 1~3 步：剔除 sign/sign_type、剔除空值、按键名升序
amount=100.00
currency=USD
member_name=user_8899
merchant_no=M10001
notify_url=https://merchant.example.com/paypal/notify
timestamp=1762339200
trade_no=PO20261106001

# 第 4 步：用 & 连接, 不再追加 apiSecret
amount=100.00&currency=USD&member_name=user_8899&merchant_no=M10001&notify_url=https://merchant.example.com/paypal/notify&timestamp=1762339200&trade_no=PO20261106001

# 第 5~6 步：以 apiSecret 为密钥做 HMAC-SHA256, 输出大写十六进制
3AB150E0DD64EEF788F99C6E4D17F180E7DB7E2A9B76D95CB190ACB4E97F388E
```

最终请求体为：

```json
{
  "merchant_no": "M10001",
  "trade_no": "PO20261106001",
  "amount": "100.00",
  "currency": "USD",
  "notify_url": "https://merchant.example.com/paypal/notify",
  "member_name": "user_8899",
  "timestamp": "1762339200",
  "sign": "3AB150E0DD64EEF788F99C6E4D17F180E7DB7E2A9B76D95CB190ACB4E97F388E"
}
```

### 2.4 各语言示例

**Java**

```java
public static String sign(Map<String, String> params, String apiSecret) throws Exception {
    Map<String, String> sorted = new TreeMap<>();
    for (Map.Entry<String, String> e : params.entrySet()) {
        String key = e.getKey();
        String value = e.getValue();
        if ("sign".equals(key) || "sign_type".equals(key)) {
            continue;
        }
        if (value == null || value.trim().isEmpty()) {
            continue;
        }
        sorted.put(key, value);
    }
    StringBuilder sb = new StringBuilder();
    for (Map.Entry<String, String> e : sorted.entrySet()) {
        if (sb.length() > 0) {
            sb.append('&');
        }
        sb.append(e.getKey()).append('=').append(e.getValue());
    }
    Mac mac = Mac.getInstance("HmacSHA256");
    mac.init(new SecretKeySpec(apiSecret.getBytes(StandardCharsets.UTF_8), "HmacSHA256"));
    byte[] digest = mac.doFinal(sb.toString().getBytes(StandardCharsets.UTF_8));
    StringBuilder hex = new StringBuilder();
    for (byte b : digest) {
        hex.append(String.format("%02X", b));
    }
    return hex.toString();
}
```

**PHP**

```php
function paypalSign(array $params, string $apiSecret): string
{
    unset($params['sign'], $params['sign_type']);
    ksort($params, SORT_STRING);
    $pairs = [];
    foreach ($params as $key => $value) {
        if ($value === null || trim((string)$value) === '') {
            continue;
        }
        $pairs[] = $key . '=' . $value;
    }
    return strtoupper(hash_hmac('sha256', implode('&', $pairs), $apiSecret));
}
```

**Python 3**

```python
import hashlib
import hmac

def paypal_sign(params: dict, api_secret: str) -> str:
    items = sorted(
        (k, v) for k, v in params.items()
        if k not in ('sign', 'sign_type') and v is not None and str(v).strip() != ''
    )
    raw = '&'.join(f'{k}={v}' for k, v in items)
    return hmac.new(api_secret.encode('utf-8'), raw.encode('utf-8'), hashlib.sha256).hexdigest().upper()
```

**Node.js**

```javascript
const crypto = require('crypto')

function paypalSign(params, apiSecret) {
  const raw = Object.keys(params)
    .filter(k => k !== 'sign' && k !== 'sign_type')
    .filter(k => params[k] !== null && params[k] !== undefined && String(params[k]).trim() !== '')
    .sort()
    .map(k => `${k}=${params[k]}`)
    .join('&')
  return crypto.createHmac('sha256', apiSecret).update(raw, 'utf8').digest('hex').toUpperCase()
}
```

### 2.5 签名常见错误

| 现象 | 原因 |
|------|------|
| 签名不通过 | 对拼接结果做了 URL 编码（如把 `://` 编码成 `%3A%2F%2F`），平台不编码 |
| 签名不通过 | 把值为空串的参数也拼进了待签串（平台会跳过空值与纯空白值） |
| 签名不通过 | 参数名大小写、拼写与文档不一致，或漏掉了某个字段 |
| 签名不通过 | apiSecret 前后有多余空格，或用了错误的 API Key 对应的 apiSecret |
| 签名不通过 | 传输时未以字符串传参（例如金额传成数字 `100`），导致参与签名的字符串与平台解析出的不同 |
| 签名不通过 | 把 apiSecret 拼到了待签串末尾（新版算法是 HMAC，apiSecret 只作为密钥，不拼进待签串） |
| 签名不通过 | 用 MD5、HMAC-MD5 或 SHA256 等其它算法（平台为 **HMAC-SHA256**，输出 64 位大写十六进制） |

> **建议：** 所有参数一律按**字符串**传递，尤其是金额与时间戳，避免不同语言对数字序列化格式的差异导致签名对不上。

---

## 3. 防重放与重试

- 平台按签名做一次性去重：**同一个 `sign` 在 10 分钟内只能使用一次**。
- 命中重复时返回 `401`，`message` 为 `Duplicate request, please regenerate timestamp and sign`。
- 去重键是签名本身，且**签名校验一通过就占用该键**：即使这次请求随后因为参数错误返回 `400`，同一个签名也不能再用第二次。
- 因此**任何重试都必须重新生成 `timestamp` 并重新签名**，不能把上一次的请求原样再发一次。
- 网络超时后的重试同理：原样重发会命中去重，重新签名后重发则会正常执行。若上一次其实已经成功，用相同 `trade_no` 再次下单会返回 `400` 提示订单号已存在，不会重复下单（见 [3.2](#32-幂等)），请改用[查询接口](#7-查询支付订单)确认结果。

### 3.1 时间戳

- `timestamp` 为必传参数，支持 **10 位（秒）** 或 **13 位（毫秒）** 时间戳。
- **平台强制校验时间戳**：与平台服务器时间偏差超过 **5 分钟** 的请求直接拒绝，返回 `400`，`message` 为
  `时间戳 timestamp 已过期: ..., 与服务器时间相差 N 秒, 允许误差5分钟`。格式不对（不是 10 位或 13 位数字）返回
  `时间戳 timestamp 不正确: ..., 请传10位(秒)或13位(毫秒)时间戳`，缺失返回 `时间戳 timestamp 不能为空`。
- 平台返回的 `tm` 是服务器时间戳（秒），可用于校准本地时间。

### 3.2 幂等

- 创建支付订单：`trade_no` 在同一商户下**唯一**，一旦下过单就**不能重复使用**。重复下单返回 `400`，错误信息为 `商户订单号 xxx 已存在, 请勿重复下单`；不会重复扣款，也**不会返回原订单信息**，需要原订单请调用[查询支付订单](#7-查询支付订单)。
- 创建订阅订单：规则相同，重复下单同样返回 `400` 重复提示，不会创建新订阅。
- 创建 Vault 订阅：规则相同，重复下单返回 `400 商户订单号 xxx 已存在, 请勿重复下单`。
- 支付订单、订阅订单、Vault 订阅是**三个独立的订单体系**，**同一个 `trade_no` 不能跨体系使用**，请按业务分别编号。
- 同一 `trade_no` 的两个请求**同时到达**时，后到的请求会等待前一个处理完（最多 5 秒）再判定；等待超时返回 `商户订单号 xxx 正在处理中, 请勿重复提交`，稍后用相同 `trade_no` 重试会得到「已存在」的提示，不会重复扣款。
- 查询类接口天然幂等，可放心重试。

---

## 4. 统一响应结构

```json
{
  "code": 200,
  "message": "success",
  "tm": 1762339201,
  "data": {
    "result": {}
  }
}
```

| 字段 | 类型 | 说明 |
|------|------|------|
| `code` | int | 业务状态码，**成功为 200** |
| `message` | string | 成功为 `success`；失败为具体原因 |
| `tm` | long | 平台服务器时间戳（**秒**） |
| `data` | object | 成功时为 `{"result": {...}}`；失败时为 `null` |

### 4.1 业务状态码

| code | 含义 | 说明 |
|------|------|------|
| `200` | 成功 | 业务数据在 `data.result` 中 |
| `400` | 参数或业务校验失败 | 例如金额格式不对、订单不存在；`message` 为英文具体原因 |
| `401` | 鉴权失败 | API Key 无效、IP 不在白名单、签名错误、重复请求等；`message` 为英文原因（HTTP 403 场景见 4.3） |
| `500` | 系统异常 | 平台内部异常，或请求体不是合法 JSON；请稍后用新的时间戳重试 |

> **重要：** 除限流（HTTP 429）、无法识别客户端 IP（HTTP 403）与请求体解析失败（HTTP 500）外，**所有失败响应的 HTTP 状态码都是 200**，业务结果以响应体中的 `code` 为准。请不要只判断 HTTP 状态码。

### 4.2 失败响应示例

```json
{
  "code": 401,
  "message": "Sign is invalid",
  "tm": 1762339201,
  "data": null
}
```

```json
{
  "code": 400,
  "message": "amount supports at most 2 decimal places, got 100.001",
  "tm": 1762339201,
  "data": null
}
```

```json
{
  "code": 500,
  "message": "System busy, please try again later",
  "tm": 1762339201,
  "data": null
}
```

### 4.3 非 200 的 HTTP 状态

绝大多数失败响应的 HTTP 状态仍是 `200`，只有下面三种例外：

| HTTP 状态 | Content-Type | 响应体 | 触发条件 |
|-----------|--------------|--------|----------|
| `429` | `text/plain` | `Too many requests, please slow down.`（**纯文本，不是 JSON**） | 单 IP 调用频率超过限流阈值 |
| `403` | `application/json` | 标准 JSON 结构，`code` 为 `401`（见下方示例） | 无法识别客户端真实 IP |
| `500` | `application/json` | `code` 为 `500`，`message` 为 `System busy, please try again later` | 请求体不是合法的 JSON 对象（解析失败时报错，见下方说明） |

HTTP `403` 的响应体仍是标准 JSON，只是 `code` 为 `401`、`message` 为英文：

```json
{
  "code": 401,
  "message": "Cannot determine the real client IP: the request was forwarded by a proxy without the client address",
  "tm": 1762339201,
  "data": null
}
```

> **排查提示：** 该状态表示请求确实经过了代理或 Cloudflare，但转发头里没有真实客户端地址。平台此时无法做 IP 白名单与风控，只能直接拒绝。请让代理把真实客户端地址写入 `X-Forwarded-For`（Cloudflare 会带 `CF-Connecting-IP`，需要由受信代理转写），并确认平台侧配置了对应的受信代理网段。

请求体解析失败（不是合法 JSON，例如少了引号、多了尾逗号）时返回 HTTP `500`，响应体形如：

```json
{
  "code": 500,
  "message": "Request body is not valid JSON",
  "traceId": "b3f1c2d4e5a6478f9c0d1e2f3a4b5c6d"
}
```

> 这不是平台内部故障，而是请求体在进入业务逻辑前就解析失败。请务必用 JSON 校验工具确认请求体合法，并且 `Content-Type: application/json`；报错时把 `traceId` 提供给平台可快速定位。

### 4.4 鉴权失败原因对照（code=401）

| message | 原因 |
|---------|------|
| `API Key is required` | 缺少请求头 `X-API-KEY` |
| `API Key is invalid` | `X-API-KEY` 不存在或已失效 |
| `[x.x.x.x] not in white ips, please add it` | 调用来源 IP 不在白名单内 |
| `Client IP [x.x.x.x] is a private or LAN address, access denied` | 调用来源是内网/局域网地址 |
| `Request body is required` | 请求体为空（或请求体是 JSON `null`）；请求体不是合法 JSON 会返回 HTTP `500`，见 [4.3](#43-非-200-的-http-状态) |
| `Sign is required` | 请求体 `sign` 与请求头 `X-SIGN` 都没有传 |
| `Sign is invalid` | 签名计算错误（见 [2.5](#25-签名常见错误)） |
| `Duplicate request, please regenerate timestamp and sign` | 同一签名重复提交（见第 3 节） |

---

## 5. 接口总览

| 接口 | 路径 | 说明 |
|------|------|------|
| 创建支付订单 | `POST /api/open/pay/order` | 生成收银台地址，引导用户完成 PayPal 支付 |
| 查询支付订单 | `POST /api/open/pay/order/query` | 按平台订单号或商户订单号查询 |
| 创建订阅订单 | `POST /api/open/pay/subscription` | 返回订阅确认页 `subscribe_url`（推荐）与 PayPal 直连链接 `approve_url` |
| 查询订阅订单 | `POST /api/open/pay/subscription/query` | 查询订阅详情与状态 |
| 取消订阅 | `POST /api/open/pay/subscription/cancel` | 取消已成功订阅的订阅（仅 `ACTIVE`、`SUSPENDED` 可取消） |
| 创建 Vault 订阅 | `POST /api/open/pay/vault/subscription` | 保存付款方式并由平台按期扣款的另一套订阅 |
| 查询 Vault 订阅 | `POST /api/open/pay/vault/subscription/query` | 查询扣款进度、下次扣款时间与状态 |
| 取消 Vault 订阅 | `POST /api/open/pay/vault/subscription/cancel` | 停止后续扣款，已保存的付款方式保留 |
| 查询余额 | `POST /api/open/balance/query` | 查询指定币种的余额与冻结金额 |

所有接口均需要 `X-API-KEY` 请求头与签名。请求示例中的 `{平台域名}` 请替换为平台分配的实际地址。

---

## 6. 创建支付订单

`POST /api/open/pay/order`

### 6.1 请求参数

| 字段 | 类型 | 必填 | 约束 | 说明 |
|------|------|------|------|------|
| `merchant_no` | string | 是 | 必须与 API Key 所属商户一致 | 商户编号 |
| `trade_no` | string | 是 | ≤64 字符 | 商户订单号，同一商户下唯一，幂等键 |
| `amount` | string | 是 | >0，最多 2 位小数 | 订单金额，如 `"100.00"` |
| `currency` | string | 是 | ≤16 字符，必须是已启用币种 | 交易币种，如 `USD`、`VND` |
| `product_no` | string | 否 | ≤32 字符，仅字母/数字/下划线/中划线 | 支付产品编号；不传时平台按币种与金额自动匹配 |
| `notify_url` | string | 否 | ≤255 字符，`http://` 或 `https://` 开头 | 异步通知地址；不传时使用 API Key 上配置的代收回调地址，两者都没有会报错 |
| `return_url` | string | 否 | ≤512 字符，`http://` 或 `https://` 开头 | 支付完成后的页面跳转地址 |
| `extra` | string | 否 | ≤255 字符 | 商户透传参数，通知时原样带回 |
| `version` | string | 否 | 不传按 `v1` 处理 | 接口版本，目前只支持 `v1` |
| `member_name` | string | 否 | ≤64 字符 | 用户唯一标识，如用户 ID |
| `identity_no` | string | 否 | ≤64 字符 | 用户证件号 |
| `timestamp` | string | 是 | 10 位或 13 位数字 | 时间戳 |
| `sign` | string | 是 | — | 签名，见第 2 节 |

### 6.2 请求示例

```json
{
  "merchant_no": "M10001",
  "trade_no": "PO20261106001",
  "amount": "100.00",
  "currency": "USD",
  "product_no": "PP_USD_001",
  "notify_url": "https://merchant.example.com/paypal/notify",
  "return_url": "https://merchant.example.com/paypal/return",
  "extra": "order-extra-001",
  "member_name": "user_8899",
  "identity_no": "110101199001011234",
  "version": "v1",
  "timestamp": "1762339200",
  "sign": "BE373535C8711C1929105D907FE0E4E2C6F69F67516B82ACDC4BF670296371B9"
}
```

> 上例签名对应**上面这个完整的请求体**（比 [2.3](#23-完整算例) 的示例多了 `product_no`、`return_url`、`extra`、`identity_no`、`version`，所以数值不同）。签名必须覆盖请求体里的每一个字段，少算或多算一个字段都会返回 `Sign is invalid`。

### 6.3 响应参数（`data.result`）

| 字段 | 类型 | 说明 |
|------|------|------|
| `platform_trace_no` | string | 平台订单号 |
| `trade_no` | string | 商户订单号，原样返回 |
| `merchant_no` | string | 商户编号 |
| `product_no` | string | 实际使用的产品编号 |
| `currency` | string | 交易币种 |
| `amount` | string | 交易金额，两位小数 |
| `order_time` | long | 下单时间，秒级时间戳 |
| `url` | string | **平台收银台地址**，请引导用户在浏览器中打开，由收银台跳转 PayPal 完成支付 |
| `status` | string | 订单状态：`pending`（待支付）/ `success` / `failed` |

### 6.4 响应示例

```json
{
  "code": 200,
  "message": "success",
  "tm": 1762339201,
  "data": {
    "result": {
      "platform_trace_no": "20261106120000001234",
      "trade_no": "PO20261106001",
      "merchant_no": "M10001",
      "product_no": "PP_USD_001",
      "currency": "USD",
      "amount": "100.00",
      "order_time": 1762339201,
      "url": "https://pay.example.com/pay/20261106120000001234",
      "status": "pending"
    }
  }
}
```

### 6.5 注意事项

- 返回的 `url` 是平台收银台地址，**不是** PayPal 的支付地址，请直接让用户访问。
- 下单成功只代表订单已受理，最终支付结果以**异步通知**或查询接口为准。
- 用户可以在 PayPal 完成付款，但**不要在本地自行把订单置为成功**：平台会以 PayPal 的真实扣款状态为准。若用户付完款后关闭了页面、没有回到收银台，平台会在约 10 分钟内自动查询 PayPal 并补单；若用户一直未完成付款，订单在 72 小时后自动关闭为 `failed`，并推送失败通知。
- 重复提交相同 `trade_no` 时返回 `400` 与 `商户订单号 xxx 已存在, 请勿重复下单`，不会生成新订单；需要原订单请改用查询接口。

---

## 7. 查询支付订单

`POST /api/open/pay/order/query`

### 7.1 请求参数

| 字段 | 类型 | 必填 | 约束 | 说明 |
|------|------|------|------|------|
| `merchant_no` | string | 是 | 必须与 API Key 所属商户一致 | 商户编号 |
| `platform_trace_no` | string | 否 | ≤64 字符 | 平台订单号，下单接口返回 |
| `trade_no` | string | 否 | ≤64 字符 | 商户订单号 |
| `timestamp` | string | 是 | 10 位或 13 位数字 | 时间戳 |
| `sign` | string | 是 | — | 签名 |

`platform_trace_no` 与 `trade_no` **至少传一个**；两个都传时按 `platform_trace_no` 查询，并核对 `trade_no` 是否一致。

### 7.2 请求示例

```json
{
  "merchant_no": "M10001",
  "platform_trace_no": "20261106120000001234",
  "timestamp": "1762339300",
  "sign": "48E23336210747B036B8AE064650596530BDBA9D1348A18A63EDF63CCD786C4E"
}
```

> 上例签名为对 `merchant_no=M10001&platform_trace_no=20261106120000001234&timestamp=1762339300` 做 HMAC-SHA256（apiSecret 为密钥）后的大写十六进制。

### 7.3 响应参数（`data.result`）

| 字段 | 类型 | 说明 |
|------|------|------|
| `platform_trace_no` | string | 平台订单号 |
| `trade_no` | string | 商户订单号 |
| `merchant_no` | string | 商户编号 |
| `product_no` | string | 产品编号 |
| `product_name` | string | 产品名称 |
| `currency` | string | 交易币种 |
| `amount` | string | 订单金额，两位小数 |
| `fee` | string | 手续费，最多四位小数并去掉末尾 0 |
| `status` | string | 订单状态：`pending` / `success` / `failed` |
| `order_time` | long | 下单时间，秒级时间戳 |
| `pay_time` | long | 支付时间，秒级时间戳；未支付时为 `null` |

### 7.4 响应示例

```json
{
  "code": 200,
  "message": "success",
  "tm": 1762339301,
  "data": {
    "result": {
      "platform_trace_no": "20261106120000001234",
      "trade_no": "PO20261106001",
      "merchant_no": "M10001",
      "product_no": "PP_USD_001",
      "product_name": "PayPal 代收 USD",
      "currency": "USD",
      "amount": "100.00",
      "fee": "3.5",
      "status": "success",
      "order_time": 1762339201,
      "pay_time": 1762339260
    }
  }
}
```

### 7.5 注意事项

- 只能查询当前 API Key 所属商户名下的订单。
- 订单不存在与订单不属于当前商户返回**相同**的提示 `订单不存在: xxx`，这是安全设计，不是接口异常。

---

## 8. 创建订阅订单

`POST /api/open/pay/subscription`

### 8.1 请求参数

| 字段 | 类型 | 必填 | 约束 | 说明 |
|------|------|------|------|------|
| `merchant_no` | string | 是 | 必须与 API Key 所属商户一致 | 商户编号 |
| `trade_no` | string | 是 | ≤64 字符 | 商户订阅订单号，同一商户下唯一，幂等键 |
| `product_no` | string | 是 | ≤32 字符，仅字母/数字/下划线/中划线 | 订阅产品编号 |
| `quantity` | int | 否 | 1~100000，默认 1 | 购买数量；仅按量/阶梯定价的产品生效，固定价产品忽略 |
| `return_url` | string | 否 | ≤512 字符，`http://` 或 `https://` 开头 | 用户在 PayPal 确认订阅后的跳转地址；不传时使用平台默认订阅结果页 |
| `cancel_url` | string | 否 | ≤512 字符，`http://` 或 `https://` 开头 | 用户取消订阅后的跳转地址；不传时使用平台默认订阅结果页 |
| `notify_url` | string | 否 | ≤512 字符，`http://` 或 `https://` 开头 | 订阅异步通知地址；不传时使用 API Key 上配置的代收回调地址，见 [8.6](#86-订阅异步通知) |
| `extra` | string | 否 | ≤255 字符 | 商户透传参数 |
| `version` | string | 否 | 不传按 `v1` 处理 | 接口版本，目前只支持 `v1` |
| `member_name` | string | 否 | ≤64 字符 | 用户唯一标识 |
| `identity_no` | string | 否 | ≤64 字符 | 用户证件号 |
| `timestamp` | string | 是 | 10 位或 13 位数字 | 时间戳 |
| `sign` | string | 是 | — | 签名 |

> **每期金额、币种、订阅周期与总期数都由订阅产品配置决定，下单时不能修改。**
> 按量（QUANTITY）、按量阶梯（VOLUME）、阶梯累计（TIERED）三种定价模型的产品，每期金额 = 产品定价规则 × `quantity`。
> 请先与平台确认订阅产品编号与定价模型。
>
> **开启了 Vault 的套餐不能在本接口下单**，会返回 `400 套餐 xxx 仅支持 Vault 订阅接口, 请使用 /api/open/pay/vault/subscription`。

### 8.2 请求示例

```json
{
  "merchant_no": "M10001",
  "trade_no": "SUB20261106001",
  "product_no": "SUB_USD_MONTHLY",
  "quantity": 1,
  "return_url": "https://merchant.example.com/subscription/return",
  "cancel_url": "https://merchant.example.com/subscription/cancel",
  "notify_url": "https://merchant.example.com/paypal/subscription/notify",
  "member_name": "user_8899",
  "timestamp": "1762339200",
  "sign": "97B498985BB8AB4DFE52D0BA44F7B2C04C41770C8AFAECB960746562D2F6D8BE"
}
```

### 8.3 响应参数（`data.result`）

| 字段 | 类型 | 说明 |
|------|------|------|
| `platform_trace_no` | string | 平台订阅订单号 |
| `trade_no` | string | 商户订阅订单号，原样返回 |
| `merchant_no` | string | 商户编号 |
| `product_no` | string | 订阅产品编号 |
| `currency` | string | 扣款币种 |
| `amount` | string | 每期金额，两位小数 |
| `quantity` | int | 购买数量 |
| `interval_unit` | string | 订阅周期单位：`DAY` / `WEEK` / `MONTH` / `YEAR` |
| `interval_count` | int | 每期跨越的周期数（如 `MONTH` + `1` 表示每月一期） |
| `total_cycles` | int | 总期数，`0` 表示不限 |
| `order_time` | long | 下单时间，秒级时间戳 |
| `subscribe_url` | string | **推荐使用：平台托管确认页**，页面内嵌 PayPal 订阅按钮，用户在这里完成授权 |
| `approve_url` | string | PayPal 直连确认链接，商户自行跳转时使用（不经过平台页面，需自行调用核验） |
| `status` | string | 订阅状态，初始为 `APPROVAL_PENDING` |

### 8.4 响应示例

```json
{
  "code": 200,
  "message": "success",
  "tm": 1762339201,
  "data": {
    "result": {
      "platform_trace_no": "20261106120000005678",
      "trade_no": "SUB20261106001",
      "merchant_no": "M10001",
      "product_no": "SUB_USD_MONTHLY",
      "currency": "USD",
      "amount": "9.99",
      "quantity": 1,
      "interval_unit": "MONTH",
      "interval_count": 1,
      "total_cycles": 0,
      "order_time": 1762339201,
      "subscribe_url": "https://paypal-gateway.example.com/paypal-subscribe/C20261203000001",
      "approve_url": "https://www.sandbox.paypal.com/webapps/billing/subscriptions?ba_token=BA-xxx",
      "status": "APPROVAL_PENDING"
    }
  }
}
```

### 8.5 注意事项

- **推荐引导用户打开 `subscribe_url`**：这是平台托管确认页，页面内嵌 PayPal 订阅按钮，用户授权后由平台服务端向 PayPal 核验，状态变为 `ACTIVE` 才算生效。
- 也可以直接使用 `approve_url`（PayPal 原生页面）：用户确认后 PayPal 会带回 `return_url`，但平台不会自动核验，**商户需要在服务端触发一次核验**（或等待平台对账任务把状态同步为 `ACTIVE`）。
- 用户未完成授权时订阅停在 `APPROVAL_PENDING`，不会产生扣款；超过保留期限（默认 24 小时）会被平台自动取消。
- **每期扣款由 PayPal 按计费计划自动执行**，平台不主动扣款；`subscribed_cycles`、`next_billing_time`、`last_payment_time` 由平台定期与 PayPal 对账后更新，可能有几分钟延迟。
- 扣款连续失败达到产品计划配置的阈值后，PayPal 会把订阅置为 `SUSPENDED`，平台会发出系统通知。
- **订阅支持异步通知**：订阅生效、每期续订、取消、到期、扣款失败都会向 `notify_url` 推送（未传时取 API Key 配置的代收回调地址），报文与签名规则见 [8.6 订阅异步通知](#86-订阅异步通知)。
- 重复提交相同 `trade_no` 时返回 `400` 与 `商户订单号 xxx 已存在, 请勿重复下单`，不会重复创建订阅；需要原订阅请改用查询接口。

### 8.6 订阅异步通知

平台在订阅事件发生时向 `notify_url` 发送 `POST`（`Content-Type: application/json`），商户返回 HTTP 2xx 视为成功；
失败按 **0m / 1m / 5m / 10m / 30m** 的间隔重试，仍失败则停止。同一事件只会通知一次（按「订阅 + 事件 + 期数」去重）。

| 字段 | 类型 | 说明 |
|------|------|------|
| `platform_trace_no` | string | 平台订阅订单号 |
| `trade_no` | string | 商户订阅订单号 |
| `merchant_no` | string | 商户编号 |
| `product_no` | string | 订阅产品编号 |
| `currency` | string | 扣款币种 |
| `amount` | string | 每期金额，两位小数 |
| `quantity` | string | 购买数量 |
| `event_type` | string | 见下表 |
| `cycle` | string | 续订时为已扣款期数，其它事件为空串 |
| `status` | string | 事件发生后的订阅状态 |
| `subscription_id` | string | PayPal 订阅号（`I-` 开头） |
| `order_time` | string | 下单时间，秒级时间戳 |
| `extra` | string | 商户下单时透传的参数 |
| `sign` | string | 签名 |

通知示例（第 3 期续订）：

```json
{
  "platform_trace_no": "AC20261203142928767954276",
  "trade_no": "SUB20261203001",
  "merchant_no": "M10001",
  "product_no": "SUB_USD_MONTHLY",
  "currency": "USD",
  "amount": "9.90",
  "quantity": "1",
  "event_type": "SUBSCRIPTION.RENEWAL",
  "cycle": "3",
  "status": "ACTIVE",
  "subscription_id": "I-BW452GLLEP1G",
  "order_time": "1764734400",
  "extra": "order-extra-001",
  "sign": "3F7C1B2E9D0A4C6B8E5F1A3D7C9B0E2F4A6C8D0E1B3F5A7C9D1E3B5F7A9C1D3E"
}
```

事件类型：

| event_type | 触发时机 |
|------------|----------|
| `SUBSCRIPTION.ACTIVATED` | 买家完成授权、订阅首次生效 |
| `SUBSCRIPTION.RENEWAL` | 每扣款成功一期推一次，`cycle` 为该期期数（第 2 期起） |
| `SUBSCRIPTION.CANCELLED` | 后台/开放接口取消，或 PayPal 侧取消、未确认超时清理 |
| `SUBSCRIPTION.EXPIRED` | 扣满总期数到期 |
| `SUBSCRIPTION.PAYMENT_FAILED` | PayPal 报告的扣款失败次数增加 |

签名规则与支付订单通知一致：去掉 `sign` 后按参数名排序，拼接 `key=value`，以 API Key 的 `apiSecret` 为密钥做 HMAC-SHA256，取大写十六进制。

**重试与应答**

- 商户校验签名后返回 HTTP 2xx（建议返回纯文本 `success`）即视为成功；非 2xx 或请求异常会重试。
- 首次立即发送，失败后分别在 **1、5、10、30 分钟**后重试，共最多 **5 次**，仍失败则停止。
- 订阅通知**暂不支持后台手动补发**，漏收时请通过[查询订阅订单](#9-查询订阅订单)对账。
- 平台已按「订阅 + 事件 + 期数」去重，但重试与成功应答的时序仍可能交错，请以
  `platform_trace_no` + `event_type`（续订再加 `cycle`）做幂等。

> 通知只保证"最终送达"，可能有几秒到几分钟延迟（由定时任务每 30 秒批量发送）。需要实时状态请同时调用[查询订阅订单](#9-查询订阅订单)。

---

## 9. 查询订阅订单

`POST /api/open/pay/subscription/query`

### 9.1 请求参数

| 字段 | 类型 | 必填 | 约束 | 说明 |
|------|------|------|------|------|
| `merchant_no` | string | 是 | 必须与 API Key 所属商户一致 | 商户编号 |
| `platform_trace_no` | string | 否 | ≤64 字符 | 平台订阅订单号 |
| `trade_no` | string | 否 | ≤64 字符 | 商户订阅订单号 |
| `timestamp` | string | 是 | 10 位或 13 位数字 | 时间戳 |
| `sign` | string | 是 | — | 签名 |

`platform_trace_no` 与 `trade_no` **至少传一个**；两个都传时按 `platform_trace_no` 查询并核对 `trade_no`。

请求示例：

```json
{
  "merchant_no": "M10001",
  "platform_trace_no": "20261106120000005678",
  "timestamp": "1762339300",
  "sign": "ED4129958D5F906E6D462794391F316FAD815178B5C04AF5BBECFDC26F1EFF6A"
}
```

### 9.2 响应参数（`data.result`）

| 字段 | 类型 | 说明 |
|------|------|------|
| `platform_trace_no` | string | 平台订阅订单号 |
| `trade_no` | string | 商户订阅订单号 |
| `merchant_no` | string | 商户编号 |
| `product_no` | string | 订阅产品编号 |
| `product_name` | string | 订阅产品名称 |
| `currency` | string | 扣款币种 |
| `amount` | string | 每期金额，两位小数 |
| `interval_unit` | string | 周期单位：`DAY` / `WEEK` / `MONTH` / `YEAR` |
| `interval_count` | int | 每期跨越的周期数 |
| `total_cycles` | int | 总期数，`0` 表示不限 |
| `subscribed_cycles` | int | 已订阅（已扣款）期数，未扣款时为 `0` |
| `status` | string | 订阅状态，见 [14.1](#141-订阅状态) |
| `subscribing` | boolean | 是否订阅中，等价于 `status == "ACTIVE"` |
| `paypal_subscription_id` | string | Billing Agreement ID（`I-` 开头），订阅创建后即有 |
| `payer_name` | string | 订阅人姓名，订阅生效后由 PayPal 带回 |
| `payer_email` | string | 订阅人邮箱，订阅生效后由 PayPal 带回 |
| `order_time` | long | 下单时间，秒级时间戳 |
| `next_billing_time` | long | 下次扣款时间，秒级时间戳；未生效或已结束时为 `null` |
| `last_payment_time` | long | 最近一次扣款时间，秒级时间戳；尚未扣款时为 `null` |

### 9.3 响应示例

```json
{
  "code": 200,
  "message": "success",
  "tm": 1762339401,
  "data": {
    "result": {
      "platform_trace_no": "20261106120000005678",
      "trade_no": "SUB20261106001",
      "merchant_no": "M10001",
      "product_no": "SUB_USD_MONTHLY",
      "product_name": "USD 月度订阅",
      "currency": "USD",
      "amount": "9.99",
      "interval_unit": "MONTH",
      "interval_count": 1,
      "total_cycles": 0,
      "subscribed_cycles": 2,
      "status": "ACTIVE",
      "subscribing": true,
      "paypal_subscription_id": "I-BW452GLLEP1G",
      "payer_name": "John Doe",
      "payer_email": "john@example.com",
      "order_time": 1762339201,
      "next_billing_time": 1767600000,
      "last_payment_time": 1765017600
    }
  }
}
```

### 9.4 注意事项

- 只能查询当前 API Key 所属商户名下的订阅。
- 订阅不存在与不属于当前商户返回相同的提示 `订阅不存在: xxx`。
- 订阅状态由核验、回调与定时对账共同维护：`subscribed_cycles`、`next_billing_time`、`last_payment_time`
  可能有几分钟延迟，期间以 [8.6 异步通知](#86-订阅异步通知) 作为变更推送。

---

## 10. 取消订阅

`POST /api/open/pay/subscription/cancel`

### 10.1 请求参数

与[查询订阅订单](#91-请求参数)完全一致（`merchant_no` 必填，`platform_trace_no` / `trade_no` 至少一个，外加 `timestamp`、`sign`）。

请求示例：

```json
{
  "merchant_no": "M10001",
  "platform_trace_no": "20261106120000005678",
  "timestamp": "1762339600",
  "sign": "90E17227234DC490D07FEAE1211A79B68C9622FB1071A5E6AFB960B85CDDE18B"
}
```

### 10.2 响应参数

与[查询订阅订单](#92-响应参数dataresult)一致，返回取消后的订阅信息，`status` 为 `CANCELLED`。

### 10.3 取消规则

- **只有订阅成功的才能取消。** 用户必须在 PayPal 完成确认、订阅进入生效状态（`ACTIVE`）后才可取消；已暂停的 `SUSPENDED` 同样可以取消。
- 仍处于 `APPROVAL_PENDING`（用户尚未在 PayPal 完成确认）的订阅不能取消，此时还没有建立扣款授权，请引导用户不要继续完成确认即可。
- 平台先向 PayPal 刷新一次已扣款期数并结算该订阅的手续费，再调用 PayPal 取消，**PayPal 取消成功后**才更新本地状态；
  PayPal 调用失败时订阅保持原状态并返回 `400`。
- 取消成功后会推送一条 `SUBSCRIPTION.CANCELLED` 异步通知（见 [8.6](#86-订阅异步通知)）。
- 以下情况会返回 `400`：
  - `订阅已取消, 无需重复取消`（`CANCELLED`）
  - `订阅已到期, 无需取消`（`EXPIRED`）
  - `订阅当前状态为 XXX, 只有订阅成功(ACTIVE)或已暂停(SUSPENDED)的订阅可以取消`（`APPROVAL_PENDING` 等其他状态）
  - `订阅缺少 PayPal 账号或订阅号, 无法取消`（订阅尚未在 PayPal 生效）
- 取消后不再产生后续扣款，已扣款项不自动退款。

---

## 11. Vault 订阅

与第 8 节的订阅是**两套相互独立的实现**，请勿混用同一 `trade_no`。

| | Subscriptions API（第 8 节） | Vault 订阅（本节） |
|---|---|---|
| 扣款方 | PayPal 按计费计划自动扣 | **平台用保存的付款方式主动建单扣款** |
| 会员延长 | PayPal 决定 | **平台扣款成功后延长** |
| 定价 | 固定价 / 按量 / 阶梯 | **仅固定价** |
| 用户确认 | 平台托管页或 PayPal 原生页 | `approve_url`（Orders 收银台） |

### 11.1 创建 Vault 订阅订单

`POST /api/open/pay/vault/subscription`

| 字段 | 类型 | 必填 | 约束 | 说明 |
|------|------|------|------|------|
| `merchant_no` | string | 是 | 与 API Key 所属商户一致 | 商户编号 |
| `trade_no` | string | 是 | ≤64 字符 | 商户订阅订单号，同一商户下唯一，幂等键 |
| `product_no` | string | 是 | ≤32 字符 | Vault 套餐编号，必须开启 Vault 且为固定价 |
| `member_name` | string | 是 | ≤64 字符 | 用户唯一标识，会员页与续费记录以它关联 |
| `member_email` | string | 否 | ≤128 字符 | 用户邮箱 |
| `notify_url` | string | 否 | ≤512 字符 | 订阅事件回调地址；不传时取 API Key 配置的代收回调地址 |
| `return_url` | string | 否 | ≤512 字符 | 用户完成付款后的跳转地址；传入后会员页会显示「Go back」按钮，不传则不显示 |
| `version` | string | 否 | 不传按 `v1` 处理 | 接口版本 |
| `timestamp` | string | 是 | 10 位或 13 位数字 | 时间戳 |
| `sign` | string | 是 | — | 签名 |

响应 `data.result`：

| 字段 | 类型 | 说明 |
|------|------|------|
| `platform_trace_no` | string | 平台订阅单号（`V` 开头） |
| `trade_no` | string | 商户订阅订单号 |
| `merchant_no` | string | 商户编号 |
| `product_no` | string | 套餐编号 |
| `currency` | string | 扣款币种 |
| `amount` | string | 每期金额，两位小数 |
| `interval_unit` | string | `DAY` / `WEEK` / `MONTH` / `YEAR` |
| `interval_count` | int | 每期跨越的周期数 |
| `total_cycles` | int | 总期数，`0` 表示不限 |
| `order_time` | long | 下单时间，秒级时间戳 |
| `approve_url` | string | **用户首次付款地址**，引导用户打开并完成支付 |
| `membership_url` | string | **会员页地址**（含访问凭证），可直接交给用户长期查看、取消续费 |
| `status` | string | 初始为 `PENDING` |

注意事项：

- 用户在 `approve_url` 完成首次付款后，PayPal 保存付款方式，订阅变为 `ACTIVE`，平台按周期扣款。
- **未完成首次付款不会扣款**；超过 24 小时未付款的订阅会被平台自动关闭。
- 重复提交相同 `trade_no` 返回 `400 商户订单号 xxx 已存在, 请勿重复下单`。
- **`membership_url` 里的 `key` 是访问凭证，等同密码**：拿到链接的人都能查看订阅、取消续费、删除付款方式。
  请按敏感数据保存（不要写日志、不要暴露在前端可被第三方读取的位置），通过站内信或邮件发给用户本人。
  凭证无法重置，泄漏后请联系平台后台处理。
- `approve_url` 是**一次性**付款链接：用户完成付款后该链接失效；若用户在 PayPal 取消，
  可以重新打开同一条链接继续付款（订阅仍为 `PENDING`），也可以调用 11.1 用新的 `trade_no` 重新下单。
- 用户首次付款成功后，后续扣款无需用户参与，全部由平台任务用保存的付款方式完成。

### 11.2 查询 Vault 订阅

`POST /api/open/pay/vault/subscription/query`

请求参数：`merchant_no`（必填）、`platform_trace_no` / `trade_no`（至少一个）、`timestamp`、`sign`。

响应在 11.1 基础字段外增加：

| 字段 | 类型 | 说明 |
|------|------|------|
| `product_name` | string | 套餐名称 |
| `billed_cycles` | int | 已成功扣款期数 |
| `subscribing` | boolean | 是否按期扣款中，等价于 `status == "ACTIVE"` |
| `vault_saved` | boolean | 是否已保存付款方式 |
| `member_name` / `member_email` | string | 用户标识与邮箱 |
| `next_billing_time` | long | 下次扣款时间，秒级时间戳 |
| `last_billing_time` | long | 最近扣款时间，秒级时间戳 |
| `last_fail_reason` | string | 最近一次扣款失败原因，成功时为空 |
| `membership_url` | string | 会员页地址 |

Vault 订阅状态：

| status | 说明 | 是否会继续扣款 |
|--------|------|----------------|
| `PENDING` | 已建单，等待用户首次付款 | 否 |
| `ACTIVE` | 生效中，平台按期扣款 | 是 |
| `PAYMENT_FAILED` | 连续扣款失败达到上限，等待用户更新付款方式 | 否 |
| `CANCELLED` | 已取消续费 | 否 |
| `EXPIRED` | 已扣满总期数 | 否 |

#### 扣款失败后如何恢复

连续扣款失败达到阈值（默认 3 次）后订阅转为 `PAYMENT_FAILED`，不再自动扣款。恢复方式：

1. 把 `membership_url` 发给用户，用户在会员页点「Update payment method」重新授权一张卡；
2. 用户付款成功后订阅立即恢复 `ACTIVE`，`failed_count` 归零，下一期按原周期继续扣款。

> 平台不会自动把 `PAYMENT_FAILED` 改成其它状态，也不会自动重试需要换卡的订阅。

### 11.3 取消 Vault 订阅

`POST /api/open/pay/vault/subscription/cancel`

请求参数与查询一致。取消后停止后续扣款、`next_billing_time` 置空，**已保存的付款方式保留**（用户以后可复用）。
响应与 11.2 一致，`status` 为 `CANCELLED`。

### 11.4 Vault 订阅的异步通知

订阅事件会推送到 `notify_url`（未传时取 API Key 配置的代收回调地址），报文结构、签名算法、重试策略与
[8.6](#86-订阅异步通知) 完全一致，差异只有两点：

- `subscription_id` 字段返回的是**已保存的付款方式标识**（Vault ID），不是 `I-` 开头的协议号；
- `extra` 固定为空串（Vault 下单不支持透传参数）。

事件类型：

| event_type | 触发时机 | `cycle` |
|------------|----------|---------|
| `SUBSCRIPTION.ACTIVATED` | 用户首次付款成功、付款方式已保存；扣款失败后换卡成功也按此事件再推一次 | 空串 |
| `SUBSCRIPTION.RENEWAL` | 每成功扣款一期推一次（第 1 期由 `ACTIVATED` 覆盖） | 该期期数 |
| `SUBSCRIPTION.PAYMENT_FAILED` | 连续扣款失败达到阈值、订阅转为 `PAYMENT_FAILED` | 空串 |
| `SUBSCRIPTION.CANCELLED` | 开放接口/会员页取消续费，或用户删除已保存的付款方式 | 空串 |
| `SUBSCRIPTION.EXPIRED` | 扣满总期数 | 空串 |

> 扣款失败但**未达阈值**时不会推送：平台会按 `renew-retry-days` 自动重试，只有转为 `PAYMENT_FAILED`
> 才推送一条，避免每次重试都打扰商户。

---

## 12. 查询余额

`POST /api/open/balance/query`

### 12.1 请求参数

| 字段 | 类型 | 必填 | 约束 | 说明 |
|------|------|------|------|------|
| `merchant_no` | string | 是 | 必须与 API Key 所属商户一致 | 商户编号 |
| `currency` | string | 是 | ≤16 字符，币种必须存在 | 查询币种，如 `USD`；大小写不敏感 |
| `timestamp` | string | 是 | 10 位或 13 位数字 | 时间戳 |
| `sign` | string | 是 | — | 签名 |

> 查询余额只要求币种存在，不要求该币种处于启用状态，方便停用币种后仍能对账。未初始化的币种按 `0` 返回。

### 12.2 请求示例

```json
{
  "merchant_no": "M10001",
  "currency": "USD",
  "timestamp": "1762339500",
  "sign": "FDE77966DE4EAD914B67863220C3F546F8B295716CB3668A43A694CBC2C7619E"
}
```

### 12.3 响应参数（`data.result`）

| 字段 | 类型 | 说明 |
|------|------|------|
| `merchant_no` | string | 商户编号 |
| `mch_name` | string | 商户名称 |
| `currency` | string | 币种（按平台配置的标准写法返回） |
| `balance` | string | 账户总余额，**四位小数** |
| `freeze` | string | 冻结金额（代付/提现冻结），**四位小数** |

> 可用余额 = `balance` - `freeze`，由商户自行计算。

### 12.4 响应示例

```json
{
  "code": 200,
  "message": "success",
  "tm": 1762339501,
  "data": {
    "result": {
      "merchant_no": "M10001",
      "mch_name": "示例商户",
      "currency": "USD",
      "balance": "99653.1183",
      "freeze": "120.0000"
    }
  }
}
```

---

## 13. 异步通知

支付订单进入终态（支付成功 `success` / 支付失败 `failed`）后，平台会向订单的 `notify_url`（未传时取 API Key 上配置的代收回调地址）发送 **HTTP POST**，`Content-Type: application/json; charset=utf-8`。

> 本节只讲**支付订单**的通知。订阅订单的通知（订阅生效、续订、取消、到期、扣款失败）报文不同，
> 见 [8.6 订阅异步通知](#86-订阅异步通知)；Vault 订阅见 [11.4](#114-vault-订阅的异步通知)；
> 三类通知共用同一个发送与重试机制。

### 13.1 通知报文

| 字段 | 类型 | 说明 |
|------|------|------|
| `platform_trace_no` | string | 平台订单号 |
| `trade_no` | string | 商户订单号 |
| `merchant_no` | string | 商户编号 |
| `product_no` | string | 产品编号 |
| `currency` | string | 交易币种 |
| `amount` | string | 订单金额，两位小数 |
| `order_time` | string | 下单时间，秒级时间戳（注意：通知报文中为**字符串**） |
| `extra` | string | 下单时透传的 `extra`，无则为空串 |
| `status` | string | `success` / `failed` |
| `sign` | string | 签名，算法与请求签名完全一致（对同样的待签串做 HMAC-SHA256，apiSecret 为密钥，大写十六进制） |

### 13.2 通知示例

```json
{
  "platform_trace_no": "20261106120000001234",
  "trade_no": "PO20261106001",
  "merchant_no": "M10001",
  "product_no": "PP_USD_001",
  "currency": "USD",
  "amount": "100.00",
  "order_time": "1762339205",
  "extra": "order-extra-001",
  "status": "success",
  "sign": "F1A0DB5AEC657CDA8152D79184D5D187AE501F4EE589903A76E7DEF0588D4E9D"
}
```

验签时按第 2 节算法，用**同一套 apiSecret** 重算（剔除 `sign`）并比对（订阅通知的验签方式完全相同），例如上例的待签串为：

```text
amount=100.00&currency=USD&extra=order-extra-001&merchant_no=M10001&order_time=1762339205&platform_trace_no=20261106120000001234&product_no=PP_USD_001&status=success&trade_no=PO20261106001
```

对该串用 apiSecret 做 HMAC-SHA256、转大写十六进制，应得到通知报文里的 `sign`（上例为
`F1A0DB5AEC657CDA8152D79184D5D187AE501F4EE589903A76E7DEF0588D4E9D`）。

### 13.3 商户应答与重试

- 商户收到通知后，请校验签名并**返回 HTTP 2xx**（建议返回纯文本 `success`），平台据此判定通知成功。
- 非 2xx 或请求异常视为失败，平台自动重试：首次立即发送，失败后分别在 **1、5、10、30 分钟**后重试，共最多 **5 次**；仍失败则停止重试，可在平台后台对该订单手动补发。
- 通知存在**重复投递**的可能（例如平台未收到应答但商户已处理），请以 `platform_trace_no` / `trade_no` 做幂等处理。
- 商户处理逻辑请尽快完成，建议先落库再返回应答，避免超时导致重试。

### 13.4 通知与查询的关系

- 通知是**结果推送**，查询接口是**最终依据**：商户漏收通知时，请主动调用[查询支付订单](#7-查询支付订单)对账。
- 通知中的 `status` 与查询接口的 `status` 取值一致，使用同一套判断逻辑。
- 订阅同理：漏收订阅通知时调用[查询订阅订单](#9-查询订阅订单)，续订期数以 `subscribed_cycles` 为准。

---

## 14. 状态枚举与格式约定

### 14.1 订阅状态

| status | 说明 | 是否可取消 |
|--------|------|-----------|
| `APPROVAL_PENDING` | 已创建，等待用户在 PayPal 授权 | 否（尚未订阅成功） |
| `ACTIVE` | 订阅生效中（`subscribing = true`） | 是 |
| `SUSPENDED` | 已暂停（连续扣款失败达到阈值） | 是 |
| `CANCELLED` | 已取消 | 否（已取消） |
| `EXPIRED` | 已到期（已扣满总期数） | 否（已到期） |

> 判断"订阅成功"请用 `status == "ACTIVE"`（即 `subscribing == true`）；取消请见[第 10 节](#10-取消订阅)。
>
> 上表是 Subscriptions API 那套订阅的状态（第 8~10 节）。**Vault 订阅**（第 11 节）另有
> `PENDING` / `PAYMENT_FAILED` 两个状态，完整枚举见 [11.2](#112-查询-vault-订阅)，两者不要混用。

### 14.2 订单状态

| status | 说明 |
|--------|------|
| `pending` | 待支付：用户还没在 PayPal 完成付款，或已付款但平台尚未完成补单（最多约 10 分钟） |
| `success` | 支付成功 |
| `failed` | 支付失败：用户取消、PayPal 订单作废，或 72 小时内未完成支付自动关闭 |

### 14.3 金额与时间格式

| 项目 | 格式 | 示例 |
|------|------|------|
| 订单金额 `amount` | 两位小数字符串 | `"100.00"` |
| 手续费 `fee` | 最多四位小数，去掉末尾 0 | `"3.5"`、`"6"`、`"0.635"` |
| 余额 `balance` / `freeze` | 四位小数字符串 | `"99653.1183"` |
| 响应时间戳 `tm`、`order_time`、`pay_time` 等 | 秒级整数时间戳 | `1762339201` |
| 请求时间戳 `timestamp` | 10 位（秒）或 13 位（毫秒）字符串 | `"1762339200"` |

> 金额与余额均为**字符串**，请用定点小数（如 Java 的 `BigDecimal`、PHP 的 `bcmath`/字符串、Python 的 `Decimal`）处理，避免浮点精度问题。

---

## 15. 常见问题排查

| 现象 | 排查方向 |
|------|----------|
| 返回 `401 Sign is invalid` | 对照 [2.5](#25-签名常见错误)：是否 URL 编码、是否跳过空值、参数名/取值是否与请求体完全一致、apiSecret 是否正确 |
| 返回 `401 Sign is required` | 请求体没有 `sign` 且没有请求头 `X-SIGN` |
| 返回 `401 API Key is invalid` | `X-API-KEY` 拼写错误或已失效，联系平台确认 |
| 返回 `401 [x.x.x.x] not in white ips` | 把该出口 IP 加入 API Key 白名单，或清空白名单 |
| 返回 `401 ... private or LAN address` | 调用来源是内网地址，需通过公网出口调用 |
| 返回 `401 Duplicate request` | 同一签名重复提交，重试时重新生成 `timestamp` 并重新签名 |
| 返回 `400 商户编号 merchant_no xxx 与 API Key 对应的商户 yyy 不一致` | `merchant_no` 与所用 API Key 不属于同一商户 |
| 返回 `400 订单金额 amount ...` | 金额不是数字、≤0 或超过 2 位小数 |
| 返回 `400 币种不存在 / 已停用` | 币种代码错误或未启用，联系平台确认 |
| 返回 `400 异步回调地址 notify_url 不能为空...` | 未传 `notify_url` 且 API Key 未配置代收回调地址 |
| HTTP `500` + `code 500` | 先检查请求体是否为合法 JSON（解析失败走这条路径），其次才是平台内部异常，重试时换新的 `timestamp` 并附上 `traceId` 报障 |
| 返回 `400 订单不存在 / 订阅不存在` | 订单号错误，或该订单不属于当前 API Key 所属商户 |
| 订阅一直 `APPROVAL_PENDING` | 用户未在 PayPal 完成授权。请确认用户打开的是 `subscribe_url`；超过 24 小时未授权会被平台自动取消，需要重新下单 |
| 订阅已生效但收不到通知 | 检查下单时的 `notify_url`（未传时为 API Key 的代收回调地址）是否可公网访问、是否返回 HTTP 2xx；通知最多重试 5 次（0m/1m/5m/10m/30m），仍失败请改用查询接口核对 |
| 订阅通知重复收到 | 平台按「订阅 + 事件 + 期数」去重，正常不会重复；若重试与成功响应时序交错，请按 `event_type + cycle` 幂等处理 |
| HTTP `429` 纯文本 | 触发限流，降低频率并退避重试 |
| HTTP `403` JSON（`code=401`） | 无法识别客户端真实 IP，见 [4.3](#43-非-200-的-http-状态) |

---

## 附录：其它接口文档

平台内部通道接口文档见 [docs/api-common-channel.md](docs/api-common-channel.md)（`CommonChannelApiController`），与本文档的开放接口不是同一套接口，请勿混用。
