# Laptime MCP servers: Reddit, 1688, Threads, transcripts and web search for AI assistants

Remote MCP servers for Claude, Cursor, VS Code, ChatGPT and other AI assistants. Each one is [Apify's hosted MCP server](https://docs.apify.com/platform/integrations/mcp) with one [Laptime](https://apify.com/laptime?utm_source=github&utm_medium=mcp-servers) Actor preselected, so your assistant gets a single, focused tool. These are the `server.json` entries for the [official MCP Registry](https://registry.modelcontextprotocol.io) (`io.github.laptimehq/*`).

| Server | Tool your assistant gets | URL | Price on Apify (2026-12-02) |
|---|---|---|---|
| [Reddit Scraper](https://apify.com/laptime/reddit-scraper?utm_source=github&utm_medium=mcp-servers) | Reddit posts, comments, searches, subreddits and users, no Reddit API key | `https://mcp.apify.com/?tools=laptime/reddit-scraper` | $0.99 / 1K posts, $0.49 / 1K comments |
| [1688 Scraper](https://apify.com/laptime/1688-scraper?utm_source=github&utm_medium=mcp-servers) | 1688.com offers and suppliers with CNY and USD prices, MOQ, sales, SKUs | `https://mcp.apify.com/?tools=laptime/1688-scraper` | $0.99 / 1K offers |
| [Threads Scraper](https://apify.com/laptime/threads-scraper?utm_source=github&utm_medium=mcp-servers) | Threads posts, replies, profiles and keyword search | `https://mcp.apify.com/?tools=laptime/threads-scraper` | $1.49 / 1K posts, $0.99 / 1K replies, $1.99 / 1K profiles |
| [Instagram Reels Transcripts](https://apify.com/laptime/instagram-reels-transcript-scraper?utm_source=github&utm_medium=mcp-servers) | Reel links or a profile to transcripts with timestamps and the hook | `https://mcp.apify.com/?tools=laptime/instagram-reels-transcript-scraper` | $3.99 / 1K reels |
| [Video Transcripts](https://apify.com/laptime/video-transcript-scraper?utm_source=github&utm_medium=mcp-servers) | YouTube, TikTok, Instagram, Facebook and X transcripts | `https://mcp.apify.com/?tools=laptime/video-transcript-scraper` | $1.99 / 1K transcripts (speech-to-text $3.99 / 1K) |
| [Web Search for AI Agents](https://apify.com/laptime/web-search?utm_source=github&utm_medium=mcp-servers) | Web results (title, URL, snippet, date) and top pages as Markdown | `https://mcp.apify.com/?tools=laptime/web-search` | $1 / 1K searches |

Prices are pay per result at Apify's free-tier list price, with no start fee. Apify's free plan includes $5 of usage a month. Besides the Actor's own tool, the server can add Apify's helper tools for reading run results (`get-actor-run`, `get-dataset-items`).

## Add one to your assistant

Pick a URL from the table. You sign in to Apify with OAuth in the browser on first use, or pass an [Apify API token](https://console.apify.com/settings/integrations) as a Bearer header.

**Claude (claude.ai and Claude Desktop):** *Settings → Connectors → Add custom connector*, paste the URL, then sign in to Apify when asked.

**Claude Code:**

```bash
claude mcp add --transport http reddit "https://mcp.apify.com/?tools=laptime/reddit-scraper"
# or with a token instead of OAuth:
claude mcp add --transport http reddit "https://mcp.apify.com/?tools=laptime/reddit-scraper" \
  --header "Authorization: Bearer $APIFY_TOKEN"
```

**Cursor** (`~/.cursor/mcp.json`), **VS Code** and other clients that take an `mcpServers` JSON:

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

Leave out `headers` to sign in with OAuth instead. Several Actors in one server: `https://mcp.apify.com/?tools=laptime/reddit-scraper,laptime/web-search`.

**Try asking:** "What do people on r/selfhosted recommend for backups this month? Summarise the top threads." · "Find 1688 factories for silicone phone cases under 10 yuan, with MOQ and USD price." · "Transcribe this reel and give me the hook: https://www.instagram.com/reel/..."

## Checked

On 2026-12-02 each URL above answered an MCP `initialize` and `tools/list` with the Actor's tool (`laptime--<actor>`) when called with an Apify token.

## Publishing (maintainers)

`.github/workflows/registry.yml` validates every `servers/*/server.json` on push. Run it by hand with **publish** checked to publish to the official MCP Registry through GitHub OIDC (no stored token). To change a listing, bump its `version`.

## About

Made by Laptime, the author of these Actors on Apify. The MCP server itself is Apify's ([apify/apify-mcp-server](https://github.com/apify/apify-mcp-server)). MIT licence.
