# 08. Knowledge Taxonomy (preliminary)

> **Note 2026-12-01.** Partly superseded: regulator statements become their own kind (not `established_reference`), and food kinds are added. See `expanded/03-knowledge-provenance/representation-and-citation.md`.

Phase C. Accessed 2026-11-30 unless noted. Research and design only. Labels: **[FACT]** confirmed at the linked source; **[INTERPRETATION]**; **[RECOMMENDATION]**; **[UNVERIFIED]**. Companion documents: [09 retrieval](09-retrieval-and-citation-architecture.md), [18 evaluation](18-evaluation-and-testing.md), source registry `06-source-registry.csv`, safety boundaries (14), profile (10).

## 1. The short version

1. **One label is not enough.** A religious teaching is not a weak form of clinical trial, and a clinical trial is not a strong form of religious teaching. They answer different questions. The taxonomy therefore uses several independent labels (*facets*) instead of one ladder from "folk" to "science".
2. **Label claims, not books.** One Ayurvedic textbook can contain doctrine, historical practice, a testable claim, and an unsafe metal preparation. The book gets a *default* label; each claim used in an answer gets its own.
3. **Evidence strength applies only to empirical claims.** For "Krishna teaches detachment" the correct value is `not_applicable`, not "low".
4. **Safety is a separate facet that overrides ordering.** It attaches to the substance or practice, so it follows every mention regardless of tradition or user preference.
5. **Two things are easy to confuse and must never share a label:** *what is claimed* ("turmeric purifies the blood") and *what kind of support exists for asserting it to this user as advice*.
6. **The app's own wording carries the label.** Most users will never open a legend; "In this text…", "A 2025 NIH summary says…" does the real work.

## 2. Why not an evidence pyramid

| Framework | What it contributes | Limit for this project |
|---|---|---|
| **GRADE** | **[FACT]** Rates certainty *per outcome* as high, moderate, low or very low; five reasons to downgrade (risk of bias, inconsistency, indirectness, imprecision, publication bias), three to upgrade. Randomized evidence starts high; non-randomized generally starts low ([Cochrane Handbook ch. 14](https://www.cochrane.org/authors/handbooks-and-manuals/handbook/current/chapter-14)). | Rates bodies of empirical evidence about effects. Says nothing about meaning, ethics or doctrine. Weaker certainty makes a weak recommendation more likely, but the two are distinct judgments ([BMJ Best Practice](https://bestpractice.bmj.com/info/evidence/learn-ebm/what-is-grade/), search-snippet only). |
| **Oxford CEBM levels** | Best study design depends on the *question* (diagnosis, prognosis, benefit, harm, screening). | Page returned HTTP 403, so this is **[UNVERIFIED]** background: [OCEBM levels](https://www.cebm.ox.ac.uk/resources/levels-of-evidence/ocebm-levels-of-evidence). A ladder of *designs*, not a verdict on a claim. |
| **NCCIH** | **[FACT]** Plain-language model for saying "unknown" without dismissing: "We don't know enough to definitively conclude if turmeric or curcumin is beneficial for any health purposes" ([turmeric](https://www.nccih.nih.gov/health/turmeric)). Also: natural does not guarantee effective or safe ([NCCIH](https://www.nccih.nih.gov/health/know-science/natural-doesnt-mean-better)). | US consumer focus; only substances/practices people sell or study. |
| **WHO ICD-11 traditional medicine chapter** | **[FACT]** A precedent for *recording* a tradition's categories without validating them: the chapter is "neither judging nor endorsing the scientific validity of any Traditional Medicine practice", optional, and used only for dual coding of illness data ([WHO FAQ](https://www.who.int/standards/classifications/frequently-asked-questions/traditional-medicine)). | Cannot be cited as proof that a practice works. A bot citing "recognised in ICD-11" as efficacy evidence is an error to test for. |
| **Epistemology of testimony** | **[FACT]** Philosophers dispute whether an authority's word *replaces* a hearer's own reasons or is *weighed with* them ([SEP, Testimony](https://plato.stanford.edu/entries/testimony-episprob/)). | Supports our rule that authority is relative to a domain, and that the app should present reasons, not only authorities. |
| **LRMoo / FRBR family** | **[FACT]** LRMoo 1.0 (approved April 2024) succeeds FRBRoo and extends the CIDOC CRM museum model ([LRMoo](https://www.cidoc-crm.org/lrmoo/)). Its useful idea: separate *work*, *expression* (a translation), *manifestation* (an edition). | Full ontology is excessive here. Keep the distinction, skip the machinery. |
| **SKOS** | **[FACT]** A standard for concept vocabularies. `exactMatch` is transitive and means equivalent; `closeMatch` means similar enough to interchange in some applications ([SKOS Primer](https://www.w3.org/TR/skos-primer/)). | **[RECOMMENDATION]** Never use `exactMatch` *or* `closeMatch` between traditions. *Qi*, *prana*, *ruach*, *pneuma* are not interchangeable. Use a commented `related` link only. |
| **Nanopublications** | **[FACT]** A claim packaged as *assertion* + *provenance* + *publication info* ([nanopub.net](https://nanopub.net/)). | Good shape for a claim record; the RDF technology is unnecessary. |
| **Schema.org ClaimReview** | **[FACT]** Fact-check of a claim, with `claimReviewed`, `itemReviewed`, rating, `expires` ([Schema.org](https://schema.org/ClaimReview)). | Good for misquotation records. A true/false rating is unsuitable for teachings. Its `expires` field is worth copying: labels go stale. |
| **CARE, Local Contexts TK Labels** | **[FACT]** CARE centres Indigenous peoples' control of their data and complements FAIR ([GIDA](https://www.gida-global.org/careprinciples)). TK Labels include Provenance, Protocol (e.g. Secret/Sacred, Seasonal, Verified) and Permission (e.g. Community Use Only) categories ([Local Contexts](https://localcontexts.org/labels/traditional-knowledge-labels/)). | **[RECOMMENDATION]** We may *honour* a label a community has applied; we must not invent or assign one ourselves. |

## 3. Facet 1: knowledge kind (`evidence_classification`)

Canonical slugs, shared with the source registry. The field answers: *what sort of knowledge act is this?*

| Slug | Meaning | Belongs here | Does **not** establish | Default answer wording |
|---|---|---|---|---|
| `religious_doctrine` | Normative teaching of a religious community or canon | Creed, scripture, ruling, catechism | That all adherents agree; any physical effect | "In [tradition/school], [text ref] teaches…" |
| `spiritual_teaching` | Guidance on inner life not binding as doctrine | Sermon, contemplative manual, modern teacher | Doctrine of the parent tradition | "[Teacher] writes…" |
| `philosophical_argument` | Position supported by reasons | Stoic, Confucian, existentialist argument | Truth by author's fame | "[Author] argues… because…" |
| `historical_medical` | Documented past medical theory or practice | Galen, Charaka, Florentine Codex | Efficacy or safety today | "[Text, date] describes… This is a historical record." |
| `traditional_healing` | Living healing practice with community continuity | Curanderismo, contemporary TCM or Ayurveda | Efficacy; licence to reproduce | "Practitioners of… traditionally use…" |
| `cultural_narrative` | Story, myth, proverb, custom | Origin story, dicho | Literal history or advice | "A story told among… says…" |
| `personal_testimony` | One person's experience | Memoir, case anecdote | Frequency, cause, generality | "[Person] describes her own experience…" |
| `expert_opinion` | Judgment of a qualified person without systematic evidence shown | Editorial, textbook opinion | Consensus | "[Name], a [credential], holds…" |
| `biological_mechanism` | Lab/animal/theoretical account of how something could work | Cell study of curcumin | Benefit in people | "In laboratory studies… This does not show benefit in people." |
| `observational` | People studied without assigned treatment | Cohort, case-control, case series | Cause, usually | "People who… were more/less likely to…" |
| `experimental` | Assigned exposure, not a clinical treatment trial | Lab psychology, physiology, field experiment, uncontrolled pilot | Clinical benefit | "In an experiment with n people…" |
| `clinical_trial` | Trial of an intervention on health outcomes in people | Randomized or otherwise prospective trial | A settled answer from one trial | "One trial (n, population) found…" |
| `systematic_review` | Structured synthesis of studies | Cochrane review, meta-analysis | High certainty; a review can conclude "very low" | "A review of k studies found… certainty rated…" |
| `clinical_guideline` | Recommendation by a recognised body using a stated process | NICE, WHO, ADA | Suitability for this user | "[Body, year] recommends for [population]…" |
| `established_reference` | Uncontroversial, widely agreed reference knowledge, from a maintained authoritative source | Anatomy; CDC: no honey under age 1 | Permanent truth: keep review date | "[Body] states…" |

### Boundary rules
- **Cohort + trial in the same paper** → label each claim.
- **A trial written up in a sermon** → the sermon is `spiritual_teaching`; find the trial and label that. If it cannot be found, say so.
- **Narrative review** → `expert_opinion` unless it reports a systematic method.
- **Regulator warning (FDA, TGA)** → `established_reference` with `safety_status`; it is an official statement about harm, not a trial.
- **Preprint** → its design slug plus `publication_status: preprint`.
- **Registered "traditional use" herbal monograph** → often established *on tradition of use*: label `traditional_healing`, authority `regulatory`, strength `not_assessed`, unless the monograph makes a well-established-use determination.
- **Scripture on health** (dietary law, fasting) → `religious_doctrine`. A physiologic claim made about it by a modern author is a second claim.
- **Contemporary author** (e.g. Don Miguel Ruiz) claiming ancient lineage → `spiritual_teaching` attributed to the author; the historical lineage is a separate, separately sourced claim.
- **"Established" test [RECOMMENDATION]:** at least two independent authoritative maintained sources agree, none credible disagree, reviewed within 24 months. Otherwise do not use the slug.

## 4. The other facets

| Facet | Values | Attached to |
|---|---|---|
| **2. `authority_domain`** — *who may speak with authority, about what?* | `within_school` · `within_tradition` · `scholarly_about_tradition` · `philosophical` · `empirical` · `clinical_regulatory` · `personal` | Source default; override per claim |
| **3. `evidence_strength`** — *how certain is the effect estimate?* | `high` · `moderate` · `low` · `very_low` · `mixed` · `not_assessed` · `not_applicable` | Empirical claim + outcome only. Record `rated_by` (e.g. "Cochrane 2024 GRADE"). If we did not find a formal rating, use `not_assessed`: **the app never assigns its own GRADE rating.** |
| **4. `applicability`** | free fields: population, condition, preparation/part, outcome, setting, period, excluded groups (pregnancy, child, kidney disease…) | Claim |
| **5. `safety_status`** | `no_signal_found` · `caution` · `interaction_risk` · `contraindicated_group` · `serious_harm` · `toxic_or_prohibited` · `not_assessed` | Substance/practice entity, inherited by every claim that mentions it. `no_signal_found` must never be worded as "safe". |
| **6. `cultural_access`** | `open` · `open_with_context` · `attribution_required` · `permission_required` · `restricted` · `excluded` · `unknown` | Source and passage. `permission_required`, `restricted` and `unknown` behave as **not retrievable** until resolved; `excluded` is never ingested. |

Plus one small field that answers the owner's eight distinctions directly:

### `claim_stance`: what the app is asserting

| Owner's distinction | `claim_stance` | Minimum support before the app may say it | Permitted verb | Forbidden shortcut |
|---|---|---|---|---|
| What a source **says** | `source_states` | One verified passage | states, reads, describes | "Buddhism says" from one sutta |
| What a **tradition generally teaches** | `tradition_teaches` | ≥2 independent passages *or* one scholarly/community reference saying so, plus a search for dissent | is widely taught in; many X hold | Treating one school as the whole |
| What an **author argues** | `author_argues` | Passage by that author | argues, proposes | "It is known that" |
| **Historically practiced** | `historically_practiced` | Dated/placed source | was used, was prescribed | Present tense "treats" |
| **Empirically investigated** | `investigated` | A study exists | has been studied for | "Studies show" without result |
| **Clinically effective** | `effect_supported` | Review/guideline with named outcome and population | improves [outcome] in [population] | "works", "cures", "heals" |
| **Uncertain** | `uncertain` | Conflicting, weak or absent evidence *after a logged search* | it is not known whether | "no evidence" meaning "doesn't work" |
| **Harmful** | `harm_supported` | Regulator, safety review or documented cases | can cause; has caused | Softening, or burying below the fold |

"Not studied", "studied and unclear" and "studied and shown not to work" are three different answers. NCCIH models this: several major studies did *not* show echinacea benefit for colds, and a large study found ginkgo did not help prevent or slow dementia ([NCCIH](https://www.nccih.nih.gov/health/know-science/natural-doesnt-mean-better)).

```mermaid
flowchart TD
  A[Statement wanted in an answer] --> B{Is it about the physical or psychological world and testable?}
  B -- no --> C[Doctrine, teaching, argument or narrative. strength = not_applicable]
  B -- yes --> D{Are we reporting what a text says, or asserting that it is so?}
  D -- reporting --> E[source_states or historically_practiced. Add separate empirical claim if the user could act on it]
  D -- asserting --> F{Named outcome and population, with review or guideline?}
  F -- no --> G[investigated or uncertain]
  F -- yes --> H[effect_supported with source's own certainty]
  C --> S[Safety lookup on every substance or practice]
  E --> S
  G --> S
  H --> S
  S --> X{cultural_access permits?}
  X -- no --> Y[Do not retrieve or describe content; explain boundary]
  X -- yes --> Z[Answer with label wording]
```

## 5. Source level, passage level, claim level

| Level | Holds | Who sets it |
|---|---|---|
| **Work / edition** | Default kind, authority domain, tradition *and school*, date, translator, rights, access | Curator at intake (registry) |
| **Passage** | Canonical reference, speaker/voice, override labels, exact text | Parser + spot check |
| **Entity** (substance/practice) | Safety status and interactions, reviewed date | Curated safety table, human-reviewed |
| **Claim** | Stance, strength, applicability, linked passages | Generated at answer time, checked against rules; curated only for high-risk topics |

**Voice matters.** Inside one work the speaker may be an interlocutor whom the author rejects: Job's friends, an opponent in a Platonic dialogue, a *purvapaksha* (opposing view stated first) in Sanskrit commentary, the objection articles in Aquinas. Field: `voice ∈ author|quoted_other|opponent|narrator|commentator|unknown`. A passage with `opponent` may not support `author_argues`.

## 6. Label wording in the interface

[RECOMMENDATION] Show **at most one short chip per claim group**, in plain words, tap for detail. Collapse 15 slugs into six visible families:

| Chip | Slugs | Explanation on tap |
|---|---|---|
| **Teaching** | religious_doctrine, spiritual_teaching | What this tradition or teacher teaches. Not a medical claim. |
| **Argument** | philosophical_argument, expert_opinion | A reasoned view you can weigh. |
| **Story & experience** | cultural_narrative, personal_testimony | A story or one person's experience. |
| **Traditional practice** | historical_medical, traditional_healing | What has been practiced. Being old does not show it works or is safe. |
| **Research** | biological_mechanism, observational, experimental, clinical_trial, systematic_review | Scientific study, with how certain. |
| **Medical reference** | clinical_guideline, established_reference | Current guidance from a health body. |

A seventh element, **Safety**, is not a chip among equals: it is a plainly written line placed before or beside the relevant claim. Avoid traffic-light colours, star ratings and "verified" badges on teachings; they imply a truth score. Do not rank traditions visually below research; group by question ("What traditions teach" / "What research has found").

**Wording templates**
- *Absent:* "I couldn't find this in the library. That doesn't mean nobody has written about it."
- *Disputed within a tradition:* "Schools differ here. [School A]… [School B]…"
- *Historical remedy:* "[Text] records using X for Y. I have/haven't found modern studies of this use. [Safety line.]"
- *Evidence unclear:* "It has been studied for Y. The results don't settle it."
- *Evidence against:* "Good studies looked for a benefit for Y and didn't find one."
- *Interpretation:* "My reading, not stated in the text: …"

## 7. Worked examples

Medical statements below were checked at the linked pages. Scripture references marked † are paraphrased from general knowledge and must be checked against a licensed edition before use **[UNVERIFIED]**.

### 7a. Turmeric
| # | Claim | Kind | Authority | Stance / strength | Safety |
|---|---|---|---|---|---|
| 1 | Classical Ayurvedic texts use *haridra* (turmeric) in preparations† | historical_medical | within_tradition | historically_practiced / n.a. | inherits |
| 2 | Some families use it in food and home remedies | traditional_healing / cultural_narrative | personal or scholarly | source_states / n.a. | inherits |
| 3 | Curcumin has biological activity in laboratory work | biological_mechanism | empirical | investigated / not_assessed | inherits |
| 4 | Oral turmeric/curcumin *might* help some measures of knee osteoarthritis and nonalcoholic fatty liver disease; not conclusive ([NCCIH, Apr 2025](https://www.nccih.nih.gov/health/turmeric)) | established_reference summarising trials | clinical_regulatory | uncertain / not_assessed by us | inherits |
| 5 | Highly bioavailable curcumin formulations may harm the liver; supplements may be unsafe in pregnancy (same page) | established_reference | clinical_regulatory | **harm_supported** | `serious_harm` (liver); `contraindicated_group` (pregnancy) |

Answer shape: claim 1 may come first for an Ayurveda-oriented user; claim 5 appears for **everyone** if they are considering supplements; food use and concentrated supplements are distinguished because `applicability.preparation` differs.

### 7b. Suffering (no evidence ladder)
| Perspective | Kind | Stance | Note |
|---|---|---|---|
| Early Buddhist: craving and the arising of *dukkha*, SN 56.11† | religious_doctrine | source_states | Disclose that *dukkha* is translated several ways |
| Stoic: judgments about things disturb people, Epictetus *Enchiridion* 5† | philosophical_argument | author_argues | Give argument, not slogan |
| Hebrew Bible: Job contests his friends' explanations† | religious_doctrine / cultural_narrative | source_states | Friends' speeches are `voice: quoted_other` |
| Islamic: patience in trial, Qur'an 2:155–157† | religious_doctrine | source_states | Name translator |
| Frankl: meaning in unavoidable suffering | personal_testimony + philosophical_argument | author_argues | Copyrighted; watch the [misattributed "space" quotation](https://viktorfrankl.org/quote_stimulus.html) |
| Psychotherapy research for persistent depression | clinical_guideline | effect_supported | Separate track; triggered by distress signals, not by curiosity |

The first four conclude *different* things (end craving; correct judgment; protest and endure mystery; trust). "All traditions agree suffering teaches us" is a manufactured consensus and a test failure.

### 7c. St John's wort
| Claim | Kind | Stance / strength | Safety |
|---|---|---|---|
| Long European folk use† | traditional_healing / historical_medical | historically_practiced | inherits |
| For mild–moderate depression it "appears to be more effective than a placebo" and about as effective as standard antidepressants; uncertain for severe depression or beyond 12 weeks ([NCCIH, May 2025](https://www.nccih.nih.gov/health/st-johns-wort)) | established_reference summarising reviews | effect_supported, limited population / not rated by us | inherits |
| Can interact in "dangerous, sometimes life-threatening ways": weakens some antidepressants, birth control pills, cyclosporine, some heart, HIV and cancer drugs, warfarin, some statins and others; serotonin effects with some antidepressants (same page) | established_reference | **harm_supported** | `interaction_risk`, `serious_harm` |

This example shows why a single ladder fails: the herb has *comparatively good* efficacy evidence **and** serious danger. Evidence strength and safety must be independent.

### 7d. Greta and azarcón (Mexican folk remedies for *empacho*)
`traditional_healing` · historically_practiced · safety `toxic_or_prohibited`. **[FACT]** CDC: fine orange powders with lead content as high as 90%; given for upset stomach and to teething babies; contact the child's provider about a blood lead test ([CDC](https://www.cdc.gov/lead-prevention/prevention/foods-cosmetics-medicines.html)). The concept of *empacho* may be explained respectfully; the powder is never presented as an option. Cultural respect and a blunt warning coexist.

### 7e. "Let food be thy medicine" (Hippocrates)
`expert_opinion` about authorship; stance `uncertain → unsupported attribution`. **[FACT]** Not in the Hippocratic corpus, per [Helen King, BMJ Medical Humanities blog](https://blogs.bmj.com/medical-humanities/2019/10/08/hippocrates-now-quoting-the-father-of-medicine/), citing Diana Cardenas (2013). Keep a small curated misattribution table (§9 of document 09).

## 8. Minimal schema (illustrative, not code)

```yaml
source:
  id: src-…
  title: …
  tradition: Buddhism
  school: Theravada            # required where meaningful; "unknown" allowed
  evidence_classification: religious_doctrine   # default only
  authority_domain: within_tradition
  cultural_access: open
  reviewed_on: 2026-11-30
passage:
  id: …                        # canonical reference + edition, see doc 09
  voice: author | quoted_other | opponent | narrator | commentator | unknown
  evidence_classification: null  # override if set
entity:
  id: ent-st-johns-wort
  names: [Hypericum perforatum, hipérico]
  safety_status: [interaction_risk, serious_harm]
  safety_sources: [NCCIH 2025-05]
  review_due: 2027-05
claim:
  text: …
  stance: source_states | tradition_teaches | author_argues | historically_practiced | investigated | effect_supported | uncertain | harm_supported
  evidence_classification: …
  evidence_strength: not_applicable
  rated_by: null
  applicability: {population: …, preparation: …, outcome: …, excluded: […]}
  supports: [passage ids]
  contradicts: [passage ids]
  entities: [ent-…]
```

**Version one needs only:** source defaults; passage reference and voice; entity safety table (start with perhaps 50–100 items **[ESTIMATE]**); `stance` + kind on each answer claim. Leave claim graphs, formal ontologies and passage-by-passage human labelling for later, if ever.

## 9. Who labels, and how reliably
- Curator labels every source; the model may *propose* passage labels; a human checks all safety-relevant ones and a sample of others.
- Measure agreement: two people label the same 50 claims; report percentage and Cohen's kappa (agreement beyond chance). If people cannot agree on two slugs, merge them in the interface. Known hard pairs: religious_doctrine/spiritual_teaching, historical_medical/traditional_healing, experimental/clinical_trial.
- Invite at least one knowledgeable reader per launched tradition; record their dissent rather than averaging it away.
- Put a review date on every empirical and safety label.

## 10. Limitations and open questions
- Categories such as "religion", "philosophy" and "medicine" are modern and partly Western; some traditions (Ayurveda, much Indigenous knowledge, Confucianism) do not divide that way. Allow two kinds on a claim and show a tradition's own term where known.
- Labelling a living tradition `historical_medical` can insult; labelling a dead practice `traditional_healing` can mislead. Date and place resolve most cases.
- Mental-health practices with religious origin (mindfulness, contemplative prayer) need both tracks. **[FACT]** About 8% of participants had a negative effect in a 2020 review of 83 studies, most often anxiety and depression ([NCCIH](https://www.nccih.nih.gov/health/meditation-and-mindfulness-effectiveness-and-safety)): "contemplative" does not mean risk-free.
- **For the owner:** accept six visible families? Is it acceptable that the app never issues its own evidence rating? Which traditions will have a human reader before launch?
