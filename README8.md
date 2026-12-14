# 礼品卡开放接口文档（Open API）

本文档面向**服务端对接方**，说明礼品卡开放接口的鉴权方式与四个接口（库存查询、下单购买、余额查询、购买订单查询）。

- 控制器：`com.nyy.cloud.controller.OpenApiController`
- 基础路径：`/api/open/card`
- 请求方式：全部为 `POST`，`Content-Type: application/json`
- 鉴权：API Key + HMAC-SHA256 签名（过滤器 `OpenApiRequestFilter` 统一校验）

---

## 1. 接入准备

1. 在后台「个人中心 → API管理」创建 API Key，记录返回的 `apiKey` 与 `apiSecret`（`apiSecret` 只在创建时展示一次）。
2. 如需要，在「API管理」中为 Key 配置 IP 白名单（逗号分隔，`*` 表示不限制）。
3. 确保账户余额充足（下单从账户余额扣款，可用余额可在「查询余额」接口查看）。

> 所有查询与下单均以 API Key 所属账户为数据边界，无法访问其他账户的订单、卡密与余额。

---

## 2. 鉴权与签名

### 2.1 请求头

| Header | 必填 | 说明 |
|---|---|---|
| `Content-Type` | 是 | 固定 `application/json` |
| `X-API-KEY` | 是 | 后台生成的 apiKey |
| `X-SIGN` | 是 | 请求签名，算法见下 |

未通过鉴权时接口**不进入业务逻辑**，直接返回：

```json
{ "code": 401, "message": "API Key or Sign is required" }
{ "code": 401, "message": "API Key is invalid" }
{ "code": 401, "message": "[1.2.3.4] not in white ips, please add it" }
{ "code": 401, "message": "Sign is invalid" }
```

### 2.2 签名算法（HMAC-SHA256）

1. 取请求体 JSON 的**全部字段**，排除 `sign`、`sign_type`；
2. 按字段名**升序**排列，拼接为 `k1=v1&k2=v2`（值为空字符串的字段跳过），得到待签字符串 `signString`；
3. 以 `apiSecret` 作为密钥，对 `signString` 计算 **HMAC-SHA256**；
4. 结果转 **大写十六进制**，放入 `X-SIGN`。

要点：

- 空请求体（`{}` 或无 body）的 `signString` 为空字符串；
- 数字按字面量拼接，如 `buyNum=2`、`timestamp=1734163200000`；
- 服务端使用常量时间比较，签名必须逐字符完全一致；
- **签名只覆盖请求体**，所有业务参数必须放在 body 中，不要通过 query 传参。

#### 参考实现

Python：

```python
import hmac, hashlib, json

def sign(body: dict, api_secret: str) -> str:
    b = {k: v for k, v in body.items() if k not in ("sign", "sign_type")}
    sign_string = "&".join(f"{k}={v}" for k, v in sorted(b.items()) if str(v) != "")
    return hmac.new(api_secret.encode("utf-8"), sign_string.encode("utf-8"),
                    hashlib.sha256).hexdigest().upper()
```

Node.js：

```js
const crypto = require('crypto')
function sign(body, apiSecret) {
  const entries = Object.entries(body)
    .filter(([k]) => k !== 'sign' && k !== 'sign_type')
    .filter(([, v]) => String(v) !== '')
    .sort(([a], [b]) => (a < b ? -1 : a > b ? 1 : 0))
  const signString = entries.map(([k, v]) => `${k}=${v}`).join('&')
  return crypto.createHmac('sha256', apiSecret).update(signString, 'utf8').digest('hex').toUpperCase()
}
```

Java：

```java
String signString = params.entrySet().stream()
        .filter(e -> !"sign".equals(e.getKey()) && !"sign_type".equals(e.getKey()))
        .filter(e -> !String.valueOf(e.getValue()).isEmpty())
        .sorted(Map.Entry.comparingByKey())
        .map(e -> e.getKey() + "=" + e.getValue())
        .collect(Collectors.joining("&"));
Mac mac = Mac.getInstance("HmacSHA256");
mac.init(new SecretKeySpec(apiSecret.getBytes(StandardCharsets.UTF_8), "HmacSHA256"));
String xSign = HexFormat.of().withUpperCase()
        .formatHex(mac.doFinal(signString.getBytes(StandardCharsets.UTF_8)));
```

#### 签名示例

以下示例假定 `apiSecret = testsecret`：

| 接口 | 请求体 | signString | X-SIGN |
|---|---|---|---|
| 库存查询 | `{"skuId":"665f1c2ab1e0f30001abcd12"}` | `skuId=665f1c2ab1e0f30001abcd12` | `CB8EDFFEE5B295857AA9ACB02A2B2ABA88B9B1E4E43CFDD939D8F9B9BE0C4200` |
| 下单购买 | `{"skuId":"665f1c2ab1e0f30001abcd12","buyNum":2,"timestamp":1734163200000}` | `buyNum=2&skuId=665f1c2ab1e0f30001abcd12&timestamp=1734163200000` | `9D9C109BDF6D6389F15C87BABF9664C77A8B443C54F4F7406FBD34D670E9EBC8` |
| 查询余额 | `{}` | ``（空） | `883A1369FA89DBC40B32496DBEC4174276F9899E88CDFDBF1B6327C2EBC7FFCB` |
| 订单详情 | `{"orderNo":"C12141234561234"}` | `orderNo=C12141234561234` | `CDD1A7C0CEF9862ED268B196D6AC2C95289C102C9A7E8FB1C027F8A551B8C00A` |
| 订单分页 | `{"page":1,"pageSize":20,"status":"success","startTime":"2026-12-01T00:00:00.000Z","endTime":"2026-12-14T23:59:59.999Z"}` | `endTime=2026-12-14T23:59:59.999Z&page=1&pageSize=20&startTime=2026-12-01T00:00:00.000Z&status=success` | `53248EC48922FBB7BB7BF727B0BFC81FF03DC26663679B432C118E28DFA6A68D` |

### 2.3 限流

- 默认按来源 IP 限流 **10 QPS**；超限返回 HTTP `429`，响应体为纯文本 `Too many requests, please slow down.`。
- 如需更高并发，需由运营在后台配置 IP 白名单（`account.whiteIp` / `account.whiteIp2`）。

---

## 3. 通用响应格式

业务响应统一为：

```json
{ "code": 1, "message": "success", "data": {} }
```

- `code = 1` 表示成功；其它值为失败，`message` 为可读原因。
- 常见错误码：

| code | 含义 | 典型场景 |
|---|---|---|
| `1` | 成功 | — |
| `0` | 通用失败 | 参数/业务校验失败 |
| `102` | 数据不存在 | 订单不存在或不属于当前账户 |
| `400` | 请求不合法 | 2FA 绑定等后台接口 |
| `401` | 鉴权失败 | API Key / 签名 / IP 白名单 |
| `1001` | 参数无效 | `timestamp` 缺失/过期、幂等键复用冲突 |
| `1003` | 商品不存在 | `skuId` 不存在或已下架 |
| `2009` | 余额不足 | 可用余额 < 订单金额 |
| `2029` | 库存不足 | 下单时库存被抢空 |
| `2036` | 下单失败/处理中 | 锁竞争；或同一 `timestamp` 的首次请求仍在处理 |

> HTTP 状态码：业务错误仍返回 HTTP 200（以 `code` 判断），限流返回 429。

---

## 4. 接口详情

### 4.1 库存查询

`POST /api/open/card/stock`

查询在售商品的可售库存与**当前 API 账户的成交单价**（含专属折扣与汇率换算）。

**请求体**

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| `skuId` | string | 否 | 指定商品；不传则返回全部在售商品 |

```json
{ "skuId": "665f1c2ab1e0f30001abcd12" }
```

**响应 `data`**（数组）

| 字段 | 类型 | 说明 |
|---|---|---|
| `skuId` | string | 商品 ID |
| `name` | string | 商品名称 |
| `skuType` | string | `single` 单卡 / `combo` 组合 |
| `cardType` | string | 卡类型，如 `amazon` / `apple` / `google` / `steam` |
| `description` | string | 商品描述 |
| `faceValue` | number | 面值 ₹（组合为子 SKU 面值合计） |
| `price` | number | 当前账户成交单价 $ |
| `stock` | number | 可售库存（已扣除预定占用） |
| `outOfStock` | boolean | 是否缺货 |
| `preOrderEnabled` | boolean | 是否开启预定（开放接口暂不提供预定下单） |

```json
{
  "code": 1,
  "message": "success",
  "data": [{
    "skuId": "665f1c2ab1e0f30001abcd12",
    "name": "Amazon 礼品卡 100",
    "skuType": "single",
    "cardType": "amazon",
    "description": "面值 ₹100",
    "faceValue": 100.00,
    "price": 1.25,
    "stock": 42,
    "outOfStock": false,
    "preOrderEnabled": false
  }]
}
```

指定了 `skuId` 但不存在或已下架时返回 `code=1003`。

---

### 4.2 下单购买

`POST /api/open/card/buy`

**请求体**

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| `skuId` | string | 是 | 商品 ID |
| `buyNum` | int | 是 | 购买数量，1 ~ 99999 |
| `timestamp` | long | 是 | 客户端当前时间戳（**epoch 毫秒**），作为幂等键，须在 24 小时内且不晚于服务器时间 5 分钟 |

```json
{
  "skuId": "665f1c2ab1e0f30001abcd12",
  "buyNum": 2,
  "timestamp": 1734163200000
}
```

**幂等说明（重要）**

- 同一账户使用**相同 `timestamp`** 重复请求（网络超时重试、并发重复提交）只会生成一笔订单、扣一次款，返回首次订单号；
- 同一 `timestamp` 被用于不同 `skuId`/`buyNum` 时返回 `code=1001`，请为每笔新订单使用新时间戳；
- 首次请求仍在处理中时可能返回 `code=2036`，稍后用相同 `timestamp` 重试即可拿到订单；
- 下单失败（余额不足、库存不足等）会释放幂等键，可用相同 `timestamp` 修正后重试；
- `timestamp` 校验：必填、正数、不晚于服务器 5 分钟、不早于 24 小时（防止误传秒级时间戳）。

**响应 `data`**

| 字段 | 类型 | 说明 |
|---|---|---|
| `orderNo` | string | 订单号 |
| `clientTimestamp` | long | 回显的幂等时间戳 |
| `skuId` / `skuName` | string | 商品 |
| `buyNum` | int | 数量 |
| `faceValue` | number | 本单面值合计 ₹ |
| `unitPrice` | number | 成交单价 $ |
| `totalPrice` | number | 实付合计 $ |
| `status` | string | `success` / `failed` / `restocking` |
| `createTime` | string | ISO 时间 |
| `cards` | array | 本单卡密明细，见下 |

`cards[]`：

| 字段 | 类型 | 说明 |
|---|---|---|
| `secret` | string | 卡密明文 |
| `skuId` / `skuName` | string | 该卡所属商品（组合订单为具体子 SKU） |
| `cardType` | string | 卡类型 |
| `faceValue` | number | 该卡面额 ₹（组合订单按子 SKU 面额） |

```json
{
  "code": 1,
  "message": "success",
  "data": {
    "orderNo": "C12141234561234",
    "clientTimestamp": 1734163200000,
    "skuId": "665f1c2ab1e0f30001abcd12",
    "skuName": "Amazon 礼品卡 100",
    "buyNum": 2,
    "faceValue": 200.00,
    "unitPrice": 1.25,
    "totalPrice": 2.50,
    "status": "success",
    "createTime": "2026-12-14T09:30:00.000Z",
    "cards": [
      { "secret": "CARD-A1", "skuId": "665f1c2ab1e0f30001abcd12", "skuName": "Amazon 礼品卡 100", "cardType": "amazon", "faceValue": 100.00 },
      { "secret": "CARD-A2", "skuId": "665f1c2ab1e0f30001abcd12", "skuName": "Amazon 礼品卡 100", "cardType": "amazon", "faceValue": 100.00 }
    ]
  }
}
```

失败示例：

```json
{ "code": 2029, "message": "库存不足" }
{ "code": 2009, "message": "余额不足，请充值" }
{ "code": 1001, "message": "timestamp 已用于其他下单请求" }
```

---

### 4.3 查询余额

`POST /api/open/card/balance`

**请求体**：`{}`（无业务参数）

**响应 `data`**

| 字段 | 类型 | 说明 |
|---|---|---|
| `userID` | string | 账户 ID |
| `balance` | number | 账户余额 |
| `frozenBalance` | number | 冻结余额（预定单占用） |
| `availableBalance` | number | 可用余额 = `balance - frozenBalance` |

```json
{
  "code": 1,
  "message": "success",
  "data": {
    "userID": "merchant001",
    "balance": 100.00,
    "frozenBalance": 10.00,
    "availableBalance": 90.00
  }
}
```

---

### 4.4 查询购买订单

`POST /api/open/card/orders`

同一接口支持两种模式：传 `orderNo` 查详情（含卡密），否则分页查询（不含卡密）。

**请求体（详情模式）**

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| `orderNo` | string | 是 | 订单号（须属于当前账户） |

```json
{ "orderNo": "C12141234561234" }
```

**响应 `data`**（单个订单对象）

| 字段 | 类型 | 说明 |
|---|---|---|
| `orderNo` | string | 订单号 |
| `clientTimestamp` | long | 下单时的幂等时间戳（如有） |
| `skuId` / `skuName` / `skuType` | string | 商品 |
| `buyNum` | int | 数量 |
| `faceValue` | number | 面值合计 ₹ |
| `unitPrice` / `totalPrice` | number | 单价 / 实付 $ |
| `orderType` | string | `buy` / `preorder` |
| `status` | string | `success` / `failed` / `restocking` |
| `failReason` | string | 失败原因（如有） |
| `createTime` / `completeTime` | string | ISO 时间 |
| `cards` | array | 卡密明细（同 4.2） |

订单不存在或不属于当前账户：`{ "code": 102, "message": "数据不存在" }`

**请求体（分页模式）**

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| `page` | int | 否 | 页码，默认 1 |
| `pageSize` | int | 否 | 每页条数，默认 20，最大 100 |
| `keyword` | string | 否 | 订单号 / 商品名模糊匹配 |
| `status` | string | 否 | `success` / `failed` / `restocking` |
| `startTime` | string | 否 | 下单时间起，`yyyy-MM-dd'T'HH:mm:ss.SSS'Z'` |
| `endTime` | string | 否 | 下单时间止 |

```json
{
  "page": 1,
  "pageSize": 20,
  "status": "success",
  "startTime": "2026-12-01T00:00:00.000Z",
  "endTime": "2026-12-14T23:59:59.999Z"
}
```

**响应 `data`**（分页对象，`data[]` 中不含 `cards`）

```json
{
  "code": 1,
  "message": "success",
  "data": {
    "pageNum": 1,
    "pageSize": 20,
    "total": 1,
    "pages": 1,
    "data": [{
      "orderNo": "C12141234561234",
      "skuId": "665f1c2ab1e0f30001abcd12",
      "skuName": "Amazon 礼品卡 100",
      "skuType": "single",
      "buyNum": 2,
      "faceValue": 200.00,
      "unitPrice": 1.25,
      "totalPrice": 2.50,
      "orderType": "buy",
      "status": "success",
      "createTime": "2026-12-14T09:30:00.000Z",
      "completeTime": "2026-12-14T09:30:00.000Z"
    }]
  }
}
```

> 列表不返回卡密，避免批量泄露与响应过大；需要卡密请按 `orderNo` 查询详情。

---

## 5. 调用示例

```bash
# 查询余额
BODY='{}'
SIGN=$(printf '%s' "$BODY" | python3 -c "
import sys, hmac, hashlib
b = sys.stdin.read().strip() or '{}'
import json
d = json.loads(b)
d = {k: v for k, v in d.items() if k not in ('sign','sign_type')}
s = '&'.join(f'{k}={v}' for k, v in sorted(d.items()) if str(v) != '')
print(hmac.new(b'YOUR_API_SECRET', s.encode(), hashlib.sha256).hexdigest().upper())
")
curl -s -X POST 'https://<your-domain>/api/open/card/balance' \
  -H 'Content-Type: application/json' \
  -H 'X-API-KEY: YOUR_API_KEY' \
  -H "X-SIGN: $SIGN" \
  -d "$BODY"
```

下单示例（注意 `timestamp` 使用**毫秒**，且必须对实际发送的 body 计算签名）：

```bash
TS=$(date +%s%3N)
BODY='{"skuId":"665f1c2ab1e0f30001abcd12","buyNum":2,"timestamp":'"$TS"'}'
SIGN=$(python3 - "$BODY" <<'EOF'
import sys, hmac, hashlib, json
body = json.loads(sys.argv[1])
body = {k: v for k, v in body.items() if k not in ('sign', 'sign_type')}
sign_string = '&'.join(f'{k}={v}' for k, v in sorted(body.items()) if str(v) != '')
print(hmac.new(b'YOUR_API_SECRET', sign_string.encode(), hashlib.sha256).hexdigest().upper())
EOF
)
curl -s -X POST 'https://<your-domain>/api/open/card/buy'   -H 'Content-Type: application/json'   -H 'X-API-KEY: YOUR_API_KEY'   -H "X-SIGN: $SIGN"   -d "$BODY"
```

> `timestamp` 必须严格按 JSON 数字（不带引号）发送；若前后端把同一个值分别当作字符串和数字处理，`signString` 会不同，签名校验失败。

---

## 6. 对接注意事项

1. **安全**：`apiSecret` 仅用于服务端计算签名，禁止下发到浏览器/客户端；`X-SIGN` 可被重放，业务层以 `timestamp` 幂等键防重复下单。
2. **卡密**：仅通过 HTTPS 传输；建议拿到后立即写入自己的订单系统，勿长期明文落盘。
3. **时间**：`timestamp` / `startTime` / `endTime` 均为 epoch 毫秒或 ISO-8601 UTC；服务器时间偏差过大会导致签名或幂等校验失败。
4. **重试**：`/buy` 务必用**同一个** `timestamp` 重试；`/stock`、`/balance`、`/orders` 无副作用，可任意重试。
5. **限额**：默认 10 QPS/IP；`/buy` 受账户余额与库存约束，库存以服务端原子领卡结果为准。
6. **未提供的接口**：预定（preorder）、退款、卡密状态查询、库存写入等均不在开放接口范围内，请走后台或联系运营。
