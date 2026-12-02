# Food knowledge infrastructure

Accessed 2026-12-01. Basis: **[P]** official page or live API read; **[S]** search result only; **[I]** interpretation; **[R]** recommendation. Regulatory statements carry jurisdiction and date. Data: [food-data-sources.csv](../registries/food-data-sources.csv).

## Short answer
1. **What is on the label is well covered and open. How the food was grown, fed and raised mostly is not.** No public database found answers "what were these cows fed?" across products.
2. Use **two open sources together**: Open Food Facts for barcode lookup, USDA FoodData Central for composition. They differ in origin, so disagreement is informative.
3. **Do not build a universal score.** Explain the product instead.
4. Company-level farming facts need a small, hand-researched registry, with "not disclosed" as a normal value.

## Live probe: Open Food Facts
The service returned 503 for most requests, including one later retry; three categories answered. United States, 20 products each; two ordered by scan popularity, breads in default order. Small sample, not a coverage estimate.

| Filled in | Breads | Wheat flours | Peanut butters | Of 60 |
|---|---|---|---|---|
| Ingredients | 20 | 20 | 19 | **59** |
| NOVA group | 20 | 16 | 18 | **54** |
| Any label or claim | 15 | 14 | 18 | **47** |
| Stores | 9 | 5 | 9 | 23 |
| Origin of ingredients | 2 | 2 | 4 | **8** |
| Place of manufacture | 2 | 0 | 6 | **8** |
| Packer/plant code | 1 | 1 | 1 | 3 |

Records reported by category: breads 10,739; peanut butters 1,295; wheat flours 99. The parquet export held 4,906,108 rows worldwide **[P]**. Filled does not mean correct: the project gives no assurance of accuracy **[P]**, and no independent audit against physical labels was found. Availability failures mean a local copy of the nightly export, not live calls, if ever built **[R]**.

**Terms [P]:** database ODbL, contents DbCL, images CC BY-SA; commercial use allowed with attribution and share-alike on adapted databases. Limits: 15 product reads and 10 searches a minute per IP; counted per user when requests come from users' devices.

## Live probe: USDA FoodData Central
| | Foundation Foods | Branded Foods |
|---|---|---|
| Origin | USDA laboratory analysis | **Company-submitted label data** |
| Nutrients per food (five queries) | 35 to 82 | 11 to 16 |
| Ingredients | none | 110 of 125 sampled |
| Barcode | none | 125 of 125 |
| Update | April and October | Monthly |
| Size | small | over 450,000 products (Aug 2026) |

**Findings**
- CC0; 1,000 requests an hour; October 2026 files available **[P]**.
- Newest modified date among the 125 top-ranked branded results was **October 2023**, oldest July 2017. Relevance-ranked, so not a staleness rate, but **always show the record's date** **[I]**.
- USDA's 2024 quality note: discontinued products are **not removed** **[P]**. Random sampling and outlier checks are by the data partner; no published error rate found.
- The submission form's required fields are barcode, brand owner, description, label nutrients, ingredients, serving, market. **Farm source, feed, animal practices and processing method are not among required or optional fields [P].** More querying cannot find them.
- A loose search for "whole milk" matched 164,091 branded records: search is not product identification. Match by barcode.

**Recheck with a personal API key (session 8, 2026-12-01)** **[P, live]**
- Branded records matching a wildcard search: **434,090**.
- **The API cannot give a random sample.** Both `foods/search` and `foods/list` refuse any request where page size × page number exceeds the results limit ("pageSize * pageNumber exceeded upper search results limit"; page 1,500 × 200 refused, page 60 × 200 accepted). Only the first ten-thousand-odd records of any ordering are reachable. A representative sample needs USDA's bulk download (CC0); not done here, because bulk ingestion is outside this phase without the owner's approval **[R]**.
- Publication dates of branded records run from **2019-04-01** (oldest) to **2026-11-19** (newest), sorting by publication date both ways. The database is being updated, and old records remain alongside new ones. The 2019 floor is probably the date the branded set was loaded, not the age of the label data (modified dates back to 2017 were seen in session 4) **[I]**.
- The session-4 conclusion stands and needs no larger sample: origin, farm and processing fields **do not exist** in the submission form, so no query can find them.

## Other sources
- **FDA recalls:** openFDA, weekly, from 2004, CC0 unless marked; 1,196 reports dated in 2026 as of the 25 Nov update **[P]**. FDA tells users not to rely on it for medical decisions. **Meat and poultry recalls are FSIS**, whose API refused access (403). Showing FDA alone as "recalls" would be a dangerous gap.
- **Organic operations:** USDA Organic Integrity Database; USDA says full data can be downloaded **[S]**; site refused our connection. It certifies **operations**, not proof about a package in hand **[I]**.
- **Residues:** USDA Pesticide Data Program, "the most comprehensive pesticide residue database in the U.S." by its own description **[P]**. Samples commodities, not brands.
- **Composition elsewhere:** UK CoFID (Open Government Licence; last updated 2021) **[P]**; FSANZ website CC BY 4.0 unless noted **[P]**, database page not checked; New Zealand over 3,400 foods, copyright held, August 2026 release **[P]**; Canada open licence allows commercial use **[P]**, nutrient file page timed out. Ireland: not researched.
- **Vocabulary:** **FoodOn, CC BY 4.0**, farm to fork, successor to LanguaL per LanguaL's own site; over 9,600 product categories **[P]**. FoodEx2 (EFSA) for exposure work; maintained yearly. **[R]** Adopt FoodOn identifiers for ingredients and processes.
- **Barcodes:** Verified by GS1 public lookup requires accepting terms per IP; bulk and API access through national offices **[S]**; cost unknown.
- **Retail:** Kroger developer API and Instacart platform exist; storage and display terms unread **[S]**. Walmart: nothing found. Assume no storing of price or stock.
- **EU health claims graph:** 260 authorised claims, Maastricht, MIT licence **[P/S]**. Authorised claims are a regulatory category, not all that is true.
- **Traceability:** US FDA rule requires company records for listed foods; compliance **20 July 2028** **[S]**. It is not a public database.

## Regulatory statements affecting labels on evidence
- **US, GRAS.** FDA proposed on **11 Aug 2026** ([Federal Register](https://www.federalregister.gov/documents/2026/08/11/2026-16296/substances-generally-recognized-as-safe), docket FDA-2025-N-3262) to require notices for substances claimed GRAS; comments close **9 Dec 2026** **[P]**. Notification would not be approval, and current voluntary practice continues until a final rule **[S]**. So today a substance may be used under a company's own conclusion that FDA was never sent. Record *who* made each determination.
- **US, "ultra-processed".** A proposed federal definition was reported sent to interagency review in August 2026; not found published **[S]**. California enacted a definition in 2025 **[S]**. Never present a NOVA group as a legal status.
- **US, organic label tiers** (USDA page): 100 percent; at least 95 percent "organic"; at least 70 percent "made with"; below that only in the ingredient list **[P]**.
- NOVA reliability between assessors is inconsistent across studies, from low to moderate or high (academic review) **[S]**; industry submissions argue it is low **[S, advocacy]**. Show the group with "assigned by [source]" and the ingredient that led to it.

## Consumer apps
A fuller comparison is held until each company's claims are rechecked. One scoring method we read directly: [Yuka](https://help.yuka.io/l/en/article/ijzgfvi1jq-how-are-food-products-scored) states 60% nutrition (based on Nutri-Score), 30% additives and 10% organic, with a cap of 49 where an additive it considers high-risk is present **[P]**. Any single score embeds a choice of weights **[I]**.

## Instead of a score [R]
1. **What it is:** ingredients in order, each explained on tap.
2. **What was done to it:** process, and why.
3. **What its claims mean:** legal definition, who checks, what they do not guarantee.
4. **What evidence says**, with amounts and certainty.
5. **What is not disclosed**, plainly.
6. **Through your priorities** (budget, faith, animals, additives): matches and conflicts; no total.
7. **Other choices at your budget**, if known.
Each fact dated and sourced: *label (company) · laboratory · regulator · certifier · advocacy · volunteer entry*.

## Can existing pieces connect label, process, maker and evidence?
Product → ingredient: yes, with cleaning. Ingredient → FoodOn: partly. Ingredient → process: generic only. Product → certificate: rarely at package level. Product → farm or feed: **no**. Claim → study: ours to make. A research prototype exists for Indian food claim traceability ([FKG.in](https://arxiv.org/abs/2508.16117)) **[S]**.

## Not completed
Organic Integrity terms; FSIS API; EU additives database; FDA GRAS inventory fields; GS1 cost; retailer terms; Irish, Canadian, Australian and New Zealand database terms; OpenFoodTox (429); CDC and EPA tools; institutions; agricultural statistics; most of 10 planned Open Food Facts categories.


**Attribution.** Contains information from Open Food Facts, made available under the Open Database License (ODbL). USDA FoodData Central is the source of US composition data.
