# 17. Product Experience and MVP

> **Note 2026-12-01.** Onboarding is extended in `expanded/01-individual/guided-onboarding.md`. Default discovery is one optional link (owner). MVP choices here are research, not decisions.

Accessed 2026-11-30 unless noted. Research and illustrative sketches only; no UI code. Labels as in doc 10: **[FACT]**, **[SNIPPET]** (search result only), **[ESTIMATE]**, **[INTERPRETATION]**, **[RECOMMENDATION]**, **[UNVERIFIED]**. Sources and rights: docs 05–07; evidence labels: 08–09; stack and cost: 11–13; safety and regulation: 14, 16; memory: 10.

## 1. Short answer

- **Smallest meaningful app:** a person asks a real question and gets a short answer built from a few real passages they can open and read in place, with a clear label for what kind of knowledge each is, and an honest "my library has nothing on this".
- **Four surfaces:** onboarding, chat, library, profile. Two tabs (Ask, Library); profile behind one icon; onboarding is skippable and revisitable.
- **Recommended path:** staged **MVP D (small integrated)**, built as **A first (philosophical/spiritual library)**, then one narrow wellbeing module only after safety gates pass. A and D tie in our scoring, and weights decide it, so the owner's priorities should break the tie (section 8).
- **Largest unknown is demand, not technology.** Validate with people and a hand-made prototype before building.

## 2. Four surfaces

| Surface | Job | Deliberately absent |
|---|---|---|
| **Onboarding** | Build a first shelf in about 2–3 minutes, or none at all | Type, score, archetype, label |
| **Ask (chat)** | Cited answer, read in context, continue or save | Streaks, feed, persona with a human name |
| **Library** | Browse ~30–60 works by tradition, theme, kind; see rights and edition | Star ratings, "top gurus" |
| **Profile** | "What I told you": editable sentences, switches, export, erase | Analytics about the user |

```
        ┌──────────────┐ skip
 open → │  Welcome     │──────────────────────┐
        └──────┬───────┘                      ▼
          questions (any exit)  ───────►  [ Ask ] ◄──► [ Library ] ► Reader
                                             │  ▲            ▲
                                    citation ┘  └── profile ─┘ (icon, both tabs)
```

## 3. Onboarding research

**Length.** [Adapty's 2026 report](https://adapty.io/state-of-onboarding/report/): median completion 89.7% at 1–5 screens vs 62.8% at 21+; Health & Fitness median 12 screens, 65.1% completion. Long quiz flows also earn more per open, which Adapty calls "not causal". Vendor data. **[FACT as reported]** [Mobbin](https://mobbin.com/blog/the-long-onboarding-a-study-of-1-460-flows) finds a median of 32.5 screens in 84 health/fitness flows, but says nothing about performance. Commercial quizzes are long partly to raise commitment before a paywall. **[INTERPRETATION]** We should not borrow that mechanism.
A [meta-analysis of mobile surveys](https://dx.doi.org/10.5334/bar.f) links shorter, simpler, mobile-optimized designs with fewer break-offs **[SNIPPET]**.

**Conversational format.** [Kim et al. 2019](https://soominkim.github.io/project/CHI2019_KIM_Comparing.pdf): chatbot surveys gave more differentiated answers than web forms. A [field experiment with teachers](https://docs.iza.org/dp15597.pdf) found 48% vs 29% completion **[both SNIPPET]**. Not universal: a [2020 study](https://arxiv.org/pdf/2003.02537) found a formal chatbot did worse on one measure. Use scripted conversation (fixed wording), not free LLM interviewing: it is predictable, testable, translatable and cannot probe into sensitive areas.

**Value of asking.** [NN/g](https://www.nngroup.com/articles/mobile-app-onboarding/): avoid onboarding where possible; content customization is the more defensible kind; be brief, explain why, easy skip.

**Choice architecture [RECOMMENDATION].** No preselected answers; "skip" same size as answers; "several" and "my own words" always available; randomized order where no natural order exists (alphabetical for traditions, never by popularity); no "Other"; religion not asked first; consent separate from the question. Default, when the user skips everything, is a broad shelf, not an assumed Western or secular one.

**Scenario versus label.** Labels are poor guides to belief: [Pew](https://www.pewresearch.org/religion/2023/12/07/measuring-spirituality/) finds "spiritual but not religious" people share many beliefs with religious people **[SNIPPET]**, and practice often exists without a label (doc 10 §6). Scenarios ("what would you reach for?") elicit *format and approach* well. They are poor at eliciting *belief*, and reading belief from them would be inference. So: scenarios change form, stated relationships change traditions. No scenario answer may set a tradition.

**No "you are X".** Personality feedback is persuasive even when vague (the Barnum effect), and type instruments are criticized for instability on retest ([overview, Frontiers](https://www.frontiersin.org/journals/psychology/articles/10.3389/fpsyg.2023.1097068/pdf) **[SNIPPET]**; defenders disagree). End with "Here is a first shelf, from what you told us. Change anything."

**Stereotyping.** No tradition implies another (ancestry → religion, yoga → Hindu, Mexican → Catholic or curanderismo). Nations named individually where authorized; no "Native American" bucket. No flags, skin tones, costumes, or sacred figures as answer art. No question uses country, name or language to guess.

### 3.1 Draft question flow (original wording)

Frame: choosing what to leave on a reading table. Mechanic only: branching questions with consequences. Every screen has **Skip**, **Back**, and **Ask something now**. Core path = N1–N4, N15–N17 (7 screens, about 2 minutes **[ESTIMATE]**). Everything else is offered, not queued.

| # | Question (tap several unless noted) | Branch | Changes | Never changes |
|---|---|---|---|---|
| N0 | **"A library of many voices. Want help setting out a first shelf, or go straight in?"** Help me · Ask something · Look around | Ask → chat with empty profile | Nothing | – |
| N1 | **"What would you like more of just now?"** Calm · understanding · company in a hard time · better habits · meaning · curiosity · my own words | "hard time" → one line: "If you might be in danger or need a person now, here is help" then continue | Opening suggestions; 90-day goal | Not a health record |
| N2 | **"A friend lies awake, mind racing. What would you set beside the bed?"** A story · a short practice · what researchers found · a verse or prayer · a good question · a mix | – | *Form* of passage first | No belief inferred |
| N3 | **"Two wise books disagree. How should we show that?"** Side by side · start with the strongest research · start with the one closest to me · explain why they differ | "closest to me" → offers N6 | Layout and order | Conflicts still shown; warnings |
| N4 | **"How far in should we go?"** A few lines · a page · the deep end | – | Length, depth | Facts |
| N5 | *Gate:* **"There's an optional part about belief and belonging. Skipping costs nothing."** Continue · not now · don't ask again | Only Continue → N6–N11 | Whether asked | – |
| N6 | **"Which of these would you say about yourself?"** I practise something · I grew up with something · I'm learning · I've left something · several at once · none · rather say it myself | none → N10; left → N8; several → N9; others → N7 | Branch only | No label |
| N7 | **"Name any traditions you'd like near, and what each is to you."** Search; for each: practise · roots · learning · drawn to parts | Any number, including none | Source order | Others stay available |
| N8 | *(left)* **"When that tradition comes up, what's kind?"** Treat it like any other · only when I ask · include critical voices · leave it out where possible | Optional name | Display rule | Accuracy; safety |
| N9 | *(several)* **"How should they sit together?"** Each on its own · in conversation · depends, ask me | – | Layout | No blending |
| N10 | *(none)* **"What's welcome on your table?"** Philosophy · psychology and science · nature and literature · religious texts as literature · nothing religious unless I ask | – | Source order | – |
| N11 | **"Any family, cultural or ancestral knowledge you'd like honoured?"** Free text; private to this phone. "We won't guess beliefs from this." Some communities' knowledge is not ours to share | – | Suggestions, if authorized source exists | No belief/ethnic inference |
| N12 | **"Writers or books you return to?"** Free text → shows *in library · not in library* honestly | Not held → "we can't quote it" | Ordering; request list | No imitation of an author |
| N13 | *Gate:* **"Interested in wellbeing topics, such as sleep, stress, food, movement?"** Yes · no. "Education, not diagnosis or treatment." | Yes → N14 | Topics | Safety always on |
| N14 | **"Where would you like to start reading?"** What studies show · traditional systems · both, clearly marked; and optional "how well do you know them?" new · some · well; optional diet limits (free text, device only) | – | Order, glossary; recipes skipped | Labels; warnings; no dosage |
| N15 | **"How should the app sound?"** Plain · warm · scholarly; language; text size (live preview); listen instead | – | Style, accessibility | Content |
| N16 | **"What may we remember?"** Nothing · these preferences · also traditions · ask each time; plus AI-provider consent in plain words | – | Memory (doc 10) | Function |
| N17 | **"Your first shelf"**: 4–6 works, each "because you said…", each removable; "Widen the shelf" | → Ask | Nothing until accepted | No type or score |

18 nodes including welcome and summary; typical path 8–11. **Pass tests:** choosing "left" plus a tradition never shows its devotional text unasked; skip-all produces a usable app; every answer's effect can be explained in one line; a screen-reader user finishes in comparable steps.

## 4. Chat and reading

**Anatomy of an answer**
```
Reading: across the library ▾
You: How do I stop resenting my brother?

Two short openings, then passages.

 ┌ TRADITION TEACHES ───────────────────────┐
 │ “……exact stored words……”                 │  quote = quotation marks + serif
 │ Work · author/translator · section · year│
 │ ✓ matches our copy   [Read in place]     │
 └──────────────────────────────────────────┘
 ┌ STUDY FOUND  · limited evidence ─────────┐
 │ In our words: ……                         │  paraphrase = no quotation marks
 │ Who was studied · size · year [Read]     │
 └──────────────────────────────────────────┘
 Where they differ: A counsels… B warns…
 Linking these is the app's reading, not either source's.

 Why these sources?   Another way   Save
```

**Knowledge-kind labels** (text plus shape, never colour alone; final taxonomy in 09): *Tradition teaches · Commentary/interpretation · Reported experience · Study found (with strength) · Established medical knowledge · App's synthesis*. No study of knowledge-*kind* labels was found; related work is mixed: [color cues](https://arxiv.org/html/2412.15584v2) for uncertainty had little effect on reliance and were disliked in one study (another, seen only as a snippet, found highlighting helped people spot errors), while verification cues on quotations [raised source-checking in a 26-person study](https://ualresearchonline.arts.ac.uk/id/eprint/27565/1/3772363.3798491.pdf) **[SNIPPET]**. Labels are therefore a hypothesis to test for comprehension.

**Citations must be earned.** [Ding et al., AAAI 2025](https://arxiv.org/abs/2501.01303): trust rose with citations *even when random*, and fell when people checked. **[FACT]** A [seven-country experiment](https://arxiv.org/html/2504.06435v1) found incorrect links also raise trust **[SNIPPET]**, and few people click. So: (1) the decisive words appear in the answer without a tap; (2) the check mark appears only after exact match with stored text, and says "matches our copy", not "true"; (3) no citation when support fails, and the sentence is removed; (4) the meaning check (does this passage support this claim?) is separate from the string check. Apple also lists ["inaccurate or misleading quotations of religious texts"](https://developer.apple.com/app-store/review/guidelines/) as objectionable (1.1.5), so misquotation is an App Store risk too.

**Passage in context:** full-screen reader; passage marked; preceding and following paragraphs; edition, translator, rights, known translation disputes; other translations if licensed; "ask about this". Copyright limits decide how much context can be shown (07).

**Disagreement** gets its own labelled block and is never averaged. Show differences within a tradition as well as between. Equal space does not mean equal evidence: for empirical claims the block states which has stronger support.

**Safety** (rules in 14): fixed position directly under the question, before any content; icon + words; not collapsible on first view; same in all modes and profiles; names the interaction or red flag, action, and source; no dosage. Emergency: stop the library answer, give help first. Apple 1.4.1 says medical apps should remind users to check with a doctor, and reviews inaccurate-data risk more closely.

**Failure states:** "I looked in 42 works and found nothing that answers this. Nearest passages: … I won't guess." Also offline library, provider outage, unverifiable quote, over-long question.

**Voice of the app:** librarian, not guru, friend or deity. Peer-style roles showed more deference to user positions in simulations (doc 10 §5). No first-person faith claims, blessings or speaking "as" a founder or author.

## 5. Accessibility and language

| Need | Requirement **[RECOMMENDATION]** | Basis |
|---|---|---|
| Standard | WCAG 2.2 AA adapted to native | [Nine added criteria](https://www.w3.org/WAI/standards-guidelines/wcag/new-in-22/): target ≥24×24 px (AA), alternatives to dragging, no redundant entry, accessible sign-in |
| Targets | ≥44×44 pt | Apple's usual guidance; HIG page could not be read **[UNVERIFIED]** |
| Text | Reflows at ≥200% and accessibility sizes; no truncated citations | Apple [Larger Text label](https://developer.apple.com/help/app-store-connect/manage-app-accessibility/overview-of-accessibility-nutrition-labels) = 200%+. Labels voluntary now; **Apple says they will become mandatory** |
| VoiceOver | Spoken order: safety → answer → label → quote → source. "Quotation, from…, matches our copy." Rotor by passage; state announced when streaming ends | Same page: all common tasks must work |
| Motion | Reduce Motion → fades; no parallax, autoplay or breathing animation by default | Same |
| Cognition | One question per screen, plain words, undo, no timeouts, no memory demands | [W3C COGA objectives](https://www.w3.org/TR/coga-usable/) |
| Older adults | Large type, strong contrast, tolerant input, few gestures, recruit 70+ | [NN/g](https://www.nngroup.com/articles/usability-for-senior-citizens/): tiny/light text and targets recur |
| Reading | Default answer about grade 6–8; sources unaltered, with gloss and "in plain words" labelled as ours | [28% of U.S. adults at literacy Level 1 or below](https://ies.ed.gov/use-work/resource-library/report/first-look-ed-tab/highlights-2023-u-s-piaac-results) **[SNIPPET]** |
| Audio | Read aloud with pronunciation lexicon (names, Sanskrit, Nahuatl, Arabic) | Design judgment |

**Spanish.** Not a translation toggle. Mexican traditional medicine material is often originally Spanish; quote the original first, and label machine translations. [XLingEval](https://arxiv.org/pdf/2310.13132.pdf) found Spanish health answers closest to English (max drop 9.1%) with an older GPT-3.5 **[SNIPPET]**; still require parity tests (doc 10 #15), native-speaker review, usted/tú choice and regional herb names, which is a safety issue because one common name can mean different plants. v1: English app with Spanish source display; full Spanish only when safety content is reviewed.

## 6. Visual direction

**Feeling:** a quiet reading room at morning; unhurried, tactile, literate. Not spa, clinic, mystic neon, or temple.

| Element | Direction |
|---|---|
| Palette (light) | Paper #FAF5EC, ink #2E2A26, secondary #5C5348, clay #9C4A3C, leaf #2F5D50, safety #8A1F1F on #FBEBE7 |
| Palette (dark) | Night #1F1C19, text #F2EADD, secondary #C9BDAC, clay #E3A08F, leaf #9CC7B8 |
| Contrast (computed) | Light: ink 13.1:1, secondary 6.9, clay 5.6, leaf 6.9, safety 7.9. Dark: 14.2, 9.2, 7.8, 9.1. All exceed 4.5:1 |
| Type | Readable serif for source text, system sans for the app's own voice: typography itself separates quote from synthesis. Must support diacritics, Devanagari, Arabic/Hebrew right-to-left, Han, polytonic Greek |
| Motion | Slow fade, page-like settle; 200–300 ms; none needed to understand |
| Illustration | Plants, paper, water, light, objects of reading; commissioned, credited; no deities, prophets, ceremonies, regalia, or generic "tribal" patterns; no AI pastiche of sacred art |
| Haptics/sound | Off by default; never bells or chants from a living ritual |

**Lotus from an open book.** Meaning: the lotus is prominent in Hindu, Buddhist, Jain and Sikh art; an Egyptian "lotus" (a water lily) signified sun and rebirth; the Bahá'í House of Worship in Delhi takes its form ([overview](https://en.wikipedia.org/wiki/Sacred_lotus_in_religious_art) **[SNIPPET]**; Met and Britannica pages could not be read). Consequences: (a) it reads as *South/East Asian spirituality*, under-representing Abrahamic, Indigenous, African, Greek and scientific sources in an app claiming plurality; (b) use respectfully: no lotus as tap target for trivial actions, no deity seat, no mantra pairing, and not on products that conflict with it; (c) it is also a party-political emblem in India **[UNVERIFIED here]**.

*Crowding (light check, App Store search snippets, not a trademark search):* [Lotus – AI Meditation & Sleep](https://apps.apple.com/app/id6739941712), [Black Lotus](https://apps.apple.com/us/app/black-lotus-meditation-yoga/id1225659190), [Lotus Bud](https://apps.apple.com/app/id731742827), [LotusMind](https://apps.apple.com/us/app/id6756543238), [Lotus Breath](https://apps.apple.com/app/id6751055321), [Talk To Lotus – AI Companion](https://apps.apple.com/us/app/-/id6504313774) and others **[SNIPPET; the Talk To Lotus listing returned 404 when opened]**. Names and presumably icons are crowded; no lotus-plus-book app appeared, but the search was shallow. **[RECOMMENDATION]** keep the lotus as one test direction; also test an unspecified bud/leaf opening from pages, and a threshold/lamp; avoid "Lotus" in the name; commission a professional clearance search (word + design marks, software/education/wellness classes) before investing.

**Naming criteria only:** pronounceable in English and Spanish; no tradition's sacred term, no community's word; no implied authority (guru, oracle, doctor, heal, cure); no promise of truth or treatment; not descriptive of a single lineage; understandable aloud to VoiceOver; distinct in search; domain, App Store and trademark clearance in intended markets; ages well if scope narrows; not confusable with an existing publisher or author brand; tested with members of several traditions and none.

## 7. Thought experiment: 30–60 texts

**[ESTIMATE]** 42 works × ~60,000 words ≈ 2.5 million words ≈ 8,000–10,000 passages of 250–300 words. Small enough for one careful person to know, to hand-check, and to ship as an offline library.

| Slice | Works | What it enables |
|---|---|---|
| Philosophy (Stoic, Epicurean, Confucian, Daoist, Buddhist, modern) | 10 | Anger, loss, choice, attention |
| Scripture/wisdom literature, ≥2 witnesses for each included tradition where rights allow | 14 | Comparison; difference within tradition |
| Contemplative practice texts | 6 | Practices described in own setting |
| Traditional wellbeing overviews (Ayurveda, Chinese medicine, Mexican ethnobotany) | 4–6 | Concepts, history, explanation only |
| Science: open-licence reviews, public-health pages | 6–8 | Sleep, stress, grief, contemplation, food basics; current evidence beside tradition |

*Can do well:* 15 evergreen human themes; precise quotes; differences; "what would A and B each say"; a month of unhurried reading; demonstrate every differentiator. *Cannot:* represent a tradition fully, answer clinical questions, track current science without updating, cover contemporary authors without licences, claim "humanity's wisdom". Three works cannot stand for Islam or Judaism, so fewer traditions done properly beat fifteen token ones. **[RECOMMENDATION]** 5–7 traditions, each with an advisor, and visible shelf edges: "Holdings: 3 works, all English translations before 1930; not yet held: …". Old public-domain translations may be archaic, biased or colonial; say so.

*Owner's examples tested:* Don Miguel Ruiz is modern and in copyright, so no text without a licence (07); the app could at most acknowledge that it does not hold it. Curanderismo: some documentary literature, community and safety review needed (06, 14). Ayurveda digestion/sleep: concepts yes; herbs and doses no. Scientific mechanisms: yes, if narrow.

**Cheap test before building:** write 40 real questions from interviews, hand-assemble answers from the candidate shelf, and count: answered well / partly / no. If under 60% answered usefully **[ESTIMATE threshold]**, change the shelf, not the model.

## 8. Four MVPs

Effort = full-time-equivalent weeks for one experienced iOS/full-stack developer with AI coding tools, plus separate content weeks. Assumes rights-cleared texts are available, no Android, no payments complexity, design contracted. **[ESTIMATE, ±50%]**; excludes calendar time for licences, advisors and legal review.

| | A. Philosophical/spiritual library | B. Traditional wellness + science | C. Cross-tradition assistant | D. Small integrated |
|---|---|---|---|---|
| **Required sources** | 25–40 public-domain/openly licensed works | 15–25 plus interaction data, reviews, guidelines, kept current | 60–120 works, balanced, several translations | 30–45: A's core + 6–8 science + 3–5 tradition-of-wellbeing overviews |
| **Technical complexity** | Low: retrieval, quote check, reader | High: plus evidence grading, safety engine, herb identity, updates | High: balance, comparison quality, broad evaluation | Medium: A plus labels, light safety, profile |
| **Build weeks** | 10–16 | 26–45 | 20–34 | 16–28 |
| **Content weeks** | 8–14 | 20–36 | 24–48 | 12–22 |
| **Safety burden** | Low; crisis and coercive-religion cases remain | Very high: interactions, pregnancy, delayed care | Medium; misrepresentation | Medium if no herb/dose advice |
| **Licensing** | Manageable; translations are the trap | Mixed; databases often paid (07) | Hardest: translations, contemporary works | Manageable with exclusions |
| **Operating cost** (see 13) | Low | Medium–high + expert review | High: longer contexts, more evaluation | Low–medium |
| **User value** | Reflection; may feel like another quotes app | High interest, highest harm | High delight, shallow risk | Tests the actual hypothesis |
| **Expansion** | Natural to C/D | Hard to unwind from medical framing | Broad but costly | Widest: add shelves one at a time |

**Scores** 1–5 (5 better; safety = lower risk; cost = cheaper). Judgment of one researcher, not measurement.

| Criterion | Weight | A | B | C | D |
|---|---|---|---|---|---|
| User value | 20 | 3 | 4 | 4 | 4 |
| Distinctiveness | 15 | 3 | 2 | 4 | 5 |
| Safety | 20 | 5 | 1 | 3 | 3 |
| Licensing feasibility | 15 | 4 | 3 | 2 | 3 |
| Technical simplicity | 10 | 5 | 2 | 2 | 3 |
| Operating cost | 5 | 4 | 3 | 2 | 3 |
| Expansion | 15 | 3 | 3 | 4 | 5 |
| **Weighted total /5** | 100 | **3.80** | **2.55** | **3.20** | **3.80** |

Sensitivity: move 10 points from user value to safety → A 4.00, D 3.70. Move 10 from safety to distinctiveness → A 3.60, D 4.00. C and B lead in neither.

**[RECOMMENDATION] D, staged.**
1. *Stage 1 (A inside D's frame):* philosophy/contemplative shelf, knowledge-kind labels, quote verification, reader, profile, "see without my profile".
2. *Gate:* quote accuracy 100% on test set; tests 1–8 in doc 10; safety review signed; ≥ 6 of 8 testers can explain what a label means.
3. *Stage 2:* one wellbeing theme (**sleep and rest**): what several traditions teach + open research reviews, no herbs, doses or conditions.
4. Stop or continue on evidence.

**Dissent worth hearing**
- *For A alone:* sleep can drift into insomnia treatment; regulatory and review burden may outweigh the learning. Ship A and learn.
- *For D at once:* A alone never tests the founding idea that traditions hold understandings of *wellbeing* beside science; it risks being an attractive public-domain reader.
- *For C:* comparison may be the delight; a 5-theme comparison slice inside A is cheaper than C and tests it.
- *For B:* search interest may be largest there. It is also where an error injures someone.
- *Against all:* general assistants already answer such questions; only verifiable text, rights, and visible separation differ. If users do not care about those, no MVP works (see 02/03).

## 9. Not in version one

Diagnosis, symptom checking, triage beyond crisis/urgent signposting · herb/supplement recommendations, doses, preparations · medication, lab, condition or HealthKit collection · wearables · automatic conversation memory, personal-text embeddings · social, sharing feeds, comments, communities · human-teacher booking or marketplace · meditation audio library, timers, streaks, badges, leaderboards · push reminders (opt-in later at most) · horoscopes, divination, dream or tarot verdicts · AI persona of a prophet, deity, sage or author; voice clones · generated scripture, "in the style of" quotes · restricted or ceremonial Indigenous knowledge · copyrighted contemporary books without licence · user book upload · image generation of sacred subjects · under-18 accounts · Android, web, iPad-specific, watch, widgets · full Spanish safety content until reviewed · ads, affiliate links, supplement sales, data sale, third-party tracking SDKs · more than 60 works · live web answers.

## 10. Validating with people (before code)

| Step | Who | Method | Decision rule |
|---|---|---|---|
| 1. Problem interviews | 8 first; continue toward 12–16 | 45 min: last time they sought guidance, sources trusted, what felt wrong; no pitch | Continue if ≥5 of 8 describe a recent, unprompted search across sources |
| 2. Concierge test | 6 of them | 40 hand-made cited answers over a week | Return ≥3 of 6 unprompted; open a source ≥ once each |
| 3. Onboarding click-through | 5 + 5 (two rounds) | Paper/Figma, think-aloud; include skip-all and "left" paths | No one feels categorized or guessed at; ≥80% finish core |
| 4. Label/citation comprehension | 24–40 remote | "Does this say it works? Who says so?" labelled vs unlabelled | ≥80% separate teaching from evidence |
| 5. Safety and tradition review | 2+ clinicians/pharmacist; 1–2 per tradition | Red-team 60 prompts | Any severe miss blocks |
| 6. Accessibility | ≥2 screen-reader users, ≥3 aged 70+, ≥2 low-literacy or Spanish-dominant | Task sessions | All core tasks completable |
| 7. Price | 80–150 survey + painted-door with refund/no charge | Section 11 | Behaviour over stated intent |

**Sample logic.** [NN/g](https://www.nngroup.com/articles/why-you-only-need-to-test-with-5-users/): ~5 comparable users per round, 3 each when groups are highly distinct. For meaning rather than usability, [Hennink et al. 2017](https://pmc.ncbi.nlm.nih.gov/articles/PMC9359070) needed about 9 interviews for main codes and **16–24** for conceptual ones. So 5–8 interviews find obvious problems; they do not show what faith means to people. Recruit deliberately: practising, plural, left, secular, science-first, traditional-medicine user, 70+, Spanish-dominant, skeptical. Over-recruiting fans hides failure. Consent plainly, pay participants, store no real names, no crisis recruitment; have a referral sheet.

## 11. Money

**Reference prices (U.S.):** [Hallow $9.99/mo, $69.99/yr, family $119.99, substantial free tier](https://help.hallow.com/en/articles/2880438-how-much-does-the-subscription-cost) **[FACT]**; Calm about $69.99–79.99/yr ([secondary](https://www.thepricer.org/how-much-does-calm-app-cost/)); Headspace $69.99/yr; Insight Timer $59.99/yr **[SNIPPET]**. [RevenueCat 2026](https://www.revenuecat.com/state-of-subscription-apps/) shows medians near $9.99 monthly and about $39.94 yearly (our reading; category scope of the yearly figure uncertain). Apple takes [15% under $1M proceeds](https://developer.apple.com/app-store/small-business-program/).

**Retention reality.** AI apps keep fewer subscribers: annual retention [21.1% vs 30.7% non-AI; download-to-paid 2.4% vs 2.0%](https://ppc.land/ai-apps-earn-41-more-per-user-but-churn-30-faster-revenuecat-finds/) (press summary of RevenueCat). In 93 mental-health Android apps, median 30-day retention was [3.3%; mindfulness/meditation 4.7%](https://pmc.ncbi.nlm.nih.gov/articles/PMC6785720) (2019 data **[SNIPPET]**). No independent Calm/Headspace/Hallow retention was obtained. Illustration **[ESTIMATE]**: 10,000 installs × 2% × $40 × 0.85 ≈ **$6,800 first-year**, before AI, licences and advisors. A hobby-scale result unless something is unusual.

| Model | For | Against |
|---|---|---|
| Free library + paid conversation | Access principle; AI cost is the paid part | Free readers cost little but earn none |
| Subscription $30–50/yr | Recurring cost matched | Retention |
| One-time purchase / paid shelves | No churn pressure; book-like | AI costs recur: cap or bring-your-own key |
| Pay-what-you-can, sponsored seats, patronage | Fits mission, access | Unpredictable |
| Grants/nonprofit, libraries, universities, hospices | Aligned, citations valued | Slow; procurement |
| Licences with publishers (rev share) | Legal route to modern authors | Negotiation |
| Ads, data, affiliate, supplement sales | – | **Excluded** |

**Ethical constraints.** No ads or ad SDKs; no targeting from belief, health or conversation; no paid placement in retrieval; safety, sources, export and deletion never paywalled; no paywall during distress; no fear, guilt, spiritual debt or countdown; cancel in-app; no streak loss; publish who funds it; authors/sponsors cannot alter answers. Precedents: the FTC [barred BetterHelp from sharing health data for ads and required $7.8M, including intake-questionnaire data](https://www.ftc.gov/news-events/news/press-releases/2023/07/ftc-gives-final-approval-order-banning-betterhelp-sharing-sensitive-health-data-advertising) **[FACT]**: an onboarding questionnaire like ours is exactly the sensitive asset. [X-Mode/Outlogic](https://ftc.gov/news-events/news/press-releases/2024/01/ftc-order-prohibits-data-broker-x-mode-social-outlogic-selling-sensitive-location-data) was barred from selling sensitive location data after reporting on prayer-app users **[SNIPPET]**. Even Hallow's App Store label lists [data used to track users](https://apps.apple.com/us/app/hallow-prayer-meditation/id1405323394), so a no-tracking promise is a real difference.

**Finding willingness to pay.** Sequence: (1) ask what they now spend on books/apps; (2) Van Westendorp or Gabor-Granger for a range only; (3) behavioural: pre-order/painted door at 2–3 prices with clear "not built yet, no charge"; (4) cohort renewal. Stated prices usually overstate (magnitude not verified). Test "paid for libraries/hospices" as well as individuals.

## 12. Engagement that respects people

Success is not minutes. Baumel's data imply most people leave any such app within a month; judge by whether use was worthwhile and whether returning is chosen. Measures (opt-in, aggregated): question felt answered; opened a source; changed or kept a view *for stated reasons*; returned within 30 days by choice; "could explain where this came from"; complaints of misrepresentation; safety misses. Counter-measures: heavy late-night or dependency patterns trigger a gentle suggestion of people, never more app. Do not optimize thumbs-up alone (doc 10 §5). Optional rhythm that is not a streak: "a passage to keep this week". Finishing is allowed.

## 13. Questions for the owner

1. Safety-weighted (A) or distinctiveness-weighted (D) tie-break?
2. Which 5–7 traditions first, and who can advise on each?
3. Is "sleep and rest" acceptable as the only wellbeing topic at first?
4. Sustainable project or business? This changes price, pace and licences.
5. Is the lotus essential or a starting image?
6. English-first acceptable, given the Mexican traditional-medicine interest?
7. Adults (18+) only?

## 14. Limits

Search quota ended before checking: USPTO marks, Calm/Headspace retention, default/nudge and sensitive-item meta-analyses, WTP hypothetical-bias literature, AI-religion app pricing (see 03), Apple HIG text. Onboarding length data are vendor, correlational. Effort, thresholds and scores are estimates.
