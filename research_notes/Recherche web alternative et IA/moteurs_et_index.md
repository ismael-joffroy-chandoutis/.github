# Moteurs de recherche et index alternatifs à Google (état décembre 2026)

Notes de recherche (en anglais/français mêlés), collectées le 2026-12-02. Chaque fait porte sa source ; les infos datées d'avant 2026 sont signalées.

## Q1. Which engines truly own an index vs. resell Bing/Google, and how has this changed 2024-2026?

### Takeaway
Only a handful of Western engines run a large, general-purpose index of their own: Google and Bing, then Brave Search (~30 B pages), Mojeek (>9 B pages), Yandex, and since August 2025 the Qwant/Ecosia joint venture EUSP with its "Staan" index (France first, Germany rolled out in 2026). Regional giants (Baidu, Naver, Seznam, etc.) also own their indexes. Most "privacy" engines (DuckDuckGo, Startpage, Swisscows, Yahoo, Lilo, MetaGer...) remain front-ends on Bing and/or Google. The big changes for 2024-2026 are: Bing's public API was retired (11 Aug 2025), EUSP/Staan launched (Aug 2025) and expanded, Ask.com (May 2026) and Presearch (~July 2026) shut down, and OpenWebSearch.eu finished (Feb 2026) with a research-only pilot index.

### Cited Findings

**(a) Own crawler / own index: large generalists**
- Rohan Kumar ("Seirdy") keeps a list titled "A look at search engines with their own indexes", originally posted 2021-03-10 and **last updated 2025-07-01**, so some statuses may be stale. It ranks Google, Bing, Yandex and Mojeek as the "large indexes, good results" tier. It calls Mojeek "the best GBY alternative" for general search. — [Seirdy](https://seirdy.one/posts/2021/03/10/search-engines-with-own-indexes/)
- **Brave Search**: Brave claims an index of about **30 billion pages**, more than **100 million page updates a day** and about **50 million consumer searches a day** (reported June 2026). The article calls Brave the only non-Big-Tech operator of a full web index among the alternatives it compares. — [Implicator, 2026-06-08](https://www.implicator.ai/brave-drops-free-search-api-tier-puts-all-developers-on-metered-billing.md)
  - Seirdy classes Brave as "semi-independent". It has its own index, but its results often resemble Google's, and Bing used to be mixed in. — [Seirdy (2025-07)](https://seirdy.one/posts/2021/03/10/search-engines-with-own-indexes/)
  - Mainstream 2026 privacy guides say Brave has its own index and does not rely on Google or Bing. Users can switch to Google, Bing or Mojeek. — [PIA blog](https://www.privateinternetaccess.com/blog/private-search-engines/), [NordVPN](https://nordvpn.com/blog/private-search-engines/)
- **Mojeek** (UK, Brighton): crawler and index of its own, with "billions of fresh pages". In 2025 it passed **9 billion pages**. — [Mojeek About](https://mojeek.com/about), [Mojeek API](https://mojeek.com/services/api.html). The 5-billion milestone dates from March 2022. — [Mojeek blog](https://blog.mojeek.com/2022/03/five-billion-pages.html)
- **Yandex**: own index, accepts IndexNow. Its English version mixes in Russian results. — [Seirdy](https://seirdy.one/posts/2021/03/10/search-engines-with-own-indexes/)
- **EUSP / Staan** (Qwant + Ecosia JV):
  - Staan stands for "Search Trusted API Access Network". It went live in **August 2025** and is open to third parties via API. It powers Ecosia, Qwant and Lilo. — [TechCrunch 2025-08-06](https://techcrunch.com/2025/08/06/qwant-and-ecosia-debut-staan-a-european-search-index-that-aims-to-take-on-big-tech), [Ecosia blog](https://blog.ecosia.org/launching-our-european-search-index/), [tech.eu](https://tech.eu/2025/08/06/ecosia-rolls-out-independent-search-results-in-europe-taking-another-giant-step-away-from-big-tech/)
  - Germany: Ecosia says EUSP results are now live for German users. In France, after the previous year's launch, "the majority of our traffic is now from EUSP". Ecosia aims to answer the majority of German queries from EUSP by year-end. — [Ecosia blog: EUSP Germany rollout](https://blog.ecosia.org/eusp-germany-rollout/). Ingenieur.de dates the German launch coverage to **11 Aug 2026**. — [ingenieur.de](https://www.ingenieur.de/technik/fachbereiche/ittk/europas-antwort-auf-google-und-bing-neuer-suchindex-startet-in-deutschland/)
  - **Targets conflict between sources.** In 2025 TechCrunch gave targets of about 50% of French queries and 33% of German queries by end of 2025. A French report speaks of at least 30% of French queries by end of 2026. — [TechCrunch](https://techcrunch.com/2025/08/06/qwant-and-ecosia-debut-staan-a-european-search-index-that-aims-to-take-on-big-tech), [L'Éclaireur Fnac](https://leclaireur.fnac.com/article/661638-souverainete-numerique-pourquoi-lunion-europeenne-est-elle-interpellee/)
  - March 2026: EUSP sent open letters to EU heads of government proposing EU-hosted national search indexes. It asked for **€50M** in public funding and offered the index free if public administrations made it their default. EUSP itself claims "99.5% of European queries are answered by US/Russian companies"; this figure has not been independently verified. — [Cybernews DE](https://cybernews.com/de/tech/ecosia-qwant-fordern-50-mio-fuer-neuen-suchindex/), [Brussels Times](https://www.brusselstimes.com/2018353/europes-google-franco-german-venture-offers-to-build-eu-search-engines), [heise](https://heise.de/-11208524)
- **Qwant (historical)**: Seirdy says Qwant "claims its own index but [is] mostly Bing" (pre-Staan assessment). — [Seirdy](https://seirdy.one/posts/2021/03/10/search-engines-with-own-indexes/)

**(a) Own index: smaller or independent**
- **Stract**: open source (AGPL-3.0). It started on Common Crawl and now runs its own crawler, with user "optics" to re-rank results. Its index is modest. — [Seirdy](https://seirdy.one/posts/2021/03/10/search-engines-with-own-indexes/). NLnet grant period 2023-12 to 2024-12. — [NLnet](https://nlnet.nl/project/Stract/). **I could not confirm its 2026 status.** I found no shutdown report.
- **Marginalia Search** (Sweden, Viktor Lofgren): own crawler that favours non-commercial and minimal sites, open source. Funded by NLnet (NGI0 Entrust), with a second NLnet grant in March 2025. — [GitHub README](https://github.com/MarginaliaSearch/MarginaliaSearch), [NLnet](https://nlnet.nl/project/Marginalia/)
  - 2026 activity: index compression work (2026-02-13), an NSFW filter (2026-03-30), a migration from Docker to systemd, and a new "unranked" query endpoint (2026-07-22). — [marginalia.nu log](https://marginalia.nu/log/a_138_systemdocker)
  - A related multilingual NLnet project ran 2024-12 to 2026-04. — [NLnet](https://nlnet.nl/project/Marginalia-multilingual/)
- **Kagi / Teclis / TinyGem**:
  - Kagi is mostly a metasearch engine (Google, Bing and others). It adds its own small web index (Teclis) and news index (TinyGem). — [Wikipedia/Wikiwand](https://wikiwand.com/en/articles/Kagi_(search_engine))
  - Teclis's web UI is shut down; its API is available to Kagi customers. — [Seirdy](https://seirdy.one/posts/2021/03/10/search-engines-with-own-indexes/)
  - One HN user (opinion, not official) said Teclis is small, mostly indie blogs crawled via RSS. — [HN](https://news.ycombinator.com/item?id=49026192)
- **Yep** (Ahrefs): claims "hundreds of billions of pages". Good for discovering related sites, weak for precise or recent queries. — [Seirdy](https://seirdy.one/posts/2021/03/10/search-engines-with-own-indexes/). No 2026 status found.
- **Others with own indexes**, per [Seirdy (2025-07)](https://seirdy.one/posts/2021/03/10/search-engines-with-own-indexes/):
  - Right Dao: biased toward large sites.
  - Alexandria: built on Common Crawl, non-profit.
  - Also listed: SeSe, greppr, Peekr, seekport, Exalead, ChatNoir (Common Crawl-based research engine), YaCy (P2P, poor relevance), Yioop and Mwmbl.
  - Mwmbl and Wiby do not fully qualify. Mwmbl crawls only pages linked from hand-picked sites, depth 1. Wiby indexes user-submitted pages only.
- **Regional giants with their own index**: Baidu, Qihoo 360, Toutiao, Sogou, Naver, Daum, Seznam (supports IndexNow), Cốc Cốc and go.mail.ru. Petal (Huawei) has been inaccessible since June 2023. — [Seirdy](https://seirdy.one/posts/2021/03/10/search-engines-with-own-indexes/)
- **Hidden indexes with no web UI**: Apple (Applebot, used in Siri/Spotlight) and Amazon (Amazonbot). — [Seirdy](https://seirdy.one/posts/2021/03/10/search-engines-with-own-indexes/)
- **Common Crawl** (open non-profit crawl, not a search engine): monthly archives of about **2 billion pages** each in 2026. Figures by month:
  - Feb 2026: 2.1 B pages, 363 TiB uncompressed — [Common Crawl Feb 2026](https://commoncrawl.org/blog/february-2026-crawl-archive-now-available)
  - Mar 2026: 1.97 B pages, 344.6 TiB — [Mar 2026](https://blog.commoncrawl.org/blog/march-2026-crawl-archive-now-available)
  - Apr 2026: 2.19 B pages, 379.2 TiB — [Apr 2026](https://blog.commoncrawl.org/blog/april-2026-crawl-archive-now-available)
  - Jun 2026: 2.10 B pages — [Jun 2026](https://commoncrawl.org/blog/june-2026-crawl-archive-now-available)
  - Aug 2026: 2.14 B pages — [Aug 2026](https://commoncrawl.org/blog/august-2026-crawl-archive-now-available)
- **OpenWebSearch.eu / Open Web Index (OWI)**:
  - The pilot launched in May/June 2025 by a 14-institution consortium including CERN. — [LRZ](https://www.lrz.de/en/news/detail/online-suchdienste-fuer-europa), [Wikipedia](https://en.wikipedia.org/wiki/Open_Web_Index)
  - The Horizon Europe project ended **28 Feb 2026** after 42 months. — [OpenWebSearch.eu April 2026](https://openwebsearch.eu/2026/04/)
  - See Q4 for usability.

**(b) Front-ends that resell or proxy other indexes**
- Seirdy's list of **Bing-based** engines: Yahoo, DuckDuckGo, AOL, Qwant (partial), Ecosia (optional), Ekoru, Privado, Disconnect, PrivacyWall, Lilo, Oscobo, Swisscows, MetaGer (default), You.com and ChatGPT Search. — [Seirdy (2025-07)](https://seirdy.one/posts/2021/03/10/search-engines-with-own-indexes/)
- Seirdy's list of **Google-based** engines: Mullvad Leta, GMX, SAPO, Ecosia (optional), and sites using Programmable Search Engine. — [Seirdy](https://seirdy.one/posts/2021/03/10/search-engines-with-own-indexes/)
- **Startpage**: historically Google. Since 2023 it also uses Bing among other providers. — [Seirdy](https://seirdy.one/posts/2021/03/10/search-engines-with-own-indexes/), [NordVPN 2026](https://nordvpn.com/blog/private-search-engines/)
- **DuckDuckGo**: still largely Bing-based. It keeps API access through a private long-term agreement after the public Bing API retirement. — [AlternativeTo](https://alternativeto.net/news/2025/5/microsoft-to-retire-bing-search-apis-in-august-2025-encourages-users-to-shift-to-azure-ai)
  - Some 2026 affiliate blogs claim DDG uses "its own index with the Web Discovery Project". This appears to confuse DDG with Brave, since the Web Discovery Project is Brave's. **Flag as unreliable.**
- **Swisscows**: Bing plus a partial own index (single source). — [NordVPN](https://nordvpn.com/blog/private-search-engines/)
- **Ecosia / Qwant / Lilo**: these are moving from Bing to Staan, starting in France (2025) and Germany (2026). Bing still serves the remaining queries.

**Shutdowns and closures**
- **Neeva** shut its consumer search engine in May 2023 to pivot to AI/enterprise, and was later acquired by Snowflake. — [TechCrunch 2023-05-21](https://techcrunch.com/2023/05/21/google-challenger-neeva-gives-up-on-consumer-search-goes-all-in-on-ai-and-the-enterprise)
- **Gigablast**: shut down mid-2023. — [Seirdy](https://seirdy.one/posts/2021/03/10/search-engines-with-own-indexes/)
- **Petal Search**: inaccessible since June 2023. — [Seirdy](https://seirdy.one/posts/2021/03/10/search-engines-with-own-indexes/)
- **Bing Search APIs**: public Bing Search and Bing Custom Search APIs were retired on **11 Aug 2025**. — [Microsoft Learn](https://learn.microsoft.com/en-us/lifecycle/announcements/bing-search-api-retirement), [The Register](https://www.theregister.com/2025/05/15/bing_search_apis_retired/)
- **Ask.com** ended its search business on **1 May 2026**. — [TechCrunch 2026-05-02](https://techcrunch.com/2026/05/02/farewell-jeeves-ask-com-shuts-down/), [Search Engine Land](https://searchengineland.com/ask-com-shuts-downa-after-over-25-years-476304)
- **Presearch** (decentralised; it had rolled out its own index) shut down after nine years, around late July 2026. The cited reasons are infrastructure costs and a user base too small to fund it.
  - SearXNG removed the engine in a commit dated **2026-07-29**. — [Failory](https://newsletter.failory.com/p/the-decentralized-google), [SearXNG commit](https://git.ikboikov.net/searxng/atom/docs/dev/engines/online/presearch.rst?h=master)
  - Presearch's own announcement is unavailable because its Medium account was deleted.

### Inferences
- Engines with their own index fall into three groups:
  - US commercial: Google, Bing, Brave, plus Apple/Amazon indexes with no public UI.
  - Russian/Asian national champions: Yandex, Baidu, Naver, Seznam (Czech).
  - A thin European and independent layer: Mojeek, Staan, Marginalia, Stract, Common Crawl and OWI.
- The Bing API shutdown made the "reseller" model more fragile. Only partners with private contracts (DuckDuckGo, probably Yahoo/Ecosia/Qwant) kept access, which pushed Ecosia and Qwant to accelerate Staan.
- Small or independent operators keep failing for economic reasons (Neeva, Gigablast, Presearch). This supports the view that index costs drive concentration.

### Gaps
- Staan index size and current real query share are not published; only targets are.
- Yep, Stract, Right Dao and Alexandria: no confirmed 2026 status found.
- Yandex, Naver, Baidu and Seznam index sizes are not found.
- Exact current Startpage provider mix in 2026 is not documented by a primary source.

## Q2. Which engines have no ads or do not let paid placement influence ranking?

### Takeaway
Fully ad-free: Kagi (subscription), Marginalia (non-profit, grant-funded), Alexandria (non-profit), Common Crawl and OWI (datasets). Mojeek and Brave both have ad-supported free search, but neither sells ranking. Front-ends like DuckDuckGo, Startpage and Ecosia show ads, usually syndicated (Microsoft Advertising for Bing-based ones). Ecosia funds tree planting with its revenue.

### Cited Findings
- **Kagi** (subscription, no ads):
  - Team plan: Professional $10/user/month, Ultimate (search + AI) $25/user/month. Kagi doesn't charge for months when the account wasn't used. — [Kagi pricing](https://kagi.com/pricing), [Kagi team pricing](https://www.kagi.com/pricing?plan=team)
  - About 50,000 members as of June 2025 (dated). — [Wikiwand](https://wikiwand.com/en/articles/Kagi_(search_engine))
- **Alexandria**: ad-free, non-profit, freely licensed. — [Seirdy](https://seirdy.one/posts/2021/03/10/search-engines-with-own-indexes/)
- **Marginalia**: open source, funded by NLnet grants, no ads. — [GitHub](https://github.com/MarginaliaSearch/MarginaliaSearch)
- **Stract**: planned "contextual ads" according to Seirdy. — [Seirdy](https://seirdy.one/posts/2021/03/10/search-engines-with-own-indexes/)
- **Ichido**: downranks pages with ads and trackers. — [Seirdy](https://seirdy.one/posts/2021/03/10/search-engines-with-own-indexes/)
- **Mojeek**: privacy-focused, offers a "Why Mojeek" page. — [Mojeek](https://www.mojeek.com/about/why-mojeek)
  - Search API data retention: 90 days by default, zero retention on request. — [Mojeek API](https://mojeek.com/services/api.html)

### Inferences
- For a "no paid influence on ranking" requirement, the safe options are Kagi (paid) and Marginalia, Mojeek or Brave (no evidence of paid ranking).

### Gaps
- I did not verify primary 2026 sources for Mojeek's or Brave's current ad policy, or for Brave Search Premium pricing.
- DuckDuckGo, Startpage and Qwant ad details for 2026 are not verified from primary sources.

## Q3. Main API options for programmatic access to each independent index, costs and limits

### Takeaway
- After Bing's exit, **Brave Search API** is the main general-purpose Western index API. It is now metered at ~$5 per 1,000 requests, with $5/month in free credits (the free tier was removed in February 2026).
- **Mojeek** sells a Search API (pricing on request).
- **Staan** offers an API to third parties.
- **Marginalia** has a free API (shared "public" key, or request a key).
- **Common Crawl** is free bulk data.
- **OpenAlex** moved to mandatory keys with usage-based pricing in 2026.
- **Microsoft** now only offers "Grounding with Bing" inside Azure AI Agents, which does not return raw results.

### Cited Findings
- **Bing**: the public Search APIs were retired on 11 Aug 2025 after only a 90-day notice. The successor, Grounding with Bing Search in Azure AI Agents, returns no raw results and was in preview. — [Microsoft Learn](https://learn.microsoft.com/en-us/lifecycle/announcements/bing-search-api-retirement), [Neowin](https://www.neowin.net/news/microsoft-pulls-plug-on-bing-search-apis/), [PPC Land](https://ppc.land/microsoft-ends-bing-search-apis-on-august-11-alternative-costs-40-483-more/)
  - PPC Land headline: the alternative "costs 40–483% more". — [PPC Land](https://ppc.land/microsoft-ends-bing-search-apis-on-august-11-alternative-costs-40-483-more/)
  - Partners with private agreements (e.g., DuckDuckGo) keep their access. — [AlternativeTo](https://alternativeto.net/news/2025/5/microsoft-to-retire-bing-search-apis-in-august-2025-encourages-users-to-shift-to-azure-ai)
- **Brave Search API** (pricing change in **February 2026**). Source for the points below: [Implicator 2026-06-08](https://www.implicator.ai/brave-drops-free-search-api-tier-puts-all-developers-on-metered-billing.md), [Brave plans](https://api-dashboard.search.brave.com/app/plans)
  - Prices:
    - Search: $5 per 1,000 requests.
    - Answers: $4 per 1,000 queries plus $5 per million tokens.
    - Spellcheck and Autosuggest: $5 per 10,000 requests each.
  - Every plan includes $5/month in credits (about 1,000 queries). Using the credits requires public attribution. A card is required for identity verification.
  - Free tiers before the change:
    - 2023: 2,000 queries/month at 1 request/second.
    - August 2025 "Free AI": 5,000 queries/month.
    - Paid tiers ran $5–9 per 1,000 queries.
  - New **LLM Context API**: "smart chunks" for LLMs at $5 per 1,000 requests, adding under 130 ms at p90.
  - Enterprise: custom terms and zero data retention.
  - Brave says the API "powers the vast majority of the world's largest AI LLM companies" (Brave's claim).
  - CostBench lists $4–5 per 1,000 and says there is no free plan as of August 2026. — [CostBench](https://www.costbench.com/software/ai-search-apis/brave-search-api/)
  - Rate limits conflict: 2 requests/second versus 50 queries/second, likely different tiers. — [Brave plans](https://api-dashboard.search.brave.com/app/plans)
- **Mojeek Search API**: configurable by country, language, ranking and clustering. — [Mojeek API](https://mojeek.com/services/api.html), [docs](https://www.mojeek.com/support/api/)
  - Data retention: 90 days by default, zero retention on request. Startup plan: results cached for 1 hour. Business/Enterprise plans may keep results indefinitely.
  - Marketed as compliant with the EU Data Act.
  - Prices are not published (contact sales).
  - The separate Site Search API ranges from Bronze (1,000 pages, 100 queries/day) to Gold (10,000 pages, 1,000 queries/day), "price on asking". — [Mojeek Site Search](https://mojeek.com/services/search/site-search-api)
- **Staan (EUSP)**: API open to third parties. — [TechCrunch](https://techcrunch.com/2025/08/06/qwant-and-ecosia-debut-staan-a-european-search-index-that-aims-to-take-on-big-tech). Pricing not found.
- **Marginalia API**: new endpoint at api2.marginalia-search.com. The old endpoints still work but get no new features. The shared "public" key is often rate-limited; individual keys are available on request. — [Marginalia API docs](https://about.marginalia-search.com/article/api)
- **Kagi**: Teclis API for Kagi customers. — [Seirdy](https://seirdy.one/posts/2021/03/10/search-engines-with-own-indexes/). Kagi also has a paid API (details not verified for 2026).
- **Common Crawl**: free monthly WARC/WAT/WET archives of about 2 B pages (~350–380 TiB uncompressed each). — [Common Crawl blog](https://commoncrawl.org/blog/february-2026-crawl-archive-now-available)
- **OpenWebSearch.eu OWI**: index shards downloadable through the openwebindex.eu dashboard (Lexis Platform at IT4I, or the OWILIX CLI) under a research licence. **No search API yet** as of April 2026. — [OpenWebSearch.eu](https://openwebsearch.eu/2026/04/)
- **OpenAlex** (academic):
  - API keys mandatory since about **13 Feb 2026**; keys are free to register.
  - Usage-based pricing: free allowance about **$1/day per key**, top-ups in $1 increments, cost varies by endpoint.
  - Rate limit: 100 requests/second maximum.
  - Sources: [OpenAlex pricing](https://help.openalex.org/access/pricing/), [OpenAlex auth docs](https://developers.openalex.org/api-reference/authentication), [openalex-users](https://groups.google.com/g/openalex-users/c/rI1GIAySpVQ)
  - The no-key budget conflicts between docs pages ($0.10/day vs $0.01/day).

### Inferences
- With Bing gone and Google offering only a capped Programmable Search JSON API, Brave is effectively the only self-serve, raw-results, general-purpose Western web index API. Mojeek and Staan are B2B alternatives behind a sales contact.
- This explains Brave's growth among LLM/AI developers. Many AI search APIs (Tavily, Exa, You.com...) also sit on top of these indexes or their own crawls (not verified here).

### Gaps
- Staan API pricing and terms.
- Mojeek API price list.
- Yandex Search API (Yandex Cloud) pricing.
- Semantic Scholar API limits for 2026 (not retrieved).
- Google Programmable Search JSON API status in 2026 (not checked).
- CORE and BASE API terms.

## Q4. European / open initiatives (OpenWebSearch.eu, EUSP, Common Crawl): do they exist and are they usable?

### Takeaway
- **EUSP/Staan** is in production. It serves most French Ecosia traffic and is rolling out in Germany in 2026, with a third-party API. It is lobbying for €50M in public funding.
- **OpenWebSearch.eu** produced a federated pilot index. Shards are downloadable for research only, with no search API or commercial licence as of April 2026. The work continues under the Open Search Foundation and the University of Passau.
- **Common Crawl** is fully usable: about 2 B pages per month, free. It is a raw dataset, not a search engine.
- **Mojeek** (UK) and **Marginalia** (Sweden, NLnet/EU NGI-funded) are other usable European options.

### Cited Findings
- **OWS.EU**:
  - 14 partners including CERN, LRZ and others. The OWI pilot launched on 6 June 2025. — [LRZ](https://www.lrz.de/en/news/detail/online-suchdienste-fuer-europa), [Horizon Magazine](https://projects.research-and-innovation.ec.europa.eu/en/horizon-magazine/europe-20-upgrading-europes-internet-search-capacity)
  - The project ended on 28 Feb 2026. Shards are available via openwebindex.eu under a research licence. Commercial use is blocked by unresolved licensing and EU regulatory questions.
  - Next steps: the Open Search Foundation coordinates, the University of Passau leads technical work, and the team is seeking EU and member-state funding. — [OpenWebSearch.eu 2026/04](https://openwebsearch.eu/2026/04/), [Wikipedia](https://en.wikipedia.org/wiki/Open_Web_Index)
- **EUSP/Staan**: see Q1. Staan is in production for Ecosia, Qwant and Lilo, has a third-party API, and launched in Germany in 2026. — [Ecosia blog](https://blog.ecosia.org/eusp-germany-rollout/)
- **Common Crawl**: monthly archives of about 2 B pages throughout 2026. — [Common Crawl](https://blog.commoncrawl.org/blog/april-2026-crawl-archive-now-available)
- **NLnet / NGI Zero** funds independent engines: Marginalia, plus Stract in 2023–24. — [NLnet Marginalia](https://nlnet.nl/project/Marginalia/), [NLnet Stract](https://nlnet.nl/project/Stract/)

### Inferences
- Only Staan and Mojeek are currently operational commercial European web indexes. OWI and Common Crawl are research or raw-data resources that need significant engineering to turn into a search service.

### Gaps
- OWI index size and languages are not stated on the April 2026 page.
- No follow-up funding decision was found as of December 2026.

## Annex: niche and specialised engines (brief)

### Takeaway
Academic, code and "small web" engines have their own indexes but serve narrow uses. Coverage here is partial because of the research budget.

### Cited Findings
- **Semantic Scholar**: own index of academic PDFs, "hundreds of millions of papers". — [Seirdy](https://seirdy.one/posts/2021/03/10/search-engines-with-own-indexes/)
- **OpenAlex**: open catalogue with usage-based API pricing since 2026 (see Q3). — [OpenAlex pricing](https://help.openalex.org/access/pricing/)
- **searchcode**: code search across selected forges. — [Seirdy](https://seirdy.one/posts/2021/03/10/search-engines-with-own-indexes/)
- **Small web**:
  - Wiby: user-submitted, early-web-style pages.
  - Search My Site: personal sites.
  - Kukei and Unobtanium: curated sites.
  - Mwmbl: open-source, community crawl seeded from hand-picked sites.
  - Marginalia: see Q1.
  - Source: [Seirdy](https://seirdy.one/posts/2021/03/10/search-engines-with-own-indexes/)

### Inferences
- For a French report, the academic layer (OpenAlex, Semantic Scholar, BASE, CORE) and code layer (GitHub code search, Sourcegraph, grep.app) are worth a short mention as "own-index vertical engines". No 2026 facts were verified beyond OpenAlex.

### Gaps
- No 2026 primary-source verification for: BASE (Bielefeld) size, CORE API terms, Semantic Scholar API limits, GitHub code search, Sourcegraph (public search changes), grep.app, Reddit search, and Internet Archive (Wayback full-text search).
- Kagi individual plan prices for 2026 were not retrieved.
- Brave Search Premium pricing was not retrieved.
