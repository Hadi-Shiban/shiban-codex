# Existing knowledge infrastructure

Accessed 2026-12-01. Basis: **[P]** official page or live API read today; **[L]** recorded 2026-11-30 in our unpublished notes, not rechecked; **[S]** search result only; **[I]** interpretation; **[R]** recommendation. Table: [reuse-matrix.csv](../registries/reuse-matrix.csv).

## Short answer
Much of the scaffolding exists: research metadata, identifiers, citation styles, provenance vocabulary. Deep passage links exist **inside** some traditions. **No open layer was found that connects human questions to passages across traditions.** That is the original contribution: smaller than building everything, and not small. **[I; a few searches, not proof of absence]**

## What we tested live
Read-only calls, small samples; counts change.

**Passage links.** Sefaria returned **748 links** for one verse (Leviticus 19:18): 190 quoting commentaries, 115 halakhah, 100 commentary, 92 Chasidut and more **[P]**. SuttaCentral returned parallels at whole-sutta and section level for MN 10 **[P]**. Not every link is interpretation.

**Human-experience topics.** Sources listed by Sefaria for our atlas words **[P]**:

| death 504 | fasting 284 | love 234 | food 178 | anger 174 | sleep 131 | forgiveness 124 | suffering 95 |
|---|---|---|---|---|---|---|---|
| **happiness 38** | **compassion 28** | **fear 17** | **grief 14** | **loneliness 8** | healing 0 | breath 0 | purpose 0 |

A zero means no source under that English slug, not that Judaism is silent. The words themselves are ours: an atlas built on English emotion words will misfit traditions **[I]**.

**Intellectual lineage.** Wikidata "influenced by" for 15 authors: Spinoza 18, Alan Watts 6, **the other 13: none**, including Epictetus, Nagarjuna, Al-Ghazali, Shankara, Yogananda, Krishnamurti, Ruiz and Kimmerer **[P]**. All 15 had a VIAF identifier and an Open Library link. So: excellent for *identity*, unusable for *lineage*. Absence is not evidence of no influence; several traditions record lineage elsewhere, such as teacher to student.

**Editions and translators.** Open Library, share of sampled editions naming any contributor: Meditations 2 of 50, Tao Te Ching 2 of 50, Bhagavad Gita 17 of 41, Four Agreements 2 of 12, Charaka Samhita 3 of 3. Two top results were weak: the Meditations record begins in 2003, and the Tao Te Ching record lists translators as authors **[P]**. **Edition and translator records must be made by hand for every text we use. [R]**

**Volume is not relevance.** OpenAlex returned 17,924 works for "Ayurveda digestion" and 3,346 for "curanderismo" **[P]**. Curation is the work.

**Licences vary within one verse.** Sefaria's English and other versions of Leviticus 19:18 included public domain, CC BY, CC BY-NC, all-rights-reserved and unknown **[P]**. Rights must be stored per version.

## Who already connects what
| Connection | Best existing source | State |
|---|---|---|
| Author to works; identifiers | Wikidata, VIAF, Open Library | Good |
| Work to editions to translators | Open Library, library catalogues | Poor in sample |
| Work to citations | OpenAlex, OpenCitations, Crossref | Good for journals |
| Claim to supporting study | Nanopublications, ORKG, Scite | Partial; Scite proprietary |
| Retraction | Crossref Retraction Watch | Good, CC0 [L] |
| Passage to commentary | Sefaria | Excellent, one tradition |
| Passage to parallel | SuttaCentral; OpenBible cross-references (~340,000) | Good, one tradition each |
| Topic to passage | Sefaria topics; OpenBible topics (popular votes) | Uneven |
| Philosopher and idea relations | InPhO | Exists; **CC BY-NC-SA** [P] |
| Author to tradition | Wikidata religion, movement | Thin; sensitive for living people |
| Great ideas to passages | Syntopicon: 102 ideas, ~163,000 references [S] | Commercial; Western canon; no open release found |
| Tradition-level comparison | Database of Religious History, open access [S] | Groups and practices, not passages |
| Practice to studies | None found | Gap |
| Passage across traditions by human question | **None found** | Gap: ours |

## Terms that change plans
- **Sefaria's links dataset is CC BY 4.0**, commercial use allowed with attribution **[P]**; its texts are per version, unknown treated as CC BY-NC; code GPL-3.0; its MCP server is MIT **[P]**. Its separate "Powered by" listing excludes projects that promote another religion; that governs the listing, not the CC BY licence **[P]**. General terms page did not render; still unread.
- **OpenAlex:** data free; API needs a key with **$1 free use a day for an entire app**, not per user; whole snapshot free, about 745-770 GB compressed, ~626M records **[P]**. Cache the papers we cite.
- **Semantic Scholar:** licence set record by record, some CC BY-NC **[P]**. Prefer OpenAlex.
- **OpenCitations:** CC0, commercial use explicit **[P]**. **Wikidata:** CC0 **[P]**. **VIAF:** ODC-BY **[P]**.
- **Open Library API:** not for high-traffic commercial use; use monthly dumps **[P]**.
- **Standard Ebooks:** its work is CC0; files public domain in the US; bulk and full feeds are for patrons **[P]**. Good edition quality and named translators deserve a check.
- **Perseus texts:** CC BY-SA 4.0 in the repositories **[P]**; website bars named AI bots [L]. Use the repositories only.
- **SuttaCentral:** CC0, with a request about generative-AI datasets (recorded 2026-11-30); licensing page unreadable. Ask first.
- **InPhO:** non-commercial and share-alike **[P]**. Study only unless permission.
- **OpenBible:** CC BY, but Scripture there is ESV, copyrighted **[P]**. Use references, not text. Topics are crowd votes: popularity, not scholarship.

## Recommended core [R]
**Adopt as vocabulary:** IFLA LRM for work, expression and edition; W3C PROV ideas for derivation and quotation; Web Annotation quote selectors; CSL-JSON for citations; SKOS with caution.
**Integrate:** Crossref with Retraction Watch, OpenAlex, OpenCitations, Wikidata and VIAF identifiers, ROR and ORCID where present.
**Integrate per tradition:** Sefaria links, STEPBible, SuttaCentral (after asking), Perseus repositories (share-alike).
**Study:** Sefaria topics and assistant, Scaife reader, InPhO, Syntopicon, DRH, QuoteKG, PaperTrail.
**Do not adopt now:** full RDF store, CIDOC CRM, BIBFRAME records, TEI authoring, automatic knowledge-graph building. Each is heavier than a small curated library needs. Keep identifiers so data can be exported later.

## Not completed
ROR (rate-limited), ORCID file policy, id.loc.gov, Europeana, DPLA, IFLA main page, Scite API (refused); WorldCat terms; ORKG licence; Zotero API terms; Local Contexts Hub costs; Quran concordances; versification sets for Gita, Stephanus and Bekker; Semantic Scholar coverage; institutions and researchers; deep case studies beyond Sefaria.
