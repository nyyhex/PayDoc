# UPay Open API 文档

> Base URL: `/api/open`
> 请求方式: 全部为 `POST`，`Content-Type: application/json`
> 鉴权: `X-API-KEY` + `X-SIGN`（见第 1 节）
> 响应格式: `{ "code": 1, "message": "success", "englishMessage": null, "bizCode": null, "data": ... }`

本文档对应 `OpenApiController`（`/api/open/*`），供商户/渠道方以 API Key 方式接入：钱包列表、OTP 收发、
收款地址查询、账单查询、钱包绑定/解绑、银行列表、余额查询、代付、补单。

接口覆盖的钱包：Mobikwik / PhonePe / PhonePe Pay / Paytm / BharatPe / Amazon Pay / Airtel / Freecharge、Yape（秘鲁）、Easypaisa / JazzCash（巴基斯坦）以及 Altoken（玻利维亚）。

---

## 1. 接入与鉴权

### 1.1 获取 API Key

在商户后台的 API Key 页面创建密钥，创建后会返回：

| 字段 | 说明 |
| --- | --- |
| `apiKey` | 24 字节随机数做 base64url（无 padding），**定长 32 个字符**，放在请求头 `X-API-KEY` |
| `apiSecret` | 48 字节随机数做 base64url（无 padding），**定长 64 个字符**，**只用于本地计算签名，绝不随请求发送** |
| `whiteIp` | IP 白名单，多个用英文逗号分隔；为空表示不限制 |
| `depositCallbackUrl` | 代收回调地址 |
| `payoutCallbackUrl` | 代付回调地址 |

### 1.2 请求头

| Header | 必传 | 说明 |
| --- | --- | --- |
| `Content-Type` | 是 | 固定 `application/json` |
| `X-API-KEY` | 是 | 1.1 中的 `apiKey` |
| `X-SIGN` | 是 | 按 1.3 计算的签名，**大写十六进制** |

> 请求来源 IP 必须命中 `whiteIp`（`whiteIp` 为空时不校验）。
> 服务端按可信代理层数（`rate.limit.trusted-proxy-hops`）从 `X-Forwarded-For` 右侧解析真实客户端 IP，
> 客户端自行伪造最左侧 `X-Forwarded-For` 不会影响白名单判定。

### 1.3 签名规则

签名只针对 **请求体 JSON**，不包含 URL、query 和请求头。

1. 把请求体解析成 JSON 对象；
2. 去掉 `sign`、`sign_type` 两个字段（其他字段即使服务端不认识，也必须参与签名）；
3. 按 key 的字典序（`TreeMap`，区分大小写）升序排列；
4. 逐个拼成 `key=value`，用 `&` 连接，**跳过值为空字符串或纯空白的字段**；
5. 末尾直接拼接 `apiSecret`（**没有** `&key=` 之类的分隔符）；
6. 对整串做 MD5，输出大写十六进制。

值转字符串规则（与请求体里的写法要一致）：

| JSON 类型 | 参与签名的字符串 |
| --- | --- |
| 字符串 | 原样 |
| 数字 | 数字的字面值，如 `100`、`10.5` |
| 布尔 | `true` / `false` |
| 对象/数组 | 紧凑 JSON（当前接口没有嵌套参数，建议一律用字符串） |

示例：请求体与密钥

> 下面以及 1.4 里的 `apiKey` / `apiSecret` / `X-SIGN` **全部是演示用的虚构值**，不对应任何真实商户，切勿照抄。

```json
{ "phone": "987654321", "typeCode": "yape" }
```

```
apiKey     = K3vp1M-rOpDOWbUItr34kABAgZjq-gdw
apiSecret  = EVgWxbPl81Bmeq0GBrU68lPPYz77336RimIMFVI67h9UdT0qYDkjlUy7poauQdq0
待签名串   = phone=987654321&typeCode=yapeEVgWxbPl81Bmeq0GBrU68lPPYz77336RimIMFVI67h9UdT0qYDkjlUy7poauQdq0
X-SIGN     = 4F598557C1F8A9B1CE71AC825CFFF02B
```

Python：

```python
import hashlib, json

def sign(body: dict, secret: str) -> str:
    params = {k: v for k, v in body.items() if k not in ("sign", "sign_type")}
    parts = []
    for k in sorted(params):
        v = params[k]
        if isinstance(v, bool):
            v = "true" if v else "false"
        else:
            v = str(v)
        if v.strip():
            parts.append(f"{k}={v}")
    return hashlib.md5(("&".join(parts) + secret).encode("utf-8")).hexdigest().upper()
```

Java：

```java
String sign = SignGenerator.generateSign(JSON.parseObject(body), apiSecret);
```

注意事项：

- 没有任何参数的接口（如 `/saasBankList`）**也必须发送 `{}` 作为请求体**，此时签名为 `MD5(apiSecret)` 的大写结果。空请求体或非 JSON 请求体会在鉴权阶段直接失败。
- 服务端按实际收到的 JSON 重新计算签名，所以**签名的内容和发出去的内容必须完全一致**；多带一个自定义字段也要一起签。
- 金额、手机号等参数建议统一用字符串，避免数字类型在不同语言里序列化差异导致签名不一致。

### 1.4 调用示例

```bash
curl -X POST 'https://<host>/api/open/saasGetBal' \
  -H 'Content-Type: application/json' \
  -H 'X-API-KEY: K3vp1M-rOpDOWbUItr34kABAgZjq-gdw' \
  -H 'X-SIGN: 4F598557C1F8A9B1CE71AC825CFFF02B' \
  -d '{"phone":"987654321","typeCode":"yape"}'
```

### 1.5 通用响应

业务成功：

```json
{
  "code": 1,
  "message": "success",
  "englishMessage": null,
  "bizCode": null,
  "data": { }
}
```

业务失败（HTTP 状态码仍为 200）：

```json
{
  "code": 400,
  "message": "account unauthorized",
  "englishMessage": null,
  "bizCode": "WALLET_ACCOUNT_UNAUTHORIZED",
  "data": null
}
```

| 字段 | 说明 |
| --- | --- |
| `code` | `1` 成功；非 1 为失败，见 1.6 |
| `message` | 提示信息。业务失败时是具体原因（如 `account unauthorized`），**保留原始/上游文案，可能逐次变化** |
| `englishMessage` | 预留字段，一般为 `null` |
| `bizCode` | **统一错误码**，一类错误一个固定值，见 1.6；成功时为 `null`。判断分支请用它，不要用 `message` 文案 |
| `data` | 业务数据；无返回值的接口为 `null` |

> ⚠️ 服务端序列化配置为**不输出 null 字段**：上面的示例是完整字段结构，实际返回里 `englishMessage`、
> 成功时的 `bizCode`、以及为 `null` 的 `data` 都会**直接省略**，而不是输出 `null`。判断存在性请用「字段是否出现」或空值判断，两者等价。

> 鉴权失败（`code: 401`）不走这个结构，只有 `code`/`message`。

`/saasGetTrans` 的 `data` 是分页结构：

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `pageNum` | Integer | 当前页，从 1 开始 |
| `pageSize` | Integer | 每页条数 |
| `total` | Long | 总条数 |
| `pages` | Integer | 总页数 |
| `data` | Array | 当前页数据 |

### 1.6 错误码

| code | 场景 |
| --- | --- |
| `1` | 成功 |
| `400` | 业务失败。`/api/open/*` 里钱包相关的异常一律压成 400，**具体类别看 `bizCode`**，原始原因看 `message` |
| `401` | 鉴权失败。`X-API-KEY`/`X-SIGN` 缺失、API Key 不存在、签名不匹配、IP 不在白名单。**该响应只有 `code`/`message` 两个字段** |
| `500` | 服务端异常，或请求体不是合法 JSON（例如 `"System busy"`） |

鉴权失败的 `message` 取值：

| message | 原因 |
| --- | --- |
| `API Key or Sign is required` | 缺少 `X-API-KEY` 或 `X-SIGN` |
| `API Key is invalid` | API Key 不存在或被删除 |
| `[x.x.x.x] not in white ips, please add it` | 来源 IP 不在白名单 |
| `Sign is invalid` | 签名不一致（最常见：参与签名的字段/取值与实际请求体不符） |

#### 1.6.1 统一错误码 bizCode

钱包侧的失败会带一个固定的 `bizCode`：**一类错误一个值**，不同钱包、不同上游说法只要属于同一类，`bizCode` 就相同。
因此判断分支、做多语言/展示文案映射都请基于 `bizCode`，不要匹配 `message` 文案（`message` 是上游原文，可能变化）。

`bizCode` 为 `null`（因序列化配置，实际是**字段不出现**）的情况：`code` 为 `1`（成功）、`code` 为 `401`（鉴权失败），
以及少数非钱包异常。只要 `code` 是 400 且来自钱包操作，`bizCode` 一定有值。

| bizCode | 含义 | 建议提示 |
| --- | --- | --- |
| `WALLET_PARAM_INVALID` | 入参缺失/格式错误（含 Yape 要求补资金来源去向） | Invalid request parameters. |
| `WALLET_PROXY_UNAVAILABLE` | 拿不到动态代理，请求没发出去，可直接重试 | Proxy is unavailable. Unable to submit. |
| `WALLET_ACCOUNT_NOT_FOUND` | 账号不存在，或未在钱包侧注册 | Account not found or not registered. |
| `WALLET_ACCOUNT_UNAUTHORIZED` | 账号不可用（unauthorized） | Account is not available. Please contact the administrator. |
| `WALLET_NO_UPI_AVAILABLE` | 账号登录正常，但取不到任何可用收款地址（UPI/VPA），需换账号或先在钱包侧开通收款 | No collection address available for this account. Please contact the administrator. |
| `WALLET_ACCOUNT_BLOCKED` | 账号被上游封禁/风控拦截/黑名单，**重试无用** | Account is blocked by the wallet provider. Please contact its support. |
| `WALLET_ACCOUNT_BIND_CONFLICT` | 账号已绑定到其他用户/手机号 | This account is already bound to another user. |
| `WALLET_LOGIN_FAILED` | 账号或密码错误 | Invalid phone number or password. |
| `WALLET_OTP_INVALID` | OTP 输错 | Incorrect OTP. Please check and try again. |
| `WALLET_OTP_EXPIRED` | OTP 会话过期 | OTP has expired. Please resend the OTP. |
| `WALLET_OTP_RATE_LIMITED` | 发送/校验 OTP 或拉取账单过于频繁（上游 429），稍后重试 | Too many requests. Please try again later. |
| `WALLET_SESSION_EXPIRED` | 上游登录会话失效，需重新登录/重绑 | Account session expired. Please log in again. |
| `WALLET_NETWORK_ERROR` | 网络/连接/超时/上游 5xx，可重试 | Network error. Please try again. |
| `WALLET_ACCESS_FORBIDDEN` | 上游/代理拒绝访问（HTTP 403），换代理或稍后重试 | Access denied by the wallet provider. Please try again later. |
| `WALLET_UPSTREAM_ERROR` | 上游失败但原因不明确，**兜底类** | The wallet provider failed to process the request. Please try again later. |
| `WALLET_PAYMENT_PROCESSING` | 银行/钱包处理中，**不是失败**，勿重复提交 | Payment is being processed by the bank. |
| `WALLET_NOT_SUPPORTED` | 当前钱包/账号不支持该操作 | This operation is not supported for this wallet. |
| `WALLET_VERIFICATION_REQUIRED` | 需要邮箱二次验证（amazonpay），按 `message` 里的 hint 继续 | Additional verification is required. |
| `WALLET_SYSTEM_ERROR` | 本服务自身问题（文件读写/系统忙） | System busy. Please try again later. |

> 「建议提示」只是给接入方的展示话术参考，**不在返回体里**；改文案无需后端配合。
> 完整的原始文案 → `bizCode` 对照、归类顺序与兜底规则见 [docs/wallet-error-codes.md](docs/wallet-error-codes.md)。

常见业务 `message`（`message` 恒为原始文案，`bizCode` 才是稳定分类）：

| message | 说明 | 通常的 bizCode |
| --- | --- | --- |
| `phone is empty` / `typeCode is empty` | 必填参数缺失 | `WALLET_PARAM_INVALID` |
| `phone should be 10 digits` | OTP 相关接口要求 10 位印度手机号 | `WALLET_PARAM_INVALID` |
| `yape phone must be 8 digits` | Yape 手机号为 8 位；带 `+51`/`51`/`00591`/`0051` 前缀也可，服务端会截取后 8 位 | `WALLET_PARAM_INVALID` |
| `typeCode is invalid` | 钱包类型不存在 | `WALLET_PARAM_INVALID` |
| `xxx not support otp` | 该钱包类型不支持 OTP 流程 | `WALLET_NOT_SUPPORTED` |
| `account not found`（上游原文）/ `account not registered` | 上游侧找不到账号 | `WALLET_ACCOUNT_NOT_FOUND` |
| `account bind other user` | 账号已绑定到其他用户 | `WALLET_ACCOUNT_BIND_CONFLICT` |
| `This account is already bound on another platform. Please unbind it on that platform before re-binding` | `/saasBindApp`、`/saasAppBankList` 的绑定归属冲突 | `WALLET_ACCOUNT_BIND_CONFLICT` |
| `account unauthorized` | 账号不存在、未绑定到当前用户，或被禁用/封禁（本地「账号查不到」统一用这条） | `WALLET_ACCOUNT_UNAUTHORIZED` |
| `account unauthorized. no main account` | **仅 `paytmbusinessotp`**：验码通过但网关判定该手机号不是商户主账号（`is_owner=false` 或 `isMerchant=0`），子账号不能用于代收/代付，绑定被拒绝 | `WALLET_ACCOUNT_UNAUTHORIZED` |
| `no upi available` | 账号能登录但拿不到收款地址（收款的 VPA 与钱包主 VPA 都为空；paytmbusinessotp 上游未返回收款字段时也是这条） | `WALLET_NO_UPI_AVAILABLE` |
| `retry again` | 同类请求正在处理（分布式锁未释放），稍后重试 | `WALLET_UPSTREAM_ERROR` |
| `third pay error` | 上游钱包返回失败，`message` 里可能带上游原文 | 按上游原文归类，认不出则 `WALLET_UPSTREAM_ERROR` |
| `sync bill failed` | 拉账单失败（登录态失效、上游报错等），原因不明确 | `WALLET_UPSTREAM_ERROR` |
| `sync bill failed. HTTP 429` | 拉账单被上游限流；限流冷却期内（数分钟）再次请求也是这条，稍后重试即可 | `WALLET_OTP_RATE_LIMITED` |
| `sync bill failed. HTTP 403` | 拉账单被上游/代理拒绝访问；换代理或稍后重试即可，不是账号本身的问题 | `WALLET_ACCESS_FORBIDDEN` |

### 1.7 钱包类型 typeCode

| 分类 | typeCode |
| --- | --- |
| OTP 类（`otpType`） | `mobikwikotp_v2`、`mobikwikotp`、`phonepebusiness`、`paytmbusiness`、`paytmbusinessotp`、`amazonpay`、`airtel`、`freecharge`、`phonepeotp`、`bharotp`、`yapeotp`、`navi` |
| 应用类（`appType`） | `mobikwik`、`phonepe`、`phonepepay`、`paytm`、`bhar`、`mobikwik_wallet_auto_buy`、`yape`、`easypaisa`、`jazzcash`、`altoken` |

- 支持代收（`sell`）：`bhar`、`paytm`、`phonepe`、`phonepepay`、`easypaisa`、`freecharge`、`mobikwik`、`mobikwikotp_v2`、`mobikwikotp`、`airtel`、`amazonpay`、`phonepebusiness`、`paytmbusiness`、`paytmbusinessotp`、`phonepeotp`、`bharotp`、`mobikwik_wallet_auto_buy`、`yape`、`yapeotp`、`navi`、`jazzcash`、`altoken`
- 支持代付（`buy`）：`paytm`、`phonepe`、`phonepepay`、`easypaisa`、`mobikwik`、`mobikwikotp`、`amazonpay`、`mobikwikotp_v2`、`freecharge`、`phonepeotp`、`mobikwik_wallet_auto_buy`、`yape`、`yapeotp`、`jazzcash`、`altoken`

> `phonepe` 与 `phonepepay` 是同一套 PhonePe 应用接口的两种账号类型：`phonepepay` 走 PIN 校验绑定，
> 支持余额查询与代付，需要先调 `3.6 查询银行列表` 拿到 `bankAccountId` / `vpa` 再绑定；
> `phonepe` 不校验 PIN、不支持余额/代付。两者的账单同步共用同一套上游接口。

> `easypaisa`（Easypaisa，巴基斯坦）是 App 类钱包：登录凭据由改包 App 上报、保存在账号的 `appToken`（JSON），
> 绑定时由服务端注入 easypaisa 网关。币种为 `PKR`；收款地址优先取上报凭据里的 `iban`（Raast 入账账号），
> 没有时才查 Raast 别名，再没有退回手机号；
> 代付 `payType=vpa` 传 Raast 别名或收款手机号，`payType=bank` 传银行账号 + 银行代码
> （银行列表 `/saasAppBankList` 返回的 `accountId`，即上游 `stateBankBicCode`，放在 `ifsc` 字段）。
> `payType=vpa` 时上游要求手机号走对通道：**easypaisa 本行钱包号码走 `Easypaisa`，JazzCash / 跨钱包号码走
> `Mobile Number`**，通道用错会得到 `PWM80422 couldn't find account number`。服务端按号段自动判断
> （Telenor 0340–0349 走 `Easypaisa`，其余走 `Mobile Number`），也可用 `aliasType` 显式指定；
> 通道不匹配时自动换另一个手机号通道重试一次（询价阶段失败，不会重复扣款）。
> 另支持 `3.7 查询账号类型`（personal / business / unknown）与 `3.8 查询账户限额`（支出/收入的日/月/年额度）。
>
> **凭据要求**：上报的凭据里**强烈建议带 `login_body`（上次成功登录的原始请求体）+ `login_signature`**。
> token 过期时网关会原样重放这次登录自动续期，不需要 PIN；缺这两个字段才会退回 PIN 自算签名，
> 后者对 `osVersion` / `macInfo` 极敏感，容易失败。
>
> **401 自动处理**：任一查询/代付接口遇到 401 时，服务端会先重推凭据并主动调网关重登，
> 重登成功则自动重试一次；重登失败或重试仍 401，账号会被置为 `ban` 并返回
> `account unauthorized`（`WALLET_ACCOUNT_UNAUTHORIZED`），此时需要人工重新上传凭据
> （常见原因 `relogin_error=URM90040`：需先在 App 里过指纹 BVS）。
>
> **出口问题自动换代理**：重登返回 `upstream_transport_error` / `upstream_timeout` /
> `upstream_unavailable` / `upstream_http_error`（出站请求没拿到上游 HTTP 响应，多为当前
> 代理出口连不上 `api.easypaisa.telenorbank.pk`）时，服务端会自动换一个 **PK 区代理**、
> 落库后重试重登，最多 3 次；换代理后仍不通才置 `ban`。
> `relogin_failed`（上游明确拒绝，如需过指纹 BVS）不换代理，直接按失败处理。

> `jazzcash`（JazzCash，巴基斯坦）是 App 类钱包：登录会话由改包 App 上报、保存在账号的 `appToken`（JSON），
> 绑定时由服务端注入 jazzcash 网关。币种 `PKR`。
> - 收款地址：`/saasVpa` 返回 `GET /api/v1/profile` 的 `data.iban`。profile 没有 iban 说明账号没有可用的
>   收款账号，直接返回 `account unauthorized. no upi available`（不再退回 `tillNumber` / 手机号）。
> - 余额：上游字段拼写是 `avaliableBalance`，服务端按此读取。
> - 代付：`payType=vpa` 走**钱包互转**，`vpa` 必须是 `03` 开头本地手机号（不支持 Raast 别名）；
>   `payType=bank` 走 IBFT，`ifsc` 传银行代码，需额外传 `bankName`；
>   收款方本身是钱包账号时传 `otherWallet=true`（此时 `bankName` 可空，网关按钱包通道处理）。
> - 会话失效由网关自动重登重试一次；网关仍报账号不存在 / 冷却时账号会被置 `ban`。
> - **对外手机号统一成 `0` 开头 11 位**：`923001234567` / `+923001234567` / `3001234567` 都会归一成
>   `03001234567`；`921` 开头的老格式（`921195040875`）按 `03195040875` 处理。只校验位数与前导 0，
>   不限制号段。归一后不是 11 位返回参数错误 `jazzcash phone must be 11 digits like 03001234567`。
> - **调网关时**转成网关的国际格式：本地 `03` 号段去掉 `03` 加 `921`（`03195040875` → `921195040875`，
>   与上游报文 `INITIATOR_MSISDN` 一致）；非 `03` 号段按「去掉前导 `0`，加 `92`」。本地号会被当成另一个账号。
> - 账单：网关 `/api/v1/transactions` 返回大写字段（`TRANS_ID` / `TRX_DTTM` / `GROSS_AMT` / `TRX_TYPE`），
>   方向按 `AC_FROM` / `AC_TO` 是否为本账号判断，对方信息取 `CONTEXT_DATA`。`utr` 等于交易号。
>   系统返现（`Incentive Payment`，`INITIATOR_NAME=SP`）没有发起人，`payer` 记为「收款原因 - 原商户」，
>   `sourceTxnId` 记原交易号（`CONTEXT_DATA.OriginalOrderId`），可与原二维码收款对账。

> `yape` 与 `yapeotp` 是同一钱包（Yape，秘鲁）的两种接入方式：`yape` 走 `saasBindApp` 绑定，
> `yapeotp` 走 `saasOtpSend` + `saasOtpVerity`（设备绑定 + 人脸 + 短信验证码），
> 绑定完成后的余额、账单、收款地址、代付、头像接口完全一致，详见 2.7。

> `altoken`（Altoken，玻利维亚）是 App 类钱包：`appToken` 由改包 App 上报（保存设备档案等账号数据），
> 登录 PIN **不放在 appToken 中**，由绑定接口 `saasBindApp` 的 `pin` 字段提交并在绑定成功后保存到账号。
> 币种为 `Bs`；对外手机号为 8 位本地号，支持 `+591` / `591` / `00591` 前缀，归一后取后 8 位。
> - 人脸验证：支付能力需要先调 `verifyFace`。支持两种方式：
>   1. 完整 SDK 人脸采集数据 `face_data`（包含 `imageJpegBase64`、`faceCoordinates`、`hint`、`metadata`、`clientGuid` 等，网关直接复用 SDK 坐标与 metadata，跳过本地照片预处理），可通过 `saasBindApp` 的 `faceData` 字段直接提交，或通过 `3.2 上传头像`（`typeCode=altoken`）的 `faceData` 字段上传并保存为 `resBak/altokenpic/{手机号}.json`；
>   2. 普通图片 `selfie_b64`，通过 `3.2 上传头像`（`typeCode=altoken`）上传图片并保存为 `resBak/altokenpic/{手机号}.jpg`（与 Yape 的 `yapepic` 分开），绑定时服务端读取图片转 base64 调用 `verifyFace`。
>   绑定请求带 `faceData` 或已上传 face_data 文件时优先使用 `face_data`，否则回退 `selfie_b64`；`verifyFace` 返回的新 session 会被保存。
> - 绑定：`saasBindApp` 必传 `pin`（登录 PIN）；服务端用手机号 + PIN + appToken 中的设备档案调 `makeSession` + `login`。
>   session 过期（`-50301`/`-50300`）自动 `login` 刷新后重试；session 无效（`-50200`）用账号保存的 PIN 重新
>   `makeSession` + `login` 后重试一次。
> - 余额：`/saasGetBal` 读取 `data.clientAccountInfo.availableBalance`，币种 `Bs`。
> - 收款地址：`/saasVpa` 优先返回账户展示号（`accountCodeDisplay`），没有时回退账号手机号。
> - 银行列表：`/saasAppBankList` 调网关 `getBanks`，返回项 `accountId` 即银行代码、`bankName` 即银行名称。
> - 代付：`/saasPay` 仅支持 `payType=bank`；`ifsc` 传银行代码，`bankName` 可传，未传时按 `ifsc` 从银行列表解析；
>   网关按 `destinationBankCode` 自动路由 Banco Sol 行内(1017)/其他银行。`payeeName` 在非 Banco Sol 时必传，
>   Banco Sol 可省略（网关内部校验收款户名）；成功返回 `voucher` 作为 `txnId`。
> - 账单：`/saasGetTrans` 分页拉取 `getMovements`，`debitCredit=Debit` 记为 `SENT_PAYMENT`，`Credit` 记为
>   `RECEIVED_PAYMENT`；`voucher` 同时作为 `txnId` / `utr`。

> 接口参数里的 `userID` 一律被忽略，服务端用 API Key 绑定的用户强制覆盖，无需传递。

---

## 2. 基础接口

### 2.1 获取钱包列表

```
POST /saasBankList
```

**请求参数**：无（请求体传 `{}`）。

**响应**：`SaasBankListDto` 数组，仅返回后台启用且类型可识别的钱包。

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `name` | String | 钱包名称，如 `Yape` |
| `code` | String | 钱包类型 `typeCode` |
| `type` | String | `otp` 或 `app`，决定后续走 OTP 流程还是绑定流程 |
| `downloadUrl` | String | App 下载地址，没有时为空串 |
| `sell` | Boolean | 是否支持代收 |
| `buy` | Boolean | 是否支持代付 |

**示例**：

```json
{
  "code": 1,
  "message": "success",
  "englishMessage": null,
  "data": [
    {
      "name": "Yape",
      "code": "yape",
      "type": "app",
      "downloadUrl": "/api/consumer/res/download/yape.apk",
      "sell": true,
      "buy": true
    }
  ]
}
```

---

### 2.2 发送 OTP

```
POST /saasOtpSend
```

适用 `otpType` 列表中的钱包。

**请求参数**：

| 字段 | 类型 | 必传 | 说明 |
| --- | --- | --- | --- |
| `phone` | String | 是 | 10 位印度手机号；带 `+91` 前缀会自动去掉。**`yapeotp` 例外：8 位本地号，可带 `+51`/`51`/`00591`/`0051`，服务端截取后 8 位** |
| `typeCode` | String | 是 | 必须是 1.7 中 `otpType` 的类型 |
| `password` | String | 条件 | `paytmbusiness` 必传；**`yapeotp` 传 Yape 登录 PIN，必传** |
| `ua` | String | 条件 | `phonepebusiness` 必传 |
| `token` | String | 条件 | `phonepebusiness` 必传 |
| `picBase64` | String | 条件 | **仅 `yapeotp` 使用**：人脸照片 base64（可带 `data:image/jpeg;base64,` 前缀，最大 5 MB）。新设备首次绑定必须过人脸；不传则读取 `3.2 上传头像` 落盘的照片 |
| `proxyIp` | String | 否 | 指定出口代理 |
| `proxyPort` | Integer | 否 | 代理端口 |
| `proxyUsername` | String | 否 | 代理用户名 |
| `proxyPassword` | String | 否 | 代理密码 |
| `sendWhatApps` | Boolean | 否 | 是否通过 WhatsApp 下发，默认 `false` |
| `deliveryType` | String | 否 | **仅 `navi` 使用**：OTP 下发渠道，`TEXT`（默认，短信）/ `RCS`；其它取值返回参数错误 |

**响应**：`SaasOtpSendRespDto`

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `requestId` | String | 本次 OTP 会话 ID，校验时原样回传 |
| `timestamp` | Long | 发送时间戳（毫秒） |
| `expireIn` | Long | 有效期 |
| `message` | String | 附加提示 |

**示例**：

```json
{ "phone": "9876543210", "typeCode": "mobikwikotp", "sendWhatApps": false }
```

```json
{ "phone": "987654321", "typeCode": "yapeotp", "password": "123456" }
```

```json
{
  "code": 1,
  "message": "success",
  "englishMessage": null,
  "data": {
    "requestId": "66f1c2a0e4b0a1b2c3d4e5f6",
    "timestamp": 1783420800000,
    "expireIn": 300,
    "message": "OTP sent"
  }
}
```

**注意**：

- 同一 `phone + typeCode` 在 60 秒内重复调用会**直接返回缓存结果**（`requestId` 不变），不会重复下发短信。
- 如果账号已存在但状态不是启用，会先清空其绑定关系再重新走 OTP 流程。
- `yapeotp` 的完整流程（设备注册 → 人脸 → 短信）见 2.7。

---

### 2.3 校验 OTP

```
POST /saasOtpVerity
```

**请求参数**：

| 字段 | 类型 | 必传 | 说明 |
| --- | --- | --- | --- |
| `otp` | String | 是 | 用户收到的验证码 |
| `requestId` | String | 是 | 2.2 返回的 `requestId` |
| `email` | Boolean | 否 | 是否走邮箱验证码，默认 `false`；也接受 `isEmail` 这个字段名 |

**响应**：`Boolean`，`true` 表示校验通过。

**示例**：

```json
{ "otp": "123456", "requestId": "66f1c2a0e4b0a1b2c3d4e5f6", "email": false }
```

**注意**：

- 账号已经是启用状态且已绑定当前用户时，直接返回 `true`，不再调用上游校验。
- `yapeotp`：验证码错误或超过重试次数返回 `incorrect otp`；校验通过后账号状态变为启用并绑定到当前用户。
  如果 2.2 已经完成设备关联（例如该设备此前已绑过，`message` 为 `account already logged in, no otp required`），
  本接口会直接返回 `true`。

---

### 2.4 查询收款地址

```
POST /saasVpa
```

**请求参数**：

| 字段 | 类型 | 必传 | 说明 |
| --- | --- | --- | --- |
| `phone` | String | 是 | 账号手机号 |
| `typeCode` | String | 是 | 钱包类型 |

**响应**：`UpiDto` 数组

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `pa` | String | 收款地址（UPI ID）。**Yape / Yape OTP 没有 UPI，返回账号手机号** |
| `pn` | String | 收款人姓名 |
| `isAdmin` | Boolean | 是否为管理员账号 |

**示例**：

```json
{ "phone": "987654321", "typeCode": "yape" }
```

```json
{
  "code": 1,
  "message": "success",
  "englishMessage": null,
  "data": [
    { "pa": "987654321", "pn": "Juan Perez", "isAdmin": false }
  ]
}
```

**注意**：

- 账号必须已绑定到当前 API Key 所属用户，否则返回 `account unauthorized`。
- 结果缓存 10 秒；同一账号并发请求会串行执行。
- `bhar` / `bharotp` 会返回该账号在 BharatPe 上的全部收款 UPI（`ui/v1/profile` 的 `qr_layer.vpas`），
  所以一个账号可能出现多条 `pa`；上游标记为失效的状态会被跳过，一个都取不到时退回收款二维码。
- Yape / Yape OTP 会先查一次余额做探活，登录态失效（`-50200`）时会把账号置为封禁并返回 `account unauthorized`。
- `phonepepay` 只返回绑定账号 `accRefId` 对应银行账户下的 VPA，不会混入同一手机号下其他银行账户。
- `altoken` 优先返回账户展示号（`accountCodeDisplay`），没有时回退账号手机号（8 位本地号）。

---

### 2.5 查询账单

```
POST /saasGetTrans
```

**请求参数**：

| 字段 | 类型 | 必传 | 说明 |
| --- | --- | --- | --- |
| `startTime` | Long | 是 | 开始时间（毫秒时间戳），闭区间 |
| `endTime` | Long | 是 | 结束时间（毫秒时间戳），闭区间 |
| `phone` | String | 是 | 账号手机号 |
| `typeCode` | String | 是 | 钱包类型 |
| `page` | Integer | 否 | 页码，从 1 开始，默认 `1` |
| `pageSize` | Integer | 否 | 每页条数，默认 `20` |
| `onceMaxPage` | Integer | 否 | 本次同步上游账单最多翻页数，默认 `6`；非正数按默认值处理 |

**响应**：`PageResult<HistoryTradeVo>`，`data` 内每条记录字段如下：

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `_id` | String | 账单记录 ID |
| `type` | String | `SENT_PAYMENT`（支出）/ `RECEIVED_PAYMENT`（收入） |
| `phone` | String | 钱包账号手机号 |
| `payee` | String | 收款方 |
| `payer` | String | 付款方 |
| `amount` | String | 金额，两位小数字符串 |
| `currency` | String | 币种，Yape 为 `PEN` |
| `status` | String | `SUCCESS` / `PENDING` / `FAILED` 等 |
| `additionalDetail` | String | 附言/备注 |
| `txnDate` | Long | 交易时间（毫秒时间戳） |
| `txnId` | String | 交易号 |
| `utr` | String | 银行流水号；没有时是空串 |
| `bindUserID` | String | 固定空串（不对外暴露归属） |
| `error` | String | 失败原因 |
| `manual` | String | 人工标记 |
| `accountType` | String | 钱包类型 `typeCode` |
| `createTime` | String | 入库时间，`yyyy-MM-dd'T'HH:mm:ss.SSS'Z'` |
| `billType` | String | 账单分类 |
| `sourceFrom` | String | `balance`（余额）/ `bank`（银行流水） |

**示例**：

```json
{
  "startTime": 1782403200000,
  "endTime": 1783420800000,
  "phone": "987654321",
  "typeCode": "yape",
  "page": 1,
  "pageSize": 20
}
```

```json
{
  "code": 1,
  "message": "success",
  "englishMessage": null,
  "data": {
    "pageNum": 1,
    "pageSize": 20,
    "total": 1,
    "pages": 1,
    "data": [
      {
        "_id": "66f1c2a0e4b0a1b2c3d4e5f6",
        "type": "RECEIVED_PAYMENT",
        "phone": "987654321",
        "payee": "987654321",
        "payer": "912345678",
        "amount": "100.00",
        "currency": "PEN",
        "status": "SUCCESS",
        "additionalDetail": "Pago de prueba",
        "txnDate": 1783405205000,
        "txnId": "0123456",
        "utr": "0123456",
        "bindUserID": "",
        "error": null,
        "manual": null,
        "accountType": "yape",
        "createTime": "2026-11-05T10:20:05.000Z",
        "billType": null,
        "sourceFrom": "bank"
      }
    ]
  }
}
```

**注意**：

- 查询前会先增量同步一次该账号的最新账单（受账号创建时间、最近 30 天、`startTime` 三者较晚者限制），再查本地库，所以首次调用可能稍慢。
- `phonepe` 与 `phonepepay` 共用同一套 PhonePe 账单接口，两种类型的账号都能查。
- **Yape 服务端只保留最近 3 个月流水**，同步也只回溯 3 个自然月，更早的数据查不到。
- `type` 只返回收支两类；`SUCCESS` 但没有 `utr` 的记录会显示为 `PENDING`；`utr` 为 `no utr` / `history utr` 时统一返回空串。
- 同一账号的同步有分布式锁，并发调用会等待，最长 60 秒。
- `altoken` 账单来自网关 `getMovements` 分页数据（`data.histories`），`debitCredit=Debit` 记为 `SENT_PAYMENT`、`Credit` 记为 `RECEIVED_PAYMENT`，`voucher` 同时作为 `txnId` / `utr`，币种 `Bs`。

---

### 2.6 解绑钱包

```
POST /saasWalletLogout
```

**请求参数**：

| 字段 | 类型 | 必传 | 说明 |
| --- | --- | --- | --- |
| `phone` | String | 是 | 账号手机号 |
| `typeCode` | String | 是 | 钱包类型 |

**响应**：无 `data`（`data: null`）。

**示例**：

```json
{ "phone": "987654321", "typeCode": "yape" }
```

**注意**：

- 只解绑**当前用户**名下的账号：`bindUserID` 清空、状态重置为 `INIT`，同时把用户 ID 记入历史绑定列表。
- 账号已绑定其他用户时不会报错，但也不会解绑（匹配不到记录）。同一账号重复解绑返回成功。
- Yape / Yape OTP 手机号会先做归一化（支持 `+51` 等前缀）。

---

### 2.7 Yape OTP 设备绑定流程（`yapeotp`）

`yapeotp` 与 `yape` 是同一个 Yape 钱包，区别只在**登录信息的获取方式**：`yape` 由 App 上报加密登录数据后调
`3.1 绑定钱包`；`yapeotp` 完全由服务端通过网关的设备绑定接口完成，需要账号 **手机号 + PIN**，新设备还要再过一次**人脸**。

对调用方来说，流程与普通 OTP 钱包一致，只是多两件事：**带 PIN**、**准备人脸照片**。

**步骤**

1. **准备人脸照片**（可选，但新设备首次绑定必需）
   - 调 `3.2 上传头像`（`typeCode=yapeotp`）把照片存到服务端，或
   - 直接在 `2.2 发送 OTP` 里带 `picBase64`。
2. **发送 OTP** `POST /saasOtpSend`
   ```json
   { "phone": "987654321", "typeCode": "yapeotp", "password": "123456" }
   ```
   服务端依次执行：设备注册 → （新设备）人脸校验并自动下发短信 → （人脸过了但短信没发出）自动重发短信。
   返回的 `requestId` 用于下一步，`expireIn` 为 `60`。
   - `message = "account already logged in, no otp required"`：该设备已关联过，登录已完成，**无需再校验 OTP**
     （仍可调用 2.3，会直接返回 `true`）。
3. **校验 OTP** `POST /saasOtpVerity`
   ```json
   { "otp": "123456", "requestId": "66f1c2a0e4b0a1b2c3d4e5f6" }
   ```
   校验通过返回 `true`，账号变为启用并绑定到当前用户；之后即可使用 2.4 / 2.5 / 3.3 / 3.4 等接口。

**常见错误**

| 错误信息 | 说明 |
| --- | --- |
| `pin is required` | 未传 `password`（Yape PIN） |
| `yape phone must be 8 digits` | 手机号不是 8 位且无法按国家码归一化 |
| `selfie is required, please upload the face picture first` | 新设备需要人脸，但既没传 `picBase64` 也没有已上传的照片 |
| `account is binding user ID.` | 该账号已绑定其他用户，不能重复走 OTP 绑定 |
| `Proxy is null. Unable to submit.` | 未指定代理且代理池取不到可用代理 |
| 网关返回的错误标题（如 `We couldn't find your account`） | 上游失败，原文透出，通常是手机号/PIN 错误 |
| `incorrect otp` | 验证码错误或超过重试次数 |
| `network error` | 网络异常，可重试 |

> 右列对应的 `bizCode` 见 1.6.1：`pin is required`/`yape phone must be 8 digits`/`selfie is required…` →
> `WALLET_PARAM_INVALID`；`account is binding user ID.` → `WALLET_ACCOUNT_BIND_CONFLICT`；
> `Proxy is null…` → `WALLET_PROXY_UNAVAILABLE`；`incorrect otp` → `WALLET_OTP_INVALID`；
> `network error` → `WALLET_NETWORK_ERROR`；网关错误标题 → `WALLET_UPSTREAM_ERROR`。

**注意**：

- 同一 `phone + typeCode` 有 60 秒结果缓存，成功后 60 秒内重复调 `saasOtpSend` 只会返回缓存的 `requestId`，
  不会真的重新请求网关；发码失败不会写缓存，失败后可直接重试。
- 设备档案和会话都会落库：再次调 `saasOtpSend` 时会带上已有设备信息重新注册，网关认得这台设备时
  （已关联完）直接返回登录态，`message` 为 `account already logged in, no otp required`；仍需要人脸时才会重做人脸校验。
  如果人脸通过但短信下发失败，同一次调用内会自动重发短信，不需要调用方重刷人脸。
- `yapeotp` 与 `yape` 各自独立建账号（同一手机号可以同时存在两个类型的账号），互不影响。

---

## 3. 应用钱包

### 3.1 绑定钱包

```
POST /saasBindApp
```

适用 `appType` 列表中的钱包（`saasOtpSend` 走 OTP 流程，本接口走账号绑定）。

**请求参数**：

| 字段 | 类型 | 必传 | 说明 |
| --- | --- | --- | --- |
| `phone` | String | 是 | 账号手机号。Yape 为 8 位，可带 `+51`/`51`/`00591`/`0051`；Altoken 为 8 位，可带 `+591`/`591`/`00591` |
| `typeCode` | String | 是 | 钱包类型；`mobikwik_wallet_auto_buy` 与 `mobikwik`、`phonepe` 与 `phonepepay` 互为兼容类型，找不到本类型账号时会按兼容类型查 |
| `pin` | String | 条件 | **`phonepepay` 必传**：UPI PIN；**`altoken` 必传**：Altoken 登录 PIN；**`mobikwik`** 选填，见下方两种绑定状态 |
| `bankAccountId` | String | 条件 | **`phonepepay` 必传**：`3.6 查询银行列表` 返回的 `accountId` |
| `vpa` | String | 条件 | **`phonepepay` 必传**：该 bankAccountId 下的收款 VPA |
| `bankName` | String | 否 | **`phonepepay`**：银行名称，可原样回传银行列表里的值 |
| `bankAccountNo` | String | 否 | **`phonepepay`**：银行账号，可原样回传银行列表里的值 |
| `proxyIp` | String | 否 | 指定出口代理，绑定成功后会落库 |
| `proxyPort` | Integer | 否 | 代理端口 |
| `proxyUsername` | String | 否 | 代理用户名 |
| `proxyPassword` | String | 否 | 代理密码 |
| `faceData` | String | 否 | **仅 `altoken`**：完整 SDK 人脸采集数据的 JSON 字符串（`imageJpegBase64`、`faceCoordinates`、`hint`、`metadata`、`clientGuid` 等），服务端会校验 JSON 合法性；传了则解析后作为 `face_data` 调用 `verifyFace`，优先于已上传的图片/face_data 文件 |

**响应**：`Boolean`，`true` 表示绑定成功。

**示例**：

```json
{
  "phone": "987654321",
  "typeCode": "yape"
}
```

```json
{
  "phone": "9876543210",
  "typeCode": "phonepepay",
  "pin": "123456",
  "bankAccountId": "acc_0001",
  "vpa": "9876543210@ybl",
  "bankName": "State Bank of India",
  "bankAccountNo": "XXXXXXX8020"
}
```

**注意**：

- 账号必须已存在（先由运营/后台导入），否则返回 `account unauthorized`（`WALLET_ACCOUNT_UNAUTHORIZED`）。
- 账号已绑定其他用户时返回 `This account is already bound on another platform. Please unbind it on that platform before re-binding`
  （`WALLET_ACCOUNT_BIND_CONFLICT`）。
- `phonepepay` 必传 `pin` / `bankAccountId` / `vpa`，三者缺一返回参数错误；绑定时会用 PIN 查一次余额做校验，
  失败返回 `pin is error` 或 `bind error, please try again`。
- 绑定成功后账号类型会落到「本次使用的实现」对应的类型：以 `mobikwik_wallet_auto_buy` 身份绑定老 `mobikwik` 账号会迁移成
  `mobikwik_wallet_auto_buy`，以 `phonepepay` 身份绑定老 `phonepe` 账号会迁移成 `phonepepay`。
  请尽量使用与账号一致的 `typeCode`；反方向（如 `phonepe` 调本接口去绑 `phonepepay` 账号）会把账号类型改回 `phonepe`，
  该账号之后不再支持余额查询与代付。
- 本接口不处理头像；需要更新 Yape 头像请调 `3.2 上传头像`。
- 绑定时会用解析到的代理重新登录一次，既能校验账号数据，也能确认代理可用；登录失败返回 `login failed`
  （`WALLET_LOGIN_FAILED`）。
- **`mobikwik` 有两种绑定状态**：
  - 带 `pin` + `bankAccountId` + `vpa`（三者必须同时传）：绑定后支持 `3.3 查询余额` 与 `3.4 发起代付`；
    绑定时会用 PIN 查一次余额做校验，失败返回 `pin is error`；
  - 三者都不传：只做收款查询（`2.4 查询收款地址`），`/saasGetBal` 与 `/saasPay` 返回 `not support`。
  只传其中一两个会返回参数错误 `pin, bankAccountId and vpa are required together`。
- `yapeotp` **不走本接口**，请使用 2.2 + 2.3 的 OTP 流程（见 2.7）。
- `altoken` 必传 `pin`（登录 PIN，**不在 appToken 中**）；服务端用手机号 + PIN + appToken 中的设备档案调用
  `makeSession` + `login`。人脸验证数据可通过本接口的 `faceData` 字段直接提交，或提前通过 `3.2 上传头像`（`typeCode=altoken`）上传
  `faceData` / 图片；绑定时优先使用 `face_data`，否则回退 `selfie_b64` 调用 `verifyFace` 启用支付能力，缺少人脸数据返回
  `please upload pic`；缺少 `pin` 返回参数错误 `pin is empty`。绑定成功后 PIN 会保存到账号，session 失效时自动重建。

---

### 3.2 上传头像

```
POST /saasUploadPic
```

单独上传账号头像，与绑定流程解耦：**绑定前、绑定后都可以调用**，已存在的头像会被新图覆盖。
支持 `typeCode=yape`、`typeCode=yapeotp` 与 `typeCode=altoken`；对 `yapeotp` 来说这张图同时作为 `2.2 发送 OTP` 时的人脸照片；
对 `altoken` 来说这张图作为绑定时 `verifyFace` 的人脸照片，保存在 `resBak/altokenpic/{手机号}.jpg`（与 Yape 的 `yapepic` 分开）；
若传 `faceData` 则保存完整人脸采集数据到 `resBak/altokenpic/{手机号}.json`，绑定时优先以 `face_data` 调用 `verifyFace`。
**不校验账号是否存在/归属**，按归一化后的手机号直接落盘。

**请求参数**：

| 字段 | 类型 | 必传 | 说明 |
| --- | --- | --- | --- |
| `phone` | String | 是 | 8 位本地手机号；Yape 可带 `+51`/`51`/`00591`/`0051` 前缀，Altoken 可带 `+591`/`591`/`00591` 前缀，服务端归一后取后 8 位 |
| `typeCode` | String | 是 | `yape`、`yapeotp` 或 `altoken`，其他类型返回 `xxx not support upload pic` |
| `picUrl` | String | 条件 | 图片地址，与 `picBase64` 二选一必传 |
| `picBase64` | String | 条件 | 图片 base64，可带 `data:image/png;base64,` 前缀，与 `picUrl` 二选一必传 |
| `faceData` | String | 否 | **仅 `altoken`**：完整 SDK 人脸采集数据的 JSON 字符串（`imageJpegBase64`、`faceCoordinates`、`hint`、`metadata`、`clientGuid` 等）；服务端校验 JSON 合法性后保存为 `resBak/altokenpic/{手机号}.json`，优先于 `picUrl`/`picBase64` |

**响应**：无 `data`（`data: null`）。

**示例**：

```json
{
  "phone": "987654321",
  "typeCode": "yape",
  "picBase64": "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAA..."
}
```

```json
{ "code": 1, "message": "success", "englishMessage": null, "data": null }
```

**注意**：

- `picUrl` 与 `picBase64` 都传时以 `picUrl` 为准；两个都不传返回 `picUrl or picBase64 is required`。
- 规则：最大 5 MB，`picUrl` 下载超时 10 秒；Yape / Yape OTP 统一转成 JPEG 保存（透明区域铺白底），图片无法解码返回 `pic is not a valid image`。
- `picUrl` 仅允许公网 `http`/`https` 地址：服务端会解析目标主机并拒绝内网/回环/链路本地/保留地址；最多跟随 5 次重定向且逐跳校验，响应体超过 5 MB 或下载失败返回 `download picUrl failed`。
- Altoken 保存原始图片字节，绑定时读取并传给 `verifyFace`（需满足 Altoken 人脸照片要求：短边 ≥ 720px、长边 ≥ 1280px，比例 1.2~2.0 等）。
- **`altoken` 人脸采集数据更新**：`verifyFace` 支持 `face_data`（完整 SDK 人脸采集数据，跳过本地人脸检测与坐标合成）；通过本接口传 `faceData` 时保存为 `resBak/altokenpic/{手机号}.json`，绑定请求也支持直接传 `faceData`。`face_data` 需包含 `imageJpegBase64`、`faceCoordinates`、`hint`、`metadata`（校验 hint 归属时还需 `clientGuid`）；请求中的 `faceData` 必须传 JSON 字符串，非法 JSON 返回 `faceData must be a valid json string`。
- 不校验账号是否存在、是否绑定其他用户：只要 `phone`/`typeCode` 合法就落盘，可提前为未导入的账号准备头像。
- `yape` 与 `yapeotp` 共用同一张照片（都按手机号存储，互不区分类型）；`altoken` 单独存放在 `altokenpic` 目录，与 Yape 互不影响。
- 覆盖是「临时文件 + 原子替换」，不会因为编码失败留下半张旧图。

---

### 3.3 查询余额

```
POST /saasGetBal
```

**请求参数**：

| 字段 | 类型 | 必传 | 说明 |
| --- | --- | --- | --- |
| `phone` | String | 是 | 账号手机号 |
| `typeCode` | String | 是 | 钱包类型 |
| `wallet` | Boolean | 否 | **仅 `mobikwik`**：`true` 查钱包（Pocket UPI）余额，默认 `false` 查银行卡余额 |

**响应**：`SaasGetBalanceRespDto`

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `amount` | BigDecimal | 当前余额 |
| `lastUpdateTimestamp` | Long | 余额对应的时间戳（毫秒） |

**示例**：

```json
{ "phone": "987654321", "typeCode": "yape" }
```

```json
{
  "code": 1,
  "message": "success",
  "englishMessage": null,
  "data": { "amount": 1520.50, "lastUpdateTimestamp": 1783420800000 }
}
```

**注意**：

- 账号必须已绑定当前用户，否则 `account unauthorized`。
- `phonepepay` 支持本接口（余额按 `checkBalance` 缓存 10 分钟）；`phonepe` 不支持，返回 `not support`。
- `mobikwik` 查银行卡余额要求绑定带 `pin` + `bankAccountId`，否则返回 `not support`；
  传 `wallet=true` 改查钱包余额，**不要求绑定 PIN/银行卡**，与银行卡余额分开缓存（1 分钟）。
- `easypaisa` 支持本接口，余额按账号缓存 1 分钟，币种 `PKR`。
- `altoken` 支持本接口，读取 `data.clientAccountInfo.availableBalance`，币种 `Bs`；session 过期会自动刷新/重建后重试一次。
- Yape / Yape OTP 余额缓存 10 分钟，缓存命中时 `lastUpdateTimestamp` 是缓存写入时间，不是本次查询时间。
- 上游返回余额异常时返回 `GET Balance ERROR`。

---

### 3.4 发起代付

```
POST /saasPay
```

**请求参数**：

| 字段 | 类型 | 必传 | 说明 |
| --- | --- | --- | --- |
| `phone` | String | 是 | **付款方**账号手机号（从哪个钱包出款） |
| `typeCode` | String | 是 | 钱包类型 |
| `payType` | String | 是 | `vpa` 或 `bank` |
| `vpa` | String | 条件 | `payType=vpa` 必传，收款方收款地址。**Yape 传收款方手机号** |
| `bankAccount` | String | 条件 | `payType=bank` 必传，收款银行账号 |
| `ifsc` | String | 条件 | `payType=bank` 必传，银行代码。Yape / Yape OTP 传 3.5 里的 `bank_code`，如 `1005`（BANCO DE CREDITO / BCP）；服务端会按代码自动补上银行名称与缩写，未知代码返回 `unknown code_bank xxx, see bankName(code)` |
| `payeeName` | String | 条件 | 收款人全名。**Yape / Yape OTP 银行代付必传**；**Altoken** 非 Banco Sol(`1017`) 时必传，Banco Sol 可省略；其他钱包可忽略 |
| `amount` | String | 是 | 金额，必须大于 0；Yape / Yape OTP 会四舍五入到两位小数 |
| `wallet` | Boolean | 否 | **仅 `mobikwik`**：`true` 用钱包（Pocket UPI）余额出款，默认 `false` 走银行卡通道；钱包支付只支持整数卢比 |
| `bankName` | String | 条件 | **`jazzcash`**：`payType=bank` 且 `otherWallet` 不为 `true` 时必传；**`altoken`**：可传；未传时服务端按 `ifsc` 从银行列表解析，解析不到返回 `bankName is empty` |
| `otherWallet` | Boolean | 否 | **仅 `jazzcash`**：收款方是钱包账号时传 `true`，`bankCode` 可空（网关默认 `99`）；默认 `false` 走普通银行卡 |
| `aliasType` | String | 否 | **仅 `easypaisa`**：收款方通道，`Easypaisa`（本行钱包）或 `Mobile Number`（JazzCash / 跨钱包手机号），也接受 `MSISDN` / `JazzCash` / `easypaisa wallet` 等写法。不传时按号段自动判断（见 3.4 注意） |
| `outTradeNo` | String | 否 | 商户代付订单号（幂等键，最长 64 字符）。传了同一用户下相同 `outTradeNo` 只会真正出款一次，成功结果缓存 24 小时并原样返回；失败不缓存，可用同一单号重试。**建议所有代付请求都传，避免网络重试/请求重放导致重复出款** |

**响应**：`SaasPayRespDto`

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `txnId` | String | 上游交易号 |

**示例（Yape 代付到银行卡）**：

```json
{
  "phone": "987654321",
  "typeCode": "yape",
  "payType": "bank",
  "bankAccount": "1234567890",
  "ifsc": "1005",
  "payeeName": "Juan Perez",
  "amount": "100.00"
}
```

```json
{
  "code": 1,
  "message": "success",
  "englishMessage": null,
  "data": { "txnId": "a1b2c3d4-0000-0000-0000-000000000001" }
}
```

**注意**：

- 账号必须已绑定当前用户，否则 `account unauthorized`（`WALLET_ACCOUNT_UNAUTHORIZED`）。
- `phonepepay` 支持本接口，`payType` 传 `vpa` 或 `bank`；`phonepe` 不支持，返回 `not support`。
- `mobikwik` 银行卡通道要求「可支付」绑定额（带 `pin` + `bankAccountId`）；
  `payType=bank` 时 `bankAccount` + `ifsc` 会拼成 `bankAccount@ifsc.ifsc.npci` 作为收款 VPA；
  **`wallet=true` 走 Pocket UPI 钱包余额支付，不需要 PIN**，金额必须是整数卢比，
  非整数返回参数错误 `Pocket UPI requires whole rupees`。
- `easypaisa` 支持本接口：`payType=vpa` 的 `vpa` 传收款方 Raast 别名或收款手机号；
  `payType=bank` 的 `ifsc` 传银行代码（`/saasAppBankList` 返回的 `accountId`）。金额单位 `PKR`。
  `payType=vpa` 的通道（`alias_type`）选择：
  - 不传 `aliasType` 时按号码特征自动判断：Telenor 号段（`0340`–`0349`，如 `03451234567` / `+923451234567`）
    走 `Easypaisa` 本行钱包；其它运营商号段及跨钱包走 `Mobile Number`（JazzCash）；非手机号（Raast 别名）走 `Mobile Number`。
  - 可传 `aliasType` 显式指定，取值同上（大小写不敏感，`MSISDN` / `mobile` / `JazzCash` 等价于 `Mobile Number`，
    `easypaisa wallet` 等价于 `Easypaisa`；其它取值原样透传给上游）。
  - 上游返回 `PWM80422 couldn't find account number` / `ESB99999`（通道与号码不匹配）时，服务端自动换另一个
    手机号通道重试一次。这类失败发生在询价阶段，未扣款，可安全重试；其它失败不会重试，避免重复出款。
  - `payType=bank` 固定走 `Account Number`，`ifsc` 即 `bank_code`。
- `altoken` 支持本接口：**仅支持 `payType=bank`**；`bankAccount` 传收款账号，`ifsc` 传银行代码（`/saasAppBankList`
  返回的 `accountId`），`bankName` 可传，未传时服务端按银行代码从银行列表解析，解析不到返回 `bankName is empty`。
  网关按 `destinationBankCode` 自动路由：Banco Sol(`1017`) 行内转账可省略 `payeeName`（网关自动校验收款户名并处理），
  其他银行 `payeeName` 必传（缺失返回 `payeeName is empty`）。成功返回的 `voucher` 作为 `txnId`；
  网络/网关异常返回 `Payment is being processed by the bank.`，不要直接重复提交。
- `jazzcash` 支持本接口：`payType=vpa` 只支持手机号收款（不支持 Raast 别名），服务端会先把
  `92` 前缀归一成 `0` 开头 11 位；不是手机号返回参数错误
  `jazzcash wallet transfer only supports mobile number receiver`；`payType=bank` 的 `ifsc` 是银行代码，
  普通银行卡还需 `bankName`，收款方为钱包账号时传 `otherWallet=true` 即可省掉 `bankName`。
  - `bankAccount` 可以直接传整条 IBAN（`PK08FAYS3259704000004624`），服务端会剥掉
    `PK + 2 位校验位 + 4 位银行代码`，只把账号部分发给上游；纯账号原样透传。
  - `ifsc`（银行代码）取 JazzCash 的银行代码，完整对照表见 3.6 末尾「jazzcash 银行代码对照表」
    （如 Faysal Bank Limited = `52`，Meezan Bank Limited = `66`）。
    服务端还会把成功出款学到的 `bankCode + bankName` 记进缓存，可用 `/saasAppBankList`
    （`typeCode=jazzcash`）查询，返回项的 `accountId` 即银行代码。
  失败时 `message` 形如 `init: upstream_error (ESB99999)`，`stage` 标明停在哪一步（`validation` / `init` / `confirm`）。
- Yape / Yape OTP `payType=vpa` 时会先用收款手机号查询收款人全名，查不到则失败
  （`validateAccount failed, target name is empty`，`WALLET_PARAM_INVALID`）。
- **超时/网络异常的语义**：如果转账请求已经发出但没拿到结果，返回
  `Payment is being processed by the bank.`（`WALLET_PAYMENT_PROCESSING`）。此时**不要直接重试**，应通过 2.5 查询账单或人工对账确认结果，
  避免重复出款。转账未发出时的网络问题返回 `network error`（`WALLET_NETWORK_ERROR`）。
- 上游明确失败时返回 `third pay error` 或上游原始错误信息（`WALLET_UPSTREAM_ERROR`，除非原文能归到更具体的类别）。

---

### 3.5 Yape 银行代码（`ifsc`）

`payType=bank` 且 `typeCode=yape` 或 `yapeotp` 时，`ifsc` 传下表的 `bank_code`。服务端按代码查出银行名称与缩写，
作为 `bank_name` / `bank_acronym` 提交给 Yape；**代码必须与下表完全一致**（区分大小写，含 `MLD` 前缀），
不在表中的代码会返回 `unknown code_bank <code>, see bankName(code)`。

| bank_code | 银行名称 | 缩写 |
| --- | --- | --- |
| `1001` | BANCO NACIONAL DE BOLIVIA | BNB |
| `1003` | BANCO MERCANTIL | BME |
| `1005` | BANCO DE CREDITO | BCP |
| `1007` | BANCO DE LA NACION ARGENTINA | BNA |
| `1009` | BANCO BISA | BIS |
| `1014` | BANCO UNION | BUN |
| `1016` | BANCO ECONOMICO | BEC |
| `1017` | BANCO SOL | BSOL |
| `1018` | BANCO GANADERO | BGA |
| `1033` | BANCO FIE S.A. | BIE |
| `1034` | BANCO FORTALEZA | FOR |
| `25009` | PANAMERICAN SAFI | SPA |
| `27002` | CIDRE IFD | ICI |
| `27003` | CRECER IFD | ICR |
| `27004` | Diaconía IFD | DIA |
| `27007` | FUNDACIÓN BOLIVIANA PARA EL DESARROLLO IFD | IFU |
| `27009` | IDEPRO IFD | IID |
| `27012` | Pro Mujer IFD. | PMIFD |
| `3001` | COOPERATIVA JESUS NAZARENO | CJN |
| `3002` | COOPERATIVA SAN MARTIN DE PORRES | CSM |
| `3003` | COOPERATIVA FÁTIMA | CFA |
| `3004` | COOPERATIVA LA MERCED | CLM |
| `3011` | Cooperativa Pio X R.L. | CPX |
| `3015` | COOPERATIVA QUILLACOLLO | CQC |
| `3016` | COOPERATIVA SAN JOSE DE PUNATA | CJP |
| `3025` | COOPERATIVA SAN MATEO | CST |
| `3029` | COOPERATIVA EDUCADORES GRAN CHACO R.L. | CEC |
| `3044` | COOPERATIVA CACEF | CCF |
| `3048` | Cooperativa Magisterio Rural de Chuquisaca | CMD |
| `51001` | LINKSER S.A. | LNK |
| `51002` | ADMINISTRADORA DE TARJETAS DE CREDITO S.A. | ATC |
| `53001` | EFECTIVO S.A | MEF |
| `74002` | BANCO PYME ECOFUTURO S.A. | BECOF |
| `74003` | BANCO PYME DE LA COMUNIDAD | PCO |
| `75003` | LA PROMOTORA EFV | VPR |
| `MLD10000` | BANCO CENTRAL DE BOLIVIA - MLD | BCBMLD |
| `MLD1004` | BANCO CENTRAL DE BOLIVIA - COMPRA DE BONOS | BCB |
| `MLD3005` | COOP SAN PEDRO LTDA. | CSP |
| `MLD3006` | COOPERATIVA LOYOLA R.L. | CAL |
| `MLD3007` | Cooperativa Catedral Tarija | 3007 |
| `MLD3010` | COOPERATIVA SAN ANTONIO R.L. | CSA |
| `MLD3012` | COOP INCA HUASI LTDA. | CIH |
| `MLD3021` | COOP TRINIDAD LTDA | CTR |
| `MLD3022` | COOP COMARAPA R.L. | CCM |
| `MLD3024` | COOPERATIVA SAN ROQUE R.L. | 3024 |
| `MLD3026` | EL CHOROLQUE R.L. | CCR |
| `MLD3027` | Cooperativa Monsenor Felix Gainza R.L. | 3027 |
| `MLD3028` | COOP MADRE Y MAESTRA LTDA. | CMM |
| `MLD3030` | COOPERATIVA CATEDRAL R.L. | CCP |
| `MLD3031` | Cooperativa Asunción R.L. | MLD |
| `MLD3033` | COOP SAN JOSE DE BERMEJO LTDA | CJB |
| `MLD3034` | Cooperativa Magisterio Rural | MLD303 |
| `MLD3036` | COOPERATIVA SAN JOAQUIN R.L. | MCJO |
| `MLD3043` | COOPERATIVA SAN CARLOS BORROMEO R.L. | CCB |
| `MLD3046` | COOPERATIVA LA SAGRADA | CLS |
| `MLD3047` | COOP PROGRESO R.L. | CPG |
| `MLD3049` | COOPERATIVA SAN FRANCISCO SOLANO S.R.L | CFS |
| `MLD3051` | COOPERATIVA SAN PEDRO DE AIQUILE R.L. | CSQ |
| `MLD3052` | Cooperativa Societaria San Martín | MLD305 |
| `MLD3054` | COOPERATIVA VIRGEN DE LOS REMEDIOS R.L. | CVE |
| `MLD3055` | COOPERATIVA ASOCIACIÓN DE PRODUCTORES DE LECHE R.L. | COO |
| `MLD3059` | COOPERATIVA HOSPICIO R.L. | 3059 |
| `MLD75001` | LA PRIMERA ENTIDAD FINANCIERA DE VIVIENDA | VL1 |
| `MLD75004` | EL PROGRESO ENTIDAD FINANCIERA DE VIVIENDA | VPG |

> 简称列里有少数值是纯数字（如 `3007`、`3024`），这是上游银行表里的原始取值，按原样提交。

---

### 3.6 查询银行列表

```
POST /saasAppBankList
```

供 `phonepepay` 绑定前选择收款账户：返回该账号在 PhonePe 下的全部银行卡与对应 VPA。
其它类型（含 `phonepe`）直接返回空数组。

`jazzcash` 例外：JazzCash 没有银行列表接口，这里返回服务端**学到的** `bankCode → bankName` 对照
（从成功出款和账单 `CONTEXT_DATA` 里补录，存 Redis 跨实例共享）。返回项的 `accountId` 就是银行代码，
代付时直接作为 `ifsc` 传回；还没学到任何银行时返回空数组。

`altoken` 通过网关 `getBanks` 实时获取银行列表，返回项的 `accountId` 即银行代码、`bankName` 即银行名称，
`accountNo` 为空串、`vpas` 为空数组；`saasPay`（`payType=bank`）时把 `accountId` 作为 `ifsc` 传回。

**请求参数**：

| 字段 | 类型 | 必传 | 说明 |
| --- | --- | --- | --- |
| `phone` | String | 是 | 账号手机号 |
| `typeCode` | String | 是 | `phonepepay`、`easypaisa`、`mobikwik`（可支付态）、`altoken` 有数据；其它类型直接返回空数组 |
| `proxyIp` | String | 否 | 指定出口代理 |
| `proxyPort` | Integer | 否 | 代理端口 |
| `proxyUsername` | String | 否 | 代理用户名 |
| `proxyPassword` | String | 否 | 代理密码 |

**响应**：`SaasAppBankListRespDto` 数组

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `accountId` | String | 银行账户 ID，绑定 `phonepepay` 时作为 `bankAccountId` 传回；`jazzcash` / `altoken` 下是银行代码（代付时作为 `ifsc`） |
| `bankName` | String | 银行名称 |
| `accountNo` | String | 银行账号（`phonepepay` 通常是掩码；`altoken` 为空串） |
| `vpas` | Array\<String\> | 该账户下的收款 VPA，绑定时任选其一作为 `vpa` 传回；`altoken` 为空数组 |

**示例**：

```json
{ "phone": "9876543210", "typeCode": "phonepepay" }
```

```json
{
  "code": 1,
  "message": "success",
  "englishMessage": null,
  "data": [
    {
      "accountId": "acc_0001",
      "bankName": "State Bank of India",
      "accountNo": "XXXXXXX8020",
      "vpas": ["9876543210@ybl", "9876543210@axl"]
    }
  ]
}
```

**注意**：

- 账号必须已存在，否则 `account unauthorized`（`WALLET_ACCOUNT_UNAUTHORIZED`）。
- 账号已绑定其他用户时返回 `This account is already bound on another platform. Please unbind it on that platform before re-binding`
  （`WALLET_ACCOUNT_BIND_CONFLICT`）。
- 只返回 `active` 的银行卡；结果缓存 10 分钟，同一账号并发请求会串行执行。
- 上游 3 次都拿不到资料时返回 `GET Bank List ERROR`。

#### jazzcash 银行代码对照表

离线对照（来源：JazzCash 上游 masterdata 接口，2026-12-04，共 49 家）。代付 `payType=bank` 时把左侧代码作为 `ifsc`、右侧名称作为 `bankName`：

| bankCode | 银行名称 |
| --- | --- |
| 75 | JS Bank Limited - Zindigi |
| 90 | First Women Bank Ltd |
| 43 | Bank Alfalah |
| 58 | Bank Makramah |
| 49 | Habib Bank Limited |
| 66 | Meezan Bank Limited |
| 64 | Standard Chartered Bank |
| 76 | Apna Microfinance Bank |
| 16 | Raqami Islamic Digital Bank |
| 48 | Allied Bank |
| 11 | SADAPAY |
| 42 | ZTBL |
| 52 | Faysal Bank Limited |
| 79 | MCB Bank Limited |
| 61 | Soneri Bank |
| 71 | Samba Bank Limited |
| 92 | HBL MFB |
| 44 | Bank Islami |
| 88 | NRSP |
| 56 | Dubai Islamic Bank |
| 98 | NBP Fund Management |
| 91 | MCB Islamic |
| 58595300000 | Mobilink Microfinance Bank Limited |
| 47 | Askari Bank |
| 99 | NayaPay |
| 32 | Mashreq Bank Pakistan Limited |
| 89 | National Bank of Pakistan |
| 81 | LOLC Microfinance |
| 51 | KASB Bank |
| 72 | Al Baraka Bank |
| 60 | United Bank Limited |
| 45 | Bank of Punjab |
| 46 | Bank Al Habib |
| 94 | Khushali Bank |
| 41 | RUPIN |
| 65 | NIB |
| 73 | Sindh Bank |
| 59 | Easypaisa Bank Limited |
| 85 | U Microfinance Bank |
| 77 | Habib Metro Bank |
| 97 | OPay |
| 86 | ABHI Microfinance Bank Limited |
| 87 | Bank of Khyber |
| 67 | Burj Bank |
| 19 | Halan Microfinance Bank |
| 17 | OneZapp |
| 13 | Digitt+ |
| 36 | Punjab Provincial Cooperative Bank Limited |
| 23 | HugoBank Limited |

#### altoken 银行代码对照表

以下为网关 `getBanks` 返回的银行代码对照（实际以 `/saasAppBankList` 实时返回为准）。代付 `payType=bank` 时把左侧代码作为 `ifsc`：

| bankCode | 银行名称 |
| --- | --- |
| 1000 | CAMARA BANCO CENTRAL MLD |
| 1001 | Banco Nacional de Bolivia |
| 1003 | Banco Mercantil Santa Cruz S.A. |
| 1004 | Banco Central de Bolivia |
| 1005 | Banco de Crédito de Bolivia |
| 1007 | BANCO DE LA NACION ARGENTINA |
| 1009 | Banco BISA S.A. |
| 1014 | Banco Unión |
| 1016 | Banco Económico |
| 1017 | Banco Solidario S.A. |
| 1018 | Banco Ganadero |
| 1033 | Banco FIE |
| 1034 | Banco Fortaleza |
| 25009 | PANAMERICAN SAFI |
| 27002 | CIDRE IFD |
| 27003 | CRECER IFD |
| 27004 | DIA-DIACONIA IFD |
| 27007 | IFU-FUNDACION BOLIVIANA PARA EL DESARROLLO IFD |
| 27009 | IID-IDEPRO-DESARROLLO EMPRESARIAL INSTITUCION FINANCIERA DE DESARROLLO |
| 27012 | PRO MUJER IFD |
| 3001 | COOPERATIVA JESUS DE NAZARENO |
| 3002 | COOPERATIVA SAN MARTIN DE PORRES |
| 3003 | COOPERATIVA FATIMA |
| 3004 | COOPERATIVA LA MERCED |
| 3010 | COOPERATIVA DE AHORRO Y CREDITO ABIERTA SAN ANTONIO R.L. |
| 3011 | COOPERATIVA PIO X R.L. |
| 3015 | COOPERATIVA QUILLACOLLO |
| 3016 | CJP- COOPERATIVA DE AHORRO Y CREDITO ABIERTA SAN JOSE DE PUNATA R.L. |
| 3025 | COOPERATIVA DE AHORRO Y CREDITO ABIERTA SAN MATEO LTDA. |
| 3029 | COOPERATIVA DE AHORRO Y CREDITO ABIERTA EDUCADORES GRAN CHACO R.L. |
| 3044 | COOPERATIVA CACEF |
| 3048 | COOPERATIVA DE AHORRO Y CREDITO ABIERTA MAGISTERIO RURAL DE CHUQUISACA R.L. |
| 51001 | LINKSER |
| 51002 | Administradora de Tarjetas de Crédito S.A. |
| 53001 | MEF- TIGO MONEY |
| 53002 | ENTEL FINANCIERA ESPM |
| 74002 | BANCO PYME ECOFUTURO S.A. |
| 74003 | BANCO PYME DE LA COMUNIDAD |
| 75003 | LA PROMOTORA EFV |
| 995 | CAMARA UNILINK |
| MLD10000 | CAMARA BANCO CENTRAL MLD |
| MLD1424 | MLD ENTIDAD DE DEPOSITO DE VALORES DE BOLIVIA S.A. |
| MLD1474 | GES-GESTORA PUBLICA DE LA SEGURIDAD SOCIAL DE LARGO PLAZO |
| MLD3005 | COOPERATIVA DE AHORRO Y CREDITO ABIERTA SAN PEDRO Ltda. |
| MLD3006 | COOPERATIVA DE AHORRO Y CREDITO ABIERTA LOYOLA R.L. |
| MLD3007 | COOPERATIVA DE AHORRO Y CREDITO ABIERTA CATEDRAL DE TARIJA LTDA. |
| MLD3012 | COOPERATIVA DE AHORRO Y CREDITO ABIERTA INCA HUASI LTDA. |
| MLD3021 | COOPERATIVA DE AHORRO Y CREDITO TRINIDAD LTDA |
| MLD3022 | COOPERATIVA DE AHORRO Y CREDITO ABIERTA COMARAPA R.L. |
| MLD3024 | COOPERATIVA DE AHORRO Y CREDITO ABIERTA SAN ROQUE R.L. |
| MLD3026 | EL CHOROLQUE R.L. |
| MLD3027 | COOPERATIVA DE AHORRO Y CREDITO ABIERTA MONSEÑOR FELIX GAINZA R.L. |
| MLD3028 | COOPERATIVA DE AHORRO Y CREDITO MADRE Y MAESTRA LTDA. |
| MLD3030 | COOPERATIVA DE AHORRO Y CREDITO ABIERTA CATEDRAL R.L. |
| MLD3031 | COOPERATIVA DE AHORRO Y CREDITO ABIERTA ASUNCION LTDA. |
| MLD3033 | COOPERATIVA DE AHORRO Y CREDITO ABIERTA SAN JOSE DE BERMEJO LTDA. |
| MLD3034 | COOPERATIVA DE AHORRO Y CREDITO ABIERTA MAGISTERIO RURAL LTDA. |
| MLD3043 | COOPERATIVA DE AHORRO Y CREDITO ABIERTA SAN CARLOS BORROMEO RL |
| MLD3046 | CLS- COOPERATIVA DE AHORRO Y CREDITO ABIERTA LA SAGRADA FAMILIA R.L. |
| MLD3047 | COOPERATIVA DE AHORRO Y CREDITO ABIERTA PROGRESO R.L. |
| MLD3049 | COOPERATIVA DE AHORRO Y CRÉDITO ABIERTA SAN FRANCISCO SOLANO R.L. |
| MLD3051 | COOPERATIVA DE AHORRO Y CREDITO ABIERTA SAN PEDRO AIQUILE R.L. |
| MLD3052 | COOPERATIVA DE AHORRO Y CRÉDITO SOCIETARIA "SAN MARTIN" R.L. |
| MLD3054 | CVE-COOPERATIVA DE AHORRO Y CREDITO SOCIETARIA VIRGEN DE LOS REMEDIOS R.L. |
| MLD3055 | COOPERATIVA DE AHORRO Y CREDITO ABIERTA ASOCIACION DE PRODUCTORES DE LECHE |
| MLD3059 | CHO-COOPERATIVA DE AHORRO Y CREDITO SOCIETARIA HOSPICIO R.L. |
| MLD75001 | LA PRIMERA ENTIDAD FINANCIERA DE VIVIENDA |
| MLD75004 | EL PROGRESO ENTIDAD FINANCIERA DE VIVIENDA |
| UNI1001 | BANCO NACIONAL DE BOLIVIA S.A. |
| UNI1016 | Banco Económico |
| UNI27009 | IDEPRO-DESARROLLO EMPRESARIAL INSTITUCION FINANCIERA DE DESARROLLO |
| UNI3025 | COOPERATIVA DE AHORRO Y CREDITO SAN MATEO |
| UNI3029 | COOPERATIVA EDUCADORES GRAN CHACO |

---

### 3.7 查询账号类型

```
POST /saasGetAccountType
```

目前只有 `easypaisa` 支持；其它类型返回 `not support`。

账号类型由网关从登录响应里的 `accountProfile` / `idType` 自动判定并缓存，本接口**不额外打上游**，
返回的是网关缓存的结论（同一账号只会变化于重新登录后）。

**请求参数**：

| 字段 | 类型 | 必传 | 说明 |
| --- | --- | --- | --- |
| `phone` | String | 是 | 账号手机号 |
| `typeCode` | String | 是 | 钱包类型，目前仅 `easypaisa` |

**响应**：`SaasAccountTypeRespDto`

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `accountType` | String | `personal` / `business` / `unknown` |
| `accountProfile` | String | 判定依据的原始字符串，如 `Subscriber Profile QR Merchant` |
| `walletProfile` | String | 判定依据的原始字符串，如 `ADA QR Merchant` |

**示例**：

```json
{ "phone": "03001234567", "typeCode": "easypaisa" }
```

```json
{
  "code": 1,
  "message": "success",
  "englishMessage": null,
  "data": {
    "accountType": "business",
    "accountProfile": "Subscriber Profile QR Merchant",
    "walletProfile": "ADA QR Merchant"
  }
}
```

**注意**：

- 账号必须已绑定当前用户且状态为启用，否则 `account unauthorized`（`WALLET_ACCOUNT_UNAUTHORIZED`）。
- 上游没给出判定依据时 `accountType` 返回 `unknown`，不会编造类型。

---

### 3.8 查询账户限额

```
POST /saasGetLimit
```

目前只有 `easypaisa` 支持；其它类型返回 `not support`。

语义：`sending` = 支出额度，`receiving` = 收入额度；每档 `usedRemaining` 是**当期剩余可用**，
`limit` 是该期**总额度**（金额单位 PKR）。

**请求参数**：

| 字段 | 类型 | 必传 | 说明 |
| --- | --- | --- | --- |
| `phone` | String | 是 | 账号手机号 |
| `typeCode` | String | 是 | 钱包类型，目前仅 `easypaisa` |

**响应**：`SaasLimitRespDto`

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `accountType` | String | 上游返回的账号类型，如 `business` |
| `sending` | Object | 支出额度，含 `daily` / `monthly` / `yearly` 三档 |
| `receiving` | Object | 收入额度，同上 |
| `accountLevels` | Object | 分级限额原始结构，随账号等级变化，原样透出 |
| `isEligibleForAda` | Boolean | 是否具备 ADA 资格 |

`sending` / `receiving` 每档结构：`{ "usedRemaining": 2000000.0, "limit": 2000000.0 }`，缺档位时该档为 `null`。

**示例**：

```json
{ "phone": "03001234567", "typeCode": "easypaisa" }
```

```json
{
  "code": 1,
  "message": "success",
  "englishMessage": null,
  "data": {
    "accountType": "business",
    "sending": {
      "daily":   { "usedRemaining": 2000000.0, "limit": 2000000.0 },
      "monthly": { "usedRemaining": 1990601.0, "limit": 2000000.0 },
      "yearly":  { "usedRemaining": 23264134.0, "limit": 24000000.0 }
    },
    "receiving": {
      "daily":   { "usedRemaining": 3000000.0, "limit": 3000000.0 },
      "monthly": { "usedRemaining": 2975450.0, "limit": 3000000.0 },
      "yearly":  { "usedRemaining": 35002340.0, "limit": 36000000.0 }
    },
    "accountLevels": { "L0": { "daily": "15000,25000", "monthly": "30000,50000" } },
    "isEligibleForAda": false
  }
}
```

**注意**：

- 账号必须已绑定当前用户且状态为启用，否则 `account unauthorized`（`WALLET_ACCOUNT_UNAUTHORIZED`）。
- 限额依赖账号凭据里的 `kyc_data`；缺失时返回
  `account credentials missing kyc_data, please re-upload the account`（`WALLET_PARAM_INVALID`）。
- 上游其它失败按 `bizCode` 归类，原始原因看 `message`。

---

## 4. 订单

### 4.1 补单

```
POST /submitTrade
```

把一笔外部订单的凭证补录到服务端，按 `txnId + utr + userID` 做 upsert（重复提交幂等）。

**请求参数**：

| 字段 | 类型 | 必传 | 说明 |
| --- | --- | --- | --- |
| `txnId` | String | 是 | 订单号 |
| `utr` | String | 是 | 银行流水号/凭证号 |
| `txnTime` | Long | 是 | 交易时间（毫秒时间戳） |
| `amount` | String | 是 | 金额 |
| `phone` | String | 是 | 相关账号手机号 |
| `typeCode` | String | 是 | 钱包类型 |

**响应**：无 `data`（`data: null`）。

**示例**：

```json
{
  "txnId": "P20261107154012345FXN",
  "utr": "0123456789",
  "txnTime": 1783420800000,
  "amount": "100.00",
  "phone": "987654321",
  "typeCode": "yape"
}
```

**注意**：同一 `txnId + utr` 重复提交只会覆盖更新 `phone`/`amount`/`txnTime`/`typeCode`，不会产生重复订单。

---

### 4.2 查询账单原始报文

```
POST /saasGetRawTrade
```

返回某笔已入库账单的上游原始报文（`HistoryTrade.rawData`，原样返回、不做裁剪），
用于对账异常时回查「上游当初到底回了什么」。**只读本地库，不会触发账单同步**。

**请求参数**：

| 字段 | 类型 | 必传 | 说明 |
| --- | --- | --- | --- |
| `phone` | String | 是 | 账号手机号。Yape 支持 `+51` 等前缀，服务端归一化 |
| `typeCode` | String | 是 | 钱包类型 |
| `txnId` | String | 条件 | 交易号。与 `utr` 二选一，**同时传时以 `txnId` 为准** |
| `utr` | String | 条件 | 银行流水号。同一账号下 utr 不保证唯一，命中多条时返回交易时间最新的一条 |

**响应**：`SaasRawTradeRespDto`

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `txnId` | String | 交易号 |
| `utr` | String | 银行流水号，没有时为空串 |
| `type` | String | `SENT_PAYMENT`（支出）/ `RECEIVED_PAYMENT`（收入） |
| `status` | String | 账单状态，如 `SUCCESS` |
| `amount` | String | 金额，两位小数字符串 |
| `currency` | String | 币种，如 `PKR` |
| `rawData` | String | 上游原始报文（各钱包格式不同，原样返回） |

**示例**：

```json
{ "phone": "03001234567", "typeCode": "easypaisa", "utr": "59139295761" }
```

```json
{
  "code": 1,
  "message": "success",
  "englishMessage": null,
  "data": {
    "txnId": "BIL1575054825091072000",
    "utr": "59139295761",
    "type": "RECEIVED_PAYMENT",
    "status": "SUCCESS",
    "amount": "30.00",
    "currency": "PKR",
    "rawData": "{\"orderNo\":\"BIL1575054825091072000\",\"amount\":30.0,...}"
  }
}
```

**注意**：

- 只能查当前 API Key 所属用户名下的账号，否则返回 `account unauthorized`（`WALLET_ACCOUNT_UNAUTHORIZED`）。
- **不校验账号状态**：账号被封禁时仍可查询，便于排查问题。
- `txnId` 与 `utr` 都没传返回 `txnId or utr is required`（`WALLET_PARAM_INVALID`）。
- 查不到账单返回 `trade not found`（`WALLET_PARAM_INVALID`），常见原因是账单还没同步或 txnId/utr 传错。
- `rawData` 是上游原文，大小不受 Open API 响应限制以外的约束；建议只在排查时按需调用。

---

### 4.3 上报成功率

```
POST /submitSuccessRate
```

商户侧统计的成功率上报给网关缓存，后台「订单交易统计」通知的用户维度会展示它。
网关只有订单流水，算不出商户视角的成功率，所以由商户自己算好推上来。

**请求参数**：

| 字段 | 类型 | 必传 | 说明 |
| --- | --- | --- | --- |
| `successRate` | Number | 是 | 成功率，`0.95`（比例）或 `95`（百分比）都支持，服务端统一归一成百分比。取值必须落在 0–1 或 0–100 之间 |
| `ttlMinutes` | Integer | 否 | 缓存有效期（分钟），默认 `10`；非正数按默认值处理 |

**响应**：无 `data`（`data: null`）。

**示例**：

```json
{ "successRate": 0.95, "ttlMinutes": 10 }
```

**注意**：

- 按 API Key 所属用户缓存，同一用户重复上报直接覆盖。
- **同时落库**：每次上报都会按**印度时区**写一条当天快照，同一天只保留**最后一次**的值；
  日报里的「昨日成功率」取自这条快照（Redis 里的值隔夜已过期）。
- **需要周期性上报**：缓存过期后实时窗口就不再展示成功率（而不是拿旧值误导），建议上报间隔小于 `ttlMinutes`。
- 值越界（如 `-1`、`101`）返回参数错误 `successRate should be between 0 and 100 (or 0 and 1)`。
- 展示口径是「商户上报值」，与网关内部统计无关，四舍五入保留两位小数。

---

## 5. 接入检查清单

1. 请求统一 `POST`，`Content-Type: application/json`，请求体必须是合法 JSON 对象（无参数也传 `{}`）。
2. 每次请求都带上 `X-API-KEY` 和按 1.3 计算的 `X-SIGN`；签名只覆盖请求体，值建议全部用字符串。
3. 先调 `/saasBankList` 拿到 `typeCode` 与 `type`，OTP 类走 `/saasOtpSend` + `/saasOtpVerity`，应用类走 `/saasBindApp`。
   `phonepepay` 绑定前先调 `/saasAppBankList` 选银行账户，再带上 `pin` / `bankAccountId` / `vpa` 调 `/saasBindApp`；
   `yapeotp` 属于 OTP 类，发码时要带 PIN（`password`）和人脸照片（`picBase64` 或先调 `/saasUploadPic`），详见 2.7。
4. 绑定成功后再调 `/saasVpa`、`/saasGetBal`、`/saasPay`、`/saasGetTrans`；头像需要单独更新时调 `/saasUploadPic`。
   `altoken` 绑定前先调 `/saasUploadPic`（`typeCode=altoken`）上传人脸照片或 `faceData`（也可在 `/saasBindApp` 直接传 `faceData`），绑定时传 `pin`；
   代付仅支持 `payType=bank`，银行代码通过 `/saasAppBankList` 获取。
   `easypaisa` 还可按需调 `/saasGetAccountType` 看号类型、`/saasGetLimit` 看剩余额度。
5. 代付遇到 `Payment is being processed by the bank.` 不要重试，先查账单或人工确认。
6. 判断结果只看 `code`（`1` 为成功），HTTP 状态码不代表业务结果；失败后按 `bizCode` 判断分支与展示文案，
   不要匹配 `message` 文案（见 1.6.1）。
