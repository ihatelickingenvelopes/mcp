# I Hate Licking Envelopes — USPS 郵便 MCP サーバー（日本語ドキュメント）

**Languages:** [English](../README.md) · [日本語](README.ja.md) · [简体中文](README.zh-CN.md) · [Español](README.es.md) · [Deutsch](README.de.md) · [Français](README.fr.md) · [العربية](README.ar.md)

**あなたが書く、こちらが郵送。アカウント不要、封筒なめ不要。**

[I Hate Licking Envelopes](https://ihatelickingenvelopes.com) は、AI アシスタントやユーザーに代わって**米国郵便（USPS）の紙の手紙（スネイルメール）**を印刷・封入・郵送するリモート MCP サーバーです。アカウント登録、API キー、プリンター、切手は一切不要です。

## 接続情報（Streamable HTTP / 認証不要）

- **メインハブ（全 USPS サービス対応）:** `https://ihatelickingenvelopes.com/mcp`
- **公式 MCP レジストリ ID:** `com.ihatelickingenvelopes/mail`
- **OpenAPI 3.1:** https://ihatelickingenvelopes.com/openapi.json
- **LLM 向け仕様:** https://ihatelickingenvelopes.com/llms.txt
- **運営:** Vistar Ventures LLC（米国）

### MCP クライアント設定例

```json
{
  "mcpServers": {
    "ihatelickingenvelopes": {
      "type": "streamable-http",
      "url": "https://ihatelickingenvelopes.com/mcp"
    }
  }
}
```

## 料金（USD・定額・アカウント不要）

| サービス | 料金 | 内容 |
|---|---|---|
| **USPS First-Class Mail（普通郵便）** | **$5**（1〜5ページ）／ **$10**（6〜40ページ） | 印刷・封入・USPS 郵送（追跡なし） |
| **USPS Certified Mail（配達証明付き書留）** | **$15**（電子配達証明）／ **$20**（紙のグリーンカード） | 1〜10ページ、公式追跡番号と配達証明 |
| **USPS Priority Mail** | **$20**（1〜10ページ）／ **$40**（11〜100ページ） | 1〜3営業日配送、追跡番号付き |
| **USPS Priority Mail Express** | **$45**（1〜10ページ）／ **$60**（11〜50ページ） | 翌日〜2日配送、最速便 |
| **USPS Registered Mail** | **$35**（1〜10ページ）／ **$50**（11〜60ページ） | 最高レベルの管理記録・セキュリティ |

> **安全な支払いフロー:** AI アシスタントが透かし入りのプレビューと Stripe 決済リンクを返します。ユーザーが決済を完了するまで課金・郵送は一切行われません。宛先・差出人ともに米国内の住所が対象です（海外からの利用も可能）。

## 主な利用シーン

- 日本や海外から米国宛ての紙の手紙を郵送したいとき（駐在員・海外在住者・越境ビジネス）
- 督促状（デマンドレター）、返金請求、請求エラーの異議申し立て
- ジム・保険・サブスクリプションの書面による解約通知
- 家主・管理会社・HOA への正式通知、敷金返還請求

## Vistar Ventures LLC 提供の単機能 MCP サーバー一覧

公式 MCP レジストリ（`registry.modelcontextprotocol.io`）に公開済みの全リモート MCP サーバー：

| サービス | 用途 | MCP エンドポイント | 公式レジストリ ID |
|---|---|---|---|
| **I Hate Licking Envelopes** | 総合 USPS 郵送ハブ | `https://ihatelickingenvelopes.com/mcp` | `com.ihatelickingenvelopes/mail` |
| **OneTimeFirstClassMail** | USPS 普通郵便専用（$5/$10） | `https://onetimefirstclassmail.com/mcp` | `com.ihatelickingenvelopes/first-class-mail` |
| **OneTimePriorityMail** | USPS プライオリティ郵便専用（$20/$40） | `https://onetimeprioritymail.com/mcp` | `com.ihatelickingenvelopes/priority-mail` |
| **OneTimeExpressMail** | USPS エクスプレス速達専用（$45/$60） | `https://onetimeexpressmail.com/mcp` | `com.ihatelickingenvelopes/express-mail` |
| **OneTimeRegistered** | USPS 書留郵便専用（$35/$50） | `https://onetimeregistered.com/mcp` | `com.ihatelickingenvelopes/registered-mail` |
| **WriteForYourRights** | 米国連邦議会議員への紙の手紙郵送（$4〜） | `https://writeforyourrights.com/mcp` | `com.ihatelickingenvelopes/write-for-your-rights` |

サポート: https://ihatelickingenvelopes.com/support
