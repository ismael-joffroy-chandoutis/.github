# Fetch, extraction and browsing tools for an AI search pipeline (Claude ecosystem, as of Dec 2026)

Research date: 2026-12-02. Method: official Anthropic docs (platform.claude.com, code.claude.com), vendor pricing pages, PyPI and npm registry metadata (queried live 2026-12-02), and secondary comparisons. The GitHub API was not reachable from this environment, so star counts come from secondary articles, are dated where possible, and should be treated as approximate.

## Q1. What is the recommended tiered strategy (fetch, then reader API, then headless, then agent browser), with latency and cost numbers?

### Takeaway
Use the cheapest tier that returns the content. Tier 0 is search snippets. Tier 1 is a plain HTTP fetch plus local extraction (trafilatura, readability, markdownify), or the Claude API `web_fetch` tool, which costs nothing beyond tokens. Tier 2 is a reader or scrape API (Jina Reader, Firecrawl, Crawl4AI self-hosted) for JS-heavy or messy pages, at about 2–8 s and roughly $0.001–0.005 per page. Tier 3 is headless Playwright or Puppeteer, or a cloud browser (Browserbase, Steel, Browserless) at about $0.08–0.12 per browser-hour, for logins, infinite scroll and interaction. Tier 4 is an LLM-driven agent browser (browser-use, Skyvern, Stagehand, Claude in Chrome, computer use), only for multi-step, stateful tasks that cannot be scripted. It takes tens of seconds to minutes and costs cents per task in LLM tokens. Vendors themselves give the same advice: "scrape when you only need to read pages; use a live browser only when the agent must click, type, choose options, or move through several steps."

### Cited Findings

**Tier 0/1: Anthropic server tools (Claude API)**
- `web_search`: $10 per 1,000 searches plus standard token costs for search-generated content. Search results count as input tokens, both within the turn and in later turns. Failed searches are not billed — [Anthropic web search tool docs](https://platform.claude.com/docs/en/agents-and-tools/tool-use/web-search-tool)
- web_search versions: `web_search_20250305` (basic), `web_search_20260209` (adds dynamic filtering, where Claude writes code to filter results before they enter context), `web_search_20260318` (adds `response_inclusion`). Parameters: `max_uses`, `allowed_domains` OR `blocked_domains` (not both; 400 error if both), `user_location` (approximate city/region/country/timezone). Citations are always on. Multi-turn requires passing back `encrypted_content` — [Anthropic web search tool docs](https://platform.claude.com/docs/en/agents-and-tools/tool-use/web-search-tool)
- Dynamic filtering is available with Claude 4.6 and later models. There is no extra charge for the auto-provisioned code execution. Set `allowed_callers: ["direct"]` to disable it, which is required for ZDR/HIPAA eligibility. Google-managed Vertex and Azure-hosted Foundry support only the basic `web_search_20250305` — [Anthropic web search tool docs](https://platform.claude.com/docs/en/agents-and-tools/tool-use/web-search-tool)
- Batches API: web search is priced the same as in regular requests but throttled per organization — [Anthropic web search tool docs](https://platform.claude.com/docs/en/agents-and-tools/tool-use/web-search-tool)
- `web_fetch`: no additional charge beyond tokens. Typical sizes: 10 kB page ≈ 2,500 tokens, 100 kB docs page ≈ 25,000 tokens, 500 kB PDF ≈ 125,000 tokens — [Anthropic web fetch tool docs](https://platform.claude.com/docs/en/agents-and-tools/tool-use/web-fetch-tool)
- web_fetch versions: `web_fetch_20250910` (basic), `20260209` (dynamic filtering), `20260309` (adds `use_cache:false` cache bypass), `20260318` (adds `response_inclusion`). Parameters: `max_uses`, `allowed_domains`/`blocked_domains`, `url_sources`, `citations` (off by default), `max_content_tokens` — [Anthropic web fetch tool docs](https://platform.claude.com/docs/en/agents-and-tools/tool-use/web-fetch-tool)
- web_fetch limits: it does not support JavaScript-rendered sites (docs point to a client-side "browser use tool" instead). It can only fetch URLs that already appeared in the conversation (user messages, client tool results, prior search/fetch results), not URLs Claude invents. The URL length limit is 250 chars. Only text, HTML and PDF are supported. Results are cached. Error codes include `url_not_allowed` (covers private addresses and `robots.txt`) — [Anthropic web fetch tool docs](https://platform.claude.com/docs/en/agents-and-tools/tool-use/web-fetch-tool)

**Claude Code built-in WebFetch / WebSearch (unofficial, reverse-engineered details)**
- WebFetch takes `url` and `prompt` and returns only an answer, never raw content. Pipeline: http→https upgrade, then a domain safety check (`domain_info` → `can_fetch`), then the fetch (about 10 MB cap; same-host redirects followed, cross-host redirects returned to the agent), then HTML→Markdown via Turndown, truncation to 100 KB, then a summary by a small model (reported as Haiku 3.5) with a 125-character quote limit. Each URL is cached with a 15-minute TTL — [mikhail.io, "Inside Claude Code's Web Tools"](https://mikhail.io/2025/10/claude-code-web-tools/)
- Claude Code WebSearch wraps the Anthropic server-side web search tool and returns only title and URL. It is hidden on Bedrock/Vertex — [mikhail.io](https://mikhail.io/2025/10/claude-code-web-tools/)
- Community plugin `claude-webcache` extends the 15-min in-session cache across sessions with SQLite. Cache size is reported as 50 MB — [search summary of tangled.org source mirror / socket.dev](https://socket.dev/npm/package/@theyahia/claude-webcache)

**Tier 2: Reader and scrape APIs**
- Firecrawl cloud pricing: Free 1,000 credits/mo (2 concurrent), Hobby $19 for 5k, Standard $99 for 100k, Growth $399 for 500k, Scale $749 for 1M. Scrape and crawl cost 1 credit per page (+4 for JSON extraction). Search costs 2 credits per 10 results. Interact (browser) costs 2 credits per browser-minute. Pages returning 403/404 still cost 1 credit. Pay-as-you-go runs about $0.005/credit (Hobby) down to $0.001 (Scale) — [Firecrawl pricing](https://www.firecrawl.dev/pricing)
- Jina Reader (`r.jina.ai`): 20 RPM without a key, 500 RPM with a free or paid key, 5,000 RPM premium. Billing is by output tokens, so cost scales with content length — [Jina pricing](https://jina.ai/api-dashboard/pricing/); [Jina Reader](https://jina.ai/reader)
- Jina publishes a 7.9 s average Reader latency. Jina Reader is single-URL only (no site crawl) — [Firecrawl vs Jina (vendor)](https://www.firecrawl.dev/alternatives/firecrawl-vs-jina-ai); [search summary of parallel.ai comparison](https://parallel.ai/articles/jina-ai-reader-vs-parallel)
- Firecrawl internal benchmark (Jan 13, 2026): 3,387 ms P95 latency, 96% coverage, 0.638 F1 — [Firecrawl vs Crawl4AI (vendor)](https://www.firecrawl.dev/alternatives/firecrawl-vs-crawl4ai)
- A competitor benchmark (fastCRW) reports p50 of 2,305 ms for Firecrawl and 1,916 ms for Crawl4AI, and p90 of 6,937 ms and 4,754 ms — [fastcrw.com (competitor)](https://fastcrw.com/blog/firecrawl-vs-crawl4ai-vs-crw)
- A competitor benchmark (Spider, Feb 2026, 1,000 URLs) reports usable content for 99.9% (Spider), 95.7% (Firecrawl) and 90.4% (Crawl4AI) — [spider.cloud (competitor)](https://spider.cloud/blog/firecrawl-vs-crawl4ai-vs-spider-honest-benchmark/)

**Tier 3: Cloud headless browsers**
- Browserbase: free plan with 1 browser-hour, $20/mo entry (100 hours), $0.12/hr Developer, $0.10/hr Startup — [Firecrawl "11 Best AI Browser Agents in 2026"](https://firecrawl.dev/blog/best-browser-agents)
- Steel: free to self-host. Cloud Launch is $0 + $0.10/hr; Scale is $250/mo + $0.08/hr — [Firecrawl blog](https://firecrawl.dev/blog/best-browser-agents)

**Tier 4: Agent browsers**
- Browser Use reports about $0.07 per 10-step task (single third-party source) — [search summary, awesomeagents.ai](https://awesomeagents.ai/tools/best-ai-browser-automation-tools-2026/)
- WebVoyager self-reported scores: Browser Use 89.1%, Skyvern 2.0 85.85%, Magnitude 93.9%, Stagehand about 75% (third-party). Task denominators (586 vs 635 vs 643) and IP and infrastructure conditions differ, so the scores are not directly comparable — [Skyvern 2.0 YC launch](https://www.ycombinator.com/launches/MbX-skyvern-2-0-state-of-the-art-web-navigation-with-85-8-on-webvoyager-eval); [aimultiple open-source web agents](https://aimultiple.com/open-source-web-agents)
- Skyvern (vision plus LLM, no selectors) "can be slower and more expensive" than DOM-based frameworks — [Firecrawl blog](https://firecrawl.dev/blog/best-browser-agents)
- Vendor guidance: scrape to read pages (JS rendered, returns Markdown, no session). Open a live browser only for click, type or multi-step flows. Per-page pricing suits pipelines and per-minute pricing suits interactive work. Mix deterministic scripts with AI steps and keep humans in the loop before submissions — [Firecrawl blog](https://firecrawl.dev/blog/best-browser-agents)
- Anthropic's figure, as cited by Firecrawl: unmitigated agents fall for 24% of prompt-injection attacks — [Firecrawl blog](https://firecrawl.dev/blog/best-browser-agents)

### Inferences
- Proposed escalation ladder for the pipeline, with rough per-URL cost:
  1. **Search snippets only.** Anthropic `web_search` at $0.01/search plus tokens. Brave, Exa or Tavily via MCP as alternatives.
  2. **Plain GET + trafilatura/readability → Markdown.** Sub-second to about 1 s, $0 marginal. The Claude API `web_fetch` is the managed equivalent, also $0 beyond tokens, but it has no JS, honors robots.txt, and only fetches URLs already in context.
  3. **Reader/scrape API on failure** (empty body, JS shell, 403). Jina Reader or Firecrawl at about 2–8 s and $0.001–0.005/page; Crawl4AI if self-hosted.
  4. **Scripted headless browser** (Playwright, Playwright MCP, Browserless/Steel/Browserbase). 3–15 s per page, about $0.10/browser-hour in the cloud, plus proxies and CAPTCHA solving if needed.
  5. **Agent browser** (browser-use, Stagehand, Skyvern; Claude in Chrome when the user's logged-in session matters). Tens of seconds to minutes, cents per task in LLM tokens, prompt-injection risk.
- Escalation triggers worth coding: HTML under N characters after extraction, `<noscript>`/SPA root-div detection, HTTP 403/429/503 with a Cloudflare challenge, login walls, or content behind interaction.
- With dynamic filtering (`*_20260209+`), Anthropic's server tools reduce context tokens. That matters more than per-call price for long pages, since a 25k-token docs page on a frontier model costs more than a Firecrawl credit.

### Gaps
- No independent, apples-to-apples benchmark of latency and cost across trafilatura, Jina, Firecrawl and Crawl4AI was found. All cited numbers are vendor or competitor numbers on different datasets.
- No official Anthropic documentation of Claude Code WebFetch internals (Haiku model, 100 KB truncation, 15-min cache). These come from reverse engineering and may be outdated.
- No sourced latency figures for plain fetch with trafilatura, or for Playwright page loads. The ranges above are inference.
- Claude computer use pricing and latency, and the newer API "browser use tool" referenced in the web_fetch docs, were not researched in depth.
- No sourced per-task costs for Skyvern or Stagehand.

## Q2. Which tools are open source, self-hostable and actively maintained (GitHub stars, last release)?

### Takeaway
Almost every library-level tool is open source and released within the last few weeks (Nov–Dec 2026). The key self-hostable options are trafilatura, readability, markdownify, newspaper4k, Crawl4AI, Firecrawl OSS, Scrapy/Crawlee, Playwright/Puppeteer, Steel, Browserless, browser-use, Skyvern and SearXNG. Managed-only offerings are the Jina Reader hosted API (its open-source repo exists), Browserbase, the Anthropic server tools, and the consumer agent browsers (Atlas, Comet, Claude in Chrome).

### Cited Findings

Latest versions below were pulled from the PyPI JSON API ([pypi.org/pypi/<pkg>/json](https://pypi.org/pypi/trafilatura/json)) and the npm registry ([registry.npmjs.org/<pkg>](https://registry.npmjs.org/@playwright/mcp)) on 2026-12-02:

| Tool | Package / latest version | Release date | License (registry) | Self-host |
|---|---|---|---|---|
| trafilatura | PyPI `trafilatura` 2.4.0 | 2026-11-23 | (not listed in metadata) | Yes (library) |
| Mozilla Readability | npm `@mozilla/readability` 0.6.0 | 2025-03-03 | Apache-2.0 | Yes (library). Note: no npm release in about 21 months |
| readability-lxml (Python port) | PyPI 0.9 | 2026-08-27 | Apache-2.0 | Yes |
| markdownify | PyPI 1.2.4 | 2026-11-18 | — | Yes |
| Turndown (HTML→MD, used by Claude Code WebFetch) | npm 7.2.5 | 2026-11-04 | MIT | Yes |
| MarkItDown (Microsoft) | PyPI 0.1.9 | 2026-10-21 | — | Yes |
| newspaper4k | PyPI 0.9.6.1 | 2026-11-01 | — | Yes |
| Crawl4AI | PyPI 0.9.6 | 2026-11-20 | — | Yes |
| Firecrawl SDK | PyPI `firecrawl-py` 4.59.0 | 2026-11-27 | MIT | OSS server self-hostable |
| ScrapeGraphAI | PyPI 2.3.1 | 2026-10-06 | — | Yes |
| Spider (client) | PyPI `spider-client` 0.1.93 | 2026-07-18 | MIT | Rust crawler OSS; cloud API |
| Scrapy | PyPI 2.20.0 | 2026-11-06 | — | Yes |
| Scrapling | PyPI 0.5.2 | 2026-11-29 | BSD-3 | Yes |
| Crawlee (Apify) | npm 3.18.2 | 2026-09-29 | Apache-2.0 | Yes |
| Apify SDK | PyPI `apify` 4.3.0 | 2026-11-18 | — | SDK; platform is cloud |
| Playwright | PyPI 1.65.3 / npm 1.65.2 | 2026-12-01 | Apache-2.0 | Yes |
| Playwright MCP (Microsoft) | npm `@playwright/mcp` 0.0.86 | 2026-11-18 | Apache-2.0 | Yes (still 0.0.x) |
| Puppeteer | npm 26.0.0 | 2026-12-02 | Apache-2.0 | Yes |
| Stagehand | npm `@browserbasehq/stagehand` 4.5.0 | 2026-11-25 | MIT | SDK OSS; designed for Browserbase |
| Steel | npm `steel-sdk` 0.24.0 | 2026-11-27 | Apache-2.0 | steel-browser self-hostable |
| browser-use | PyPI 1.0.9 | 2026-11-26 | — | Yes |
| Skyvern | PyPI 1.0.58 | 2026-11-15 | — | Yes + cloud |
| Brave Search MCP | npm `@brave/brave-search-mcp-server` 2.2.0 | 2026-11-19 | MIT | Local stdio, needs API key |
| Exa MCP | npm `exa-mcp-server` 3.5.1 | 2026-11-19 | MIT | Local or hosted |
| Tavily MCP | npm `tavily-mcp` 0.2.22 | 2026-08-05 | MIT | Local, needs API key |
| SearXNG MCP | npm `mcp-searxng` 2.12.0 | 2026-11-24 | MIT | Fully self-hostable with SearXNG |
| Firecrawl MCP | npm `firecrawl-mcp` 3.42.0 | 2026-11-27 | MIT | Yes (point at self-hosted Firecrawl) |
| Fetch MCP (reference server) | PyPI `mcp-server-fetch` 2026.11.27 | 2026-11-27 | MIT | Yes |
| Kagi MCP | PyPI `kagimcp` 1.2.0 | 2026-11-23 | — | Local, needs Kagi API key |
| Perplexity MCP | npm `@perplexity-ai/mcp-server` 1.5.0 | 2026-11-25 | MIT | Local, needs Perplexity API key |

- GitHub stars (secondary sources, approximate): Firecrawl 200,000+ and Browser Use 120,000+ (both checked Nov 9, 2026); Stagehand 25,000+; Skyvern 23,000+; Vercel Labs "Agent Browser" CLI 44,000+ (Oct 2026); Steel 7,800+ (Oct 2026) — [Firecrawl "11 Best AI Browser Agents in 2026"](https://firecrawl.dev/blog/best-browser-agents). Earlier snapshot: browser-use 96K, Stagehand 22.8K (May 2026) — [search summary, aimultiple](https://aimultiple.com/open-source-web-agents)
- Browser Use is model-agnostic, built on Playwright, and uses DOM distillation to cut tokens. Stagehand primitives are `act()`, `extract()` and `observe()` — [Firecrawl blog](https://firecrawl.dev/blog/best-browser-agents)
- Crawl4AI is "free" only in licensing terms; the real cost is operating it — [search summary, dev.to decision guide](https://dev.to/sharonbull_ca141b00035fd6/crawl4ai-vs-firecrawl-a-practical-decision-guide-for-ai-crawling-in-2026-be8)
- Closed or commercial agent browsers: Perplexity Comet (free; Max $200/mo; HN-documented prompt-injection issue), ChatGPT Atlas (Mac-only; Agent Mode with Plus at $20/mo), Dia (acquired by Atlassian), Opera Neon — [Firecrawl blog](https://firecrawl.dev/blog/best-browser-agents)
- Claude in Chrome is generally available (GA reported Aug 26, 2026). It auto-approves actions Claude judges safe, using the same mechanism as Claude Code auto mode — [Anthropic: Claude in Chrome is generally available](https://claude.com/blog/claude-in-chrome-generally-available); [Gigazine](https://gigazine.net/gsc_news/en/20260827-claude-chrome-available/)
- Claude Code connects to the Chrome extension with `--chrome` or `/chrome`. It is disabled with API-key or `setup-token` auth, for third-party-provider-only users, and for orgs with ZDR — [code.claude.com/docs/en/chrome](https://code.claude.com/docs/en/chrome)

### Inferences
- Maintenance is not a differentiator: everything except `@mozilla/readability` on npm has shipped within about 4 months. Choose on architecture (library vs service vs agent) and license.
- For a fully self-hosted stack: SearXNG (+ mcp-searxng) for search, trafilatura for extraction, Crawl4AI or Firecrawl OSS for JS pages, Playwright or Steel for interaction, browser-use for agentic flows.
- Playwright MCP is still at version 0.0.x, so expect breaking changes.

### Gaps
- Direct GitHub star counts and last-commit dates were not retrievable (GitHub API blocked in this environment). Stars for trafilatura, Crawl4AI, Scrapy, Playwright, Playwright MCP, Puppeteer, Jina Reader and the MCP servers are unverified.
- License fields are empty in PyPI metadata for several packages (trafilatura, crawl4ai, browser-use, skyvern, scrapy). Check repo LICENSE files. Firecrawl's open-source server is AGPL-3.0 per prior knowledge, but this was not verified in this session.
- Differences between Firecrawl OSS and cloud (for example, anti-bot "Fire-engine" being cloud-only) are not stated on the pricing page and were not verified.
- No sourced information on Browserless pricing or OpenAI Operator status (it was folded into ChatGPT agent/Atlas per general knowledge, unverified here).

## Q3. What are the robots.txt, ToS and legal considerations, including anti-bot measures and Cloudflare?

### Takeaway
In the US, robots.txt is a convention, not an access control under the DMCA (Ziff Davis v. OpenAI, S.D.N.Y. Dec 2025). Copyright and fair use for AI use remain case-by-case, and ToS and contract claims, as well as anti-circumvention of real technical barriers, remain live risks. Practically, the infrastructure layer now enforces what the law does not. Cloudflare has blocked AI crawlers by default since July 2025. From Sept 15, 2026, its defaults block training and agent crawlers on ad-supported pages, and Pay Per Crawl is evolving into "Pay Per Use." The Anthropic server tools already refuse robots.txt-disallowed URLs. A compliant pipeline should honor robots.txt, identify its user agent, rate-limit, and avoid bypassing CAPTCHAs or logins without permission.

### Cited Findings
- Ziff Davis v. OpenAI (S.D.N.Y., Dec 2025, Judge Stein): robots.txt is not a "technological measure that effectively controls access" under DMCA §1201. Crawling in violation of robots.txt does not violate anti-circumvention provisions; the judge compared it to a "keep off the grass" sign — [Eric Goldman blog](https://blog.ericgoldman.org/?p=28390); [Barry Sookman](https://barrysookman.com/2025/12/22/ziff-davis-v-openai-key-copyright-litigation-ruling/)
- The ruling is narrow: it does not resolve fair use or other doctrines (contract/ToS, trespass) — [Barry Sookman](https://barrysookman.com/2025/12/22/ziff-davis-v-openai-key-copyright-litigation-ruling/); [Pearl Cohen](https://www.pearlcohen.com/u-s-courts-step-in-to-rule-on-digital-copyright-ai-and-online-child-protection-issues/)
- The US Copyright Office declined a categorical rule; fair use in AI training is case-by-case — [search summary, Pearl Cohen / law.co.il](https://www.law.co.il/en/news/2025/12/31/us-courts-step-rule-digital-copyright-ai-and-online-child-pr/)
- Commentary describes a Reddit-related development giving content hosts "an upper hand against AI scraping" (Aug 2026) — [Duane Morris](https://www.duanemorris.com/news/reddit_gives_content_hosts_upper_hand_against_ai_scrapping_0826.html); [Bloomberg Law](https://news.bloomberglaw.com/ip-law/reddit-has-given-content-hosts-an-upper-hand-against-ai-scraping). Details not fetched.
- Practitioner guidance for scrapers and data owners (May 2026) — [Ropes & Gray](https://www.ropesgray.com/en/insights/alerts/2026/05/web-scraping-in-the-age-of-ai-guidance-for-data-owners-and-scrapers). Not fetched.
- Authors Alliance argues anticircumvention law is not the right tool against web scraping (Jan 2026) — [Authors Alliance](https://www.authorsalliance.org/2026/01/08/anticircumvention-law-is-not-the-right-solution-to-webscraping/)
- EU: in the Hamburg LAION case, commentary argues robots.txt is ill-equipped for AI-training permissions — [Spawning substack](https://spawning.substack.com/p/reflections-on-the-hamburg-courts)
- Cloudflare (July 1, 2025): blocks AI crawlers by default for new customers and launched Pay Per Crawl — [The Register](https://www.theregister.com/2025/07/01/cloudflare_creates_ai_crawler_toll/); [MIT Tech Review](https://www.technologyreview.com/2025/07/01/1119498/cloudflare-will-now-by-default-block-ai-bots-from-crawling-its-clients-websites/amp/)
- Cloudflare (July 1, 2026 announcement): from Sept 15, 2026 the defaults block training and agent crawlers on pages that show ads, while search crawlers stay allowed. Mixed-use crawlers that don't separate search from training are also blocked on ad pages. Pay Per Crawl is becoming "Pay Per Use" (publishers are paid when content shapes an AI answer), with Ceramic.ai and You.com as early partners — [The Register](https://www.theregister.com/a/5264727); [TheNextWeb](https://thenextweb.com/news/cloudflare-block-ai-crawlers-pay-publishers?type=AI); [TechCrunch](https://techcrunch.com/2026/07/01/cloudflares-new-policy-pushes-ai-companies-to-pay-for-publishers-content/)
- Scope conflict: The Register says the new defaults apply to new customers and new sites of existing customers, while a Medium explainer says "new domains." One low-authority blog says Pay Per Crawl is still in private beta — [The Register](https://www.theregister.com/a/5264727); [Medium](https://medium.com/@bernardloki/cloudflare-is-now-blocking-ai-bots-by-default-heres-what-it-means-for-your-traffic-bbc7fddf0a5e); [dev.to](https://dev.to/simon_paxton/cloudflare-is-blocking-many-ai-crawlers-by-default-on-ad-supported-pages-not-charging-them-4hcm)
- The Anthropic `web_fetch` tool returns `url_not_allowed` for URLs blocked by Anthropic-side restrictions including `robots.txt` and private addresses. It refuses URLs containing credentials not supplied by the user. Anthropic warns of data-exfiltration risk when combining untrusted input with sensitive data — [Anthropic web fetch tool docs](https://platform.claude.com/docs/en/agents-and-tools/tool-use/web-fetch-tool)
- Anthropic requires displaying citations to original sources when showing web search output to end users — [Anthropic web search tool docs](https://platform.claude.com/docs/en/agents-and-tools/tool-use/web-search-tool)
- Claude Code WebFetch's summarizer enforces a 125-char max quote and refuses song lyrics. This is a copyright-exposure control — [mikhail.io](https://mikhail.io/2025/10/claude-code-web-tools/)
- Agent browsers carry prompt-injection risk (Comet HN incident; 24% unmitigated attack success per Anthropic as cited) — [Firecrawl blog](https://firecrawl.dev/blog/best-browser-agents)

### Inferences
- An "agent" fetching on behalf of a live user is likely to be classified differently by Cloudflare than a bulk crawler. Since Sept 2026, though, agent crawlers are explicitly in the default-blocked set on ad pages. Expect more 403s and challenges at Tier 1–2, and more pressure to use the user's own browser (Claude in Chrome) or licensed and paid access.
- Using stealth plugins, residential proxies or CAPTCHA solvers to defeat Cloudflare challenges creates ToS and possibly anti-circumvention exposure that robots.txt-only crawling does not. The Ziff Davis reasoning covers robots.txt, not real access barriers. Treat a challenge page as a stop signal, or route to a licensed source or Pay Per Use.
- Recommended pipeline hygiene: a descriptive user agent with a contact URL, a robots.txt check (RFC 9309 parsing), per-host rate limits, caching, storing provenance and citations, and short quotes only.

### Gaps
- IETF AI-preferences work (aipref vocabulary and robots.txt extensions) and RFC 9309 status were not returned by searches. Unverified.
- EU AI Act text-and-data-mining opt-out obligations (Art. 53 / CDSM Art. 4 machine-readable opt-out) were not researched in this session.
- No primary Cloudflare blog post was fetched. The Sept 15, 2026 details rely on The Register and TheNextWeb.
- CAPTCHA and anti-bot tooling specifics (Cloudflare Turnstile, Web Bot Auth/signed agents, stealth modes in Browserless/Steel/Browserbase) were not researched in depth.

## Q4. How do you wire the search and fetch MCP servers into Claude Code and Claude Desktop?

### Takeaway
In Claude Code, use `claude mcp add` with `--transport http` for hosted servers (Exa: `https://mcp.exa.ai/mcp`) or stdio with `--` for npm/uvx packages (Brave, Tavily, SearXNG, Firecrawl, Fetch, Kagi, Perplexity). Pass keys via `--env`, and choose a scope: local (default), project (`.mcp.json`, shared via git), or user. Claude Desktop uses the same `mcpServers` JSON block, and Claude Code can ingest it with `claude mcp add-json`.

### Cited Findings
- Syntax: `claude mcp add --transport http <name> <url> [--header "Authorization: Bearer …"]` for remote servers. `claude mcp add --env KEY=VAL --transport stdio <name> -- npx -y <pkg>` for local servers. SSE is deprecated; Claude Code v2.1.265+ tries HTTP first and falls back to SSE. `ws` is only available via `.mcp.json` or `add-json` — [Claude Code MCP docs](https://code.claude.com/docs/en/mcp)
- Scopes: `local` (default, `~/.claude.json` per project), `project` (`.mcp.json` at repo root, shared, approval prompt before use), `user` (`~/.claude.json`, all projects). Precedence: local > project > user > plugin > claude.ai connectors. Entries are not merged — [Claude Code MCP docs](https://code.claude.com/docs/en/mcp)
- `.mcp.json` supports `${VAR}` and `${VAR:-default}` expansion in command, args, env, url and headers. Anthropic credential variables expand to empty in remote url/headers to prevent leakage. Per-server `"timeout"` (ms) is supported, as is `MCP_TIMEOUT` for startup. MCP tool search is on by default (`ENABLE_TOOL_SEARCH=false` disables it) — [Claude Code MCP docs](https://code.claude.com/docs/en/mcp)
- To import a Claude Desktop-style config, pass each `mcpServers` entry to `claude mcp add-json <name> '<json>'`. An entry with `url` but no `type` is treated as stdio and skipped, so add `"type":"http"` — [Claude Code MCP docs](https://code.claude.com/docs/en/mcp)
- Manage servers with `claude mcp list|get|remove|login|logout`, or `/mcp` in a session — [Claude Code MCP docs](https://code.claude.com/docs/en/mcp)
- Exa hosted MCP: `claude mcp add --transport http exa https://mcp.exa.ai/mcp`. Uses OAuth, or `?exaApiKey=…` in the URL for rate limits. Use `npx -y mcp-remote https://mcp.exa.ai/mcp` for clients without remote support — [Exa MCP docs](https://exa.ai/docs/reference/exa-mcp)
- Brave Search MCP requires `BRAVE_API_KEY` (stdio) — [search summary of community listing](https://glama.ai/mcp/servers/exa-labs/exa-mcp-server). Official package `@brave/brave-search-mcp-server` 2.2.0 (npm, 2026-11-19) — [npm registry](https://registry.npmjs.org/@brave/brave-search-mcp-server)
- Firecrawl offers its own MCP server (`firecrawl-mcp` 3.42.0) — [Firecrawl blog](https://firecrawl.dev/blog/best-browser-agents); [npm registry](https://registry.npmjs.org/firecrawl-mcp)
- Claude in Chrome from Claude Code: `claude --chrome` or `/chrome`, which provides browser automation from the CLI or VS Code — [code.claude.com/docs/en/chrome](https://code.claude.com/docs/en/chrome)

### Inferences
Example wiring for Claude Code. The package names are verified on npm/PyPI; the exact env var names apart from BRAVE_API_KEY follow each project's README conventions and should be checked:
- `claude mcp add --transport http exa https://mcp.exa.ai/mcp`
- `claude mcp add -e BRAVE_API_KEY=… brave -- npx -y @brave/brave-search-mcp-server`
- `claude mcp add -e TAVILY_API_KEY=… tavily -- npx -y tavily-mcp`
- `claude mcp add -e SEARXNG_URL=http://localhost:8080 searxng -- npx -y mcp-searxng`
- `claude mcp add -e FIRECRAWL_API_KEY=… firecrawl -- npx -y firecrawl-mcp` (set `FIRECRAWL_API_URL` for self-hosted)
- `claude mcp add fetch -- uvx mcp-server-fetch`
- `claude mcp add -e KAGI_API_KEY=… kagi -- uvx kagimcp`
- `claude mcp add -e PERPLEXITY_API_KEY=… perplexity -- npx -y @perplexity-ai/mcp-server`
- `claude mcp add playwright -- npx -y @playwright/mcp@latest`

The `fetch` reference MCP server overlaps with built-in WebFetch but returns raw Markdown instead of a model summary. That is useful when the pipeline needs full text rather than an answer. Keep it to a project scope with domain restrictions because of exfiltration risk.

### Gaps
- No official hosted remote URLs were verified for Tavily, Brave, Kagi or Perplexity MCP. Their env var names (except BRAVE_API_KEY) are not verified from official docs in this session.
- The Claude Desktop config file location and Desktop Extensions (.mcpb) install flow were not fetched in this session.
- MCP output token limits (`MAX_MCP_OUTPUT_TOKENS`) are not documented in the fetched portion of the Claude Code MCP page.
- The official MCP Registry (registry.modelcontextprotocol.io) entries were not queried.
