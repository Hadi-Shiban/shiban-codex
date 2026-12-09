# Science-minded health, biohacking, and serving each outlook without sorting people

Batch H2, accessed 2026-12-03. The owner asked that people who approach health through science, including biohackers and healthy people optimising, find specific people, books and ideas when they ask. The owner also asked that the library serve different belief systems and strengthen them with AI, without categorising people.

This document continues [clinicians on alternatives](clinician-perspectives-on-alternatives.md).

Registries:
- [health-books.csv](../registries/health-books.csv): 30 books, 16 from H1 and 14 new
- [health-ideas.csv](../registries/health-ideas.csv): 13 ideas, each with its evidence and strength

**Marks:**
- **[A]** abstract read in full
- **[O]** official page
- **[S]** search result only
- **[I]** interpretation
- **[R]** recommendation
- **[U]** unverified

**No book was read.** Summaries of what a book argues are marked [U].

## 1. Lenses, not categories [R]
The [worldview design](worldview-and-instruments.md) already rejects sorting people into types. It asks instead whom a person trusts on which subject ("trust by domain") and how much challenge they welcome ("distance"). Health outlooks fit that design as **lenses a person may choose, combine, or drop**:

| Lens (person's own choice) | What it changes | What it never changes |
|---|---|---|
| Science and data first (often "biohacker") | leads with trials, effect sizes, mechanisms, measurable markers; names researchers and protocols | the safety lines; the strength label on each claim |
| Integrative or functional | leads with whole-person and lifestyle framing, clinicians such as Weil and Hyman | same |
| Traditional or spiritual | leads with the traditions' own texts and practices | same |
| Critical or sceptical | leads with critics, null results, and harms | same |

**How a lens strengthens someone [R]:**
- It gives them the **best sources of their own outlook**, in its own vocabulary.
- It shows the **practices in that outlook that have the strongest evidence**, such as fitness and strength training for the data-first reader.
- It is **honest about the weak spots** within that outlook (see section 3).

**What a lens does not do [R]:**
- It does not confirm a belief by hiding the evidence against it. That would break operating rules 1 and 3 (personalisation never changes what is true; findings stated at their real strength).
- It is set only by the person. The app never infers it.
- It is shown and editable, and it is stored only with confirmation, because health outlooks are sensitive (rule 9).

**For AI:** each lens is a source ordering plus a vocabulary. The evidence labels are identical across lenses. That means one corpus and one fact base, with many front doors [I].

## 2. People and books for the science-minded lens
Bibliographic facts are checked against Open Library.

| Focus | Books |
|---|---|
| Longevity medicine | Attia, *Outlive* (2023); Topol, *Super Agers* (2025) |
| Ageing biology | Sinclair, *Lifespan* (2019); Longo, *The Longevity Diet* (2018) |
| Sleep | Walker, *Why We Sleep* (2017) |
| Exercise and energy | Lieberman, *Exercised* (2020); Pontzer, *Burn* (2021); Sims, *Roar* (2016, women's physiology) |
| Nutrition | Spector, *Spoon-Fed* (2020); Greger, *How Not to Die* (2015); Taubes, *Good Calories, Bad Calories* (2007); Fung, *The Obesity Code* (2016) |
| Self-experimentation | Ferriss, *The 4-Hour Body* (2010); Asprey, *The Bulletproof Diet* (2014); Johnson, *Don't Die* (2024) |
| Protocols | Huberman, *Protocols* (catalogue record 2025; publication not confirmed) |

### Standing and disputes found
This applies symmetric skepticism to science writers too.
- **David Sinclair** [S]: resigned as president of the Academy for Health and Lifespan Research in March 2024. This followed criticism of a claim, based on a preprint, that a supplement "reversed ageing" in dogs. Reporting also notes financial ties to supplement companies, and Attia, Brenner and Kaeberlein among others have criticised his reverse-ageing claims. Sources ([Wikipedia](https://en.wikipedia.org/wiki/David_A._Sinclair); [Business Insider via WSJ](https://www.businessinsider.in/science/health/news/a-longevity-researcher-is-facing-backlash-for-claiming-to-reverse-aging-scientists-say-theres-no-consensus-on-what-it-means-/amp_articleshow/109674511.cms)) are search results and secondary reporting; the WSJ original was not read.
- **Matthew Walker** [S]: Alexey Guzey published a detailed critique in 2019 alleging miscitations and impossible numbers ([Guzey](https://guzey.com/books/why-we-sleep/)). Statistician Andrew Gelman discussed it ([Gelman](https://statmodeling.stat.columbia.edu/2019/11/18/is-matthew-walkers-why-we-sleep-riddled-with-scientific-and-factual-errors/)). Neither the critique nor any later correction was read.
- **Commercial ties [U]:** Asprey, Johnson, Longo and Spector are reported to sell products related to their books. This is general knowledge, not verified this session, and should be checked before it is shown. *Superseded 2026-12-05: verified from their own pages; see [H3 update](#h3-update-2026-12-05).*
- **Not clinicians or scientists [U]:** Ferriss, Asprey, Johnson and Taubes. A lens on science should show that plainly, without dismissing them.

## 3. Ideas, at the strength the evidence supports
Each line is drawn from an abstract **[A]**. Full rows, with caveats, are in [health-ideas.csv](../registries/health-ideas.csv).

| Idea | Finding | Strength |
|---|---|---|
| Cardiorespiratory fitness | Unfit people had 2-3x the mortality of fit normal-weight people; fit people with overweight or obesity did not differ significantly ([Weeldreyer 2025](https://doi.org/10.1136/bjsports-2024-108748)) | strong association, observational |
| Strength training | About 10-20% lower mortality at 30-60 min a week; above that, unclear ([Momma 2022](https://doi.org/10.1136/bjsports-2021-105061)) | moderate, cohorts |
| Sleep duration | Short sleep RR 1.12 and long sleep RR 1.30 for death ([Cappuccio 2010](https://doi.org/10.1093/sleep/33.5.585)) | association; long sleep may reflect illness |
| Sauna | 4-7 sessions a week: sudden cardiac death HR 0.37, in Finnish men ([Laukkanen 2015](https://doi.org/10.1001/jamainternmed.2014.8187)) | one cohort, men only |
| Cold-water immersion | Few, small trials; stress and inflammation effects depend on timing; fewer sick days in one trial; no effect on mood ([Cain 2025](https://doi.org/10.1371/journal.pone.0317615)) | weak |
| NMN, NR, IV NAD+ | Raise NAD+ levels and are well tolerated; health outcomes "heterogeneous and often null"; no outcome trials of IV NAD+ ([Gallagher 2026](https://doi.org/10.1016/j.arr.2026.103057); the first author has clinic interests) | inconclusive |
| Metformin for ageing | Rationale only; the TAME trial is meant to test it ([Zhang 2025](https://doi.org/10.3390/molecules30040816), narrative review) | unproven |
| Rapamycin and mTOR inhibitors | 5 short trials: better vaccine response, fewer respiratory infections, no excess adverse events; no healthspan outcomes ([Fonseca 2026](https://doi.org/10.36849/JDD.10010), in a dermatology journal) | early, surrogate outcomes |
| "Biological age" clocks | Technical noise alone moved six well-known clocks by up to 9 years between replicate samples ([Higgins-Chen 2022](https://doi.org/10.1038/s43587-022-00248-2); authors hold related IP) | measurement concern |
| CGM without diabetes | Cleared for over-the-counter sale (FDA 2024); no outcome evidence found | unknown benefit |
| Protein with resistance training | Not covered in H2; *see H3 update below* | see below |

**Pattern [I]:**
- **Best supported:** the unglamorous basics. Fitness, strength training and adequate sleep have the strongest and most consistent evidence.
- **Less supported:** the most marketed interventions (NAD+, metformin, rapamycin, biological-age tests) are biologically plausible but unproven for healthspan. Several of their reviews have commercial conflicts.
- **What the lens should say:** a science-first answer that tells this reader so is serving them well, not undermining their outlook.

## 4. Safety lines for this lens [R]
- **Prescription drugs taken for ageing** (metformin, rapamycin) need a prescriber. Rapamycin is an immunosuppressant. Shown plainly, without moralising.
- **Cold-water immersion** carries cold-shock risk. People with heart conditions should be careful [U: not checked this session].
- **Stacks of supplements** go through the interaction checks in [clinicians on alternatives](clinician-perspectives-on-alternatives.md#3-interactions-what-the-evidence-shows).
- **The NCCIH digest (December 2024) [O]:** "Most herb-drug interactions identified in current sources are hypothetical, inferred from animal studies or cellular assays, or based on other indirect means". It says attention is still needed for narrow-therapeutic-index drugs such as chemotherapy, warfarin and digoxin ([NCCIH](https://www.nccih.nih.gov/health/providers/digest/herb-drug-interactions)). The answer should therefore separate **documented** interactions from **theoretical** ones.

## Weaknesses
- **No book read.** Author standing is verified only by search results for 4 of 30 authors (Weil, Means, Sinclair, Walker).
- **Abstracts only.**
- **Uncovered:** protein, zone 2 training and time-restricted eating for this lens. Fasting is in the [nourishment theme](nourishment-worked-theme.md).
- **Budget:** about 29 reads against about 35 (Open Library 14, PubMed 12, NCCIH 1, searches 2).

## Next (H3)
- Verify the standing and commercial ties of the remaining authors from primary pages.
- Cover protein, zone 2 training and VO2max-training trials.
- Cover the integrative clinicians' own studies.
- Retry LiverTox; read the DSLD terms.
- Design the lens settings on the mock-up (static, if the owner wants it).

## H3 update (2026-12-05)
Accessed 2026-12-05.

### Commercial ties, from the companies' or authors' own pages [O, company disclosure]
| Author | Tie, as stated on the page read |
|---|---|
| Mark Hyman | Co-founder and Chief Medical Officer, [Function Health](https://www.functionhealth.com/about) (consumer lab testing) |
| Casey Means | Co-founded Levels (glucose-monitor metabolic health company). [Her page](https://www.caseymeans.com/about) also gives: Stanford MD 2014, four years of surgical residency, resigned late 2018, private functional-medicine practice from 2019 |
| Dave Asprey | ["Founder of Bulletproof Coffee"](https://daveasprey.com/about/); the page lists further brands (coffee, supplements, Upgrade Labs, blue-light glasses) |
| Bryan Johnson | [Blueprint shop](https://blueprint.bryanjohnson.com/) sells foods, supplements, skincare and test kits, including a "Speed of Aging" test |
| Tim Spector | ZOE scientific co-founder ([ZOE](https://zoe.com/about)), and disclosed as such in the ZOE trial |
| Valter Longo | USC calls L-Nutra, maker of the ProLon fasting-mimicking diet, "his venture", founded 2009 at USC ([USC Stevens Center](https://stevens.usc.edu/news/l-nutra-closes-47-million-in-first-stage-of-growth-investment-round/)); equity not stated |
| Andrew Huberman | On Function Health's Medical & Scientific Board, listed as "Andrew Huberman, PhD, Professor of Neurobiology at Stanford School of Medicine" (confirmed in H4) |

**What a commercial tie means [R]:**
- It is shown beside the author, plainly, every time.
- It is not a verdict on whether the author is right.
- Critics' ties should be checked by the same standard (not yet done).

**Missing disclosure [O]:** the PubMed record of Longo's own fasting-mimicking-diet trial (Wei 2017) carries no competing-interest statement. The journal's own disclosure was not read.

### Training and diet evidence [A]
- **Protein:**
  - Protein supplementation added modestly to strength and muscle gains during prolonged resistance training.
  - There was no further gain above about **1.6 g/kg/day**.
  - The effect was smaller with age and larger in trained people.
  - Source: [Morton 2018](https://doi.org/10.1136/bjsports-2017-097608), meta-analysis of RCTs. An author disclosed dairy-council funding, and an erratum exists.
- **Interval vs steady endurance training:** both raise VO2max substantially in healthy young to middle-aged adults. Intervals possibly add a little (about 1.2 mL/kg/min) ([Milanović 2015](https://doi.org/10.1007/s40279-015-0365-0)).
- **Zone 2:**
  - A 2025 narrative review finds that the evidence does **not** support zone 2 as the *optimal* intensity for mitochondrial or fat-burning capacity.
  - It argues that higher intensities matter for cardiometabolic benefit ([Storoschuk 2025](https://doi.org/10.1007/s40279-025-02261-y)).
  - This disputes a popular longevity-medicine emphasis. It does not show that zone 2 is harmful [I].
- **Fasting-mimicking diet:**
  - In 100 healthy adults, three monthly 5-day cycles lowered weight, body fat, blood pressure and IGF-1, with larger effects in those at risk ([Wei 2017](https://doi.org/10.1126/scitranslmed.aai8700)).
  - Limits: one trial, surrogate markers, and a co-author with the commercial tie above.
- **Personalised nutrition (ZOE):**
  - In 347 adults over 18 weeks, triglycerides were lower than with general advice. LDL, blood pressure, glucose and insulin did not differ.
  - There were some secondary gains, such as weight and HbA1c.
  - Source: [Bermingham 2024](https://doi.org/10.1038/s41591-024-02951-6); the authors include ZOE co-founders and consultants.
- **Ornish group, prostate cancer:**
  - In 93 men under active surveillance, the intervention changed lifestyle. Quality of life was high in both groups ([Daubenmier 2006](https://doi.org/10.1016/j.urology.2005.07.056)).
  - The link between improved lifestyle and better quality of life is within-group, and so observational.

**Pattern, now firmer [I]:** where authors have tested their own programmes, the results are real but modest, in small or short trials, often on surrogate markers, and often by people with a commercial stake. The science-first lens should show exactly that.

### Still blocked
- **LiverTox (NCBI):** blocked by a browser check twice.
- **DSLD "about" page:** needs JavaScript.
- **ODS website policy:** URL not found.
- **Their reuse terms remain unknown.** Next step: ask a search engine for the policy URLs (1-2 searches).

### Budget H3
About 21 of 30: PubMed 9 (incl. 3 retries), pages 10, searches 2.

## H4 update (2026-12-05)
### The critics, by the same standard
- **Paul Offit:**
  - **[O]** [CHOP](https://www.chop.edu/doctors/offit-paul-a) lists him as Director of its Vaccine Education Center, as the Hilleman Professor of Vaccinology at Penn, and as a member of the FDA's vaccines advisory committee.
  - **[S]** He co-invented RotaTeq, Merck's rotavirus vaccine, and received an undisclosed sum for his interest. The dollar figures that circulate come from advocacy groups and are **unverified** ([CBS News](https://www.cbsnews.com/news/vaccine-watch-online-report-claims-vaccine-advisor-made-millions/); [Wikipedia](https://en.wikipedia.org/wiki/Paul_Offit)).
  - **Relevance [I]:** the tie is to vaccines, not to supplements. It is shown beside him by the same rule as the advocates' ties.
- **Edzard Ernst [S]:**
  - A German-trained physician who held the first UK chair in complementary medicine (Exeter, 1993-2012) and is now emeritus.
  - He worked early in his career in a homeopathic hospital.
  - No commercial tie was found ([Wikipedia](https://en.wikipedia.org/wiki/Edzard_Ernst); [Times Higher Education](https://www.timeshighereducation.com/416567.article)).
  - His own site refused automated reading (403).

**[I] Symmetry check:** advocates and critics both have professional and financial positions. The library shows them for both and lets the evidence tables carry the weight.

### More standing
- **Peter Attia [S]:**
  - Stanford MD; general-surgery training at Johns Hopkins; a surgical oncology fellowship at the National Cancer Institute; later consulting and finance.
  - Founder of Early Medical, a longevity practice ([Hopkins](https://www.hopkinsmedicine.org/news/articles/2024/02/aging-better); [Wikipedia](https://en.wikipedia.org/wiki/Peter_Attia)).
  - **A claim on his own page [O], to check in H5:** moving VO2max from the bottom quarter to the next quarter "is associated with a 50% reduction in all-cause mortality" ([peterattiamd.com](https://peterattiamd.com/about/)). The fitness meta-analysis above (Weeldreyer 2025) supports the direction. The 50% figure was not checked.
- **David Sinclair [O]:** [his Harvard lab page](https://sinclair.hms.harvard.edu/) describes the group's aim as understanding "why we age and how to reverse it". It says lab members have helped form over 15 companies, including Sirtris.

### Interaction data terms, resolved
- **NIH ODS [O]:**
  - Most site content is public domain and "may be freely downloaded and reproduced, provided the content has not been changed or modified".
  - Users should avoid implying that ODS endorses a product ([Site Policies](https://ods.od.nih.gov/About/Site_Policies.aspx)).
  - **Usable:** quote unchanged and cite.
- **LiverTox [S]:**
  - Search snippets of NCBI's copyright page and the LiverTox PDF say the text is not copyright protected (NIDDK), and acknowledgement is requested.
  - NCBI Bookshelf **forbids crawlers and automated systematic retrieval**.
  - **Usable:** cite and quote individual entries. Bulk use would need an official download and the owner's decision.
- **DSLD [I]:** probably covered by the ODS policy. Its label text remains company disclosure.

**Outcome [I]:** an open, citable interaction layer is possible from NCCIH, ODS and LiverTox entries, one by one with dates. It cannot be a checker. A checker still needs a licensed database.

### Still unverified
- 17 of 30 authors' standing.
- Attia's 50% claim.
- Topol and Walker (their institutional pages gave no usable text).

### Budget H4
About 15 of 25: pages 10, searches 4, ODS home-page links 1.

## H5 update (2026-12-08)
*Superseded note:* the H4 lists "Still unverified" and "Next (H3)" above are partly answered here. The earlier text stays as it was.

### Attia's "50%" claim [A]
- **Claim [O, own page, read 2026-12-05]:** moving VO2max from the bottom quarter to the next quarter "is associated with a 50% reduction in all-cause mortality".
- **Probable source:** the claim most likely rests on [Mandsager 2018](https://doi.org/10.1001/jamanetworkopen.2018.3605) (JAMA Netw Open, PMID 30646252, CC BY). The study was read in full through Europe PMC; its figures could not be retrieved. This match is our inference [I]: his page as read gives no citation.
  - **Design:** a retrospective cohort of 122,007 adults *referred* for treadmill testing at one academic centre (1991-2014), with a median follow-up of 8.4 years. Fitness was **estimated METs** from the treadmill, not measured VO2max. Groups were age- and sex-matched percentiles: low (<25th), below average, above average, high, and elite (≥97.7th).
  - **Results in the text [A]:** below average vs above average, adjusted HR 1.41 (1.34-1.49). Low vs elite, adjusted HR 5.04 (4.10-6.20). The reduced-fitness risk was "comparable to or greater than" smoking (HR 1.41) or diabetes (HR 1.40). The authors reported no conflicts of interest.
  - **The bottom quarter against the next quarter** appears only in Figure 2. PMC and Europe PMC refused automated image download. **The 50% figure is unverified.**
- **Corroboration:** in [Kodama 2009](https://doi.org/10.1001/jama.2009.681), a meta-analysis of healthy adults (PMID 19454641), low fitness had RR 1.40 for all-cause death compared with intermediate fitness, and RR 1.70 compared with high. The groupings differ, so these figures do not test the 50% claim directly.
- **Reading [I]:** the direction is well supported and the effect is large. The exact "50%" figure is unconfirmed. The evidence is observational (a referred clinical population; residual confounding by illness is likely). It shows an association. It does not show that raising one person's VO2max halves their risk. An answer should state it that way.

### Author standing from own or institutional pages [O] (read 2026-12-08)
Details are in [health-books.csv](../registries/health-books.csv) (`standing_mark`).
- **Confirmed [O]:**
  - **Lustig:** UCSF "Recall Professor, Pediatrics"; MD, Cornell, 1980; neuroendocrinologist.
  - **Low Dog:** MD, University of New Mexico; in the first board-certified cohort in integrative medicine; fellowship roles at Arizona and now UC Irvine.
  - **Perlmutter:** board-certified neurologist; MD, Miami; his site has a products section (not examined).
  - **Rankin:** former OB/GYN; founder of a training institute and a non-profit. "Radical remission researcher" is her own description.
  - **Pontzer:** Duke professor of evolutionary anthropology; PhD, Harvard, 2006.
  - **Topol:** Scripps Research chair of translational medicine; founder of its translational institute; senior cardiology consultant.
  - **Ferriss:** investor and author; claims no clinical or scientific credential.
  - **Greger:** "M.D. FACLM"; founded NutritionFacts.org, which says it is strictly non-commercial.
- **Commercial ties newly found [O, company disclosure]:**
  - **Fung:** a fasting clinic since 2012 and paid coaching since 2014. The outcome evidence the site cites is a BMJ case report.
  - **Ornish:** his programme is "now delivered by Carda Health". The site claims "82% reversed coronary artery blockages" and calls it "the only" lifestyle programme proven in RCTs to reverse heart disease. Both are company claims and unchecked; compare the 48 patients at five years in 1998.
  - **Chatterjee:** co-founder of the Do Health app (blood tests and coaching); qualified at Edinburgh in 2001.
  - **Maté:** sells training in his own method, Compassionate Inquiry.
- **Partly confirmed [O][U]:**
  - van der Kolk: the MD is confirmed; his specialty is not stated in the text read.
  - Fung and Ornish: their degrees are not on the pages read.
  - Maté: no credential appears in the short text retrieved.
- **Not reached:**
  - Kaptchuk: the placebo-programme domain did not resolve.
  - Lieberman: Harvard returned 403.
  - Taubes: 404.
  - Sims: her page returned template placeholder text.
  - Walker: the Berkeley page showed only the department list.
  - These remain [U] or [S] as before.
- **Symmetry note [I]:** the commercial-tie column now covers advocates (Hyman, Means, Asprey, Johnson, Spector, Longo, Fung, Ornish, Chatterjee) and critics (Offit) by the same rule. The count of ties says nothing about whether a claim is true. It tells the reader what to weigh.

### Worked example: one question, science-first lens [R, drafted text, no AI]
For the mock-up. Every figure below is taken from sources already graded in this document. The lens changes order and vocabulary only.

> **Question:** "What is the single most useful thing I can do to live longer and better?"
>
> **Short answer:** Get fitter, and add some strength training. Among everything studied, cardiorespiratory fitness has the largest and most consistent link with lower mortality. In one cohort of 122,007 adults, the least-fit group had about five times the adjusted death rate of the fittest ([Mandsager 2018](https://doi.org/10.1001/jamanetworkopen.2018.3605)). Unfit people had 2-3 times the mortality of fit normal-weight people; fit people with overweight or obesity did not differ significantly ([Weeldreyer 2025](https://doi.org/10.1136/bjsports-2024-108748)). *Strength: association from observational studies; a large, consistent effect.*
>
> **Practical:** Both interval and steady endurance training raise VO2max. Intervals may add a little ([Milanović 2015](https://doi.org/10.1007/s40279-015-0365-0)). Strength training for 30-60 minutes a week is associated with 10-20% lower mortality; more than that is unclear ([Momma 2022](https://doi.org/10.1136/bjsports-2021-105061)). Protein supports strength gains up to about 1.6 g/kg/day ([Morton 2018](https://doi.org/10.1136/bjsports-2017-097608)). Both short and long sleep are associated with higher mortality (RR 1.12 and 1.30; long sleep may reflect illness) ([Cappuccio 2010](https://doi.org/10.1093/sleep/33.5.585)).
>
> **Safety line:** if you have heart disease, chest pain on exertion, or have been inactive for a long time, build up gradually, and get checked before hard intervals.
>
> **Where the evidence is weaker:** zone 2 is not shown to be the *optimal* intensity ([Storoschuk 2025](https://doi.org/10.1007/s40279-025-02261-y)). NAD+ boosters, metformin and rapamycin for ageing are plausible but unproven for healthspan. Rapamycin and metformin need a prescriber. Biological-age clocks can move by years on technical noise alone ([Higgins-Chen 2022](https://doi.org/10.1038/s43587-022-00248-2)).
>
> **Perspectives (optional):** Attia, *Outlive* (fitness-centred longevity medicine; runs a longevity practice). Pontzer, *Burn*, and Lieberman, *Exercised* (evolutionary view of activity and energy). Critics of longevity marketing: see the Sinclair dispute.
>
> **One optional link:** Mandsager 2018 (open access).

**Same question, sceptical lens [R]:** it opens with "Where the evidence is weaker" and the observational caveat, then gives the same fitness finding *with the same strength label*. Nothing is added or removed.

**Check of the example [I]:** the safety line in the example is drafted, not sourced. Before the mock-up uses it, it should be matched to a public guideline (for example, the pre-participation guidance of the WHO or a national health service; not yet read).

### Budget H5
25 of 25: PubMed 3 (two searches plus one full abstract), Europe PMC full text 1, figure image attempts 3 (all refused), author pages 18 (13 usable). 0 searches. 0 subagents.

### Still open after H5
- Attia's 50%: the Figure 2 value, from a browser or the PDF (needs one read).
- Kaptchuk, Lieberman, Taubes, Sims and Walker: try alternative institutional pages.
- Source the exercise safety line before it enters the mock-up.
- Static lens setting on the mock-up: only if the owner wants it.
