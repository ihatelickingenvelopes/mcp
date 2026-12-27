# I Hate Licking Envelopes — 美国邮政 USPS 实体信件 MCP 服务器（简体中文文档）

**Languages:** [English](../README.md) · [日本語](README.ja.md) · [简体中文](README.zh-CN.md) · [Español](README.es.md) · [Deutsch](README.de.md) · [Français](README.fr.md) · [العربية](README.ar.md)

**你来写，我们来寄。无需账号，无需舔信封。**

[I Hate Licking Envelopes](https://ihatelickingenvelopes.com) 是一个远程 MCP 服务器，可让 AI 助手直接打印并通过**美国邮政（USPS）**寄送真实的**纸质实体信件**。无需注册账号、无需 API Key、无需打印机或邮票。

## 连接信息（Streamable HTTP / 免认证）

- **主服务（全部 USPS 邮寄方式）：** `https://ihatelickingenvelopes.com/mcp`
- **官方 MCP Registry ID：** `com.ihatelickingenvelopes/mail`
- **OpenAPI 3.1：** https://ihatelickingenvelopes.com/openapi.json
- **LLM 文档：** https://ihatelickingenvelopes.com/llms.txt
- **运营主体：** Vistar Ventures LLC（美国）

### MCP 客户端配置示例（支持 ModelScope / Claude / Cursor 等）

```json
{
  "mcpServers": {
    "ihatelickingenvelopes": {
      "type": "streamable_http",
      "url": "https://ihatelickingenvelopes.com/mcp"
    }
  }
}
```

## 透明一口价（美元 USD，无需注册）

| 邮寄服务 | 价格 | 说明 |
|---|---|---|
| **USPS First-Class Mail（平信）** | **$5**（1–5 页）/ **$10**（6–40 页） | 含打印、装封与邮资（无追踪） |
| **USPS Certified Mail（挂号回执信）** | **$15**（电子回执）/ **$20**（纸质绿色回执卡） | 1–10 页，具法律与合规送达凭证 |
| **USPS Priority Mail（优先邮件）** | **$20**（1–10 页）/ **$40**（11–100 页） | 1–3 个工作日送达，含追踪号 |
| **USPS Priority Mail Express（特快专递）** | **$45**（1–10 页）/ **$60**（11–50 页） | 次日或 1–2 天送达 |
| **USPS Registered Mail（最高安全级挂号信）** | **$35**（1–10 页）/ **$50**（11–60 页） | 全程严密监管链 |

> **安全确认机制：** AI 助手会生成带水印的信件预览与 Stripe 一次性支付链接；在用户确认付款前不会扣费也不会寄出。收件与退件地址须为美国地址（全球用户均可远程下单）。

## 常见使用场景

- 身在中国或海外，需要向美国寄送实体纸质信件（跨境业务、留学生、海外华人）
- 催款函（Demand Letter）、退款申请、账单争议申诉
- 书面取消美国健身房、保险或订阅服务
- 向房东、物业、HOA 发送正式通知或押金退还函

## Vistar Ventures LLC 旗下全部在线 MCP 服务器

所有服务均已发布至官方 MCP Registry（`registry.modelcontextprotocol.io`）：

| 服务名称 | 专注功能 | MCP 端点 | 官方 Registry ID |
|---|---|---|---|
| **I Hate Licking Envelopes** | 全功能 USPS 实体信件中心 | `https://ihatelickingenvelopes.com/mcp` | `com.ihatelickingenvelopes/mail` |
| **OneTimeFirstClassMail** | USPS 平信专站（$5/$10） | `https://onetimefirstclassmail.com/mcp` | `com.ihatelickingenvelopes/first-class-mail` |
| **OneTimePriorityMail** | USPS 优先邮件专站（$20/$40） | `https://onetimeprioritymail.com/mcp` | `com.ihatelickingenvelopes/priority-mail` |
| **OneTimeExpressMail** | USPS 特快专递专站（$45/$60） | `https://onetimeexpressmail.com/mcp` | `com.ihatelickingenvelopes/express-mail` |
| **OneTimeRegistered** | USPS 安全挂号信专站（$35/$50） | `https://onetimeregistered.com/mcp` | `com.ihatelickingenvelopes/registered-mail` |
| **WriteForYourRights** | 向美国国会议员寄送纸质信件（$4 起） | `https://writeforyourrights.com/mcp` | `com.ihatelickingenvelopes/write-for-your-rights` |

技术支持：https://ihatelickingenvelopes.com/support
