# Google Ads Transparency Scraper & Winning Creative Longevity API

[![Run on Apify](https://img.shields.io/badge/Run%20on-Apify-FF9900?style=for-the-badge&logo=apify&logoColor=white)](https://apify.com/viktornovakuae/google-ads-transparency-spy?fpr=1q038u)
[![MCP Ready](https://img.shields.io/badge/MCP-Ready-38BDF8?style=for-the-badge)](https://mcp.apify.com/?tools=viktornovakuae/google-ads-transparency-spy)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg?style=for-the-badge)](./LICENSE)

Extract competitor creatives from **Google Ads Transparency Center** (`adstransparency.google.com`) using pure **browserless JSON RPC** — no headless Chrome, no Playwright overhead, and automatic **active longevity ranking** (`EVERGREEN_CASH_COW_90D+`, `PROVEN_WINNER_30D+`).

## Why Longevity Matters
Raw ad volume is noise. Brands pause losing ads in days and keep profitable creatives running for 30, 90, or 300+ days. This tool computes `activeDaysCount` for every Search, Display, and YouTube ad so you immediately see what converts.

## Quick Start (Python)
```python
from apify_client import ApifyClient

client = ApifyClient("YOUR_APIFY_API_TOKEN")
run = client.actor("viktornovakuae/google-ads-transparency-spy").call(run_input={
    "domains": ["shopify.com", "hubspot.com"],
    "countryCode": "US",
    "minActiveDays": 30,
    "maxAdsPerDomain": 25
})
for item in client.dataset(run["defaultDatasetId"]).iterate_items():
    print(item)
```

## Quick Start (MCP for Claude / Cursor)
```json
{
  "mcpServers": {
    "google-ads-spy": {
      "type": "http",
      "url": "https://mcp.apify.com/?tools=viktornovakuae/google-ads-transparency-spy"
    }
  }
}
```

## Related Workflows & Docs
- **Run live in browser (Free demo included):** https://apify.com/viktornovakuae/google-ads-transparency-spy?fpr=1q038u
- **n8n & Make.com Templates + Full 10-Tool Suite:** https://github.com/Viktornovakuae/apify-b2b-ai-n8n-actors
- **Technical Deep Dive:** https://dev.to/viktornovakuae/reverse-engineering-winning-google-meta-ads-by-active-longevity-days-no-browser-needed-for-19em
