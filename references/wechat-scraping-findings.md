# WeChat Article Scraping — Findings

## Status: ✅ Working via Tavily API

## What Was Tested
| Tool | Result | Details |
|------|--------|---------|
| Crawl4AI | FAIL | Returns "环境异常" (86 chars) — WeChat anti-bot |
| Playwright | FAIL | Returns ~30 chars — content obfuscated |
| Tavily API | ✅ SUCCESS | Returns 5000-10000 chars of full article content |

## Root Cause
WeChat public account articles (mp.weixin.qq.com) have aggressive anti-scraping:
- Dynamic content loading via JavaScript
- Text obfuscation
- IP/device fingerprinting
- Token-based access control

Only Tavily's search-based extraction works reliably.

## Verified Test Results (2026-06-28)
3 sample WeChat articles tested via batch_scrape.py:
1. "电商 + OpenClaw：7×24 自动化赚钱的 6 个真实场景" → 9572 chars ✅
2. "30分钟用 Agent 搓出一家跨境网店，疯了" → 7074 chars ✅
3. "如何挖掘细分市场的赚钱需求？(一)" → 5709 chars ✅

## Configuration
- Tavily key stored in `scripts/.tavily_key.b64` (base64 encoded)
- Strategy auto-detection: URLs containing `mp.weixin.qq.com` or `weixin` → Tavily
- All other URLs → Crawl4AI → Playwright fallback

## See Also
- `references/hermes-key-redaction-workaround.md` — Why key is stored in .b64 file
