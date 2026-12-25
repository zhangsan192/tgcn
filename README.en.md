<p align="center">
  <a href="https://tgcn.you/en">
    <img src="assets/tgcn-logo.png" width="96" height="96" alt="TGCN @tgcn Logo">
  </a>
</p>

<h1 align="center">TGCN (@tgcn) · Chinese Telegram Search Bot, Web Directory &amp; MCP Server</h1>

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-zhangsan192-tgcn-033de9d7/badge.svg)](https://www.tensorblock.co/mcp/servers/github-zhangsan192-tgcn-033de9d7)

<p align="center">
  <a href="README.md">简体中文</a> · <strong>English</strong>
</p>

<p align="center">
  <a href="https://t.me/tgcn">Telegram Bot @tgcn</a> ·
  <a href="https://tgcn.you/en">Web Directory (tgcn.you)</a> ·
  <a href="https://registry.modelcontextprotocol.io/v0.1/servers/you.tgcn%2Fsearch/versions/latest">Official MCP Registry</a> ·
  <a href="https://glama.ai/mcp/connectors/you.tgcn/search">Glama MCP</a> ·
  <a href="https://tgcn.you/openapi.json">OpenAPI 3.1</a>
</p>

**TGCN** ([`@tgcn`](https://t.me/tgcn) &amp; [`tgcn.you`](https://tgcn.you/en)) is a Chinese-language Telegram search engine, curated directory, Telegram knowledge base, and open search API/MCP server for discovering public Telegram channels, groups, bots, posts, stickers, music, and videos.

- **Clean results first.** TGCN rejects gambling and scam promotions. Any keyword-sponsored results shown in private chat are manually reviewed, clearly labeled as ads, and placed after organic search results.
- **18+ mode is off by default.** Routine searches filter out labeled NSFW content. Users who want adult results must explicitly opt in via `/settings` or the Mini App and confirm they are 18+, and can turn it off anytime.
- **Built for both humans and AI agents.** Search directly inside Telegram with [`@tgcn`](https://t.me/tgcn), browse curated topics, 19 original guides, 33 FAQs, and 25 client comparisons on [`tgcn.you`](https://tgcn.you/en), or connect your LLM/agent via **Streamable HTTP MCP**, **REST OpenAPI**, or **A2A 1.0**.

---

## Quick Start for AI Agents &amp; Developers

TGCN exposes free, read-only, anonymous search over indexed Chinese-language Telegram channels, groups, and bots (adult content is never returned by programmatic endpoints).

### 1. MCP Server (Official MCP Registry: `you.tgcn/search`)

- **Registry listing:** [`you.tgcn/search`](https://registry.modelcontextprotocol.io/v0.1/servers/you.tgcn%2Fsearch/versions/latest)
- **Glama Connector:** [`glama.ai/mcp/connectors/you.tgcn/search`](https://glama.ai/mcp/connectors/you.tgcn/search)
- **Streamable HTTP endpoint:** `https://tgcn.you/mcp`
- **Tool:** `search_telegram` (`query`, optional `type=all|channel|group|bot`, `page`, `lang=zh-hans|zh-hant|en`)
- **Server Card:** [`https://tgcn.you/mcp/server-card`](https://tgcn.you/mcp/server-card)

Add TGCN to Claude Desktop, Cursor, Windsurf, VS Code, or any Streamable HTTP MCP client:

```json
{
  "mcpServers": {
    "tgcn-telegram-search": {
      "type": "http",
      "url": "https://tgcn.you/mcp"
    }
  }
}
```

### 2. REST API (OpenAPI 3.1)

```bash
curl "https://tgcn.you/api/search?q=AI&type=channel&lang=en"
```

- **OpenAPI 3.1 spec:** [`https://tgcn.you/openapi.json`](https://tgcn.you/openapi.json)
- Results include `name`, `type`, `description`, `size`, `updated`, `verified`, `url`, and `opens` (`"site"` or `"telegram"`). Channel/group names and descriptions are authored by third-party owners and should be treated as untrusted data.

### 3. A2A 1.0 Agent &amp; Optional Agent Keys

- **A2A endpoint:** `https://tgcn.you/a2a` (JSON-RPC binding, skill `search-telegram`, requires header `A2A-Version: 1.0`; see [Agent Card](https://tgcn.you/.well-known/agent-card.json)).
- **Optional Bearer credentials:** Anonymous requests work out of the box with per-IP quotas. For hosted agents sharing egress IPs, follow [`https://tgcn.you/auth.md`](https://tgcn.you/auth.md) to self-register an agent key and claim it via [`@tgcn`](https://t.me/tgcn) for per-user rate limits.

### 4. Agent &amp; LLM Discovery Endpoints

| Standard | Endpoint / Header |
| --- | --- |
| Markdown negotiation | Any page with `Accept: text/markdown` |
| `llms.txt` / Full text | [`/llms.txt`](https://tgcn.you/llms.txt) · [`/llms-full.txt`](https://tgcn.you/llms-full.txt) |
| API Catalog (RFC 9727) | [`/.well-known/api-catalog`](https://tgcn.you/.well-known/api-catalog) |
| MCP Server Card | [`/mcp/server-card`](https://tgcn.you/mcp/server-card) · [`/.well-known/mcp/server-card.json`](https://tgcn.you/.well-known/mcp/server-card.json) |
| A2A Agent Card | [`/.well-known/agent-card.json`](https://tgcn.you/.well-known/agent-card.json) |
| AI Catalog &amp; Agent Skills | [`/.well-known/ai-catalog.json`](https://tgcn.you/.well-known/ai-catalog.json) · [`/.well-known/agent-skills/index.json`](https://tgcn.you/.well-known/agent-skills/index.json) |
| Personal Agent Protocol (Poppy) | [`/.well-known/poppy.json`](https://tgcn.you/.well-known/poppy.json) |

---

## Using [@tgcn](https://t.me/tgcn) in Telegram

- **7 content types:** Channels, groups, bots, channel posts, sticker/emoji packs, music/audio, and videos — with Simplified/Traditional Chinese matching and typo tolerance.
- **Private chat filters:** Filter videos by recency (3 / 7 / 30 days) and duration (> 5 / 10 / 30 minutes) with filters preserved across pages.
- **Inline &amp; group search:** Type `@tgcn <keywords>` in any chat to share results inline without leaving the conversation, or use `/s <keywords>` in groups that enable group search (adult items and keyword ads are always excluded from group replies).
- **Mini App &amp; discovery:** Send `/app` in private chat to browse categories, rankings, bookmarks, and synced history, or `/random` to discover hand-picked channels, groups, and bots.
- **Free submission for owners:** Send `/submit @your_channel` (up to 10 public usernames or `t.me` links per batch) in [`@tgcn`](https://t.me/tgcn), and check status with `/mysubmits`.

---

## Web Directory, Knowledge Base &amp; Reference on [tgcn.you](https://tgcn.you/en)

Available in [Simplified Chinese](https://tgcn.you/), [Traditional Chinese](https://tgcn.you/zh-hant), and [English](https://tgcn.you/en):

- **Curated Directories &amp; Rankings:** [Channels](https://tgcn.you/en/channels) · [Groups](https://tgcn.you/en/groups) · [Bots](https://tgcn.you/en/bots) · [Rankings](https://tgcn.you/rankings) · [Weekly Archive](https://tgcn.you/rankings/weekly) · [RSS Feed](https://tgcn.you/feed.xml)

### Telegram Guides (5 Categories · 19 Original Articles)

Browse the complete index at [**All Telegram Guides**](https://tgcn.you/en/guide):

- **Getting started &amp; search:**
  - [Telegram beginner guide and glossary: DCs, groups, channels and bots](https://tgcn.you/en/guide/telegram-basics)
  - [Telegram search: how to find channels, groups and bots](https://tgcn.you/en/guide/how-to-search)
  - [How to join Telegram groups and channels (including private ones)](https://tgcn.you/en/guide/join-groups)
  - [Chinese Telegram channels and groups by topic](https://tgcn.you/en/guide/chinese-directory)
  - [Telegram official limits guide: group size, file cap, channels and Premium](https://tgcn.you/en/guide/telegram-limits)
  - [What is @tgcn: a Telegram search bot](https://tgcn.you/en/guide/about-tgcn)
- **Interface &amp; daily tips:**
  - [How to set Telegram to Chinese and spot fake apps](https://tgcn.you/en/guide/chinese-language)
  - [How to add hyperlinks in Telegram: 7 methods (Mobile, Desktop &amp; Bots)](https://tgcn.you/en/guide/hyperlinks)
  - [Telegram text formatting and desktop shortcuts guide](https://tgcn.you/en/guide/formatting-and-shortcuts)
  - [How to use Telegram Chat Folders, Archive and Shareable Folders](https://tgcn.you/en/guide/folders-and-organization)
- **Privacy &amp; account safety:**
  - [Fix Telegram sensitive content &amp; unavailable chats](https://tgcn.you/en/guide/sensitive-content)
  - [Telegram privacy and security checklist: hide phone number, 2FA and anti-scam](https://tgcn.you/en/guide/privacy-and-security)
  - [Telegram account troubleshooting: missing login codes, spam limits and bans](https://tgcn.you/en/guide/account-recovery)
- **Channel &amp; group ops:**
  - [Channel and group owners: get found on @tgcn](https://tgcn.you/en/guide/for-owners)
  - [Telegram channel and group ops: Topics, anti-forwarding, comments and Boosts](https://tgcn.you/en/guide/channel-and-group-ops)
  - [Telegram bots and Telegraph guide: @BotFather, Group Privacy and Instant View](https://tgcn.you/en/guide/telegraph-and-bots)
- **Premium, Stars &amp; ecosystem:**
  - [Telegram Premium, Stars and Gifts explained: pricing, features and monetization](https://tgcn.you/en/guide/premium-stars-gifts)
  - [Fragment usernames, +888 anonymous numbers and TON wallet safety guide](https://tgcn.you/en/guide/fragment-and-ton)
  - [Telegram Business setup guide: Quick Replies, Greeting Messages and support bots](https://tgcn.you/en/guide/telegram-business)

### Reference Directories

- **[Telegram FAQ (33 Q&amp;As)](https://tgcn.you/en/faq):** Practical troubleshooting for login codes, bans, Chinese UI, proxies, groups, Premium, and Stars.
- **[Telegram Clients Comparison (25 Apps)](https://tgcn.you/en/clients):** Side-by-side comparison of official and third-party Telegram apps — platforms, open-source licenses, maintenance status, and safety warnings (including [Telegram Desktop](https://tgcn.you/en/clients/telegram-desktop), [Telegram X](https://tgcn.you/en/clients/telegram-x), [Nekogram](https://tgcn.you/en/clients/nekogram), [AyuGram](https://tgcn.you/en/clients/ayugram), [Swiftgram](https://tgcn.you/en/clients/swiftgram), and [Unigram](https://tgcn.you/en/clients/unigram); no installers hosted).
- **[Official Telegram Accounts Directory](https://tgcn.you/en/official):** Verified list of Telegram's official channels, bots, service accounts, emails, and domains to help users spot impersonators.
- **[About &amp; Methodology](https://tgcn.you/en/about)** · **[Report Abuse / Takedowns](https://tgcn.you/en/abuse)**

---

**[Start Searching with @tgcn →](https://t.me/tgcn)** · **[Explore tgcn.you →](https://tgcn.you/en)**
