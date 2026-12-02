# 13. Operating cost estimates (E5)

Accessed 2026-11-30 unless noted. USD, excluding sales tax/VAT and the owner's own time. **Everything here except the price table is [ESTIMATE]**: there are no users yet. "Active user" means someone who converses at least once that month. Model and policy context: [document 12](12-ai-model-and-api-comparison.md).

## 1. Summary (base scenario)

| | Prototype (5 testers) | 100 | 1,000 | 10,000 |
|---|---|---|---|---|
| Technical cost/month, mix B (Haiku 5.5 + Sonnet 5.5) | $16 | $183 | $1,534 | $15,216 |
| per active user | $3.15 | $1.83 | $1.53 | $1.52 |
| Technical cost/month, mix A (Haiku 5.5 only) | $10* | $51 | $218 | $2,058 |
| Low to high scenario range, mix B | $9-110 | $28-1,566 | $227-15,387 | $1,977-153,748 |

\*rounded up from $9.

1. **The answer-writing model is about 93% of the AI cost** in mix B. Hosting, database and vectors are small.
2. **Heavy use, not user count, is the danger.** A user in the high scenario costs $15/month in mix B, ten times the base user. Unlimited cheap plans are unsafe.
3. **Re-evaluate the cheapest models.** Mix A is one-eighth the AI cost of mix B. Whether its answers are good enough is unknown until tested.
4. **Software ingestion is nearly free** ($10-60 for 50 million words). Rights, licences, curation, experts and lawyers are the real one-time cost.
5. **A free app funded by a small paying minority is expensive**: at 5% paying, mix B needs about $43/month from each payer unless free use is tightly limited.

## 2. Verified price table (2026-11-30)

| Item | Price | Source |
|---|---|---|
| Haiku 5.5 in / 5-min cache write / cache read / out | 0.10 / 0.125 / 0.01 / 0.50 per MTok (prompts up to 100K) | [Anthropic](https://platform.claude.com/docs/en/about-claude/pricing) |
| Sonnet 5.5 | 2 / 2.50 / 0.10 / 10 | same |
| Opus 5.5 | 4 / 5 / 0.20 / 20 | same |
| GPT-6 Luna (30-min cache write) | 0.10 / 0.125 / 0.01 / 0.50 | [OpenAI](https://developers.openai.com/api/docs/pricing) |
| GPT-6.2 Sol | 2 / 2.50 / 0.10 / 10 | same |
| DeepSeek V4.1 Flash at Together | 0.30 / none listed / 0.006 / 1.20 | [Together](https://www.together.ai/pricing) |
| voyage-4-large; rerank-3 | 0.12; 0.05 (200M tokens free each) | [Voyage](https://docs.voyageai.com/docs/pricing) |
| US-only inference, Anthropic / regional, OpenAI | ×1.1 | vendor pages above |
| Supabase Free / Pro / Team | 0 / 25 / 599 per month; $10 compute credit on Pro and Team | [Supabase](https://supabase.com/pricing) |
| Supabase compute Micro / Small / Medium / Large / XL | 10 / 15 / 60 / 110 / 210 per month | same |
| Supabase point-in-time recovery | 100/month per 7 days | same |
| Expo EAS Free / Starter / Production | 0 / 19 / 199 per month | [Expo](https://expo.dev/pricing) |
| Sentry Developer / Team / Business | 0 / 29 / 89 per month | [Sentry](https://sentry.io/pricing/) |
| RevenueCat | 0 below $2,500 monthly tracked revenue, then 1% | [RevenueCat](https://www.revenuecat.com/pricing/) |
| Apple Developer Program | 99/year | [Apple](https://developer.apple.com/programs/whats-included/) |
| Apple commission, Small Business Program | 15%, [including every subscription cycle](https://developer.apple.com/app-store/subscriptions/) | [Program](https://developer.apple.com/app-store/small-business-program/); $1M limit |
| Apple commission, standard | 30% first year of a subscriber, 15% after | [Apple](https://developer.apple.com/app-store/subscriptions/) |

The program page's "10% after the first year" concerns developers on the alternative EU terms; it is not the US rate.

**Not verified:** Supabase HIPAA add-on (no public price); Cohere v5 prices; Turso HIPAA; legal, insurance, expert and licence fees; domain and email; taxes; vendor minimum cache lengths. They are excluded or labelled.

## 3. Assumptions

| Parameter | Low | Base | High |
|---|---|---|---|
| Conversations per active user per month | 4 | 10 | 30 |
| User turns per conversation (T) | 3 | 5 | 8 |
| Turns per month (product) | 12 | 50 | 240 |
| System prompt, words | 1,500 | 2,000 | 3,000 |
| Profile in prompt, words | 100 | 200 | 400 |
| User message, words | 30 | 50 | 80 |
| Answer, words | 250 | 400 | 600 |
| Thinking, tokens per answer | 100 | 400 | 1,500 |
| Retrieved passages in prompt, words | 1,500 | 3,000 | 6,000 |
| Rerank candidates (375 words each) | 30 | 40 | 60 |
| Retrieval passes | 1 | 1 | 2 |

Fixed: router reads 800 system words + profile + up to 900 words of history + message and writes 80 words; verifier reads answer + passages + 300 words and writes 100; 3 query embeddings of 20 words. Tokens per word: Claude 1.8 ([1M tokens is about 555K words](https://platform.claude.com/docs/en/about-claude/models/overview)); others 1.33 [UNVERIFIED]. Full conversation history is resent each turn, without old passages. System prompt and profile are cached within a conversation; history is not (conservative). Every user is assumed identical, so "high" at 10,000 users is an upper bound. Free embedding credit ignored.

## 4. Formulas

Let k = tokens/word, p = price/MTok (in, w = cache write, r = cache read, out). For turn t = 1..T:

- history(t) = (t-1) × (user + answer)
- router = [(800 + profile + min(history, 900) + user) × k × in + 80 × k × out] / 10⁶
- synthesis = [(system + profile) × k × (w if t=1, else r) + (history + passages + user) × k × in + (answer × k + thinking) × out] / 10⁶
- verify = [(answer + passages + 300) × k × in + 100 × k × out] / 10⁶
- retrieval = [passes × 60 × 1.33 × 0.12 (3 queries × 20 words) + passes × candidates × 395 × 1.33 × 0.05] / 10⁶
- user-month = conversations × Σ over t of (router + synthesis + verify + retrieval)
- technical total = N × user-month + hosting(N) + 99/12
- break-even price = (technical total + overhead) / (N × paying share × (1 - commission))

Check, mix B base turn average: router $0.00037 + synthesis $0.02772 + verify $0.00076 + retrieval $0.00106 = **$0.0299**; × 50 turns = **$1.50**. Script used: `cost_model.py` in the session scratchpad (temporary; the formulas and tables here are sufficient to rebuild it).

## 5. Model mixes

| Mix | Router / answer / verifier | Per turn (base) | Per user-month low / base / high |
|---|---|---|---|
| A economy | Haiku 5.5 for all | $0.0036 | $0.03 / $0.18 / $1.90 |
| B balanced | Haiku 5.5 / Sonnet 5.5 / Haiku 5.5 | $0.0299 | $0.19 / $1.50 / $15.28 |
| C premium | Haiku 5.5 / Opus 5.5 / Sonnet 5.5 | $0.0720 | $0.47 / $3.60 / $35.44 |
| D OpenAI balanced | GPT-6 Luna / GPT-6.2 Sol / Luna | $0.0234 | $0.15 / $1.17 / $12.43 |
| E open-weight, hosted | DeepSeek V4.1 Flash for all | $0.0064 | $0.05 / $0.32 / $3.20 |

B and D have identical list prices; D looks 22% cheaper **only** because of the unverified 1.33 tokens/word. Thinking is held equal, which real models will not do.

## 6. Monthly technical recurring cost (AI + hosting + Apple fee)

| Users | Mix | Low | Base | High |
|---|---|---|---|---|
| Prototype, 5 | A | $8 | $9 | $43 |
| | B | $9 | $16 | $110 |
| | C | $11 | $26 | $210 |
| | D | $9 | $14 | $95 |
| | E | $8 | $10 | $49 |
| 100 | A | $11 | $51 | $228 |
| | B | $28 | $183 | $1,566 |
| | C | $56 | $393 | $3,582 |
| | D | $23 | $150 | $1,281 |
| | E | $13 | $65 | $359 |
| 1,000 | A | $61 | $218 | $2,009 |
| | B | $227 | $1,534 | $15,387 |
| | C | $507 | $3,638 | $35,550 |
| | D | $182 | $1,209 | $12,538 |
| | E | $79 | $357 | $3,317 |
| 10,000 | A | $313 | $2,058 | $19,967 |
| | B | $1,977 | $15,216 | $153,748 |
| | C | $4,776 | $36,256 | $355,377 |
| | D | $1,527 | $11,972 | $125,250 |
| | E | $500 | $3,451 | $33,041 |

Hosting included per month (low / base / high):

| Users | Amount | Made of |
|---|---|---|
| 5 | 0 / 0 / 25 | Supabase Free, or Pro |
| 100 | 0 / 25 / 30 | Free; Pro; Pro + Small |
| 1,000 | 25 / 30 / 104 | Pro; Pro + Small; Pro + Medium + Sentry Team |
| 10,000 | 30 / 254 / 988 | Pro + Small; Pro + Large + recovery + Sentry Team; Team + XL + recovery + Sentry Business |

Free-tier Supabase pauses after a week idle and is for testing, not real users. Sign-in (Apple) and 100,000 monthly users are within Pro. Storage is small: 10,000 users × 50 turns × about 5 KB is roughly 2.5 GB/month of chat if stored on the server, less if on the phone.

## 7. People and business overhead, separate [ESTIMATE, UNVERIFIED]

| Recurring/month, low / base / high | 5 | 100 | 1,000 | 10,000 |
|---|---|---|---|---|
| Content curation, safety review, support, insurance | 0 / 0 / 0 | 0 / 0 / 300 | 0 / 300 / 1,500 | 500 / 2,500 / 8,000 |

Zero means the owner does it unpaid. Content licences with royalties are unknown and excluded.

| One-time | Low | Base | High |
|---|---|---|---|
| Company formation and registration | $100 | $500 | $1,500 |
| Lawyer: terms, privacy, copyright, health-regulation read | $1,500 | $6,000 | $25,000 |
| Clinical/pharmacist review of safety rules and test set | $0 | $3,000 | $15,000 |
| Tradition experts and community consultation (paid fairly) | $0 | $3,000 | $25,000 |
| Content licences, initial | $0 | $2,000 | unknown |
| Logo, illustration, accessibility testing | $0 | $1,500 | $8,000 |
| Mac suitable for Xcode, if not owned | $0 | $800 | $1,500 |
| Ingestion compute (below) | $5 | $60 | $550 |
| **Total known** | **~$1,600** | **~$16,900** | **~$76,600 + licences** |

These are planning placeholders. Obtain quotes; only ingestion is calculated.

**Ingestion** (embed once; optionally add a one-line context to each passage with Haiku 5.5, 8K-token documents, 500-token passages):

| Library | Passages | Embedding | Context lines (batch price) | Database size |
|---|---|---|---|---|
| 5M words (~60 books) | 13,000 | $1 | $2 | ~0.1 GB |
| 50M words | 133,000 | $8 | $22 | ~1 GB |
| 500M words | 1.33M | $80 | $218 | ~10 GB |

Embedding cost = words × 1.33 × 0.12 / 10⁶. Context = words × 1.8 / 10⁶ × (16 × 0.01 + 0.125 + 0.10 + 0.2 × 0.50), halved in batch (real batch caching may be worse; unhalved $44 for 50M). The $60 base and $550 high rows use the unhalved figures, rounded up. Optical scanning of page images would cost extra.

## 8. Break-even subscription price (base usage, overhead included)

Monthly price needed **per paying user**. Non-payers are assumed to use the app as much as payers.

| Users | Mix | Everyone pays, 15% | 20% pay, 15% | 5% pay, 15% | Everyone pays, 30% |
|---|---|---|---|---|---|
| 100 | A | $0.60 | $3.01 | $12.05 | $0.73 |
| | B | $2.15 | $10.75 | $43.01 | $2.61 |
| | C | $4.63 | $23.13 | $92.52 | $5.62 |
| 1,000 | A | $0.61 | $3.05 | $12.19 | $0.74 |
| | B | $2.16 | $10.79 | $43.14 | $2.62 |
| | C | $4.63 | $23.16 | $92.65 | $5.63 |
| 10,000 | A | $0.54 | $2.68 | $10.73 | $0.65 |
| | B | $2.08 | $10.42 | $41.68 | $2.53 |
| | C | $4.56 | $22.80 | $91.19 | $5.54 |

Excludes taxes, RevenueCat's 1%, refunds, one-time costs and owner pay.

Margin test: a $7.99 plan nets $6.79 after 15%, which covers about 227 mix-B turns a month, just under the high user's 240 base-size turns. But high-scenario turns are larger, costing $0.064 each, so the same $6.79 buys about 107 of those. A fair-use allowance is needed either way.

## 9. Sensitivity (mix B, base $1.50 per user-month)

| Change | Result | Effect |
|---|---|---|
| Passages 1,500 / 6,000 words | $1.21 / $2.06 | -19% / +38% |
| Thinking 0 / 1,500 tokens | $1.30 / $2.05 | -13% / +37% |
| Answer 250 / 800 words | $1.30 / $2.00 | -13% / +34% |
| 10 turns per conversation | $3.30 | +121% (history grows) |
| Conversations 5 / 20 | $0.75 / $2.99 | ±proportional |
| No prompt caching | $1.78 | +19% |
| 100 rerank candidates | $1.57 | +5% |
| 3 retrieval passes | $1.60 | +7% (extra model reasoning excluded) |
| US-only inference | $1.64 | about +10% |
| 60% of answers by Haiku | $0.71 | -53% |
| Half of answers by Apple's free server model | $0.80 | -46% |
| Put 150,000 words in every prompt, uncached | $29.28 | +1,858% |

Thinking at zero is arithmetic only: Sonnet 5.5 does not accept thinking fully disabled.

## 10. Cost controls, in order of value

1. Route simple lookups to the small model, if tests support it.
2. Visible fair-use allowance and a hard monthly spend cap with vendor alerts; per-device rate limits against abuse.
3. Summarize history after about six turns.
4. Set thinking effort per task; cap answer length and offer "go deeper".
5. Cache the stable prompt; put changing material last.
6. Retrieve fewer, better passages (reranking is cheap, passages are not).
7. Batch pricing for ingestion and evaluation only (no ZDR for Anthropic batches).
8. Apple PCC or on-device models for eligible tasks: no token cost, but daily user limits, eligible devices only, and a paid tier is planned ([Apple](https://developer.apple.com/foundation-models-framework/)).
9. Free tier of a few conversations rather than unlimited; annual plans.
10. Do not cache personal answers across users.

**What would most change this:** measured turns per user, measured tokens per turn, and whether the small model is good enough. All three can be learned from a 20-person test for under about $100 in mix B at base usage ($30/month of AI).
