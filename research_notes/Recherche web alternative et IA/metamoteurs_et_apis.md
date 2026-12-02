# Self-hostable metasearch engines and search APIs for programmatic / LLM use (as of 2 Dec 2026)

Scope note: about 20 search and fetch calls. Most per-API pricing comes from third-party aggregators checked in Nov 2026, not from vendor pages. The exceptions are Kagi and Mojeek, whose official pages were fetched. Benchmarks come mostly from vendors (Parallel, Tavily); Artificial Analysis is the one independent source. Treat every number as something to re-check before you budget.

## Q1. What is the best free/self-hosted stack today, and what are its reliability problems (CAPTCHAs, blocking)?

### Takeaway
SearXNG is still the default self-hosted metasearch engine (about 40k stars, AGPL-3.0). Its weak point is the upstream engines. Google, and increasingly DuckDuckGo and Qwant, return CAPTCHAs or suspend scraper traffic, especially from datacenter/VPS IPs. Whoogle is dead: it was archived in Aug 2026 after Google's JavaScript requirement. A self-hosted stack that works reliably in late 2026 is therefore usually hybrid: SearXNG for aggregation, with Google disabled or proxied, plus a cheap paid API (Brave, Mojeek, Serper) as a fallback.

### Cited Findings
**SearXNG**
- GitHub searxng/searxng: about 40.1k stars, AGPL-3.0, about 9,929 commits (fetched Dec 2026). The README excerpt gave no number of engines, JSON API details or limiter details. — [GitHub](https://github.com/searxng/searxng)
- The original Searx project was archived on 7 Sep 2023, and SearXNG is its maintained fork. — [AlternativeTo](https://alternativeto.net/software/searx/about)
- Google's anti-bot and rate-limit systems flag SearXNG traffic as automated, which leads to CAPTCHAs or "access denied". — [Lemmy thread](https://lemmy.uninsane.org/post/757276)
- A SearXNG GitHub issue from Sept 2025 logged CAPTCHAs from DuckDuckGo and Qwant. Qwant was suspended for 24h, and the reporter said blocking of primary engines "severely" hurt search. — [searxng issues](https://github.com/searxng/searxng/issues/2498) (date/issue mapping is from the search snippet and was not verified)
- VPS/datacenter IPs get challenged more often than residential ones. A failing engine is suspended and skipped, so it looks missing rather than broken. — [SSD Nodes guide](https://www.ssdnodes.com/learn/lang/fr/fix-searxng-engine-captcha-errors)
- SurfSense PR (Jul 2026) adds a fallback for Google searches because "Google walls all proxy IPs". It disables SearXNG's google engine for that reason. — [SurfSense PR #1643](https://github.com/MODSetter/SurfSense/pull/1643)
- The agenticSeek project also has a SearXNG-related reliability issue. — [agenticSeek #410](https://github.com/Fosowl/agenticSeek/issues/410)

**Whoogle (Google proxy)**
- On 17 Jan 2025 Google began requiring JavaScript for Search, saying the goal was to fight bots. — [TechCrunch](https://techcrunch.com/2025/01/17/google-begins-requiring-javascript-for-google-search)
- Whoogle's README carries the notice "Whoogle has reached the end of the road — 24 Jul 2026": "Whoogle no longer returns search results". The Custom Search fallback "is also no longer viable". The repo was archived on 14 Aug 2026. It has about 11.6k stars and an MIT license. — [GitHub benbusby/whoogle-search](https://github.com/benbusby/whoogle-search)
- Note: the search summary also mentioned an earlier "final release" notice dated 14 Apr 2026. The README fetched on 2 Dec 2026 shows the 24 Jul 2026 notice and the 14 Aug 2026 archive.

**Other projects (thin evidence)**
- 4get: a self-hosted metasearch engine that sends each query to the configured backends and merges the results. It is described as the closest functional substitute for SearXNG. — [findalternative.to](https://findalternative.to/searxng)
- Websurfx: a Rust metasearch engine with caching, filtering and privacy-focused defaults. — [worldmetrics](https://worldmetrics.org/alternatives/searxng/)
- LibreX: a minimalist metasearch engine that needs no JavaScript and uses few resources. — [sider.ai](https://sider.ai/blog/ai-tools/searxng-alternatives-for-private-powerful-metasearch-in-2025)
- YaCy: a P2P engine that builds its own independent index instead of aggregating, at a higher resource cost. — [HomelabCompass](https://homelabcompass.com/alternatives/self-hosted-search-engine)
- Alternative for a Google-CSE drop-in: a DEV post (2026) offers a self-hosted drop-in for the Custom Search JSON API ahead of its 1 Jan 2027 shutdown. — [DEV](https://dev.to/booyaka101/google-kills-the-custom-search-json-api-on-2027-01-01-here-is-a-self-hosted-drop-in-3nk0)

**Cheap independent-index APIs that can serve as fallbacks**
- Mojeek API (own index, "billions of fresh webpages"): £2/1k requests (Startup, 5 QPS, 100k/day) and £3/1k (Business, 10 QPS, 400k/day). Output is JSON/XML with URL, title and snippet. "AI Usage" is included in every plan. Startup results may be cached for only 1h; Business has indefinite storage rights. — [Mojeek API](https://www.mojeek.com/services/api.html)

### Inferences
- The engines SearXNG can rely on are degrading because of anti-bot measures (Google's JS wall, SearchGuard, DDG/Qwant CAPTCHAs). For an AI answer engine with real volume, a lone SearXNG instance on a VPS is unlikely to be reliable unless it uses residential proxies, which raises ToS and legal questions. Running it with independent-index engines (Brave, Mojeek, Wikipedia, etc.) and a paid API fallback is the pragmatic approach.
- Running YaCy, or a crawler-plus-index stack, is the only fully independent self-hosted option, but its coverage and quality are far below the commercial indexes.

### Gaps
- I did not verify GitHub stars, license, or last release for 4get, LibreY (the LibreX fork), Stract, Mwmbl, Websurfx or Degoog. The searches did not return primary repo data for them. Stract and Mwmbl (independent-index projects) and Degoog did not appear in the results at all.
- SearXNG engine count, JSON output config (`search.formats: [html, json]` in settings.yml) and the built-in "limiter" (bot detection, needs Valkey/Redis): from memory, not verified in this session.
- How each metasearch engine merges and ranks results was not documented in fetched sources. From memory, SearXNG scores each result by how many engines returned it, weighted by position and engine weight. Verify this.

## Q2. Which APIs offer the best quality/price for an AI answer engine, and which have independent indexes vs. scraping Google?

### Takeaway
The only independent benchmark, Artificial Analysis (Aug 2026, data through Nov 2026), puts Perplexity Search, Octen, Parallel, Brave LLM-context, Exa, You.com and Firecrawl within about 10 points of each other. List prices for AI-native APIs cluster around $1–$12 per 1k queries. Parallel (Fast/Turbo) and Perplexity Fast ($1/1k) look like the best quality per dollar; Exa and Parallel Advanced suit deep or agentic research. Brave, Mojeek, Exa and Parallel have their own indexes. Serper, SerpApi, SearchAPI and DataForSEO resell scraped Google/Bing SERPs, and Bing's own API is gone.

### Cited Findings
**Price table (per 1,000 queries; aggregator, checked 14 Nov 2026 unless stated)** — [WebSearchAPIs price comparison](https://websearchapi.space/blog/web-search-api-pricing); [Price Index Nov 2026](https://websearchapi.space/price-index)

| API | $/1k | Free tier | Index | Content returned |
|---|---|---|---|---|
| Serper (Google SERP) | $0.30–$1.00 | 2,500 one-time | Scrapes Google | SERP JSON |
| SerpApi (Google etc. SERP) | $1.96–$25 | 250/month | Scrapes Google/others | SERP JSON |
| SearchAPI.io | $1–$4 (from site nav only) | n/a | Scrapes SERPs | SERP JSON |
| DataForSEO | from $0.60 (queued tier) | n/a | Scrapes SERPs | SERP JSON |
| Jina Search (s.jina.ai) | ~$0.50 (unconfirmed, single source) | 10M tokens/key | n/a | Yes, page text |
| Perplexity Search API | $1 fast / $5 standard | none listed | n/a | Snippets, no page text |
| Parallel Search | $1 fast / $5 basic | $5 credits/month (per Parallel) | Own index (per Parallel) | Token-efficient excerpts |
| Exa | $4 instant/lite, $7 auto; $12 deep, $15 deep-reasoning; contents +$1/1k pages per type | $10 credit/month | Own index (neural) | Yes, text included |
| Tavily | $5–$8 (PAYG $8/1k credits; advanced = 2 credits) | 1,000 credits/month | n/a | Citation-ready content |
| Brave Search API | $5 Search; Answers $4/1k + $5/M in & out tokens, 2 QPS | $5 credit/month (replaced the old free plan; card required) | Own independent index | SERP JSON; separate "LLM Context" endpoint |
| You.com | $5 | n/a | n/a | Snippets |
| Linkup | $5 standard / $50 deep | $20/month (work email) | n/a | Sourced answers |
| Kagi Search API (official page) | $12; Extract $4/1k pages | none | Kagi's own blend | Web/news/images; Extract returns MD/JSON |
| Mojeek (official page) | £2–£3 | none | Own index | Snippets |
| Grounding with Bing (Azure) | $14/1k transactions; up to 150/s, 1M/day | n/a | Bing index | Only usable as a tool inside Azure AI Agents |
| Google Custom Search JSON API | $5/1k after 100/day free, existing customers only | closed to new customers | Google | Shuts down 1 Jan 2027 |

- Brave pricing sources: [WebSearchAPIs Brave](https://websearchapi.space/blog/brave-search-api-pricing), [Keirolabs Brave](https://keirolabs.cloud/blog/brave-search-api-pricing-2026). Answers plan details come from aggregators.
- Exa per-mode and Perplexity Agent API web_search ($2.50/1k) figures: [Keirolabs AI search pricing](https://keirolabs.cloud/blogs/comparisons/ai-search-api-pricing-compared); [omidsaffari](https://omidsaffari.com/blog/perplexity-vs-exa-vs-tavily-search-api-cost-2026). These figures differ by source.
- Kagi official: Search $12/1k, Extract $4/1k pages (up to 10 URLs/request, Markdown/JSON), Enterprise custom. The page does not mention FastGPT or Summarizer. A third-party aggregator lists FastGPT at $15/1k and search at $2.50/1k, both unverified and conflicting with Kagi's page. — [Kagi API pricing](https://kagi.com/api/pricing); [CostBench (unverified)](https://costbench.com/software/ai-search-apis/kagi-search-api/)
- Bing Search APIs (Web, Image, News, Custom Search, etc.) were retired on 11 Aug 2025. The replacement, Grounding with Bing, costs $14/1k and feeds results to an Azure agent rather than returning them to your code. The classic agents it runs in are slated for retirement on 31 Mar 2027. — [WebSearchAPIs Bing](https://websearchapi.space/blog/bing-search-api-pricing); [Parallel on Bing](https://parallel.ai/articles/bing-api-comparison)
- Google Custom Search JSON API: "not available for new customers", discontinued 1 Jan 2027. Google points to Vertex AI Search (up to 50 domains) and says to contact it for full-web search. — [Google developers](https://developers.google.com/custom-search/v1/overview?hl=en). New orgs get 403 PERMISSION_DENIED. — [Google dev forum](https://discuss.google.dev/t/custom-search-json-api-returns-403-permission-denied-on-new-org-new-account-restriction/347093). A partner-only Web Search Service API exists. — [SEJ](https://searchengineland.com/google-documents-partner-only-api-for-full-web-search-results/589194) (URL from search result; snippet only). Heise: Google is discontinuing its free web search index for developers. — [heise](https://heise.de/-11152411)

**Benchmarks**
- Artificial Analysis Search Index (launched 18 Aug 2026; harness GPT-5.6 Luna in Stirrup, 25 turns, max_results=10; mean of DeepSearchQA, BrowseComp and AA-Omniscience; no-search baseline = 33). Scores with search cost per 1k tasks: Parallel advanced 75 ($47.93); Exa auto 74 ($65.57); Firecrawl 73 ($30.48); Parallel basic 73 ($45.14); Exa fast 68 ($78.11); You.com 68 ($68.93); Parallel turbo 67 ($13.64); Keenable pro and realtime 67 ($23.69 / $26.87); Tavily basic 66 ($126); Brave 65 ($71.61). — [Artificial Analysis](https://artificialanalysis.ai/articles/search-api)
- A later snapshot quoted in search results shows Perplexity Search (medium) at 80, Octen 77, Parallel advanced and Brave LLM-context tied at 75, Exa auto and You.com at 74. This conflicts with or updates the launch table, so the leaderboard has evolved. — [Artificial Analysis (KO mirror)](https://artificialanalysis.ai/ko/articles/search-api), via search summary
- Parallel's own runs (vendor-biased, 9 Sep 2026; ~100-question SimpleQA Verified sample, 50-question BrowseComp sample):
  - SimpleQA Verified: Parallel Fast 94% at $2/1k, Tavily 92% at $61.3, Exa Auto 91% at $35.7.
  - BrowseComp: Parallel Advanced 74%, Exa 70%, Tavily 66%.
  - Perplexity Search returns ranked snippets only.
  - Exa per-content surcharges can push bills above the headline rate.
  - Sources: [Parallel best web search API](https://parallel.ai/articles/best-web-search-api-for-ai-applications.md); [Parallel BrowseComp report](https://parallel.ai/articles/most-powerful-search-api-for-ai)
- Tavily claims #1 on SealQA and SimpleQA (vendor claim). — [Tavily blog](https://tavily.com/blog/exa-vs-parallel-benchmarking-retrieval-apis-for-ai-agents-in-2026)
- Latency (Openbenchmarks via Parallel): Parallel Turbo 348 ms mean, Exa Instant 398 ms, Brave 601–630 ms, Tavily Basic 1.88 s. Turbo answered only 71.3% correctly versus Exa Instant's 97.7% on that board. — [Parallel fast search APIs](https://parallel.ai/articles/best-fast-search-apis)
- AIMultiple: Brave LLM Context endpoint at its default budget scored 77.9% answer accuracy. — cited in [Parallel article](https://parallel.ai/articles/best-web-search-api-for-ai-applications.md)

### Inferences
- Independent indexes: Brave, Mojeek, Exa (neural index), Parallel, Kagi (partly its own Teclis/TinyGem plus third parties), Bing (Azure only now) and Google (closed to new self-serve customers). Serper, SerpApi, SearchAPI and DataForSEO resell scraped SERPs, so they inherit Google's ranking (including SEO/ads bias) and the scraping legal risk.
- Best quality per dollar for an answer engine: Parallel Fast or Turbo, or Perplexity Fast (~$1/1k), for high-volume factual lookups. Brave ($5/1k, independent index, LLM Context endpoint) is the safest independent default. Exa or Parallel Advanced suit deep research. Tavily scores well but costs the most per task on the AA harness ($126/1k tasks).
- Cost per task on agentic harnesses differs from list price per query, because agents issue many queries and fetches.

### Gaps
- No verified official pricing for Jina (s.jina.ai / r.jina.ai), Firecrawl search (2 credits/search; plan dollars not found), SearchAPI.io, You.com's current plans, or Vertex AI "Grounding with Google Search" (Vertex AI Search was reportedly renamed Agent Search under the "Gemini Enterprise Agent Platform"; unconfirmed).
- Freshness and recency guarantees, and documented ranking biases per API, were not found in primary sources.
- Kagi FastGPT price and availability in Dec 2026 is unconfirmed: it is not on the official pricing page.
- Brave's "AI grounding" / summarizer endpoint specifics were not fetched from Brave docs.

## Q3. What legal/ToS issues exist with scraping Google/Bing SERPs (Google v. SerpApi)?

### Takeaway
Google sued SerpApi (N.D. Cal., 4:25-cv-10826-YGR) on 19 Dec 2025 under DMCA §1201 anti-circumvention, alleging that SerpApi bypassed "SearchGuard". The court dismissed the claims on 20 Jul 2026, and dismissed the amended complaint on 9 Nov 2026. Scraping public SERPs is therefore not, so far, a §1201 violation. ToS and contract claims, IP blocking, and other suits (Reddit v. SerpApi & Perplexity) remain risks.

### Cited Findings
- Google filed on 19 Dec 2025, alleging that SerpApi circumvents its "SearchGuard" anti-scraping system and so violates DMCA §1201 by circumventing protection of copyrighted content shown in results. — [Google blog](https://blog.google/technology/safety-security/serpapi-lawsuit/); [Search Engine Land](https://searchengineland.com/google-sues-serpapi-466541); [complaint PDF](https://storage.courtlistener.com/recap/gov.uscourts.cand.461513/gov.uscourts.cand.461513.1.0.pdf)
- One report says the suit sought about $2.8M and a permanent injunction. — via search summary of [Computerworld](https://www.computerworld.com/article/4110587/google-sues-data-scraping-company.html) (figure not verified on the page)
- SerpApi's defense: the data "is the same information any person can see in their browser without signing in". It also accuses Google of hypocrisy about scraping. — [The Register, 21 Feb 2026](https://www.theregister.com/2026/02/21/serpapi_google_scraping_lawsuit/)
- On 20 Jul 2026 Judge Yvonne Gonzalez Rogers dismissed both §1201 claims. The claim covering ordinary search results was dismissed without leave to amend; Google had 21 days to amend the other, and discovery was stayed. — [SerpApi blog](https://serpapi.com/blog/google-v-serpapi-the-court-granted-our-motion-to-dismiss/); [Search Engine Land](https://searchengineland.com/google-loses-key-dmca-claims-against-serpapi-in-scraping-lawsuit-483185); [PPC Land](https://ppc.land/google-faces-21-day-deadline-to-save-its-dmca-case-against-serpapi/)
- On 9 Nov 2026 the court granted the motion to dismiss Google's amended complaint in a 19-page order, decided on the papers. The reasoning: Google had to plead that SearchGuard effectively controls access to a copyrighted work and was put in place with the copyright owner's authority. Blocking automated access to public results is not circumvention when the results hold no copyrighted content. — [SerpApi blog](https://serpapi.com/blog/court-dismisses-googles-amended-complaint-against-serpapi/); [SEJ](https://www.searchenginejournal.com/court-dismisses-googles-dmca-claims-against-serpapi/); [PPC Land](https://ppc.land/google-loses-dmca-bid-to-treat-search-scraping-like-dvd-piracy/)
- Whether Google appealed or refiled is unconfirmed as of the sources found, and Google had not commented. Most sources are secondary or written by SerpApi. — the same sources
- Reddit sued SerpApi and Perplexity in 2025 over similar scraping (SDNY); that case is pending. — via search summary ([Computerworld](https://www.computerworld.com/article/4136288/serpapi-fights-back-against-google-lawsuit.html))

### Inferences
- The DMCA §1201 route against SERP scraping has failed at the pleading stage, at least in N.D. Cal. That lowers but does not remove legal risk: Google's ToS bans automated queries, and contract claims, CFAA-type theories and copyright in result snippets were not settled. Technical countermeasures (JS wall, SearchGuard, IP bans) are the more practical barrier. These are what killed Whoogle and what degrade the SearXNG google engine.
- Google's own legal route for new customers is now essentially gone: CSE is closed and full-web access is partner-only. That pushes builders toward independent indexes (Brave, Mojeek, Exa, Parallel) or toward SERP resellers that carry the legal exposure.

### Gaps
- No primary-source check of the 9 Nov 2026 order PDF itself (only party and press accounts), nor of an appeal.
- No sources were gathered on Bing ToS enforcement against scrapers, or on EU law (database right, TDM exception) for SERP scraping.
