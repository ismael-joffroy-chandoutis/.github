# Open-source AI answer engines and deep-research agents vs commercial AI search (as of Dec 2026)

> Method note: the GitHub API was blocked in this session (HTTP 403 from the session proxy), so star counts, licenses and activity dates could **not** be pulled live. Figures below come from web search snippets and third-party pages, each with its date. Entries marked **[TK, unverified]** come from the researcher's background knowledge (cutoff around mid-2026) and need checking against the repo before anyone relies on them. Treat every star count as approximate.

## Which open-source project is most mature and closest to a good base to extend?

### Takeaway
No open-source project is clearly "better than Perplexity" out of the box. For a **Perplexity-style quick-answer engine**, Vane (formerly Perplexica) is the most mature and best-maintained self-hostable base: it uses SearXNG, supports Ollama and Claude, does embedding reranking and is still actively released. For **deep research** (multi-step reports), GPT Researcher is the most mature agent you can use as a library, and ByteDance's DeerFlow 2.0 is the fastest-growing harness. LangChain's open_deep_research was **archived in Aug 2026**. At the model layer, Alibaba's Tongyi DeepResearch-30B-A3B is the strongest open-weight agentic search model with public numbers.

### Cited Findings

**Vane (formerly Perplexica), "answer engine" category**
- Perplexica was renamed **Vane**. The repo is now at github.com/ItzCrazyKns/Vane, the old URL redirects there, the maintainer (ItzCrazyKns) and codebase are unchanged, and the Docker image is `itzcrazykns1337/vane`. Third-party guides date the rename to about March 2026; I could not confirm the date from the maintainer. — [Korben](https://korben.info/en/vane-perplexica-new-name.html); [PositionIsEverything](https://www.positioniseverything.net/perplexica-open-source-ai-search-engine-the-project-is-now-vane/); [dev.to quickstart](https://dev.to/rosgluk/vane-perplexica-20-quickstart-with-ollama-and-llamacpp-132o)
- Stars are reported anywhere from >18k to 33.7k+ depending on the snapshot date. One review says the current version is v1.12.2 (April 2026). — [dev.to review 2026](https://dev.to/jovan_chan_9500711396d4e6/perplexica-review-2026-open-source-ai-search-with-ollama-4i4a); [PromptQuorum review](https://www.promptquorum.com/power-local-llm/vane-review)
- Architecture: query reformulation → SearXNG metasearch → page extraction → **embedding-based reranking** → LLM answer with citations. Docker Compose bundles its own SearXNG instance. Providers are Ollama (local), OpenAI, **Claude**, Gemini and Groq. It has "focus modes" (Academic, Writing, Reddit, etc.; sources disagree on the exact list). — [The Decoder](https://the-decoder.com/perplexica-is-an-open-source-ai-search-engine-alternative-to-perplexity-ai/); [DeepWiki](https://deepwiki.com/ItzCrazyKns/Perplexica); [dev.to review](https://dev.to/jovan_chan_9500711396d4e6/perplexica-review-2026-open-source-ai-search-with-ollama-4i4a)
- License is MIT. [TK, unverified]
- I found no independent 2026 test of Vane's answer quality. — [search result summary, no primary source]

**GPT Researcher (assafelovic/gpt-researcher), "deep research" category**
- About 30.5k stars according to the project site (other snapshots show 28k to 31k). It is still active. — [gptr.dev](https://gptr.dev/); [GitHub](https://github.com/assafelovic/gpt-researcher)
- Architecture is planner + parallel "execution" agents. It generates sub-questions, scrapes and summarizes each source, then writes a long report with citations. It supports many retrievers (Tavily default, plus DuckDuckGo, SearXNG, Bing, Google, Serper, Exa) and many LLM providers (OpenAI, Anthropic, Ollama, etc.), along with local documents and MCP. License is Apache-2.0. [TK, unverified]

**LangChain open_deep_research**
- **Archived by owner Aug 21, 2026** and now read-only, at about 12.7k stars. — [GitHub](https://github.com/langchain-ai/open_deep_research) (per search snippet)
- A separate project, btahir/open-deep-research (about 2.1k stars), was **archived Jun 29, 2026**. — [GitHub](https://github.com/btahir/open-deep-research)

**DeerFlow 2.0 (bytedance/deer-flow)**
- v2 launched in about February 2026 and hit #1 on GitHub Trending (Feb 28, 2026). One review counted **~85.4k stars on Nov 17, 2026**, with latest release v2.2.0 on Nov 4, 2026. Earlier counts were ~45.6k (Mar 2026) and ~75k (late Jun 2026). — [andrew.ooo review](https://andrew.ooo/posts/deer-flow-bytedance-superagent-harness-review/); [Pandaily](https://pandaily.com/byte-dance-open-sources-deer-flow-2-0-tops-git-hub-trending); [aiforautomation](https://aiforautomation.io/news/2026-03-26-bytedance-deer-flow-45k-stars-superagent-open-source)
- It is described as a "super-agent harness": a real sandbox, long-term memory, sub-agents and a web UI. It is broader than search (it also does coding and other tasks). The license is reported inconsistently (MIT vs Apache-2.0). — [kiledjian.com](https://kiledjian.com/2026/03/06/deerflow-bytedances-opensource-ai-agent.html); [dev.to](https://dev.to/arshtechpro/deerflow-20-what-it-is-how-it-works-and-why-developers-should-pay-attention-3ip3)

**Tongyi DeepResearch (Alibaba-NLP/DeepResearch), open-weight agent model**
- It is a 30.5B-total / 3.3B-active MoE built on Qwen3-30B-A3B. The weights, framework and recipes are released ([HF](https://huggingface.co/Alibaba-NLP/Tongyi-DeepResearch-30B-A3B)). The tech report gives **HLE 32.9, BrowseComp 43.4, BrowseComp-ZH 46.7**. The "Heavy" parallel multi-agent mode reaches HLE 38.3 and BrowseComp 58.3, against 49.7 for o3. A launch thread cites 45.3 on BrowseComp, which conflicts with the paper's 43.4. — [arXiv 2510.24701](https://arxiv.org/abs/2510.24701v2); [VentureBeat](https://venturebeat.com/ai/the-deepseek-moment-for-ai-agents-is-here-meet-alibabas-open-source-tongyi)
- "On par with OpenAI Deep Research" is the developers' own claim and has not been independently verified. — [VentureBeat](https://venturebeat.com/ai/the-deepseek-moment-for-ai-agents-is-here-meet-alibabas-open-source-tongyi)

**Other projects (thin evidence; status needs checking against each repo)**
- **Scira (zaidmukaddam/scira, ex-MiniPerplx):** about 12k stars according to a third-party listing. Next.js + Vercel AI SDK, multi-provider, uses Exa/Tavily plus specialized tools (X, YouTube, academic). AGPL-3.0 [TK, unverified]. — [search snippet, no primary page fetched]
- **Morphic (miurla/morphic):** Next.js + Vercel AI SDK, generative UI, uses Tavily/SearXNG/Exa, Apache-2.0 [TK, unverified]. I found no 2026 status.
- **MindSearch (InternLM/MindSearch):** a "WebPlanner" that breaks the question into a DAG of sub-questions plus parallel "WebSearcher" agents, Apache-2.0 (paper arXiv 2407.20183) [TK, unverified]. I found no 2026 activity, so it is **possibly stale**.
- **Farfalle (rashadphz/farfalle):** a self-hosted answer engine (local LLMs via Ollama, SearXNG/Tavily/Serper) [TK]. Little activity after 2024, so it is **likely stale**. — [search snippet only]
- **LLocalSearch (nilsherzig/LLocalSearch):** local-only agent on Ollama + SearXNG. The author stopped development in 2024 [TK, unverified], so it is **likely stale**.
- **OpenPerplex:** a small Groq/Cohere-rerank based backend [TK]. **Likely stale.**
- **Khoj (khoj-ai/khoj):** a "personal AI second brain". It combines web search with your own documents, supports local and cloud LLMs, AGPL-3.0, and is active [TK, unverified].
- **STORM / Co-STORM (stanford-oval/storm):** writes Wikipedia-style articles. It asks questions from several perspectives, simulates a conversation with grounded retrieval, and outlines before writing. Co-STORM adds a mind-map with a human in the loop. MIT license, about 27k stars [TK, unverified].
- **HF smolagents open Deep Research:** a code-agent reproduction of OpenAI Deep Research. It reported about 55% on the GAIA validation set at launch (Feb 2025) [TK, unverified].
- **jina-ai/node-DeepResearch** and **dzhng/deep-research:** minimal iterative loops of search → read → reflect → refine until a budget runs out. They are good teaching references but not products [TK, unverified]. I did not verify their 2026 status.
- **Onyx (onyx-dot-app/onyx, ex-Danswer):** enterprise RAG and search over internal connectors, with web search added. MIT core [TK, unverified].
- **II-Researcher (Intelligent-Internet)**, **WebThinker (RUC-NLPIR)**, **Search-R1**, **DeepResearcher (GAIR-NLP)**: research-grade code and RL-trained "search while reasoning" models. They are useful as model and training recipes, not as end-user apps [TK, unverified].
- Other 2026 research pipelines seen on arXiv include OpenResearcher (open trajectory synthesis) and Step-DeepResearch. — [arXiv 2603.20278](https://arxiv.org/pdf/2603.20278); [arXiv 2512.20491](https://arxiv.org/pdf/2512.20491)

### Inferences
- **Best base to extend for quick answers:** Vane. It is mature, actively maintained after the rename, and already wired for SearXNG + Ollama + Claude. Its weak spots are a single-pass pipeline (no deep multi-hop loop) and no claim-level citation verification. Those are exactly the layers a custom build would add.
- **Best base for the deep-research mode:** GPT Researcher, which is library-friendly and supports many retrievers, or DeerFlow 2.0 if you want a sandboxed general agent harness. Avoid building on LangChain open_deep_research now that it is archived.
- For local or open-weight inference, Tongyi-DeepResearch-30B-A3B is the strongest documented open agentic-search model and runs on a single GPU because only 3.3B parameters are active.
- Many 2024-era Perplexity clones (Farfalle, LLocalSearch, OpenPerplex, possibly MindSearch) appear stale. That fits a market that consolidated around a few maintained projects.

### Gaps
- Live star counts, licenses, last-commit dates and archive flags for most repos were not verified because the GitHub API was blocked. Check them on github.com before deciding.
- No head-to-head benchmark (SimpleQA, FRAMES, BrowseComp) exists for the end-user apps (Vane, Morphic, Scira, GPT Researcher). Only models and agents published by labs have scores.
- I could not confirm the status of Morphic, MindSearch, Khoj, Onyx, II-Researcher, node-DeepResearch or dzhng/deep-research in 2026.

## What measurable weaknesses do commercial AI search products have that a custom system could beat?

### Takeaway
Commercial products are now strong at factual recall: Google AI Overviews scored about 91% on SimpleQA with Gemini 3, and frontier models report 90%+ on BrowseComp. Their measurable weakness is **grounding and attribution**. Answers are often correct but **not supported by the cited pages**, citations to news are wrong or fabricated, and the systems rarely express uncertainty. A custom system that verifies each claim against its citation, abstains when evidence is missing, and is transparent about sources can beat them on these axes, but probably not on raw recall.

### Cited Findings

**Citation accuracy and news**
- **Tow Center / CJR (Mar 2025):** 8 AI search tools, 1,600 queries (excerpts from 20 publishers), each asked to identify headline, publisher, date and URL. The tools were wrong in **more than 60%** of cases. Perplexity was best at 37% errors and Grok-3 worst at 94%. ChatGPT gave 134 wrong answers but signaled uncertainty only 15 times and never declined. The tools fabricated links, cited syndicated copies, and **premium models were more confidently wrong** than free ones. Licensing deals did not guarantee correct citation. — [CJR](https://www.cjr.org/tow_center/we-compared-eight-ai-search-engines-theyre-all-bad-at-citing-news.php); [Nieman Lab](https://www.niemanlab.org/2025/03/ai-search-engines-fail-to-produce-accurate-citations-in-over-60-of-tests/)
- **EBU/BBC "News Integrity in AI Assistants" (Oct 2025):** 18 countries and 14 languages. **45%** of answers had at least one significant issue, and **31%** had serious sourcing problems (missing, misleading or incorrect attribution). **Gemini** was worst, with 76% of responses having significant issues, driven by sourcing. Sample sizes are reported as 2,709 or 3,000+. An earlier BBC study (Feb 2025) found 51% significant issues. — [EBU press release](https://www.ebu.ch/news/2025/10/ai-s-systemic-distortion-of-news-is-consistent-across-languages-and-territories-international-study-by-public-service-broadcaste); [EBU report](https://www.ebu.ch/research/open/report/news-integrity-in-ai-assistants); [NPR](https://www.npr.org/sections/npr-extra/2025/10/21/g-s1-94424/global-study-on-news-integrity-in-ai-assistants-shows-need-for-safeguards-and-improved-accuracy)

**Google AI Overviews**
- **Oumi analysis (reported by NYT, Apr 2026):** 4,326 searches using SimpleQA. Accuracy was **85% with Gemini 2 and 91% with Gemini 3**. However, the share of correct answers that were **ungrounded** (cited pages do not fully support them) rose from **37% (Oct) to 56% (Feb)**. Google said: "This study has serious holes." — [Search Engine Land](https://searchengineland.com/google-ai-overviews-accuracy-wrong-answers-analysis-473837) (could not fetch, 403; figures from search snippet); [Technology.org](https://www.technology.org/2026/04/08/googles-ai-answers-are-wrong-millions-of-times-per-hour-and-most-people-have-no-idea/)
- The "millions of errors per hour" headlines are **extrapolations** (error rate × more than 5 trillion searches a year), not measurements. — [Yahoo Tech](https://tech.yahoo.com/ai/gemini/articles/google-ai-overviews-put-millions-210041797.html)
- A WashU study (May 2026) found 89.0% of AIO claims consistent with their cited sources and 2.7% incorrect. Google disputed the method. This comes from a secondary summary only. — [growthx.ai summary](https://growthx.ai/learn/are-google-ai-overviews-reliable)
- A 2026 arXiv paper studies AIO grounding quality for medical questions. — [arXiv 2610.39339](https://arxiv.org/pdf/2610.39339)

**Deep-research products (DeepResearch Bench, FACT metric)**
- In the original paper, Gemini-2.5-Pro Deep Research scored RACE 48.88 with **81.44% citation accuracy** and 111 effective citations per task. OpenAI Deep Research scored RACE 46.98 with **77.96% citation accuracy** and about 41 effective citations. **Perplexity Deep Research had the highest citation accuracy at 90.24%.** In other words, roughly 1 citation in 5 does not support its claim in OpenAI and Gemini reports. — [DeepResearch Bench](https://deepresearch-bench.github.io); [arXiv 2506.11763](https://arxiv.org/pdf/2506.11763)
- The leaderboard later moved to a new judge pipeline, and after June 1, 2026 only a GPT-5.5-judged board is maintained, so old and new numbers are not comparable. — [README](https://raw.githubusercontent.com/Ayanami0730/deep_research_bench/main/README.md); [HF leaderboard CSV](https://huggingface.co/spaces/muset-ai/DeepResearch-Bench-Leaderboard/blob/main/data/leaderboard.csv)

**Benchmarks and leaderboards**
- BrowseComp aggregators (Oct–Nov 2026) show **vendor-reported** top scores around 91–92.5% (GPT-5.6 Sol, GPT-6 Astra, Kimi K3/K3.1). The aggregators disagree with each other and use different configurations. — [BenchLM](https://benchlm.ai/benchmarks/browsecomp); [TensorFeed](https://tensorfeed.ai/benchmarks/browsecomp)
- OpenAI Deep Research was reported at 51.5% on BrowseComp (2025 reference point). — [arXiv 2506.18959](https://arxiv.org/pdf/2506.18959)
- On LMArena Search Arena at launch (Apr 2025), Perplexity Sonar-Reasoning-Pro-High scored 1136, tied with Gemini-2.5-Pro-Grounding at 1142. A Feb 25, 2026 snapshot shows Anthropic first (1255±10), then xAI (1225) and OpenAI (1219). Perplexity's current rank was not visible. — [Perplexity blog](https://www.perplexity.ai/en-GB/hub/blog/perplexity-sonar-dominates-new-search-arena-evolution); [arena.ai search leaderboard](https://arena.ai/leaderboard/search); [paper arXiv 2506.05334](https://arxiv.org/pdf/2506.05334v2)
- A third-party site claims Sonar has a SimpleQA F-score of 0.858. **Unverified**: I found no official source. — [suprmind.ai](https://suprmind.ai/hub/perplexity/vs-other-ai/)

**Security of agentic browsers (Comet, Atlas)**
- Brave (Aug 2025) showed that **Perplexity Comet** fed page content to the LLM without separating it from user instructions. A hidden instruction in a Reddit comment hijacked the agent during "summarize this page". In Oct 2025 Brave showed nearly invisible text in screenshots as an injection vector and called indirect prompt injection "a systemic challenge" for AI browsers. **ChatGPT Atlas** was also reported vulnerable at launch. — [Brave: Comet](https://brave.com/blog/comet-prompt-injection/); [Brave: unseeable injections](https://brave.com/blog/unseeable-prompt-injections/); [The Register](https://www.theregister.com/2025/08/20/perplexity_comet_browser_prompt_injection/); [TechRadar on Atlas](https://www.techradar.com/pro/openais-new-atlas-browser-may-have-some-extremely-concerning-security-issues-experts-warn); [Dark Reading](https://darkreading.com/application-security/no-perfect-fix-ai-browser-prompt-injection-flaws)

**Content ecosystem and SEO**
- 2026 research measures how AI search affects traffic to Reddit and publishers, and there is a growing GEO/AEO industry ("be the AI-cited source") that optimizes content for AI citations. — [arXiv 2605.16428](https://arxiv.org/pdf/2605.16428); [arXiv 2611.19655](https://arxiv.org/pdf/2611.19655); [Press Gazette](https://pressgazette.co.uk/news/ai-companies-steal-publisher-traffic-then-undermine-trust-by-getting-answers-wrong/)

### Inferences
- The gap a custom system can **measurably** beat is **citation faithfulness and calibrated abstention**, not raw accuracy. Google AIO's 56% ungrounded-but-correct rate, ChatGPT's near-zero uncertainty signaling, and the ~20% unsupported citations in OpenAI and Gemini deep-research reports are all things a claim-level verification step can target directly.
- GEO/AEO optimization means commercial engines are increasingly fed content written to be cited. A custom system with user-controlled source weighting (domain allow/deny lists, primary-source preference, de-duplication of syndicated copies) can address source quality in a way consumer products do not expose.
- A custom system is unlikely to beat frontier vendors on BrowseComp-style hard retrieval unless it uses frontier models (for example Claude via API) plus a high-quality search API. Its edge comes from the pipeline design, not the model.
- If a custom system browses agentically, it inherits the prompt-injection risk. Treat page content as untrusted data, keep it out of the instruction channel, and give the agent no ambient credentials.

### Gaps
- I could not fetch the primary Oumi/NYT report (403). Figures come from secondary coverage.
- No 2026 replication of the Tow Center study across 2026 products (ChatGPT Atlas, AI Mode, Claude Research, Kagi, Brave, You.com) was found.
- No found data on: ad or sponsored-answer influence inside Perplexity or AI Mode answers; quantified source diversity; freshness or latency comparisons; Kagi Assistant, Brave AI Answers, You.com or Phind accuracy. (Phind's status in 2026 is unverified.)
- I found no FRAMES or GAIA numbers for the consumer products specifically.

## What architectural patterns do the best systems use (iterative search, planning, verification, citation grounding)?

### Takeaway
The leading systems have moved from single-pass RAG (rewrite → search → rerank → answer) to **agentic loops**. They plan and decompose the question, search and read iteratively with reflection and a budget, run parallel sub-agents with a synthesis step, and increasingly use RL-trained "search-while-reasoning" models. Claim-level citation verification is the least mature layer, and benchmarks show it is where everyone still loses points.

### Cited Findings
- **Single-pass answer-engine pattern (Vane/Perplexica):** query reformulation → metasearch (SearXNG) → content extraction → embedding reranking → LLM synthesis with inline citations. — [The Decoder](https://the-decoder.com/perplexica-is-an-open-source-ai-search-engine-alternative-to-perplexity-ai/); [DeepWiki](https://deepwiki.com/ItzCrazyKns/Perplexica)
- **Parallel agents + synthesis ("Heavy" mode):** Tongyi runs several agents in parallel and has a final agent synthesize their findings. This raised BrowseComp from 43.4 to 58.3 and HLE from 32.9 to 38.3 with the same 30B-A3B model. — [arXiv 2510.24701](https://arxiv.org/abs/2510.24701v2); [Tongyi thread](https://threadreaderapp.com/thread/1967988004179546451.html)
- **RL-trained search agents:** Tongyi's training pipeline (agentic continual pre-training, then SFT, then on-policy RL on synthetic data) and the Search-R1/WebThinker line of work train the model to decide when and what to search inside its reasoning. — [arXiv 2510.24701](https://arxiv.org/abs/2510.24701v2); [survey arXiv 2506.18959](https://arxiv.org/pdf/2506.18959)
- **Harness pattern:** DeerFlow 2.0 combines a sandbox, long-term memory and sub-agents. — [dev.to DeerFlow](https://dev.to/arshtechpro/deerflow-20-what-it-is-how-it-works-and-why-developers-should-pay-attention-3ip3)
- **Evaluation of citation grounding:** DeepResearch Bench's FACT metric (citation accuracy plus count of effective citations) separates "many citations" (Gemini) from "accurate citations" (Perplexity, about 90%). — [DeepResearch Bench](https://deepresearch-bench.github.io)
- **Reproducible evaluation:** BrowseComp-Plus fixes the corpus and uses human-verified supporting documents, which lets teams evaluate their own pipeline offline. — [arXiv 2506.18959 refs](https://arxiv.org/pdf/2506.18959)
- Newer evaluations focus on process as well as output (DREAM, MiroEval, DR³-Eval). — [DREAM arXiv 2602.18940](https://arxiv.org/pdf/2602.18940); [MiroEval arXiv 2603.28407](https://arxiv.org/pdf/2603.28407); [DR³-Eval arXiv 2604.14683](https://arxiv.org/pdf/2604.14683)
- **Further patterns [TK, unverified]:** perspective-guided question asking and an outline-first approach (STORM); planning sub-questions as a DAG (MindSearch); a planner plus parallel researchers plus a writer (GPT Researcher); a "search → read → reflect → identify gaps → re-query until budget" loop (Jina node-DeepResearch, dzhng/deep-research).

### Inferences
- A strong custom design would layer these steps:
  1. A router that decides between a quick answer and deep research.
  2. Query decomposition and planning.
  3. Hybrid retrieval: SearXNG or Brave/Exa/Tavily APIs, plus full-page fetch.
  4. A cross-encoder reranker with source-quality priors and de-duplication of syndicated copies.
  5. An iterative reflect-and-requery loop with a budget, using parallel sub-agents for broad questions.
  6. A **post-hoc claim-to-citation verifier** that checks each sentence against its cited passage with an NLI/LLM judge and drops or flags unsupported claims.
  7. Calibrated abstention.
- Steps 6 and 7 are the measurable differentiators, given the Oumi "ungrounded" finding, Tow Center's overconfidence finding, and FACT citation accuracy around 78–81% for OpenAI and Gemini.
- Recommended build path: take Vane as the quick-answer UI and backend (or GPT Researcher as the deep-research engine), add the verification and abstention layer, and evaluate on SimpleQA, FRAMES, BrowseComp-Plus and DeepResearch Bench FACT, plus a Tow-Center-style citation test.

### Gaps
- I found no open-source project that ships a validated claim-level citation verifier as a first-class feature. This may exist in smaller projects I did not reach.
- I could not confirm the internal architectures of commercial products (Perplexity Pro Search, Google AI Mode "query fan-out", Claude Research multi-agent, ChatGPT Deep Research) from primary sources in this session, beyond what is listed above.
