<div align="center">

<img src="https://raw.githubusercontent.com/laptimehq/mcp-servers/main/docs/media/banner.png" alt="Laptime MCP servers: live web data for your AI assistant" width="820">

# MCP servers for Reddit, 1688, Threads, transcripts and web search

**Your AI assistant can't read Reddit, 1688 or a reel. With one URL, it can.**

Add a server to Claude, ChatGPT, Cursor or VS Code and your assistant gets one focused tool<br>
for live data: Reddit threads, Chinese wholesale prices, Threads posts, video transcripts or web search.<br>
No Reddit API key, no scraping code, pay per result.

[![MCP Registry](https://img.shields.io/badge/MCP%20Registry-io.github.laptimehq-FF5A1F)](https://registry.modelcontextprotocol.io)
[![Apify](https://img.shields.io/badge/runs%20on-Apify-1D1D1F)](https://apify.com/laptime?utm_source=github&utm_medium=mcp-servers&fpr=0ojymf)
[![MIT](https://img.shields.io/badge/license-MIT-green)](LICENSE)

**[Pick a server](#full-servers-per-platform)** · **[Add it to your assistant](#add-one-to-your-assistant)** · [Try asking](#try-asking)

</div>

## Full servers per platform

Want every tool for a platform in one server, with install buttons, a Claude Code plugin and a skill that teaches your assistant the inputs that work? Use these:

| Server | Tools |
|---|---|
| [**Reddit MCP**](https://github.com/laptimehq/reddit-mcp) | Posts, full comment threads, search, subreddits, users |
| [**Instagram MCP**](https://github.com/laptimehq/instagram-mcp) | Profiles, reels with exact views, hashtags, comments, reel transcripts |
| [**YouTube Transcript MCP**](https://github.com/laptimehq/youtube-transcript-mcp) | YouTube, TikTok, Instagram reel and Douyin transcripts, any video link |
| [**Web Search MCP**](https://github.com/laptimehq/web-search-mcp) | Web search, pages as Markdown, site crawler, contact details |
| [**Ad Library MCP**](https://github.com/laptimehq/facebook-ad-library-mcp) | Meta Ad Library, TikTok ads, Google Ads Transparency |
| [**Job Search MCP**](https://github.com/laptimehq/job-search-mcp) | Google Jobs, Greenhouse, Lever, Workday and other ATS boards |
| [**Threads MCP**](https://github.com/laptimehq/threads-mcp) | Profiles, posts, replies, keyword search |

## Single-tool servers

| | Server | What your assistant can do | URL | Price |
|---|---|---|---|---|
| <img src="docs/media/icons/reddit-scraper.png" width="40" alt=""> | [**Reddit**](https://apify.com/laptime/reddit-scraper?utm_source=github&utm_medium=mcp-servers&fpr=0ojymf) | Read posts, comment trees, searches, subreddits and users | `https://mcp.apify.com/?tools=laptime/reddit-scraper` | $0.99 / 1K posts |
| <img src="docs/media/icons/1688-scraper.png" width="40" alt=""> | [**1688**](https://apify.com/laptime/1688-scraper?utm_source=github&utm_medium=mcp-servers&fpr=0ojymf) | Find suppliers with CNY and USD prices, MOQ, sales and every SKU | `https://mcp.apify.com/?tools=laptime/1688-scraper` | $0.99 / 1K offers |
| <img src="docs/media/icons/threads-scraper.png" width="40" alt=""> | [**Threads**](https://apify.com/laptime/threads-scraper?utm_source=github&utm_medium=mcp-servers&fpr=0ojymf) | Read posts, replies and profiles, and search by keyword | `https://mcp.apify.com/?tools=laptime/threads-scraper` | $1.49 / 1K posts |
| <img src="docs/media/icons/instagram-reels-transcript-scraper.png" width="40" alt=""> | [**Reels transcripts**](https://apify.com/laptime/instagram-reels-transcript-scraper?utm_source=github&utm_medium=mcp-servers&fpr=0ojymf) | Turn reels or a whole profile into text with timestamps and the hook | `https://mcp.apify.com/?tools=laptime/instagram-reels-transcript-scraper` | $3.99 / 1K reels |
| <img src="docs/media/icons/video-transcript-scraper.png" width="40" alt=""> | [**Video transcripts**](https://apify.com/laptime/video-transcript-scraper?utm_source=github&utm_medium=mcp-servers&fpr=0ojymf) | Transcribe YouTube, TikTok, Instagram, Facebook and X videos | `https://mcp.apify.com/?tools=laptime/video-transcript-scraper` | $1.99 / 1K transcripts |
| <img src="docs/media/icons/web-search.png" width="40" alt=""> | [**Web search**](https://apify.com/laptime/web-search?utm_source=github&utm_medium=mcp-servers&fpr=0ojymf) | Search the web and read the top pages as Markdown | `https://mcp.apify.com/?tools=laptime/web-search` | $1 / 1K searches |

Pay per result, no start fee, no subscription. Apify's free plan includes $5 of usage every month. Prices from 2026-12-02; each server's page has the full list.

## Add one to your assistant

Pick a URL from the table. The first time, you sign in to Apify in the browser (OAuth), or you pass an [Apify API token](https://console.apify.com/settings/integrations) as a Bearer header.

**Claude (claude.ai and Claude Desktop):** *Settings → Connectors → Add custom connector*, paste the URL, sign in to Apify.

**Claude Code:**

```bash
claude mcp add --transport http reddit "https://mcp.apify.com/?tools=laptime/reddit-scraper"
```

**Cursor, VS Code** and other clients with an `mcpServers` JSON:

```json
{
  "mcpServers": {
    "reddit": {
      "url": "https://mcp.apify.com/?tools=laptime/reddit-scraper",
      "headers": { "Authorization": "Bearer <your Apify token>" }
    }
  }
}
```

Leave out `headers` to sign in with OAuth. Want several in one server? Join them: `?tools=laptime/reddit-scraper,laptime/web-search`.

## Try asking

- "What do people on r/selfhosted recommend for backups this month? Summarise the top threads."
- "Find 1688 factories for silicone phone cases under 10 yuan, with MOQ and the price in USD."
- "Transcribe this reel and give me the hook: https://www.instagram.com/reel/..."
- "Search the web for this week's reviews of the Framework 13 and summarise what changed."

## Why these

- **One tool, not fifty.** Each URL preselects one Actor, so your assistant sees a single clear tool instead of a catalogue to search through.
- **Live data, not a cached index.** Every call runs the scraper now, on Apify's servers, and returns clean JSON your assistant can quote.
- **Fast, and timed.** Laptime measures its scrapers and publishes the numbers on each Actor's page.
- **In the official [MCP Registry](https://registry.modelcontextprotocol.io)** under `io.github.laptimehq/*`, so registry-aware clients can find them.

<details>
<summary>For maintainers</summary>
<br>

`.github/workflows/registry.yml` validates every `servers/*/server.json` on push. Run it by hand with **publish** checked to publish to the official MCP Registry through GitHub OIDC (no stored token). To change a listing, bump its `version`. Each URL was checked on 2026-12-02 with an MCP `initialize` and `tools/list` call.

</details>

---

<sub>Made by <a href="https://apify.com/laptime?utm_source=github&utm_medium=mcp-servers&fpr=0ojymf">Laptime</a>. The MCP server itself is Apify's (<a href="https://github.com/apify/apify-mcp-server">apify/apify-mcp-server</a>). Not affiliated with Reddit, Alibaba, Meta, Google or the MCP project. MIT licensed.</sub>
