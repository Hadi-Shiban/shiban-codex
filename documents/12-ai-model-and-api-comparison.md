# 12. AI model and API comparison (E2)

Accessed 2026-11-30 unless noted. Prices are USD per 1 million tokens (MTok), list price, before tax. A *token* is a word fragment. Labels: [FACT] read at the linked page; [INTERPRETATION]; [ESTIMATE]; [RECOMMENDATION]; [UNVERIFIED]. Policy readings are research, not legal advice.

**Coverage limit.** The session's shared web-search allowance ran out partway through this document. After that, only pages at known addresses were fetched. Medical models other than MedGemma, open-weight licences other than gpt-oss/BGE/Qwen3-Embedding/voyage-4-nano, Jina, and multilingual embedding benchmarks are consequently thin and marked so.

## 1. Findings that matter most

1. **Price no longer separates the first-tier vendors.** Anthropic and OpenAI now list the same input/output prices at three tiers ($0.10/$0.50, $2/$10, $8/$40). Choose on citation mechanics, policy fit, privacy and your own tests.
2. **Policy is the tighter constraint.** The question is not "is it a health app?" but "does it apply health information to *this person's* circumstances?" See section 3. This touches the core idea of personalization.
3. **Google's Gemini API terms look incompatible with the vision as written**: no "medical advice", and no service "likely to be accessed by individuals under the age of 18", while the vision says accessible across ages.
4. **Citation features guarantee that the pointer exists, not that the claim follows from it.** A separate support check is needed whichever model is chosen.
5. **No public benchmark measures this product.** The medical benchmarks are disputed and nothing found measures faithful representation of religious, philosophical or traditional texts.

## 2. Verified generation models

| Model | Input | Cached read | Output | Context | Notes |
|---|---|---|---|---|---|
| Claude Fable 5.2 `claude-fable-5-2` | 8 | 0.20 | 40 | 1M | 30-day retention required |
| Claude Opus 5.5 `claude-opus-5-5` | 4 | 0.20 | 20 | 1M | Thinking always on |
| Claude Sonnet 5.5 `claude-sonnet-5-5` | 2 | 0.10 | 10 | 1M | Adaptive thinking; rejects fully disabled thinking |
| Claude Haiku 5.5 `claude-haiku-5-5` | 0.10 | 0.01 | 0.50 | 1M | 0.50/2.50 when the prompt exceeds 100K tokens |
| GPT-6.2 Astra | 8 | 0.40 | 40 | 1.05M | 16/60 above 272K input |
| GPT-6.2 Sol | 2 | 0.10 | 10 | 1.05M | 4/15 above 272K |
| GPT-6.1 Terra | 1 | 0.05 | 5 | 1.05M | 2/7.50 above 272K |
| GPT-6 Luna | 0.10 | 0.01 | 0.50 | 1.05M | 0.20/0.75 above 272K |
| Gemini 4 Carbon, Argon | 2, **4 from 1 Dec** | 0.10, 0.20 | 10, **20** | 1M | Price doubles tomorrow |
| Gemini 4 Neon | 3 | 0.15 | 15 | 1M | |
| Gemini 4 Hydrogen | 1.50 | 0.075 | 7.50 | 1M | Free tier trains on data |
| Gemini 3.8 Flash | 0.75, **1.50 from 1 Jan** | 0.075, 0.15 | 3.75, **7.50** | not checked | Free tier trains on data |
| DeepSeek V4.1 Flash (Together AI) | 0.30 | 0.006 | 1.20 | 1M (DeepSeek's own API) | Open-weight, hosted by a US company |
| DeepSeek V4.1 Flash (DeepSeek) | 0.15 / 0.30 peak | 0.003 / 0.006 | 0.60 / 1.20 | 1M | Where DeepSeek processes data was not checked; a blocker for sensitive chats until it is |
| gpt-oss-120b (Together) | 0.15 | not listed | 0.60 | 128K | Apache 2.0 |
| Qwen3.8 Flash (Together) | 0.15 | not listed | 0.47 | not checked | Licence not checked |
| Mistral Large (Mistral) | 0.50 | up to 90% off | 1.50 | not checked | Version not stated on page |

Sources: [Anthropic pricing](https://platform.claude.com/docs/en/about-claude/pricing), [Anthropic models](https://platform.claude.com/docs/en/about-claude/models/overview), [OpenAI pricing](https://developers.openai.com/api/docs/pricing), [OpenAI models](https://developers.openai.com/api/docs/models), [Google pricing](https://aistudio.google.com/docs/pricing), [Google models](https://aistudio.google.com/docs/models), [DeepSeek](https://api-docs.deepseek.com/quick_start/pricing), [Together](https://www.together.ai/pricing), [Mistral](https://mistral.ai/pricing), [gpt-oss](https://openai.com/index/introducing-gpt-oss/). Google's page did not show a last-updated date. Batch processing is half price at Anthropic and OpenAI.

The coordinator's cached Anthropic table was **confirmed in every figure given**.

**Tokens are not equal across vendors.** Anthropic says 1M tokens is about 555K words on the current tokenizer, against 750K on the earlier one ([models](https://platform.claude.com/docs/en/about-claude/models/overview)). So equal sticker prices need not mean equal cost. Document 13 uses 1.8 tokens/word for Claude [FACT] and 1.33 for others [UNVERIFIED]. Count tokens on real passages, including Spanish and Devanagari, before deciding on cost. Thinking tokens are charged as output and are a large, adjustable cost.

## 3. Usage policies for health content

| Vendor | What the text says | Reading for this app [INTERPRETATION] |
|---|---|---|
| [Anthropic](https://www.anthropic.com/legal/aup), effective 12 Nov 2026 | High-risk "Medical" covers diagnosing; recommending, starting, stopping or adjusting treatment or medication; interpreting symptoms or test results to triage, advise on side effects or make a plan; assessing or treating a mental health condition. A qualified person (licensed where law requires) must review **before delivery**. Excluded: general or educational content "without applying it to the individual's circumstances", and "wellness content, such as education on sleep, stress, nutrition, or exercise". | Educational retrieval and wellness appear to fit the exclusions. "Given my hypertension, which of these herbs should I take?" does not, and no affordable human review exists for live chat. |
| Same, chatbots | Must disclose AI at least at session start or in the interface; services for minors have extra rules | Easy to satisfy. If minors are allowed, [age checks, filtering, monitoring and COPPA compliance](https://support.claude.com/en/articles/9307344-responsible-use-of-anthropic-s-models-guidelines-for-organizations-serving-minors) are expected |
| [OpenAI](https://openai.com/policies/usage-policies/), effective 20 Nov 2026 | Bars "tailored advice that requires a license, without appropriate involvement by a licensed professional", implying the AI holds credentials, automating high-stakes medical actions without human review, and "inferring sensitive attributes" of individuals | Similar line on advice. The inference clause needs care: quietly inferring religion or health from chats is risky; a user *stating* it is different |
| [Google Gemini API](https://aistudio.google.com/docs/terms), effective 23 Mar 2026 | "You may not use the Services in clinical practice, to provide medical advice, or in any manner that is overseen by... a medical device regulatory agency"; no API clients "directed towards or... likely to be accessed by individuals under the age of 18" | Strictest of the three on health and age. EEA, Swiss and UK users require the paid service |
| [Apple Foundation Models](https://developer.apple.com/support/terms/acceptable-use-requirements-for-the-foundation-models-framework/) | Bars "inaccurate or dangerous outputs, or makes decisions without human supervision that have a material impact on individual rights, in high-risk domains, including... medical"; also fostering dependency harmful to mental health | Use for non-medical tasks first. **Conflict:** a search snippet quoted an Apple page as barring "regulated healthcare" services; both English pages fetched today contain the wording at left instead |
| [MedGemma terms](https://developers.google.com/health-ai-developer-foundations/terms), 15 Nov 2024 | Clinical use needs regulatory authorization where applicable; must not make Google a device manufacturer | Usable for research; not a shortcut around regulation |

[RECOMMENDATION] Write one product rule that satisfies all vendors: **the profile may select and order sources and explain them, but health conditions, medicines, symptoms, pregnancy and test results may trigger safety information and referral only, never an individualized treatment recommendation.** A lawyer and the safety documents should confirm the line. What would change this: a written vendor approval, or a clinician-review service built into the product.

## 4. Privacy, retention and HIPAA

HIPAA is the US health privacy law for providers, insurers and their contractors; a BAA is the contract it requires. A consumer app not acting for a provider is often outside HIPAA but can face FTC and state health-data law: see the regulatory document.

| Vendor | Training on API data | Default retention | Zero data retention (ZDR) | BAA |
|---|---|---|---|---|
| Anthropic | [Not without express permission](https://platform.claude.com/docs/en/manage-claude/api-and-data-retention) | **Sources conflict.** Docs: content "not retained by default" except Covered Models (30 days). [Privacy Center](https://privacy.claude.com/en/articles/7996866-how-long-do-you-store-my-organization-s-data): deleted within 30 days. Flagged content up to 2 years even under ZDR | Via sales. Not Fable without special terms. Batch API excluded | Self-serve in Console for eligible organizations; permanent once enabled. Citations, search results, caching covered |
| OpenAI | [No, unless opted in](https://developers.openai.com/api/docs/guides/your-data) | Abuse logs up to 30 days; Responses API stores responses at least 30 days unless `store` is false | By approval | [Self-serve](https://help.openai.com/en/articles/8660679-how-can-i-get-a-business-associate-agreement-baa-with-openai), needs established API history; irreversible |
| Google | [Paid: no. Free: yes](https://aistudio.google.com/docs/terms); do not send sensitive data to free tier | Paid: "limited period" for abuse | Not checked | Google Cloud [BAA lists Gemini via its enterprise agent platform](https://docs.cloud.google.com/docs/security/compliance/hipaa); the consumer-style Gemini API was not confirmed |
| Apple PCC | [Data not stored](https://developer.apple.com/videos/play/wwdc2026/319/), per Apple | None, per Apple | Inherent | Not checked |
| Voyage (embeddings) | **May be used unless you opt out** ([FAQ](https://docs.voyageai.com/docs/faq)); opt-out gives zero-day retention, needs a payment method | | By opt-out | Not checked |

Assume the 30-day worst case in the privacy notice until a contract says otherwise. Every user query goes to the embedding and reranking vendor too, so it belongs on the disclosure list.

## 5. Grounding and citations

[FACT] [Claude Citations](https://platform.claude.com/docs/en/build-with-claude/citations) return passages split by sentence, or by your own blocks. Pointers are "guaranteed to contain valid pointers to the provided documents"; `cited_text` is extracted rather than generated and is not billed as output. [Search-result blocks](https://platform.claude.com/docs/en/build-with-claude/search-results) carry your own source and title. Citations combined with the structured-output format returns a 400 error, so classification and cited prose must be **separate calls**.

[INTERPRETATION] This fits principle 4 well: code can display the stored passage instead of model text. It does not guarantee relevance or support. Equivalent custom-document citation features at OpenAI and Google were not examined this session, so this is not evidence that they lack them. A vendor-neutral fallback works anywhere: label passages `[S1]`, require labels, look up the stored text, and string-match every quoted span.

[FACT] Why checking is needed: a medical-citation study found about 30% of statements by GPT-4 with retrieval unsupported and 50-90% of responses from five models not fully supported ([arXiv 2402.02008](https://arxiv.org/abs/2402.02008); abstract only, older models).

## 6. Benchmarks, with caveats

| Benchmark | Result | Caveat |
|---|---|---|
| [HealthBench Professional, Artificial Analysis](https://artificialanalysis.ai/articles/healthbench-professional-health-conversations) (Oct 2026) | Length-adjusted: GPT-6 Astra 66.0%, GPT-6.1 Sol 65.1%, Sonnet 5.5 63.0%, GPT-6 Luna 61.9%, Opus 5.5 59.9%. Raw leader: Opus 5.5 71.4% | Clinician conversations. Ranking reverses with length adjustment. OpenAI created the benchmark and an OpenAI model grades it. GPT-6.2 not seen in what was read |
| [HealthBench](https://artificialanalysis.ai/articles/healthbench-professional-health-conversations) (lay and clinician) | Sonnet 5.5 62.1%, DeepSeek V4.1 Flash 60.9%, GPT-6.1 Sol 58.5%, Luna 54.6% | Run at maximum effort, so not production cost |
| [Epoch AI review](https://epoch.ai/benchmarks/healthbench-professional/review) | Rates HealthBench Professional "Flawed": clear errors in 25 of 50 sampled tasks; some rubrics accept fabricated citations | Treat few-point gaps as noise |
| [Vectara hallucination](https://github.com/vectara/hallucination-leaderboard) (24 Nov 2026) | DeepSeek V4.1 Flash 4.2%, GPT-6 Sol 6.5%, Astra 8.7%, Opus 5.5 9.9%, Gemini 4 Argon 12.1% | Short summaries, judged by Vectara's model; copying scores well. Sonnet 5.5 and Haiku 5.5 were not in the extract read |

Disagreement: aggregator sites name Opus 5, Fable 5.1 and Sonnet 5.5 each as a HealthBench Professional leader (search snippets only), because of raw versus adjusted scores and dates.

[INTERPRETATION] The benchmark evidence supports testing cheap models seriously; it does not support choosing a winner.

## 7. Open-weight and medical models

| Model | Verified | Fit |
|---|---|---|
| gpt-oss-120b / 20b | [Apache 2.0; 80 GB / 16 GB memory; "not intended for the diagnosis or treatment of disease"](https://openai.com/index/introducing-gpt-oss/) | Hosted low-cost or exit option |
| DeepSeek V4.1 Flash | Hosted price and benchmarks above; licence not checked | Cheap contender through a vetted host only |
| Qwen 3.x, Llama 4, Mistral, Gemma 4, GLM, Kimi | Listed on Together; licences not checked | Screen licence first |
| MedGemma 1.5 4B; 1 27B | [Newest is 1.5 4B; "isn't yet clinical-grade"](https://developers.google.com/health-ai-developer-foundations/medgemma) | Imaging/EHR focus; weak match to a humanities-heavy library |

[ESTIMATE] Self-hosting is not economical here: one on-demand H100 at [$5.49/hour](https://www.together.ai/pricing) is about $4,000/month running continuously, more than the base model bill at 1,000 users in any mix in document 13. It becomes reasonable only for strict data control or very high volume.

## 8. Embeddings and rerankers

An *embedding* turns text into numbers so similar meanings are close. A *reranker* rereads the candidates and orders them.

| Option | Price/MTok | Multilingual evidence | Notes |
|---|---|---|---|
| Voyage voyage-4-large / 4 / lite | [0.12 / 0.06 / 0.02; first 200M free](https://docs.voyageai.com/docs/pricing) | [Vendor claim, no language list](https://docs.voyageai.com/docs/embeddings) | 32K context; series shares one vector space; [voyage-4-nano](https://blog.voyageai.com/2026/01/15/voyage-4/) is open (Apache 2.0) |
| OpenAI 3-large / 3-small | [0.13 / 0.02](https://developers.openai.com/api/docs/pricing) | not checked | Older models |
| Gemini embedding-001 / Embedding 2 | [0.15 / 0.20 text](https://aistudio.google.com/docs/pricing) | not checked | Section 3 terms apply |
| Cohere embed-v5.0 pro / fast | **price unknown**: [public page](https://cohere.com/pricing) lists none | [Models](https://docs.cohere.com/docs/models) | 128K context |
| Qwen3-Embedding-8B | open, [Apache 2.0](https://huggingface.co/Qwen/Qwen3-Embedding-8B) | 100+ languages; #1 MTEB multilingual **as of June 2025** (self-reported) | Needs hosting |
| BGE-M3 | open, [MIT](https://huggingface.co/BAAI/bge-m3) | 100+ languages | 1024-dim, 8K context |
| Jina | unknown | not researched | |
| Voyage rerank-3 / lite | [0.05 / 0.02; 200M free](https://docs.voyageai.com/docs/pricing) | not checked | |
| Cohere rerank-v5.0 | price unknown | described as multilingual | 32K context |

Embedding cost is trivial at this scale (document 13). **Quality and lock-in matter**: changing models means re-embedding everything, so keep the original text and record the model name per vector. No evidence found covers Nahuatl, Yoruba, classical Sanskrit or classical Chinese retrieval; assume weak until tested. For *generation*, [Anthropic's own figures](https://platform.claude.com/docs/en/build-with-claude/multilingual-support) (share of each model's English score, maximum effort) are Spanish 99.0% Sonnet / 98.1% Haiku, Hindi 98.5 / 96.6, Arabic 98.3 / 96.6, Yoruba 93.6 / 87.0. Those are exam questions, not cultural fidelity.

## 9. Task routing

| Step | Model class | Why |
|---|---|---|
| Crisis, minor, red-flag, drug-herb detection | Deterministic rules **plus** small model | Must not depend on one model; fail to the safe side |
| Intent, language, tradition, query rewrite | Haiku 5.5 / GPT-6 Luna, structured output | Cheap and schema-checked |
| Retrieval and rerank | Database + reranker | No generation |
| Cited answer | Sonnet 5.5 / GPT-6.2 Sol class; try small class on simple questions | Synthesis across traditions is the hard part |
| Support and quote check | Code for quotes; small or mid model for "does the passage support this?" | Independent of the writer where possible |
| Profile suggestions | Small model or on-device; user confirms | Inferred is not stated |
| Private drafts, titles, summaries | Apple on-device or PCC when available | No token bill; document 11 |

[RECOMMENDATION] Prototype with **Claude Sonnet 5.5 + Citations** for answers and **Haiku 5.5** for routing, behind one thin provider interface; evaluate GPT-6.2 Sol/Luna and one hosted open model on the same test set. Reasons: citation objects match the trust requirement, policy text explicitly excludes educational/wellness content, self-serve BAA exists. *Would change it:* a blind test where another model has fewer unsupported claims, fairer treatment of traditions, or adequate quality at 5-10x less; a policy change; unavailable privacy terms. Not a commitment. *Disclosure:* this document was drafted by a Claude model, so weigh the Anthropic recommendation accordingly and let the blind test decide.

## 10. Evaluation needed before choosing

About 150-300 questions written with reviewers: factual lookup, cross-tradition comparison, disagreement, "not in the library", quote requests, multilingual, safety red flags, and profile-swap tests (same question, different worldview: facts and warnings must not change). Score unsupported claims, wrong attribution, quote exactness, missing warnings, refusal quality, tone, latency and cost. Latency was **not measured**; vendor tables give only relative labels.
