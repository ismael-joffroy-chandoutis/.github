# Fusion, re-ranking and synthesis of multi-engine web results for an unbiased AI answer engine (state: Dec 2026)

Note on sourcing: claims from 2026 web searches are cited to the page found. Classic, stable academic references (RRF, CombMNZ, MMR, SimHash, ALCE, RankGPT, IRCoT, FLARE, SimpleQA, FRAMES, BrowseComp, etc.) are cited to their canonical arXiv/paper URLs from established knowledge rather than re-fetched in this session; their core parameters (e.g., RRF k=60) are long-established. Many 2026 benchmark numbers come from vendor model cards or third-party aggregator blogs and are flagged as such.

## Q1. What concrete pipeline (stages, models, parameters) yields the best quality per cost?

### Takeaway
A cascade wins on quality per cost: (1) fan out to several engines + rewritten sub-queries, (2) fuse with weighted RRF (k≈60) over URL-normalized, de-duplicated results, (3) filter spam/near-duplicates and apply user/domain-reputation priors, (4) fetch pages and chunk, (5) cross-encoder rerank the top ~50–100 chunks (Qwen3-Reranker-0.6B/4B locally, or Cohere Rerank 5 / Voyage rerank-2.5 hosted), (6) MMR/domain-cap for diversity, (7) generate with sentence-level citations bound to retrieved spans, (8) post-hoc claim verification, and (9) escalate to an iterative multi-hop "deep research" loop only when the answer is uncertain. LLM listwise reranking is reserved for the final top-10–20 or hard queries because of cost.

### Cited Findings

**Stage A – Result fusion**
- Reciprocal Rank Fusion: score(d) = Σ_r 1/(k + rank_r(d)), with k=60 in the original paper; it outperformed Condorcet fusion and individual learning-to-rank systems on TREC/LETOR data, and needs no score calibration across engines — [Cormack, Clarke & Büttcher, SIGIR 2009](https://plg.uwaterloo.ca/~gvcormac/cormacksigir09-rrf.pdf)
- CombSUM (sum of normalized scores) and CombMNZ (CombSUM × number of systems that retrieved the doc) are the classic score-based fusion methods; they require per-engine score normalization (min-max/z-score), which is unavailable for most web engines that return only ranks — [Fox & Shaw, TREC-2 1994](https://trec.nist.gov/pubs/trec2/papers/txt/23.txt)
- SearXNG's actual merge (searx/results.py): results are keyed by a hash of the (normalized) URL; duplicates are merged (keep longer title/content, union of engines, append positions, upgrade http→https). `calculate_score` starts weight=1.0, multiplies by each contributing engine's configured `weight`, then multiplies by len(positions) (i.e., number of times seen ≈ number of engines). Score = Σ over positions of weight/position for normal priority; priority 'high' adds full weight per position; priority 'low' (set by the hostnames plugin) yields score 0 — [SearXNG source, results.py](https://raw.githubusercontent.com/searxng/searxng/master/searx/results.py); field definitions in [result_types/_base.py](https://raw.githubusercontent.com/searxng/searxng/master/searx/result_types/_base.py)
- A third-party Rust reimplementation (a3s-search) documents the same SearXNG-style formula: "Score is sum of (weight / position)", weight multiplied by engine weights and by the number of engines — [a3s-search aggregator.rs](https://docs.rs/crate/a3s-search/1.0.0/source/src/aggregator.rs)

**Stage B – Reranking (models, prices)**
- Qwen3-Reranker (0.6B/4B/8B, Apache 2.0), Qwen's own run reranking top-100: MTEB-R 65.80 / 69.76 / 69.02; MMTEB-R 66.36 / 72.74 / 72.94; MTEB-Code 73.42 / 81.20 / 81.22; vs bge-reranker-v2-m3 (568M) MTEB-R 57.03, MMTEB-R 58.36, MTEB-Code 41.38 — [reranker.uk comparison (citing Qwen model cards)](https://reranker.uk/guides/compare-rerankers)
- Jina's 2026 evaluation (nDCG@10, reranking top-100 from jina-embeddings-v5-text-small): jina-reranker-v3.5 (0.6B) BEIR 63.20; mxbai-rerank-large-v2 (1.5B, Apache 2.0) 62.45; Qwen3-Reranker-4B 62.28 (but best on MIRACL 76.56, RTEB 77.68, Struct-IR 55.6); Qwen3-Reranker-0.6B 56.94 — [reranker.uk](https://reranker.uk/guides/compare-rerankers). jina-reranker v3/v3.5 weights are non-commercial (CC BY-NC) — [reranker.uk](https://reranker.uk/guides/compare-rerankers); [search summary of 2026 comparisons](https://xerj.org/compare/best-reranker-models-2026)
- bge-reranker-v2-m3 remains the most-downloaded baseline (~14.7M downloads/30 days per one list) and CPU-friendly multilingual default; ms-marco-MiniLM-L6-v2 for tight CPU latency; gte-reranker-modernbert-base (149M) as a tiny option — [futureagi 2026 comparison](https://futureagi.com/blog/best-rerankers-for-rag-2026/); [ai-opensource.com](https://ai-opensource.com/best/reranker-models/)
- Hosted: Cohere Rerank 5 (Pro/Fast) launched Oct 2026 (one OpenRouter page says Nov 3, 2026), 32K context, $0.05 / $0.02 per 1M tokens, adds "Context Focus" (returns relevant passages inside each doc) and calibrated relevance scores; text-only and does not support relevance-steering instructions; Cohere-reported (unverified) BEIR 90.4, BRIGHT 82.2 — [MarkTechPost](https://www.marktechpost.com/2026/10/22/cohere-rerank-5-context-focus/); [Vercel AI Gateway](https://vercel.com/ai-gateway/models/rerank-v5-pro); [AI Tools Review](https://aitoolsreview.co.uk/insights/cohere-rerank-5)
- Cohere Rerank 4 (Pro/Fast) quadrupled context to 32K vs 3.5 — [Cohere changelog](https://docs.cohere.com/changelog/rerank-v4.0); [VentureBeat](https://venturebeat.com/ai/coheres-rerank-4-quadruples-the-context-window-to-cut-agent-errors-and-boost). Release date conflicts (Vercel: Dec 11, 2025; OpenRouter: Apr 6, 2026) — [Vercel](https://vercel.com/ai-gateway/models/rerank-v4-pro.md); [OpenRouter](https://openrouter.ai/cohere/rerank-4-pro)
- Voyage rerank-2.5 / 2.5-lite (Aug 2025): first instruction-following Voyage rerankers (natural-language instruction steers relevance — useful for user preferences like "prefer primary sources"); 32K context (8K query); Voyage-reported +7.94% over Cohere Rerank 3.5 on 93 datasets and +12.70% on MAIR instruction-following — [MongoDB/Voyage blog](https://mongodb.com/company/blog/product-release-announcements/rerank-2-5-and-rerank-2-5-lite-instruction-following-rerankers); a newer Voyage rerank-3 ($0.05/1M, lite $0.02) is listed by aggregators — [reranker.uk](https://reranker.uk/guides/compare-rerankers)
- ZeroEntropy zerank-2 hosted API ($0.025/1M tokens) was reported sunset on 4 Sep 2026 — [reranker.uk](https://reranker.uk/guides/compare-rerankers)
- LLM-as-reranker: RankGPT uses sliding-window permutation (listwise) generation; GPT-4 listwise reranking beat supervised cross-encoders on TREC-DL/BEIR, and the capability can be distilled into small models — [Sun et al., 2023, arXiv:2304.09542](https://arxiv.org/abs/2304.09542). A 2026 paper argues "System One models are not better rerankers" (reasoning vs non-reasoning reranking trade-offs) — [arXiv:2610.32318](https://arxiv.org/pdf/2610.32318)
- Late interaction (ColBERT/ColBERTv2) stores per-token embeddings and scores with MaxSim, giving near cross-encoder quality at much lower query-time cost; ColBERTv2 residual compression cuts storage 6–10× — [Santhanam et al., arXiv:2112.01488](https://arxiv.org/abs/2112.01488). Useful for an own index/cache, less so for on-the-fly web results.
- Abstention in reranking (deciding no candidate is relevant) — [arXiv:2402.12997](https://arxiv.org/pdf/2402.12997)

**Stage C – Synthesis and multi-hop**
- ReAct interleaves reasoning traces and tool actions — [arXiv:2210.03629](https://arxiv.org/abs/2210.03629); Self-Ask decomposes into explicit follow-up questions answered by search — [arXiv:2210.03350](https://arxiv.org/abs/2210.03350); IRCoT interleaves retrieval with each chain-of-thought step (large gains on HotpotQA/2Wiki/MuSiQue) — [arXiv:2212.10509](https://arxiv.org/abs/2212.10509); FLARE triggers retrieval when the next sentence contains low-confidence tokens — [arXiv:2305.06983](https://arxiv.org/abs/2305.06983)
- Anthropic's search_result content blocks let you pass your own fused/reranked results (source, title, text, citations enabled) directly to Claude; returned citations are `search_result_location` objects with source, title, cited_text and search_result_index/block range — enabling sentence-level, span-grounded citations without prompt hacks — [Claude docs: search results](https://platform.claude.com/docs/en/build-with-claude/search-results)

### Inferences
- Recommended defaults for a personal/self-hosted engine: 4–8 engines (e.g., Brave, Mojeek, Marginalia, Wikipedia, arXiv/Semantic Scholar, a news API, own index) × 2–4 query rewrites; weighted RRF with k=60 and per-engine weights learned from your eval set (start 1.0; raise for engines with high precision@10 on your evals); keep top ~50 URLs; fetch & chunk (~300–500 tokens); rerank top 100 chunks with Qwen3-Reranker-0.6B (CPU/small GPU) or 4B (GPU); MMR λ≈0.7 plus a cap of 2–3 chunks per domain; send 15–30 chunks to the LLM.
- RRF is preferable to SearXNG's weight/position sum for transparency: both are rank-based, but RRF's k dampens the dominance of rank 1 and SearXNG's multiplication by len(positions) aggressively rewards consensus, which can amplify SEO-optimized pages that every engine ranks (popularity ≠ quality). Showing per-engine ranks next to each result exposes this.
- Cost: hosted rerankers at $0.02–0.05/1M tokens mean ~100 chunks × 400 tokens ≈ 40K tokens ≈ $0.001–0.002/query; LLM listwise reranking of the same set costs 1–2 orders of magnitude more, so use it only on the final top-20 or when the cross-encoder's top scores are low/flat.
- Escalation rule: run the single-pass pipeline first; trigger an iterative loop (Self-Ask/IRCoT style) when verification finds unsupported claims, the reranker's max score is below a threshold, or the query is detected as multi-hop.

### Gaps
- No independent, head-to-head latency/cost benchmark across Qwen3-Reranker, mxbai v2, Cohere 5 and Voyage on web-search data was found; most scores are vendor-reported.
- Cohere Rerank 5 benchmark numbers (e.g., "BEIR 90.4") are on Cohere's own scale and not comparable to nDCG@10 figures above.
- No published optimal RRF k or engine weights for web meta-search specifically; must be tuned on own evals.

## Q2. Which open-source rerankers/embedders are state of the art in 2026 and runnable locally?

### Takeaway
Rerankers: Qwen3-Reranker (0.6B/4B/8B, Apache 2.0) is the consensus open-weight leader; mxbai-rerank-large-v2 (1.5B, Apache 2.0) is a close alternative; bge-reranker-v2-m3 (568M) remains the CPU-friendly multilingual baseline; jina-reranker-v3/v3.5 score well but are non-commercial. Embedders: Qwen3-Embedding (0.6B–8B, Apache 2.0) is the most-cited open leader; NVIDIA Llama-Embed-Nemotron-8B leads multilingual; EmbeddingGemma (300M) for laptops.

### Cited Findings
- Across a shared BEIR table, jina-reranker-v3 61.94, mxbai-rerank-large-v2 61.44, Qwen3-Reranker-4B 61.16; one guide names Qwen3-Reranker-4B the top self-hosted GPU choice — [2026 reranker comparisons summarized via search](https://futureagi.com/blog/best-rerankers-for-rag-2026/); [usefulai](https://usefulai.com/models/reranking)
- Qwen3-Reranker numbers and bge-reranker-v2-m3 numbers: see Q1 — [reranker.uk](https://reranker.uk/guides/compare-rerankers)
- Multimodal: Qwen3-VL-Reranker (2B/8B, Apache 2.0) handles text/images/video; NVIDIA Nemotron 3.5 Rerank 8B reports a slight lead over Qwen3-VL-Reranker-8B on ViDoRe v3.1 — [xerj.org 2026 comparison](https://xerj.org/compare/best-reranker-models-2026)
- Embeddings: Qwen3-Embedding-8B topped MTEB in a Jan 2026 snapshot (70.6); by Oct 2026 QZhou-Embedding scored slightly higher on English v2; Microsoft harrier-oss-v1-27b reported leading multilingual v2 at 74.27 — [DEV Community](https://dev.to/saaswithalex/embedding-models-why-leaderboards-lie-about-rag-performance-2465); [Future AGI](https://futureagi.com/blogs/best-embedding-models-2025)
- Llama-Embed-Nemotron-8B reported as top open model on multilingual MMTEB retrieval — [NVIDIA forums](https://forums.developer.nvidia.com/t/llama-embed-nemotron-8b-model-tops-the-multilingual-text-retrieval-leaderboard/348440)
- A ~300M Google open embedder built on Gemma 3 targets phones/laptops (consistent with EmbeddingGemma) — [Modal MTEB article](https://modal.com/blog/mteb-leaderboard-article)

### Inferences
- Local tiers: (a) CPU-only: bge-reranker-v2-m3 or gte-reranker-modernbert-base + EmbeddingGemma/Qwen3-Embedding-0.6B; (b) single consumer GPU (8–16 GB): Qwen3-Reranker-0.6B/4B + Qwen3-Embedding-0.6B/4B; (c) workstation: Qwen3-Reranker-8B. For a French-speaking user, multilingual strength matters: Qwen3 models' MMTEB-R scores (~72–73 for 4B/8B) far exceed bge-v2-m3 (58).
- Embedders matter less for a meta-search engine (engines do first-stage retrieval); they are mainly for chunk pre-filtering, semantic dedup, MMR and caching your own index.

### Gaps
- No verified MTEB score for jina-embeddings-v5; leaderboard snapshots mix English/multilingual/legacy boards.
- No independent latency numbers (ms per 100 pairs) for these models on common hardware were found.

## Q3. De-duplication, spam/SEO filtering, credibility and diversity

### Takeaway
SEO spam and affiliate-driven content are documented to correlate with high rankings in Google/Bing/DDG, so consensus across engines is not a quality signal on its own. Combine URL canonicalization + SimHash/MinHash near-dup collapsing, a domain-reputation prior (user-editable block/lower/raise/pin, à la Kagi and uBlacklist), content-level slop heuristics, source-type priors (primary, academic, official), freshness decay by query type, and MMR/domain caps for diversity.

### Cited Findings
- Year-long study of 7,392 product-review queries on Google, Bing, DuckDuckGo: strong correlation between ranking and affiliate marketing, and a trend toward simplified, repetitive, potentially AI-generated content; authors call it a cat-and-mouse game — [Bevendorff et al., ECIR 2024 (PDF)](https://gwern.net/doc/technology/google/2024-bevendorff.pdf); [The Register](https://www.theregister.com/2024/01/17/google_search_results_spam)
- Kagi: per-domain ranking with levels (block / lower / raise / pin) set from a shield icon on each result; community Domain Insights leaderboard of most-blocked/pinned domains; Lenses restrict to site sets; Small Web lens from curated personal blogs; personalization toggle per search; per-lens rankings remain a feature request — [Kagi blog: domain ranking](https://blog.kagi.com/tips/domain-ranking); [Kagi help: personalized results](https://help.kagi.com/kagi/features/website-info-personalized-results.html); [Kagi most promoted/blocked domains (mjtsai)](https://mjtsai.com/blog/2023/08/07/kagi-searchs-most-promoted-and-blocked-domains); [Kagi feedback on lens rankings](https://kagifeedback.org/d/5051-suggestion-super-lenses-portals/1); [Small Web in results](https://help.kagi.com/kagi/search-details/small-web-in-search-results.html)
- SearXNG supports hostname priority rules (high/low/remove/replace) via its hostnames plugin, which feed the 'priority' field used in scoring (low → score 0) — [SearXNG results.py](https://raw.githubusercontent.com/searxng/searxng/master/searx/results.py)
- SimHash: 64-bit fingerprints with Hamming distance ≤3 detect near-duplicates at web scale (8B pages) — [Manku, Jain & Das Sarma, WWW 2007](https://www2007.org/papers/paper215.pdf); MinHash/shingling estimates Jaccard resemblance — [Broder 1997](https://www.cs.princeton.edu/courses/archive/spring13/cos598C/broder97resemblance.pdf)
- MMR: select argmax λ·Sim(d,q) − (1−λ)·max Sim(d, selected) to balance relevance and novelty — [Carbonell & Goldstein, SIGIR 1998](https://www.cs.cmu.edu/~jgc/publication/The_Use_MMR_Diversity_Based_LTMIR_1998.pdf)
- Tow Center found AI search tools cited syndicated/copied versions of articles rather than originals and fabricated links — evidence that canonical-source resolution (dedup to the original publisher) is a real accuracy issue — [CJR Tow Center, Mar 2025](https://www.cjr.org/tow_center/we-compared-eight-ai-search-engines-theyre-all-bad-at-citing-news.php)

### Inferences
- Dedup order: (1) URL canonicalization (strip tracking params, AMP, mobile subdomains, trailing slashes, http/https); (2) rel=canonical from fetched HTML; (3) SimHash on main-text shingles (Hamming ≤3) or MinHash Jaccard ≥0.8 to collapse syndicated copies, keeping the earliest-published / original-publisher copy and listing others as "also published by".
- Spam/slop features to score (combine in a small logistic model trained on your labels): affiliate-link density, ad/tracker count, "best X of 2026" listicle patterns, boilerplate ratio, author/date absence, domain age, ratio of templated pages, perplexity/AI-text detector scores (weak signal on its own), and community block lists (uBlacklist subscriptions, Kagi-style leaderboards).
- Credibility prior (transparent, additive): source type (primary/official doc, peer-reviewed/arXiv, government/intergovernmental, established news with corrections policy, Wikipedia and its cited references, forums/UGC, commercial/affiliate) + user overrides + "cited by Wikipedia" or "cited by other top results" signals. NewsGuard-style criteria (corrections policy, separation of news/opinion, ownership disclosure) can be implemented as a checklist score; no license needed for the criteria.
- Freshness: classify query temporal intent (news / evolving / evergreen); apply exponential decay only for the first two (e.g., half-life days for news, months for tech docs, none for evergreen).
- Diversity: MMR λ≈0.6–0.8 on chunk embeddings plus a per-domain cap and a "viewpoint diversity" slot (ensure at least one source per distinct stance when contradiction is detected).

### Gaps
- I did not retrieve NewsGuard's current methodology page or any open alternative dataset (e.g., Lin et al. domain-quality ratings) in this session; recommend separate verification.
- No 2026 primary source evaluating AI-slop detectors on web pages was found.
- Exact numeric effect of Kagi's ranking levels on scores is undocumented.

## Q4. Synthesis with citation grounding, verification, disagreement, confidence

### Takeaway
Existing AI search products are frequently wrong and overconfident when citing (Tow Center: >60% incorrect across 8 tools). A better engine should (1) force span-level citations from supplied sources (Anthropic search_result blocks / Citations), (2) run post-hoc claim extraction + NLI verification against multiple sources (VeriScore/SAFE style), (3) explicitly surface contradictions and source counts per claim, and (4) abstain or mark low confidence when support is thin.

### Cited Findings
- Tow Center (Mar 2025): 1,600 queries across 8 generative search tools; >60% incorrect overall; Perplexity lowest error at 37%, Grok-3 Search 94%; ChatGPT misidentified 134 articles yet signaled uncertainty only 15 times in 200; premium tools more confidently wrong; fabricated links; licensing deals did not ensure correct citation. Google AI Overviews was not tested (Gemini was) — [CJR](https://www.cjr.org/tow_center/we-compared-eight-ai-search-engines-theyre-all-bad-at-citing-news.php); [Nieman Lab](https://www.niemanlab.org/2025/03/ai-search-engines-fail-to-produce-accurate-citations-in-over-60-of-tests/)
- ALCE benchmark defines citation recall (is each statement fully supported by its cited passages, judged by NLI model TRUE) and citation precision (is each citation necessary/relevant); found even the best models lacked complete citation support ~50% of the time on ELI5 — [Gao et al., 2023, arXiv:2305.14627](https://arxiv.org/abs/2305.14627)
- RAGAS: reference-free RAG metrics (faithfulness, answer relevancy, context precision/recall) using LLM judges — [Es et al., arXiv:2309.15217](https://arxiv.org/abs/2309.15217)
- SAFE: claim extraction → revision (decontextualize) → relevance check → iterative Google search per claim; VeriScore extracts only verifiable claims using inter-sentence context, uses claims themselves as search queries, and its claims were preferred by humans across 8 long-form tasks; VeriFastScore does single-pass decomposition+verification — [VeriScore, arXiv:2406.19276](https://arxiv.org/abs/2406.19276); [VeriFastScore, arXiv:2505.16973](https://arxiv.org/html/2505.16973v3); [SAFE, Wei et al., arXiv:2403.18802](https://arxiv.org/abs/2403.18802)
- Newer 2026 work: agentic end-to-end factuality verification (EAVer) — [arXiv:2609.22223](https://arxiv.org/pdf/2609.22223); element-level complexity-aware verification (ElementCheck) — [arXiv:2608.26118](https://arxiv.org/pdf/2608.26118)
- Anthropic search_result blocks give structured `search_result_location` citations (cited_text + result index) — [Claude docs](https://platform.claude.com/docs/en/build-with-claude/search-results)
- Cohere Rerank 5's "Context Focus" returns the relevant passages inside each document, reducing tokens passed to the generator (reported 41% token reduction, vendor/news claim) — [MarkTechPost](https://www.marktechpost.com/2026/10/22/cohere-rerank-5-context-focus/); [AlphaSignal](https://alphasignal.ai/news/cohere-s-rerank-5-cuts-ai-search-token-use-by-41-while-boosting-accuracy)

### Inferences
- Synthesis architecture: Answer = list of atomic claims, each with {supporting sources, contradicting sources, source-type mix, freshness}. Render a confidence badge per claim from: number of independent (non-duplicate, different-owner) supporting domains, presence of a primary source, NLI entailment score, and absence of contradictions.
- Contradiction detection: for each claim, run NLI (entail/contradict/neutral) over top chunks from all sources (not only the cited ones); if ≥1 credible source contradicts, render "Sources disagree" with both sides and dates rather than picking one silently.
- Independence matters: syndicated copies (collapsed via SimHash) must count as one source, otherwise consensus is inflated — directly addressing Tow Center's syndication finding.
- Abstain: if fewer than N supported claims or verification fails, say "not found / insufficient evidence" — the Tow Center data show overconfidence is the dominant failure mode.

### Gaps
- No published citation-accuracy measurement for Anthropic's Citations/search_result feature or for Google AI Overviews was found.
- No standardized "disagreement display" evaluation exists in the sources retrieved.

## Q5. Evaluation: benchmarks and building a personal eval set

### Takeaway
Use SimpleQA (short-fact accuracy + calibrated abstention), FRAMES (multi-hop retrieval + reasoning), and BrowseComp (hard browsing) as public anchors, ALCE-style citation precision/recall and VeriScore-style claim support as grounding metrics, and a personal set of ~100–300 queries from your own history with gold answers, gold sources, and "known spam" URLs to tune engine weights, RRF k, thresholds and domain priors.

### Cited Findings
- SimpleQA: 4,326 short fact-seeking questions with single indisputable answers; grades correct / incorrect / not-attempted, rewarding abstention over hallucination — [Wei et al., arXiv:2411.04368](https://arxiv.org/abs/2411.04368)
- FRAMES: 824 multi-hop questions requiring 2–15 Wikipedia articles; tests factuality, retrieval and reasoning jointly; multi-step retrieval pipelines improved accuracy substantially over single-shot — [Krishna et al., arXiv:2409.12941](https://arxiv.org/abs/2409.12941)
- BrowseComp: 1,266 hard-to-find but easy-to-verify browsing questions (OpenAI, 2025); OpenAI Deep Research launch figure 51.5% — [arXiv:2504.12516](https://arxiv.org/abs/2504.12516); [Keirolabs summary](https://keirolabs.cloud/blog/search-api-benchmarks-that-matter-2026-financebench-simpleqa)
- 2026 BrowseComp top scores conflict across aggregators (e.g., one lists a multi-agent Claude system at 93.3, another a GPT model at 91.5%); Gemini Deep Research reported 85.9%; open-weight agents: Tongyi DeepResearch 43.4, MiroThinker v1.0-72B 47.1% — [ScholarCompass](https://scholarcompass.net/en/tasks/deep-research-agents/benchmarks/browsecomp); [TensorFeed](https://tensorfeed.ai/benchmarks/browsecomp); [Steel leaderboard](https://leaderboard.steel.dev/leaderboards/browsecomp/). BrowseComp-Plus uses a fixed corpus for reproducible retriever comparisons — [ScholarCompass BrowseComp-Plus](https://scholarcompass.net/en/tasks/deep-research-agents/benchmarks/browsecomp-plus)
- Perplexity Sonar Deep Research reported at 93.9% SimpleQA (vendor-adjacent blog; treat cautiously) — [Keirolabs](https://keirolabs.cloud/blog/search-api-benchmarks-that-matter-2026-financebench-simpleqa)
- Citation metrics: ALCE citation recall/precision via NLI — [arXiv:2305.14627](https://arxiv.org/abs/2305.14627); Tow Center's protocol (excerpt → identify headline/publisher/date/URL) is a reusable source-attribution test — [CJR](https://www.cjr.org/tow_center/we-compared-eight-ai-search-engines-theyre-all-bad-at-citing-news.php)

### Inferences
- Personal eval set recipe: sample 150–300 real queries across types (fact lookup, how-to, product, news, contested topics, French-language, multi-hop); for each record gold answer, acceptable sources, primary source URL, and known-bad domains. Metrics: answer accuracy (LLM-judge with gold), not-attempted rate, citation recall/precision (NLI), unique-domain count and primary-source presence in top-10, spam rate in top-10, latency and $/query. Add a Tow-Center-style attribution subset (paste a quote, require exact original URL).
- Use the eval set for ablations: engine set, per-engine weights, RRF k ∈ {10, 30, 60, 100}, reranker choice, MMR λ, domain priors; track regressions in CI.
- Compare against Google AI Overview / Perplexity on the same set by capturing their answers manually; judge blind.

### Gaps
- No primary-source FRAMES leaderboard for 2026 systems found.
- Aggregator BrowseComp leaderboards have unclear methodology/harness; numbers not mutually consistent.

## Q6. Transparency (why a result ranks where it does) and user-tunability

### Takeaway
Make every score decomposable and every lever user-editable: show per-engine ranks, fused RRF contribution, reranker score, credibility/freshness/diversity adjustments and user overrides as an additive "score breakdown"; expose Kagi-style domain levels, lenses (site sets), uBlacklist imports, engine weights, freshness and diversity sliders, and instruction-steered reranking (Voyage rerank-2.5 instructions, or LLM reranker prompts) — all persisted per profile.

### Cited Findings
- SearXNG already exposes per-result engines and positions and lets operators set engine `weight` and hostname priorities — [SearXNG results.py](https://raw.githubusercontent.com/searxng/searxng/master/searx/results.py)
- Kagi's user controls (block/lower/raise/pin, lenses, per-search personalization toggle, community leaderboard) are a proven UX model — [Kagi blog](https://blog.kagi.com/tips/domain-ranking); [Kagi help](https://help.kagi.com/kagi/features/website-info-personalized-results.html)
- Instruction-following rerankers allow natural-language relevance steering (e.g., "prefer peer-reviewed or official sources") — [Voyage rerank-2.5 announcement](https://mongodb.com/company/blog/product-release-announcements/rerank-2-5-and-rerank-2-5-lite-instruction-following-rerankers); Cohere Rerank 5 does not support such instructions but returns calibrated scores (better for thresholds/abstention) — [AI Tools Review](https://aitoolsreview.co.uk/insights/cohere-rerank-5)
- Overconfidence of current AI search tools (uncertainty signaled in 15/200 wrong answers for ChatGPT) argues for explicit confidence display — [CJR Tow Center](https://www.cjr.org/tow_center/we-compared-eight-ai-search-engines-theyre-all-bad-at-citing-news.php)

### Inferences
- Final score formula (log-space, additive, explainable): S = w_rrf·RRF + w_rr·rerank_calibrated + w_cred·cred_prior + w_fresh·freshness + user_boost, then MMR selection. Each term shown in a "Why this result?" popover; no opaque ads/sponsorship term exists by construction.
- Store user overrides as plain files (YAML/uBlacklist format) so they are portable and auditable.
- Log full pipeline traces (queries issued, engines, raw ranks, dropped results with reason: dedup / blocked / spam score) to make "what was excluded and why" visible.

### Gaps
- No academic evaluation found of user-facing ranking explanations for web search in 2026.
