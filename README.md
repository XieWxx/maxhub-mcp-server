# MaxHub API MCP Server

Official remote **Streamable HTTP MCP server** for [MaxHub API](https://www.aconfig.cn/mcp/?utm_source=github_mcp) — unified access to **650+ social media and e-commerce data APIs across 50+ platforms** (TikTok, TikTok Shop, YouTube, Instagram, X/Twitter, Reddit, Xiaohongshu, Douyin, Bilibili, WeChat, Zhihu, Amazon, Taobao, Pinduoduo, and more).

- **Remote MCP Endpoint**: `https://www.aconfig.cn/mcp`
- **Setup Guide**: https://www.aconfig.cn/mcp/
- **API Docs**: https://docs.aconfig.cn/
- **Free AI Data Workbench**: https://www.aconfig.cn/tools/
- **Pricing**: https://www.aconfig.cn/pricing/

## Highlights
- **Zero local installation**: Pure remote Streamable HTTP MCP endpoint.
- **Free keyless discovery**: Connect without an API key to browse all 50+ platforms, 650+ endpoints, and JSON schemas via `maxhub_list_endpoints` and `maxhub_get_endpoint_schema`.
- **Pay-per-call & auto-refund**: Credits never expire; upstream 502, 429, or validation errors are never charged / automatically refunded.

## Quick Start (Cursor / Claude Code / Codex / Windsurf / TRAE / WorkBuddy)

```json
{
  "mcpServers": {
    "maxhub": {
      "url": "https://www.aconfig.cn/mcp",
      "headers": {
        "x-api-key": "mh_sk_your_api_key"
      }
    }
  }
}
```

> Omit `headers` to explore the full API catalog for free before registering an API key at [www.aconfig.cn](https://www.aconfig.cn/auth/register).
