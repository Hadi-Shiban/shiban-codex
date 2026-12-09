# Clinicians on alternative medicine, and supplement-drug interactions

Batch H1, accessed 2026-12-03. Asked for by the owner: research on books such as Andrew Weil's *Mind Over Meds* and Casey Means's *Good Energy*, by people from clinical medicine who hold a view on alternatives, and on how alternatives interact with medicines.

This document builds on [doc 14, medical safety](14-medical-safety.md), which already lists about 30 herbs and products with official safety pages. It does not repeat that list.

**Marks:**
- **[A]** abstract read in full
- **[O]** official or primary page read
- **[S]** search result only
- **[I]** interpretation
- **[R]** recommendation
- **[U]** unverified or general knowledge

**None of the books was read.** Every summary of a book's argument is marked [U]: it is how the book is commonly described, not a reading of it. The books are in copyright, so the library links to them and summarises them; it does not quote them without permission.

Registries:
- [health-books.csv](../registries/health-books.csv): 16 books
- [interaction-sources.csv](../registries/interaction-sources.csv): 8 sources

## 1. The books, by stance
Bibliographic facts (title, authors, year, publisher) are checked against Open Library. Where Open Library differs from common knowledge, both are recorded.

| Stance | Books |
|---|---|
| Integrative | Weil, *Mind Over Meds* (2017); Low Dog, *Fortify Your Life* (2016) |
| Metabolic health / functional | Means and Means, *Good Energy* (2024); Hyman, *Young Forever* (2023); Lustig, *Metabolical* (2021); Fung, *The Obesity Code* (2016); Perlmutter, *Grain Brain* (2013) |
| Lifestyle and preventive | Ornish and Ornish, *Undo It!* (2019); Attia, *Outlive* (2023); Chatterjee, *The 4 Pillar Plan* (2017) |
| Mind-body | Rankin, *Mind Over Medicine* (Open Library: 2014); Maté and Maté, *The Myth of Normal* (2022); van der Kolk, *The Body Keeps the Score* (2014) |
| Explaining a tradition | Kaptchuk, *The Web That Has No Weaver* (1983) |
| Critics | Offit, *Do You Believe in Magic?* (2013); Singh and Ernst, *Trick or Treatment?* (2008) |

The critics are included on purpose. **Symmetric skepticism** applies to both sides: a medical degree does not make a book right, and neither does a critic's.

**Stance labels are ours [I].** Several authors would reject them; for example, Attia and Ornish describe their work as mainstream medicine.

### Author standing verified this session
- **Andrew Weil [S].**
  - Harvard AB 1964, MD 1968.
  - Founded the University of Arizona's Program in Integrative Medicine in 1994, now the Andrew Weil Center for Integrative Medicine, and directs it.
  - Sources: [University of Arizona](https://awcim.arizona.edu/formalbio_aweil.html), [Britannica](https://www.britannica.com/biography/Andrew-Weil).
- **Casey Means [S].**
  - Did not complete her surgical residency.
  - Her Oregon medical licence has been inactive since January 2024, not expired. She describes the inactive status as voluntary because she does not see patients.
  - Nominated US Surgeon General in 2025. After a February 2026 Senate hearing the nomination stalled; the latest reporting found is from about April 2026. **Its status today is unknown.**
  - Sources: [NPR 2025-05-09](https://www.npr.org/sections/shots-health-news/2025/05/09/nx-s1-5392389/casey-means-trumps-surgeon-general), [NPR 2026-02-25](https://www.npr.org/2026/02/25/nx-s1-5725399/surgeon-general-casey-means-vaccines-birth-control), [The Hill](https://thehill.com/policy/healthcare/5825058-senate-confirmation-casey-means-update/).
  - Licence detail is as reported; the Oregon Medical Board record was not read.
- **Everyone else [U].** Not verified this session; this is the first item for H2.

## 2. Their central claims against the evidence
One claim per book where a check was cheap. Each check is limited to the abstracts named.

### *Good Energy*: "most Americans are metabolically unhealthy"
- **What the studies measured:** only **12.2%** of US adults had *optimal* metabolic health in NHANES 2009-2016, using five risk factors at recent cut points. Among adults with obesity it was 0.5% ([Araújo 2019](https://doi.org/10.1089/met.2018.0105)) **[A]**.
- A wider definition that includes heart disease gives **6.8%** optimal cardiometabolic health in 2017-2018, getting worse over time and lower in less-educated and Mexican American adults ([O'Hearn 2022](https://doi.org/10.1016/j.jacc.2022.04.046)) **[A]**.
- **What this does not say [I]:** "not optimal" is not "sick". Many people outside the optimal range on one marker are at only modestly raised risk.
- **The book's exact figure was not checked** [U]. It is often quoted as 93%, which matches the O'Hearn figure.
- **The direction is well supported**, and the claim stands. It should be stated at its real strength: few US adults meet *every* optimal threshold.

### *Good Energy*: glucose monitors for people without diabetes
- **Regulatory statement [O]:**
  - On 2024-03-05 the FDA cleared the first over-the-counter CGM (Dexcom Stelo), for adults not on insulin, including people without diabetes.
  - The FDA release adds that users should not make medical decisions based on the device's output without talking to a health professional. That is paraphrased from a truncated read.
  - Source: [FDA](https://www.fda.gov/news-events/press-announcements/fda-clears-first-over-counter-continuous-glucose-monitor).
- **Clearance is not proof of benefit (symmetric skepticism):**
  - The one review found on CGM in healthy people ([Jarvis 2023](https://doi.org/10.1016/j.metabol.2023.155640)) **[A]** is narrative and written by **Abbott employees**. Abbott makes CGMs.
  - It says the effect of post-meal glucose spikes in people without diabetes is "less well defined".
  - Two PubMed queries found **no outcome trial or systematic review** showing that CGM use improves health in people without diabetes. This is not covered, and the gap is not a finding of harm.
  - In type 2 diabetes, CGM improves glucose control compared with fingersticks, but all trials were open-label ([Jancev 2024](https://doi.org/10.1007/s00125-024-06107-6)) **[A]**.

### *Mind Over Meds*: fewer drugs, more mind
- **Deprescribing:** across 32 randomised trials in adults aged 60 and over (18,670 patients), deprescribing interventions reduced potentially inappropriate medicines and adverse drug reactions, and improved adherence ([Zhou 2023](https://doi.org/10.1016/j.jamda.2023.07.016); an erratum exists) **[A]**.
  - The abstract does not report a significant effect on mortality.
  - This supports *reviewing* medicines, done with the prescriber. It does not support stopping them alone [I].
- **Placebo without deception:** in chronic musculoskeletal pain, open-label placebo gave small-to-moderate improvements in *self-reported* pain (SMD 0.46) and function, with low-certainty evidence. There was no effect on objective physical tests; the authors say clinical value "is not yet established" ([Borg 2025](https://doi.org/10.1038/s41598-025-09415-y)) **[A]**.
- **Mind-body effects:**
  - **Supported:** measurable effects on how people feel.
  - **Not supported here:** effects on disease processes.

### *Undo It!*: lifestyle reverses heart disease
- **The Lifestyle Heart Trial** (5-year follow-up) ([Ornish 1998](https://doi.org/10.1001/jama.280.23.2001)) **[A]**:
  - **Arteries:** coronary narrowing regressed slightly in the intensive-lifestyle group (by 3.1 percentage points) and progressed in controls (by 11.8 points).
  - **Cardiac events:** 25 among 28 patients, against 45 among 20 controls.
  - **Limits:**
    - The trial is very small (48 patients at five years).
    - Its outcomes are surrogate (artery narrowing) or event counts.
    - An erratum exists.
- **Status [I]:** a real randomised finding, but too small to settle the question. Replication at scale was not checked.

### Functional medicine (*Young Forever*)
- **The only study checked** is a Cleveland Clinic cohort ([Beidelschies 2019](https://doi.org/10.1001/jamanetworkopen.2019.14017)) **[A]**:
  - At 6 months, patients' self-rated physical health improved more than at a family practice (1.59 against 0.33 points on PROMIS; 398 matched pairs).
  - At 12 months the matched comparison was not significant. A subgroup of 91 pairs with data at both 6 and 12 months still differed.
- **Strength:** an observational study of self-reported outcomes; the authors call for prospective studies. This is weak support, honestly stated [I].

### The critics (Offit; Singh and Ernst)
- **Their main empirical point, harm from supplements, is supported:**
  - An estimated **23,000 US emergency department visits a year** (2004-2013) were attributed to supplements.
  - In young adults these were mostly heart symptoms from weight-loss and energy products.
  - In people over 65, mostly choking or swallowing problems with pills.
  - Source: [Geller 2015](https://doi.org/10.1056/NEJMsa1504267) **[A]**.
- **Their broader verdicts on acupuncture, homeopathy and chiropractic were not checked** in this batch. Doc 14 links the NCCIH pages.

### Not checked in H1
- Attia, Chatterjee, Maté, van der Kolk, Perlmutter, Kaptchuk: no claim was checked.
- Fung: see the [nourishment theme](nourishment-worked-theme.md) for the intermittent-fasting evidence.
- Lustig: see [food-processing.md](food-processing.md).

## 3. Interactions: what the evidence shows
- **Who takes supplements:**
  - **70%** of US adults aged 60 and over used a supplement in the past 30 days (2011-2014).
  - 29% of users took four or more.
  - Use was *more* likely among people on three or more prescription drugs.
  - Source: [Gahche 2017](https://doi.org/10.3945/jn.117.255984) **[A]**.
- **Who tells their doctor:** pooled across observational studies (2003-2016), only about **33%** of people using biologically based complementary medicine had told their medical provider (95% CI 24-43%; rates ranged from 7 to 80%) ([Foley 2019](https://doi.org/10.1038/s41598-018-38279-8)) **[A]**. Reasons given:
  - nobody asked
  - fear of disapproval
  - believing it unimportant or safe
  - believing the provider knows little about it
- **Warfarin, the best-documented case:** a systematic review found reports that **45 herbs, foods or supplements strengthened** warfarin's effect (raising bleeding risk) and 23 weakened it ([Tan 2021](https://doi.org/10.1111/bcp.14404)) **[A]**.
  - Bleeding events ran from minor to fatal intracranial bleeding.
  - Named examples include ginkgo, St John's wort, cranberry, green tea, ginger and chamomile tea.
  - Many of these are case-level reports.
- **St John's wort, the strongest mechanism:** it induces CYP3A4 and P-glycoprotein through PXR activation, lowering levels of ciclosporin, tacrolimus, digoxin, indinavir, warfarin, simvastatin, oral contraceptives and others ([Nicolussi 2020](https://doi.org/10.1111/bph.14936)) **[A]**.
  - In 2000 this caused acute rejection in two heart transplant patients.
  - **Induction scales with hyperforin content**, so products differ.
  - **Conflict:** three of the four authors work for a St John's wort manufacturer. The mechanism is independently well established [U: general knowledge, not re-checked].
- **Official consumer statement [O]:** NIH ODS names vitamin K reducing warfarin's effect, and St John's wort speeding the breakdown of many medicines, including some antidepressants and birth control ([ODS](https://ods.od.nih.gov/factsheets/WYNTK-Consumer/)).

### Interaction data we could use
| Source | Terms found | Use for the Codex |
|---|---|---|
| NCCIH pages and herb-drug digest | US federal work [I] | quote and link |
| NIH ODS fact sheets | US federal work; policy page 404 [I] | likely quote and link; confirm |
| NIH DSLD (label database) | API answers without a key; terms not read | product contents as **company disclosure** |
| LiverTox (NIH) | not read: blocked by a browser check | unknown |
| MedlinePlus herbs | **copyrighted** (Natural Medicines), licensed only for MedlinePlus [O] | link only |
| DrugBank | **CC BY-NC 4.0** with an academic licence; commercial use paid [O] | research only |
| MSK About Herbs | all rights reserved [O] | link only |
| Natural Medicines | commercial subscription [U] | only by licence (owner's decision; a purchase) |

- **[I]** No open, reusable, curated herb-drug interaction database was found. The open route is official US pages (NCCIH, ODS) and primary literature, cited case by case.
- **[I]** A full interaction checker would need a licensed database. That is an owner decision for later, not a research step.

## 4. What the answer would do [R]
For "I take X; can I also take Y [herb or supplement]?":
1. **Short answer first:** what is known about X with Y, at its real strength. That might be "a well-documented interaction", "case reports only" or "no data found", and "no data" is not "safe".
2. **Always**, when a prescription drug is involved:
   - tell your prescriber or pharmacist what you take
   - do not stop a prescribed drug on your own
3. **Strong-signal pairs** are named plainly: St John's wort with transplant drugs, HIV drugs, contraceptives and antidepressants; anything that changes warfarin's effect.
4. **Doors:** what the integrative clinicians argue · what the critics argue · what trials show · what the product label says (company disclosure).
5. **Never:**
   - "natural means safe"
   - "a medical degree settles it"
   - present one author's protocol as the library's advice

## Weaknesses
- **No book was read.** H2 could read publishers' own descriptions, which count as company statements.
- **Abstracts only** for all evidence.
- **Two of the four interaction and CGM reviews have industry authors** (Jarvis: Abbott; Nicolussi: a St John's wort maker).
- **Unverified standing:** 14 of 16 authors' credentials, and Casey Means's current status.
- **Budget:** about 46 reads against about 35 planned (Open Library 18 incl. 2 retries, PubMed 16 incl. 4 retries, pages 10, searches 2).

## Next (H2)
- Verify the authors' standing from institutional pages or licensing boards.
- Read the publishers' descriptions.
- Check one claim each for Attia, Maté, van der Kolk and Perlmutter.
- Read the NCCIH herb-drug digest in full.
- Retry LiverTox.
- Read the DSLD terms.
