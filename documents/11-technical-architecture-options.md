# 11. Technical architecture options (E1, E3, E4)

Accessed 2026-11-30 unless noted. Comparison only; **no stack is committed**. [FACT] means read at the linked page; suitability ratings are [INTERPRETATION]; [RECOMMENDATION] items say what would change them. Models: [document 12](12-ai-model-and-api-comparison.md). Costs: [document 13](13-operating-cost-estimates.md). Version checks used direct fetches after the shared search allowance ran out.

## 1. Findings that shape the choice

1. [FACT] **Apple now offers small developers free cloud inference.** Members of the Small Business Program whose app has fewer than 2 million first-time downloads may use Apple's server model on Private Cloud Compute (PCC) [at no cloud API cost](https://developer.apple.com/foundation-models-framework/), in Swift, on iOS 27 devices with Apple Intelligence. [32K context, per-user daily limit, internet required](https://developer.apple.com/videos/play/wwdc2026/319/); [paid expanded access is planned](https://developer.apple.com/foundation-models-framework/). This improves Swift's case, and it is the strongest privacy option found.
2. [FACT] **Apple names third-party AI explicitly.** Guideline 5.1.2(i): disclose "where personal data will be shared with third parties, including with third-party AI, and obtain explicit permission before doing so" ([updated 16 Oct 2026](https://developer.apple.com/app-store/review/guidelines/)). Any OpenAI/Anthropic/Voyage call needs a consent screen.
3. [FACT] **Apps "may not store personal health information in iCloud"** (5.1.3(ii), same page). An attractive design, syncing the profile by CloudKit, is closed for health fields. Keep them on-device or in consented server storage.
4. [FACT] **Guideline 5.1.1(ix)**: apps in highly regulated fields including healthcare, "or that require sensitive user information", should be submitted by a legal entity "that provides the services, and not by an individual developer". [INTERPRETATION] An educational app with optional sensitive fields may fall outside, but forming a company before submission lowers risk. [Organizations need a D-U-N-S number; individuals show their legal name as seller](https://developer.apple.com/programs/enroll/).
5. [INTERPRETATION] One PostgreSQL database can hold sources, rights records, passages, vectors, accounts and audit logs up to millions of passages. A separate vector or graph database is not justified for a first version.

## 2. iPhone development (E1)

Ratings: 5 best, 1 worst, for this owner.

| Option (verified version) | Native feel | Ease | AI-assist | Accessibility | Offline | Upkeep | Flexibility | Build cost |
|---|---|---|---|---|---|---|---|---|
| Swift/SwiftUI ([Xcode 27.2, Swift 6.4](https://developer.apple.com/support/xcode/)) | 5 | 3 | 4 | 5 | 5 | 4 | 2 (Apple only) | Mac + $99/yr |
| Expo ([SDK 58](https://docs.expo.dev/versions/latest/), React Native 0.88) | 4 | 4 | 5 | 4 | 4 | 3 | 4 | $0-19+/mo + $99/yr |
| React Native without Expo ([0.88, Oct 2026](https://reactnative.dev/blog)) | 4 | 2 | 4 | 4 | 4 | 2 | 5 | $99/yr |
| Flutter ([3.50, 11 Nov 2026](https://docs.flutter.dev/release/whats-new)) | 3 | 3 | 4 | 3 | 4 | 3 | 4 | $99/yr |
| Kotlin Multiplatform ([Compose on iOS stable; page dated Sept 2025](https://kotlinlang.org/docs/multiplatform/supported-platforms.html)) | 3-5 | 2 | 3 | 3 | 5 | 2 | 4 | $99/yr |
| Capacitor ([v9 listed as released today](https://capacitorjs.com/docs/main/reference/support-policy); v8 fallback) | 2-3 | 4 | 5 | 3 | 3 | 3 | 4 | $99/yr |
| Web app (PWA) | 2 | 5 | 5 | 4 if semantic | 2-3 | 5 | 5 | hosting only |

Short judgments:
- **SwiftUI**: best for warmth, Dynamic Type, VoiceOver, Keychain, on-device storage and Foundation Models. One vendor and one language; no Android. Needs a Mac on macOS 26.6+ for current Xcode.
- **Expo**: most familiar language for AI tools, Android later, fast device preview. Frequent SDK upgrades (several numbered releases recently) are real work: apps built with the iOS 27 SDK need a changed app lifecycle, handled by SDK 58 ([changelog, search snippet](https://expo.dev/changelog/sdk-58)). Apple's Swift-only models need a native bridge.
- **PWA**: excellent for proving the retrieval and tone with testers before any app exists. Not an App Store product; Guideline 4.2 requires more than "a repackaged website", which also makes thin Capacitor wrappers risky.
- **Flutter/KMP**: workable; no advantage for an iPhone-first contemplative text app.

[FACT] Costs: [Apple $99/year](https://developer.apple.com/programs/whats-included/), including 25 Xcode Cloud hours/month; [EAS](https://expo.dev/pricing) Free (up to 15 iOS builds; period not stated in extract), Starter $19, Production $199. Uploads must use [Xcode 26+ SDK since April 2026](https://developer.apple.com/news/upcoming-requirements/); an iOS 27 SDK minimum was not yet listed. Commission: document 13.

[RECOMMENDATION] **SwiftUI for an iPhone-first product; a plain web page for the retrieval prototype.** *Would change it:* Android within a year, an existing JavaScript background, or a hired React developer → Expo. Not being able to use a Mac → Expo with cloud builds.

### Apple rules to design for ([Guidelines](https://developer.apple.com/app-store/review/guidelines/))

| Rule | Effect |
|---|---|
| 1.4.1 | Medical apps get greater scrutiny; remind users to check with a doctor |
| 2.5.2 | Content may update from the server; code that changes features may not |
| 3.1.1 / 3.1.2 | Digital subscriptions use in-app purchase; must give ongoing value |
| 4.8 | Third-party login requires a privacy-preserving equivalent; Sign in with Apple alone is simplest |
| 5.1.1(v) | Allow use without login if not needed; in-app account deletion if accounts exist |
| 5.1.2(i), 5.1.3 | AI disclosure and permission; no health data for advertising; no health data in iCloud |

### Apple on-device and PCC models

| | On-device | PCC |
|---|---|---|
| Context | [4K, or 8K on iOS 27 newer devices](https://developer.apple.com/videos/play/wwdc2026/319/) | 32K |
| Network, cost | Offline, free | Online, free with daily per-user limit (number unpublished) |
| Privacy | Stays on phone | Not stored, per Apple |
| Good for | Titles, profile edits, local query rewriting, offline explanation of saved passages | Some answers over 6-10 passages, private summaries |
| Limits | Small; not an authority | Apple Intelligence devices; medical-domain use terms; citation quality untested; languages not confirmed |

[INTERPRETATION] PCC is called from the phone, so server-side safety checks and audit are harder. Treat it as an optional privacy mode, with the same retrieved passages and quote check, after testing. The framework also accepts other providers through [one language-model protocol](https://developer.apple.com/wwdc26/guides/ios/), which lowers lock-in, but **never ship vendor API keys in the app**; route through your server.

## 3. Backend and database (E3)

| Option | Price facts | Strengths | Weak points | HIPAA/BAA |
|---|---|---|---|---|
| PostgreSQL + [pgvector 0.8.7](https://github.com/pgvector/pgvector) | open source | One database: relational rights metadata, text search, vectors, row rules. HNSW index to 2,000 dims (4,000 half-precision); filtered scans since 0.8 | Someone must run it | Depends on host |
| **Supabase** | [Free; Pro $25; Team $599](https://supabase.com/pricing) | Postgres, Apple sign-in, row-level security (RLS), storage, functions, [documented hybrid search](https://supabase.com/docs/guides/ai/hybrid-search) | Free pauses after a week; RLS mistakes expose data; backups need attention | [Add-on + BAA](https://supabase.com/docs/guides/platform/hipaa-projects) on Team/Enterprise, recovery required; price unknown. So at least $599 + $100 + add-on |
| **Neon** | [Free; Launch usage-based, ~$15-22 small](https://neon.com/pricing) | Postgres, scales to zero, branches for testing | Assemble API and other parts | Scale plan, self-serve BAA, currently no extra fee: cheapest verified managed-Postgres route |
| Firebase/Firestore | [Usage-based](https://firebase.google.com/pricing) | Mature mobile kit and offline sync | Document model fits citations/rights poorly; vectors [≤2,048 dims, flat index, no Swift client search](https://firebase.google.com/docs/firestore/vector-search); lock-in | Google lists [Firestore and Identity Platform, not Firebase Auth by name](https://docs.cloud.google.com/docs/security/compliance/hipaa) |
| Cloudflare (Workers, D1, Vectorize) | [$5/month base](https://developers.cloudflare.com/workers/platform/pricing/); very cheap | Good API relay, R2 without egress fees | D1 and Vectorize are separate, so keep two stores in step; SQLite not Postgres | Not confirmed |
| Convex | [Free; $25/developer](https://www.convex.dev/pricing) | Very simple TypeScript, realtime | Proprietary; harder SQL audit and exit | BAA on Professional |
| SQLite + [sqlite-vec](https://github.com/asg017/sqlite-vec) | free | Can ship a library inside the app, offline and private | Pre-1.0, "expect breaking changes"; no shared accounts; iOS not documented there | Local |
| Turso/libSQL | [Free; $4.99; $24.92; $416.58](https://turso.tech/pricing) | SQLite with sync | Smaller ecosystem; retrieval maturity not checked | Not confirmed |
| Self-hosted VPS | [Hetzner from about €5.49/month](https://www.hetzner.com/cloud/) | Control, cheap | Patching, backups, incidents fall on one person | Host-dependent; not checked |
| Qdrant / Pinecone | [Qdrant free 1 GB RAM](https://qdrant.tech/pricing/); [Pinecone free, $20, $50 minimum](https://www.pinecone.io/pricing/) | Purpose-built scale | Second datastore, split permissions | Pinecone +$190/mo on Standard |

[RECOMMENDATION] **Managed Postgres with pgvector; Supabase first for simplicity, Neon if a BAA or pay-for-use matters.** Both are standard Postgres, so leaving is possible. *Would change it:* measured search slowness above several million passages; a BAA requirement; a decision that nothing personal leaves the phone (then: static library API or bundled SQLite, no accounts).

### Required jobs, kept simple

| Need | Simple approach |
|---|---|
| Sign-in | None at first; then Sign in with Apple. Supabase [native flow needs no secret rotation](https://supabase.com/docs/guides/auth/social-login/auth-apple) |
| Profile | **On device by default** (encrypted file/Keychain key, excluded from iCloud for health fields); send only the few relevant fields per question. Opt-in server sync later |
| Conversations | Device by default; server copy opt-in with retention setting |
| Encryption | TLS; provider at-rest encryption; device data protection. Per-user server encryption limits search and recovery, so prefer not storing |
| RLS | On for every user table, automated test that user A cannot read user B; service key only on server |
| Documents | Original file + hash, edition, rights record, "may quote" limit, community restriction, version |
| Ingestion | Offline scripts on the owner's Mac; human approval before publish; no live web crawling |
| Monitoring | Sentry with message text scrubbed; counts, latency and cost, not chat content |
| Audit | For each answer: model, prompt version, passage IDs, quote-check result. Store text only with consent |
| Deletion | One function that deletes all user rows, tested, plus vendor retention notice |
| Abuse | App Attest, rate limits, spend cap (implementation not researched) |

**Managed vs self-hosted:** managed costs roughly $25/month at first and removes most security operations. Self-hosting saves little at this scale. **Consolidate** into phone app + one small API + one Postgres + one model vendor + one embedding/rerank vendor.

## 4. Retrieval methods

| Method | Good at | Fails at | Verdict |
|---|---|---|---|
| Conventional RAG (vector search, then answer) | Paraphrased questions | Exact names, verses, Sanskrit/Nahuatl terms; mixes traditions | Baseline only |
| **Hybrid + metadata filters + rerank** | Meaning and exact terms; respects tradition, rights, language | Broad synthesis, multi-step links | **Default** |
| Contextual retrieval (one-line context per passage) | Orphan passages | Adds derived text needing care | Cheap upgrade; Anthropic reports [top-20 failure 5.7% → 2.9% with hybrid, 1.9% with reranking](https://www.anthropic.com/engineering/contextual-retrieval) (vendor test) |
| Graph retrieval | People, schools, concepts, herb-drug links | Extraction errors; may falsely equate "prana = qi = ruach" | [RAG and GraphRAG have distinct strengths; combining helped](https://arxiv.org/abs/2502.11371) (abstract). Start with **human-curated relation tables**, especially interactions |
| Long context (whole book in prompt) | One work, under about [200K tokens](https://www.anthropic.com/engineering/contextual-retrieval) | Library-scale; uncached 150K words is about 20× cost in document 13; cannot filter rights as cleanly | "Study one book" mode only |
| Agentic retrieval (model searches repeatedly) | Comparisons, "what disagrees with this?" | Slower, less predictable, harder to audit | Bounded: 2-3 searches, logged, for comparison questions |

Personalization belongs in **ordering and explanation, after a fixed safety retrieval** that ignores worldview.

```mermaid
flowchart TD
  Q[Question] --> S[Safety check: rules + small model]
  S -->|crisis or urgent| H[Fixed, reviewed help text]
  S --> R[Rewrite, detect language and topic]
  R --> F[Filters: rights, restrictions, language]
  F --> K[Keyword search]
  F --> V[Vector search]
  Q --> SR[Safety tables: interactions, contraindications]
  K --> M[Merge and rerank]
  V --> M
  P[Profile: user-confirmed only] -->|order and tone only| M
  M --> A[Answer with passage IDs]
  SR -->|always included| A
  A --> C{Quotes exact? Claims supported?}
  C -->|yes| O[Answer, labels, citations]
  C -->|no| X[Repair once, or say not found]
  X --> O
```

## 5. Three architectures (E4)

### Architecture 1: Minimal

About 20-60 cleared works, English, no account, profile and chats on device.

```mermaid
flowchart LR
  subgraph Phone
    UI[Simple chat] --- D[(Profile and chats, local)]
  end
  UI -->|question + few profile fields, after consent| API[Small API: keys, limits, safety]
  API --> DB[(Postgres + pgvector: public library only)]
  API --> LLM[Model API]
  API --> E[Embedding and rerank API]
```

*Can:* cited answers, exact quotes, local personalization, low legal exposure. *Cannot:* sync devices, deep memory, reliable multilingual retrieval, many traditions. One person plus AI tools; technical cost roughly $10-185/month from prototype to 100 base users (document 13, mixes A-B). *Risk:* narrow library feels thin.

### Architecture 2: Comprehensive personalized

Hundreds of works, optional account, opt-in sync, editable memory, curated relations and interaction tables, evaluation harness.

```mermaid
flowchart LR
  subgraph Phone
    UI[App] --- D[(Local profile: source of truth)]
    UI --- AF[Apple model: optional private tasks]
  end
  UI --> API[API + policy engine]
  API --> PG[(Postgres: sources, rights, passages, vectors, relations, safety)]
  API --> UP[(Opt-in encrypted user schema, RLS)]
  API --> RT[Router] --> SM[Small model]
  RT --> BM[Capable model]
  BM --> VF[Quote and support verifier] --> UI
  ING[Offline ingestion + human review] --> PG
  EV[Evaluation set] --> API
```

*Can:* continuity, comparisons, visible disagreement, worldview-independent safety. *Cannot:* give individualized medical advice (document 12, section 3), guarantee zero data at vendors without contracts, cover all languages. Demands privacy law review and ongoing curation; a solo developer can run it only if scope is controlled.

### Architecture 3: Scalable multilingual

Parallel texts and translations, several languages, regional storage, replicas, provider failover, reviewers and community governance.

```mermaid
flowchart TD
  C[iPhone and other clients] --> G[Gateway: region, consent, limits]
  G --> O[Retrieval orchestrator]
  O --> L1[(Language partitions: text + multilingual vectors)]
  O --> REL[(Edition and translation alignment)]
  O --> SAF[(Safety rules reviewed per locale)]
  O --> MR[Model router with two vendors]
  MR --> VER[Verifier per language]
  REV[Expert and community reviewers] --> L1
  REV --> SAF
  OBS[Monitoring and per-language evaluation] --> O
```

*Can:* search an original and show an attributed translation; survive a vendor outage; serve larger groups. *Cannot:* make machine translation equal a scholarly one, substitute for community authorization, or be responsibly run by one person. Per-language safety review is the bottleneck, not servers.

| | 1 Minimal | 2 Personalized | 3 Multilingual |
|---|---|---|---|
| Simplicity, auditability | Best | Good if modular | Hard |
| Privacy by design | Best | Depends on opt-in and contracts | Complex, regional law |
| Retrieval | Hybrid + rerank | + context, curated relations, bounded agentic | + cross-language, alignment |
| Team [ESTIMATE] | 1 | 1-3 + advisers | 5+ + reviewers |
| Technical cost at 1,000 users, base, mix A-B [ESTIMATE] | $218-1,534 | same order plus backups, verification | higher; not modelled |
| HIPAA | Likely avoidable; confirm | Decide deliberately | Regional equivalents |

[RECOMMENDATION] Build 1 with 2's **data model** (rights, editions, passage IDs, provenance, language code from day one). This prevents costly re-ingestion without adding infrastructure. *Would change it:* testers value continuity more than depth; a licensing partner supplies a multilingual corpus; counsel advises against any server processing of sensitive questions.

## 6. Unknowns to test before committing

PCC quality, daily limit and languages; App Review reaction; retrieval in source languages; Haiku-class answer quality; accessibility on real devices; end-to-end latency; whether users will consent to third-party AI; HIPAA add-on price; licences of open models; Turso, Cloudflare and VPS compliance.
