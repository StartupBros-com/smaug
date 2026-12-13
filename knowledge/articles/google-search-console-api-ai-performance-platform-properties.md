---
title: "Google Adds API Access To Search Console AI Performance Data & Platform Properties"
type: article
date_added: 2026-12-09
source: "https://www.seroundtable.com/google-sc-ai-api-access-42726.html"
author: "Barry Schwartz"
tags: [seo, gsc, search-console, api, generative-ai, platform-properties]
via: "Twitter bookmark from @glenngabe"
---

Barry Schwartz reports that Google's Search Console API now exposes generative AI performance data and platform properties. Setting the new optional `scope` parameter to `generativeAi` on the Search Analytics API returns clicks, impressions, and CTR for AI Overviews, AI Mode, and Discover generative AI features. Average position and query-level breakdowns are not included, and data goes back to May 18, 2026. Platform properties (YouTube, Instagram, TikTok, X) work with the existing Sites and Search Analytics methods using the `sc-creator-profile:` siteUrl prefix.

## Key Takeaways

- Generative AI data is available for web text, web multimodal, and Discover search types; dimensions and filters match the Search Console AI reports
- `sites.list` and `sites.get` now return an optional `platformProperty` object with platform and handle; adding or deleting platform properties is not yet supported
- Platform property data covers Search, Discover, and News performance, with history from the verification date
- Bulk BigQuery export can be enabled for platform properties
- Use cases: automated AI reporting at scale, country and site-section comparisons, combined website and social dashboards

## Links

- [Article](https://www.seroundtable.com/google-sc-ai-api-access-42726.html)
- [Original Tweet](https://x.com/glenngabe/status/2130668077637333310)
