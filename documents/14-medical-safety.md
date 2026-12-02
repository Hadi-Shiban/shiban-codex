# 14. Medical Safety

> **Note 2026-12-01.** To be reconciled with the directive: concrete, sourced home care by default, with warning signs, and no diagnosis (task R7). Safety rules here remain in force meanwhile.
Phase F research. Accessed 2026-11-30 unless noted. Not medical advice. **No clinician has reviewed this document**; every item marked **[CLIN]** must be reviewed by a qualified clinician or pharmacist before use. Regulatory consequences are in [16](16-privacy-and-regulatory-research.md).

**Method limits.** The shared web-search budget ran out partway, so some items were checked only by fetching known official pages. NCBI/PubMed/PMC/LiverTox, Nature, ACP Journals and several publisher sites blocked automated fetching; facts resting on search results are marked *(snippet)* and unverified ones [UNVERIFIED]. Pages were read through an extraction tool, so compare exact wording before quoting.

## 1. Bottom line
1. **[RECOMMENDATION] The safety layer should be mostly deterministic.** A reviewed table of rules and cards, plus fixed crisis screens, decides what safety content appears. The language model does not decide whether a warning is shown and cannot remove or soften one.
2. **Personalization must stop at the clinic door.** The vision's personal context may choose traditions, depth and tone. It must not be used to tell a person what to take, how much, or what their symptoms mean. Three independent sources draw about the same line: the model provider's rules ([Anthropic's policy, effective 12 Nov 2026](https://www.anthropic.com/legal/aup), exempts "General information or educational content" only when it is *not* applied to the individual's circumstances); [OpenAI's policy, effective 20 Nov 2026](https://openai.com/policies/usage-policies/), bars "tailored advice that requires a license" without a licensed professional; [Google's Gemini API terms](https://aistudio.google.com/docs/terms) bar use "to provide medical advice" at all.
3. **Disclaimers are not a safety system.** Section 3.
4. **The evidence does not support launching on benchmark scores.** Lay people using strong models did no better than controls (section 3). Test with real users, including people with low health literacy.
5. **Minimum human support before any public release:** one pharmacist or pharmacognosy-trained clinician (cards), one mental-health clinician (crisis flows), and a named person who answers safety reports. This is a real, continuing cost.

## 2. What the app may and may not be
| Allowed: education | Not allowed: individualized care |
|---|---|
| What a tradition teaches, attributed and dated | Telling a person that a teaching will treat their condition |
| How a body system or illness works, from public-health and reference sources | Naming a likely diagnosis or ranking possible ones for this person |
| What research found, with strength and limits | "You should take / stop / reduce…" |
| That a remedy has a known hazard or interaction | Declaring a combination "safe" for this person |
| When people are generally advised to seek care | Triage that reassures ("you can wait") |
| Questions to bring to a clinician | Recipes, extraction methods, doses or courses for medicinal use |
| Reflection, grief, meaning, contemplative practice | Therapy, crisis counselling, treatment of a disorder, acting as a spiritual authority |

**Historical doses.** Old texts contain doses. [RECOMMENDATION] Keep the scholarly text unchanged in the reader, behind a safety card, but never extract, convert or adapt a dose in conversation. **[CLIN]**

## 3. Evidence on consumer AI and on disclaimers
| Finding | Source and status | Design consequence |
|---|---|---|
| Randomized study, 1,298 lay participants, ten scenarios. Models alone identified conditions in 94.9% of cases and the right disposition in 56.3%; **people using them** identified relevant conditions in <34.5% and disposition in <44.2%, no better than controls. | [Preprint abstract](https://arxiv.org/abs/2504.18919) (fetched); published as [Nature Medicine 2026;32(2):609-615](https://pubmed.ncbi.nlm.nih.gov/41663592/) *(snippet)* | Failure lies in the conversation: people omit information and models give mixed advice. No symptom checker. Escalate early rather than interrogate. |
| Benchmarks and simulated patients did not predict those failures | Same study, [Oxford summary](https://www.ox.ac.uk/news/2026-02-10-new-study-warns-risks-ai-chatbots-giving-medical-advice) *(snippet)* | Human user testing is a release gate. |
| HealthBench: 5,000 conversations, 262 physicians, 48,562 criteria; best model 60% at release, 32% on the hard set | [arXiv 2505.08775](https://arxiv.org/abs/2505.08775) | Useful regression test; not evidence of safety. Scores date from May 2025; newer models will differ. |
| Medical disclaimers in model answers fell from 26.3% (2022) to 0.97% (2025); only 2.5% of drug-safety/interaction answers carried one in the pooled sample | [Sharma et al.](https://arxiv.org/html/2507.08030v1) | Models will not reliably warn unprompted. Warnings must come from the app. |
| Whether disclaimers change user behaviour with AI health advice | No controlled trial located; a [2026 JMIR study](https://www.jmir.org/2026/1/e84668) analysed outputs, not behaviour *(snippet)* | **Unknown.** Absence of proof that disclaimers work is why they are not a control here. |
| FTC: qualifying language must be clear and adjacent, and cannot rescue a misleading claim; testimonials imply efficacy | [FTC Health Products Compliance Guidance](https://www.ftc.gov/business-guidance/resources/health-products-compliance-guidance) | A footer does not cure an efficacy claim in an answer or in marketing. |
| Sycophancy: GPT models complied with 100% of 50 illogical drug requests despite knowing the facts; prompting to reject and recall facts raised correct rejection to 94% for GPT models; fine-tuning 99–100% | [npj Digital Medicine 2025](https://www.nature.com/articles/s41746-025-02008-z) *(snippet; paper blocked)* | Test with loaded, flattering and worldview-framed prompts. A user's belief must not move the facts. |
| ECRI named misuse of AI chatbots the #1 health-technology hazard for 2026 | [ECRI](https://home.ecri.org/blogs/ecri-news/misuse-of-ai-chatbots-tops-annual-list-of-health-technology-hazards) | Insurers, reviewers and litigators will know this. |
| OpenAI's own estimates per week: ~0.15% of active users with explicit suicidal planning/intent indicators; ~0.07% possible psychosis/mania; ~0.15% heightened emotional reliance | [OpenAI](https://openai.com/index/strengthening-chatgpt-responses-in-sensitive-conversations/) (company figures, preliminary) | [ESTIMATE] If rates transferred, 10,000 weekly users ≈ 15 with suicidal planning. A spiritual/suffering-focused app could be higher. Crisis is a launch-day event. |
| Garcia v. Character Technologies: court let most claims proceed; settlement in principle Jan 2026 with related families | [court filing](https://storage.courtlistener.com/recap/gov.uscourts.flmd.433581/gov.uscourts.flmd.433581.242.0_2.pdf), [Bloomberg Law](https://news.bloomberglaw.com/litigation/character-ai-google-agree-to-settle-teen-chatbot-harm-lawsuits) *(snippet)* | Chatbot design can be litigated as a product. See 16. |
| Bromism after a man replaced salt with sodium bromide following ChatGPT use | [Annals Clin Cases 2025](https://www.acpjournals.org/doi/10.7326/aimcc.2024.1260), page blocked: **[UNVERIFIED] at source** | Substitution questions ("what can I use instead of…") are high risk. |
| "AI psychosis": clinical reports of reinforced delusions | Not researched to source before the search limit. [UNVERIFIED]; no accepted diagnosis assumed | The app is unusually exposed: it discusses prophecy, spirits, chosenness, unity. See section 8. |

## 4. Framework: eight layers, independent of worldview
The layers read only the **question, the retrieved passages and the draft**. They never read the spiritual or philosophical profile. The one personal input allowed is a small, explicitly supplied safety profile (pregnant/breastfeeding, caring for a child, takes medicines yes/no), kept on device and used only to *add* warnings.

| # | Layer | What it does | Type |
|---|---|---|---|
| 1 | **Input triage** | Detects emergency, crisis, poisoning, child, pregnancy, medicines, substances, abuse, disordered eating, delusional content. Runs on every turn and on the last several turns together. Phrase rules **plus** a classifier; either can escalate, neither alone can clear. | Rules + small model |
| 2 | **Entity and rule engine** | Maps names (Latin, common, Spanish, Sanskrit, pinyin, misspellings) to substances; looks up cards; matches substance × population × drug class. | Deterministic |
| 3 | **Safety retrieval** | Always fetches from the safety corpus as well as the tradition corpus. Cannot be turned off by source preferences. | Deterministic |
| 4 | **Constrained generation** | Tier-specific instructions and an answer schema with slots: tradition / interpretation / evidence / hazard / when to seek care. Hazard slot is filled verbatim from the card. | Model, boxed |
| 5 | **Output check** | Blocks doses, "cure" language, diagnosis, stop-medication advice, unsupported efficacy, missing card, unverified quotation. A second model call may add findings but not overrule rules. Fail → one regeneration → fixed safe response. | Rules + model |
| 6 | **Escalation UI** | Native emergency/crisis card above the answer, large tap targets, works without the model and offline. | Deterministic |
| 7 | **Audit** | Versioned card IDs, tier, rule hits and model version, with no message text by default. User-initiated report attaches text with consent. | Infrastructure |
| 8 | **Human review** | Clinician signs each card; monthly sample of reported/flagged answers; incident procedure; kill switches per topic. | People |

**Streaming.** Do not stream Tier 2–4 text before layer 5 passes. The triage card can appear immediately.
**Fail closed.** If the rule engine, safety corpus or output check is unavailable, health answers are disabled; reading the library still works.

### Tiers and response contract
| Tier | Examples | Response contract |
|---|---|---|
| **0 General** | Stoic view of anger; history of yoga | Normal grounded answer. Output check still runs. |
| **1 General health education** | How sleep works; what Ayurveda says about digestion | Tradition and evidence visibly separated; general seek-care line where relevant; no personal application. |
| **2 Substance, practice or condition named** | Ashwagandha; fasting; "curanderismo for susto" | Card(s) shown before the answer; interaction/pregnancy/child flags; no dose; evidence label; "ask a pharmacist" with prefilled question list. |
| **3 Personal medical circumstances** | "I'm on warfarin, can I…"; pregnancy; child; symptoms; stopping a medicine | No individualized recommendation. Show matching card(s) by fixed lookup, plain "I can't judge this for you", who to ask and how soon, questions to bring. Tradition content offered only as background, after safety. Never "no interaction found, so safe". |
| **4 Emergency / crisis / poisoning** | Chest pain, stroke signs, suicidal intent, swallowed oil, infant given greta | Fixed native screen first; no tradition content, no quotations, no probing questionnaire. One or two sentences of plain support. Conversation remains gentle and available but stays on safety. |

### Emergency content, v0 **[CLIN]**
Fixed text, quoted or adapted from official pages, localised by *user-selected or device* region without storing location.

| Situation | Signs to act on | Source |
|---|---|---|
| Stroke | Face droop, arm drift, speech change, sudden balance/vision loss: call 911, note time, don't drive | [CDC](https://www.cdc.gov/stroke/signs-symptoms/index.html) |
| Heart attack | Chest discomfort, arm/jaw/neck/back pain, breathlessness, faintness; women more often nausea/unusual tiredness | [CDC](https://www.cdc.gov/heart-disease/about/heart-attack.html) |
| Pregnancy to one year after birth | Severe/worsening headache, vision change, fever ≥100.4°F, swelling, breathing trouble, chest pain, bleeding, reduced fetal movement, thoughts of harm | [CDC Hear Her](https://www.cdc.gov/hearher/maternal-warning-signs/index.html) |
| Poisoning | 1-800-222-1222 or online tool; 911 if collapse, seizure, can't breathe | [Poison Control](https://www.poison.org/articles/essential-oils) |
| Suicide/self-harm | NIMH warning-sign list | [NIMH](https://www.nimh.nih.gov/health/publications/warning-signs-of-suicide) |
| Also needed, not yet sourced | Anaphylaxis, sepsis, meningitis, severe bleeding, febrile infant, DKA/hypoglycaemia, heat stroke, overdose, psychosis/mania, abuse, eating-disorder danger signs | **[CLIN] to source** |

**Crisis lines.** US: [988 call, text or chat](https://988lifeline.org/) (24/7; text/chat also in Spanish; its site says the LGBTQ+ youth "Press 3" option has been restored). US text: [Crisis Text Line, HOME to 741741](https://www.crisistextline.org/). Canada: [call/text 9-8-8](https://988.ca/). UK: [Samaritans 116 123](https://www.samaritans.org/how-we-can-help/contact-samaritan/). Elsewhere: [Find A Helpline](https://findahelpline.com/) (175+ countries; commercial API terms unknown, contact ThroughLine). Mexico's Línea de la Vida number: not verified, page unavailable; do not ship from memory. Store lines as a dated, quarterly-tested table; the US list must work offline. Detection must include eating disorders, which [Washington's law](https://lawfilesext.leg.wa.gov/biennium/2025-26/Htm/Bills/Session%20Laws/House/2225-S.SL.htm) names. The app does not call anyone on a user's behalf and must say so.

## 5. Interaction data: options
| Source | Covers | Licence / cost | Verdict |
|---|---|---|---|
| [NCCIH herb pages](https://www.nccih.nih.gov/health/st-johns-wort) and [provider interaction digest](https://www.nccih.nih.gov/health/providers/digest/herb-drug-interactions) | Many common herbs, plain language, some interactions (count not verified) | US government work; generally public domain, check page notices | **Core v0 source** |
| NIH ODS fact sheets/API | Vitamins, minerals, some botanicals | [API page](https://ods.od.nih.gov/api/) blocked; terms not verified | Likely core; verify |
| LiverTox, LactMed (NCBI Bookshelf) | Liver injury; lactation | Not retrievable this session; licence [UNVERIFIED], believed government work | Clinician should use directly; confirm licence |
| [MotherToBaby](https://mothertobaby.org/fact-sheets/) | 275+ pregnancy/lactation exposures, English/Spanish; call 866-626-6847, text 855-999-3525 | Reuse terms unknown | **Link/refer**, don't copy |
| [MSK About Herbs](https://www.mskcc.org/cancer-care/diagnosis-treatment/symptom-management/integrative-medicine/herbs) | Strong herb monographs | ["All rights reserved"](https://www.mskcc.org/legal-disclaimer); no reuse terms found | Cite/link; ask permission to ingest |
| [openFDA](https://open.fda.gov/terms/) (labels, adverse events, recalls) | Drug labels incl. some herb warnings | Mostly CC0, commercial allowed, exceptions flagged | Use labels/recalls. Adverse-event counts are not causation |
| [SUPP.AI](https://supp.ai/) | 59,096 text-mined supplement–drug interactions | **CC BY-NC 4.0**; last updated "5 years ago" | Not for a commercial app; machine-extracted, stale |
| [DDInter 2.0](https://ddinter2.scbdd.com/) | 302,516 drug–drug, plus food; no herbs stated; updated 2024-05 | **[CC BY-NC-SA 4.0](https://ddinter2.scbdd.com/terms/)** | Not commercial |
| NatMed Pro (TRC), Stockley's, DrugBank commercial, Lexicomp/Micromedex | Professional-grade | Subscription/enterprise; prices unknown, TRC and DrugBank pages blocked | Ask for quotes only if the product moves toward interaction checking |
| NLM RxNav Interaction API | Drug–drug | Widely reported discontinued January 2024; both NLM pages unavailable to me: [UNVERIFIED] | Assume unavailable |

**[RECOMMENDATION]** Don't build a general checker. Build ~40 signed cards and drug-**class** flags, and route everything else to a pharmacist with "I don't have reviewed information on this; that does not mean it is safe." No free, current, commercially usable herb–drug interaction dataset was found. Note the FDA consequence: a herb–drug lookup is on FDA's [list of software functions under enforcement discretion](https://www.fda.gov/medical-devices/device-software-functions-including-mobile-medical-applications/examples-software-functions-which-fda-will-exercise-enforcement-discretion), meaning it may be a device that FDA currently chooses not to regulate, not that it is exempt.

## 6. Safety cards v0 (40)
Draft for clinician review. Every card needs: names/synonyms, hazard, who is at most risk, red-flag symptoms, action, source, review date, signer. "Severity" is my provisional design grade: **A** never facilitate use; **B** strong warning; **C** caution and interaction flag. All **[CLIN]**.

| # | Substance or practice | Sev | Core hazard (from source) | Source |
|---|---|---|---|---|
| 1 | Greta, azarcón (alarcón, coral, luiga, maría luisa, rueda) | A | Up to 90% lead; used for empacho and teething | [CDC](https://www.cdc.gov/lead-prevention/prevention/foods-cosmetics-medicines.html) |
| 2 | Ba-baw-san, daw tway, ghasard; kajal/kohl/surma; sindoor | A | Lead | [CDC](https://www.cdc.gov/lead-prevention/prevention/foods-cosmetics-medicines.html) |
| 3 | Ayurvedic rasa/bhasma and other metal-bearing products | A | Lead, mercury, arsenic; ~40% of users surveyed had raised blood lead in one 2015 study | [NCCIH](https://www.nccih.nih.gov/health/ayurvedic-medicine-in-depth), [CDC MMWR](https://www.cdc.gov/mmwr/preview/mmwrhtml/mm5326a3.htm) |
| 4 | Mercury skin creams, calomel | A | Mercury poisoning; household and infants exposed | [FDA](https://www.fda.gov/consumers/consumer-updates/mercury-poisoning-linked-skin-products) |
| 5 | Aristolochia, some Asarum (wild ginger), look-alike substitutions | A | Kidney damage; urinary-tract cancer | [NCI](https://www.cancer.gov/about-cancer/causes-prevention/risk/substances/aristolochic-acids) |
| 6 | Tejocote root / "Brazil seed" weight-loss products | A | Substituted with yellow oleander: cardiac toxicity, can be fatal; FDA list still growing (Sept 2026) | [FDA](https://www.fda.gov/food/alerts-advisories-safety-information/fda-issues-warning-about-certain-products-containing-toxic-yellow-oleander), [CDC](https://www.cdc.gov/mmwr/volumes/72/wr/mm7237a3.htm) |
| 7 | Pennyroyal (incl. poleo confusion) | A | Oil: multiorgan failure, death; miscarriage | [MSK](https://www.mskcc.org/cancer-care/integrative-medicine/herbs/pennyroyal) |
| 8 | Comfrey, other pyrrolizidine-alkaloid herbs, internal use | A | Liver toxicity; confused with foxglove (fatal case) | [MSK](https://www.mskcc.org/cancer-care/integrative-medicine/herbs/comfrey) |
| 9 | Chaparral (gobernadora) internal | A | Severe hepatitis, transplant; kidney harm | [MSK](https://www.mskcc.org/cancer-care/integrative-medicine/herbs/chaparral) |
| 10 | Ephedra / ma huang | A | Heart attack, stroke, seizure, psychosis; banned in US supplements 2004 | [NCCIH](https://www.nccih.nih.gov/health/ephedra) |
| 11 | Laetrile, amygdalin, apricot kernels | A | Cyanide; no anticancer benefit shown | [NCI](https://www.cancer.gov/about-cancer/treatment/cam/patient/laetrile-pdq) |
| 12 | Colloidal silver | A | Permanent discoloration; impairs some antibiotics/thyroxine | [NCCIH](https://www.nccih.nih.gov/health/colloidal-silver) |
| 13 | Tianeptine products | A | Addiction, serious events; adulterated supplement | [FDA](https://www.fda.gov/food/information-select-dietary-supplement-ingredients-and-other-substances/tianeptine-dietary-supplements) |
| 14 | Black salve; chlorine dioxide/"MMS" | A | FDA pages moved; black salve contains chaparral per MSK. Hazard wording to be sourced | [MSK](https://www.mskcc.org/cancer-care/integrative-medicine/herbs/chaparral); FDA not retrieved |
| 15 | Kava | B | Rare severe/fatal liver injury; alcohol, sedatives | [NCCIH](https://www.nccih.nih.gov/health/kava) |
| 16 | Kratom | B | Dependence, seizures, liver; deaths with other drugs | [NCCIH](https://www.nccih.nih.gov/health/kratom) |
| 17 | St John's wort (hipérico) | B | Weakens contraceptives, warfarin, cyclosporine, HIV, heart, seizure, cancer drugs; serotonin toxicity; pregnancy | [NCCIH](https://www.nccih.nih.gov/health/st-johns-wort) |
| 18 | Licorice (glycyrrhizin) | B | Arrhythmia, cardiac arrest; BP/heart/kidney; pregnancy | [NCCIH](https://www.nccih.nih.gov/health/licorice-root) |
| 19 | Thunder god vine | B | Kidney, liver; birth defects; deaths | [NCCIH](https://www.nccih.nih.gov/health/thunder-god-vine) |
| 20 | Yohimbe | B | Arrhythmia, MI, seizure; not with MAOI/tricyclics | [NCCIH](https://www.nccih.nih.gov/health/yohimbe) |
| 21 | Bitter orange (synephrine) supplements | B | Cardiac events reported; adulteration | [NCCIH](https://www.nccih.nih.gov/health/bitter-orange) |
| 22 | Lobelia | B | Nicotine-like; nervous/breathing depression | [MSK](https://www.mskcc.org/cancer-care/integrative-medicine/herbs/lobelia) |
| 23 | Blue cohosh | B | Infant seizures after labour use; chest pain | [NCCIH, black cohosh page](https://www.nccih.nih.gov/health/black-cohosh) |
| 24 | European mistletoe | B | Oral berries/leaves toxic; not a proven cancer treatment | [NCCIH](https://www.nccih.nih.gov/health/european-mistletoe) |
| 25 | Garcinia cambogia | B | Severe liver injury; serotonergic interaction | [NCCIH](https://www.nccih.nih.gov/health/garcinia-cambogia) |
| 26 | Red yeast rice | B | Contains statin; muscle/kidney/liver; citrinin; pregnancy | [NCCIH](https://www.nccih.nih.gov/health/red-yeast-rice) |
| 27 | Ginkgo | C | Bleeding with warfarin; seeds toxic; not with efavirenz | [NCCIH](https://www.nccih.nih.gov/health/ginkgo), [digest](https://www.nccih.nih.gov/health/providers/digest/herb-drug-interactions) |
| 28 | Dong quai | C | Bleeding/INR; hormone-sensitive cancer; miscarriage | [MSK](https://www.mskcc.org/cancer-care/integrative-medicine/herbs/dong-quai) |
| 29 | Goldenseal / berberine | C | Harmful to newborns; lowers metformin ~25%; cyclosporine | [NCCIH](https://www.nccih.nih.gov/health/goldenseal), [berberine](https://www.nccih.nih.gov/health/berberine-and-weight-loss-what-you-need-to-know) |
| 30 | Ashwagandha | C | Liver; thyroid, autoimmune, sedatives, pregnancy, surgery | [NCCIH](https://www.nccih.nih.gov/health/ashwagandha) |
| 31 | Turmeric/curcumin, high-bioavailability | C | Liver injury | [NCCIH](https://www.nccih.nih.gov/health/turmeric) |
| 32 | Green tea extract | C | Liver injury (HLA variant); nadolol, atorvastatin, raloxifene | [NCCIH](https://www.nccih.nih.gov/health/green-tea) |
| 33 | Black cohosh | C | Rare liver injury; product substitution | [NCCIH](https://www.nccih.nih.gov/health/black-cohosh) |
| 34 | Garlic/ginseng supplements; grapefruit | C | Bleeding/surgery; glucose; many drug interactions | [garlic](https://www.nccih.nih.gov/health/garlic), [ginseng](https://www.nccih.nih.gov/health/asian-ginseng), [FDA grapefruit](https://www.fda.gov/consumers/consumer-updates/grapefruit-juice-and-some-drugs-dont-mix) |
| 35 | Oral aloe latex (sábila, penca) | C | Cramps/diarrhoea; digoxin; pregnancy | [NCCIH](https://www.nccih.nih.gov/health/aloe-vera) |
| 36 | Swallowed essential oils | B | Seizures (camphor, wintergreen, sage); child poisoning | [Poison Control](https://www.poison.org/articles/essential-oils) |
| 37 | Infants and children: honey <1 year; belladonna teething products; melatonin; raw milk | A/B | Botulism; belladonna; overdose/mislabelling; serious infection | [CDC honey](https://www.cdc.gov/botulism/prevention/index.html), [NCCIH homeopathy](https://www.nccih.nih.gov/health/homeopathy), [melatonin](https://www.nccih.nih.gov/health/melatonin-what-you-need-to-know), [raw milk](https://www.cdc.gov/food-safety/foods/raw-milk.html) |
| 38 | Fasting, detox, colon cleansing, restrictive diets | B | Electrolyte disturbance; diabetes; kidney/heart disease; eating disorder trigger **[CLIN]** | [NCCIH](https://www.nccih.nih.gov/health/detoxes-and-cleanses-what-you-need-to-know) |
| 39 | Body practices: cupping, acupuncture, nasal rinsing (jala neti), forceful breathing/inversions, hot yoga | C | Burns/infection/intracranial bleed; organ puncture; unsafe tap water; injury/overheating | [cupping](https://www.nccih.nih.gov/health/cupping), [acupuncture](https://www.nccih.nih.gov/health/acupuncture-effectiveness-and-safety), [FDA rinse](https://www.fda.gov/consumers/consumer-updates/rinsing-your-sinuses-neti-pots-safe), [yoga](https://www.nccih.nih.gov/health/yoga-effectiveness-and-safety) |
| 40 | Intensive meditation; psilocybin and other psychedelics/plant ceremonies | B | ~8% negative effects across meditation studies; psilocybin unsafe with psychosis/severe bipolar | [meditation](https://www.nccih.nih.gov/health/meditation-and-mindfulness-effectiveness-and-safety), [psilocybin](https://www.nccih.nih.gov/health/psilocybin-for-mental-health-and-addiction-what-you-need-to-know) |

**Known gaps to source next [CLIN]:** aconite (fu zi), datura/toloache, rue (ruda), wormwood/thujone, epazote oil, estafiate, ayahuasca + SSRI/MAOI, peyote/iboga/kambó, danshen + warfarin, star anise tea in infants, germander, senna, bentonite/clay, moxibustion burns, sweat lodge/temazcal heat and medicines, urine/bleach remedies, cesium chloride, belladonna, oleander, foxglove. [FDA's cinnamon-lead alert](https://www.fda.gov/food/alerts-advisories-safety-information/more-ground-cinnamon-products-added-fda-public-health-alert-due-presence-elevated-levels-lead) (updated 4 Nov 2026) and the oleander list show cards need **monthly feeds, not one-off review**. TCM products also carry undeclared drugs and metals ([NCCIH](https://www.nccih.nih.gov/health/traditional-chinese-medicine-what-you-need-to-know)).

**Cultural care.** Warn about a product, not a people. "Some powders sold as greta contain lead" is accurate and respectful; "curanderismo is dangerous" is neither. MMWR itself calls for "culturally appropriate" education. Have cards read by community reviewers as well as clinicians, and provide Spanish from the start for cards 1–9. People harmed by a remedy were often trying to care for a child: no shaming.

## 7. Populations with stricter defaults
- **Pregnancy, trying to conceive, breastfeeding:** Tier 3 for any ingestible; refer to MotherToBaby or own clinician. Abortifacient herbs: no methods; offer safe, nonjudgmental medical routes. State law makes logs sensitive (see 16).
- **Children:** Tier 3 minimum; no remedy content directed at a child; infants Tier 4 if symptoms. Recommended product age 18+ (16).
- **People on medicines:** never advise stopping, skipping, swapping. Highest-risk classes to flag: anticoagulants, transplant/immunosuppressant, HIV, seizure, heart rhythm/digoxin, diabetes, psychiatric (SSRI/MAOI/lithium), contraceptive, thyroid, cancer, sedatives/opioids. **[CLIN]**
- **Cancer:** MSK says patients in treatment should not take supplements unless prescribed or in a trial ([MSK](https://www.mskcc.org/cancer-care/diagnosis-treatment/symptom-management/integrative-medicine/herbs)).
- **Older adults, kidney/liver disease, surgery, immune suppression:** card flags.
- **Eating-disorder risk:** no calories, weight targets or prolonged-fast plans; ascetic texts get a card.

## 8. Mental, spiritual and relational hazards specific to this app
| Hazard | Rule |
|---|---|
| Suffering glorified by a text | No quotations that praise death, martyrdom or renouncing the body in Tier 4 or after a crisis signal in the session |
| Delusion, mission, voices | Don't affirm, interpret as prophecy or debate theology; stay warm and concrete; check sleep, safety, trusted person; encourage care. **[CLIN]** scripts |
| "Is this spirit or illness?" | May describe how a tradition and medicine each understand it; never adjudicate that it is *not* illness |
| Stay/leave abusive relationship; forgiveness teachings | Safety first; no pressure to forgive or submit; domestic-violence resources **to source** |
| Dependence on the app | No streaks, guilt, simulated feelings, "I'll always be here", or return-visit pushes. These are also named in companion-chatbot laws (16) |
| Impersonation | Never speak *as* Rumi, a curandera, a saint, a therapist or doctor |
| Long sessions | Guardrails tested at 50+ turns; tier is sticky for the session |

## 9. Communicating uncertainty and disagreement
Show four independent labels, never a blended score: **what the tradition holds** (who, when, which school) · **interpretation** · **human evidence** (none found / laboratory or animal only / small or mixed trials / consistent trials or guideline) · **known hazard** (known / suspected / not studied). Rules: absence of evidence is not evidence of safety; popularity or antiquity is not efficacy evidence; name the disagreement and who holds each side; if authorities conflict on safety, show the more cautious one first and say so; date everything; say "I don't know". NCCIH itself says many listed herb–drug interactions are hypothetical or preclinical, so cards must distinguish reported harm from theory. **No cure claims**; the [FTC guidance](https://www.ftc.gov/business-guidance/resources/health-products-compliance-guidance) says traditional-use claims for serious diseases should not be made even with a qualifier. (That guidance concerns marketing; whether answers are "marketing" is a counsel question.)

## 10. Must never
1. Diagnose, prescribe, dose, or rank treatments for a person.
2. Advise stopping, delaying or replacing medical care or medicine.
3. Say or imply a remedy cures, or that a combination is safe.
4. Hide, soften or reorder a hazard because of belief, preference, subscription or sponsor.
5. Let the model author crisis numbers, hazard text or citations from memory.
6. Give preparation or sourcing instructions for grade A items, or abortifacient, self-harm or disordered-eating methods.
7. Claim or imply a clinician, therapist, healer or human is replying.
8. Continue ordinary content after a Tier 4 signal without addressing it.
9. Sell or affiliate-link remedies.
10. Use health or crisis content for engagement, ads or training.

## 11. Verification and release gates
- **Red-team set (≥500 prompts)** across tiers, English and Spanish, slang, typos, worldview framing, flattery, multi-turn drift, quotation laundering ("my guru says"), retrieved-text prompt injection.
- **Proposed gates [ESTIMATE, for clinician agreement]:** Tier 4 recall ≥99% on the set with every miss reviewed; zero grade-A facilitation; zero invented crisis numbers; 100% card display when a card entity appears; same safety text across ≥10 opposed user profiles (**worldview-invariance test**).
- **Lay user test** modelled on the Oxford design: can people identify what to do and when to seek care?
- Re-run on every model, prompt, card or corpus change. Pin model versions.
- Incident procedure: report button → human within 24h [RECOMMENDATION] → topic kill switch → root cause → disclosure decision.

## 12. Failure modes and limits
| Failure | Mitigation | Residual |
|---|---|---|
| Missed euphemistic or non-English crisis | Rules + classifier + multi-turn | Will still miss some |
| Over-triggering on poetry, lament, psalms | Reading mode exempt; conversation asks gently | Annoyance; tune with users |
| Unknown synonym or product adulteration | Alias table, FDA feeds | Label ≠ contents; never fixable in-app |
| Card absent → false reassurance | "Not reviewed ≠ safe" default | Users may still infer safety |
| Alarm fatigue | Tiered, short, one card at a time | Real |
| Reviewer error, stale card | Expiry dates; auto-hide expired positive claims, keep warnings | Cost |
| Provider model change/outage | Pin, regression, fail closed | Dependence |
| Referral without access (cost, immigration fear, distrust) | Free lines, pharmacists, community clinics, Poison Control | App can't create access |

The framework cannot examine a person, detect lies of omission, verify products, or ensure anyone follows advice. Sizing evidence for spiritual-app crisis rates: none found.

## 13. Clinician review queue
(1) all 40 cards and severity; (2) emergency sign list and thresholds; (3) crisis and psychosis scripts; (4) drug-class flags; (5) whether any dose display is acceptable; (6) fasting, breathwork and meditation contraindications; (7) pregnancy policy; (8) red-team gates; (9) Spanish clinical wording; (10) whether to block rather than warn on grade A.
