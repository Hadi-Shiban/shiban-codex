# 04. Digital Libraries, Databases and APIs

Accessed 2026-11-30 unless noted. Research, not legal advice. Machine-readable twin: a working file (not released) (not released) (153 resources). Legal doctrine is in document 07; safety use of drug/herb data in 14.

## 1. How to read this

**Assumption.** The app is judged as **commercial** (paid, subscription, or funded by a business). That is the strictest reading; if it became a genuinely non-commercial project, about a dozen Tier 4 resources would become easier, though not automatically free.

**Four separate permissions.** Having one does not give you the others:
1. **Read** it on a website.
2. **Store and index** it (a search index, or "embeddings": numeric fingerprints of passages used for semantic search).
3. **Retrieve and quote** it inside an answer. This is RAG, retrieval-augmented generation.
4. **Train or evaluate** a model on it.

**Licence words.** *CC0 / public domain (PD)*: no conditions. *CC BY*: credit. *BY-SA* (share-alike): adapted versions must carry the same licence. *NC*: no commercial use. *ND*: no altered versions, including translations. *PD in the US* does not mean PD in Mexico or Europe; a *modern translation* of an ancient text has its own copyright. *Database right*: EU/UK protection of a collection even if each item is free.

**Tiers.** 1 ingest now · 2 API/live use, or conditional on per-item filtering or one confirmation · 3 link only · 4 licence, permission or partnership first · 5 avoid or restricted. A tier is a [RECOMMENDATION], not a legal finding.

**V (verification).** F = the resource's own licence/terms or authoritative record read · P = site reached but the decisive terms not found · S = search snippet only · B = blocked, so not read · N = not checked. **[U]** = unverified; from general knowledge. Of 153 rows: 83 F, 38 P, 25 B, 4 S, 3 N. **A Tier 1 row that is not F must be confirmed by a person in a browser before ingestion**; its tier is a forecast.

"Blocked" partly means the site refuses automated readers, which is itself useful information. No block was circumvented.

## 2. Tiered recommendation

### Tier 1: ingest now (per-item licence recorded)
| Purpose | Use | Why |
|---|---|---|
| Buddhist canon | SuttaCentral `bilara-data` | CC0, segment-aligned Pali with translations; rare combination of clean rights and clean structure |
| Bible | WEB, BSB, RV1909 via helloao/eBible; STEPBible; Open Scriptures Hebrew | PD/CC BY, no key |
| Jewish texts | Sefaria export, **filtered to PD, CC0, CC BY, CC BY-SA** | Per-version licence field |
| Qur'an | Tanzil Arabic text, verbatim | CC BY 3.0 with a no-change condition |
| Classics | PerseusDL and First1KGreek **GitHub** repos | CC BY-SA 4.0 TEI |
| General PD books | Standard Ebooks, Wikisource, Project Gutenberg*, EEBO-TCP*, BHL, Wellcome* PD items | Use these instead of "wrapper" sites that restrict PD texts |
| Sanskrit | Digital Corpus of Sanskrit | CC BY 4.0, no translations |
| Regulator-grade herbs | **EMA HMPC monographs** | Commercial reproduction expressly allowed with acknowledgement |
| Drugs and nutrition | openFDA, RxNorm, MeSH, FoodData Central, Duke CSV, DailyMed* | CC0/US Government |
| Consumer health | MedlinePlus PD parts, CDC, NCCIH*, NIH ODS*, LiverTox*, LactMed* | Largely PD, with conditions |
| Literature | PubMed, PMC OA **commercial groups**, OpenAlex, Crossref, Retraction Watch | Open and documented |
| Rights metadata | Wikidata, Local Contexts label vocabulary | Infrastructure, not content |

\* not fully verified; human confirmation first.

### Tier 2: API, live use or conditional
Quran Foundation API; QuranEnc; BDRC PD works; GRETIL/SARIT (per header); Kanripo; Internet Archive and LoC (per item); DOAB/OAPEN CC BY titles; Europe PMC; NCBI Bookshelf OA; ClinicalTrials.gov; Health Canada; Common Corpus (filtered); plant-name authorities.

### Tier 3: link only
SEP, IEP, MSKCC About Herbs, NICE (outside the UK), New Advent, Vatican.va, HathiTrust, bioRxiv, Gallica/BNE, WHO TM Global Library and others.

### Tier 4: licence or partner
**Content partners worth a letter:** 84000, BDK America, dhammatalks.org, Lotsawa House, CBETA, OpenITI, Usul, Baha'i International Community, UNAM, WHO, AHRQ (USPSTF), NIIMH/CCRAS, OpenStax, Harvard IDI. **Commercial data:** NatMed, DrugBank, API.Bible, Cochrane, ABC Commission E.

### Tier 5: avoid or restricted
Chinese Text Project (scraping), Perseus website crawling, sacred-texts bulk copying, Google Books API in a paid app, TKDL, NAPRALERT (registration down), TCMSP/HERB, JSTOR, medRxiv for health answers, Native American Ethnobotany DB in v1, GitHub "scripture JSON" repos whose translation rights are unproven.

## 3. Tables by domain

### 3.1 General libraries, national libraries, open books and AI datasets

| Resource | Materials · formats · languages | API / bulk / full text | Licence | Commercial | AI indexing / retrieval | Cost · limits | Tier | V | Notes |
|---|---|---|---|---|---|---|---|---|---|
| [EEBO-TCP / ECCO-TCP / Evans-TCP](https://www.textpartnership.net) | General (early English); TEI, TXT; English | API: GitHub; bulk: yes; text: yes | PD/CC0 by phase [U] | yes [U] | unknown | free; n/a | 1 | P | Bulk download confirmed; per-phase licence not retrieved. Early herbals (Gerard, Culpeper). |
| [Project Gutenberg](https://www.gutenberg.org) | General; EPUB, TXT, HTML [U]; 60+ [U] | API: No official content API (catalogue feeds) [U]; bulk: mirrors/rsync [U]; text: yes | US public domain texts; "Project Gutenberg" name is a trademark with royalty terms | yes for text with PG name/licence stripped; royalty when trading on the name | unknown | free; unknown | 1 | S | Site answered HTTP 503 (Retry-After 6 h) on the access date. 20% royalty figure seen only in secondary copies. PD in US only; check other countries. Some titles are copyrighted and marked so [U]. |
| [Standard Ebooks](https://standardebooks.org) | General; EPUB, XHTML source; English | API: OPDS/Atom feeds; bulk: feeds for patrons/projects [U]; text: yes | CC0 on their work; underlying text believed US PD | yes | not restricted | free; feed access conditions not read; unknown | 1 | F | Best-quality clean text; small literary/philosophy catalogue. US-only PD caveat. |
| [Wellcome Collection](https://developers.wellcomecollection.org) | Medical history; JSON, IIIF, OCR; many | API: catalogue + IIIF; bulk: snapshots [U]; text: yes | per item (PD/CC BY/CC BY-NC) [U]; dev site CC BY 4.0 | per item | unknown | free; unknown | 1 | P | Collection terms URL 404. Use PD-marked items only. |
| [Wikidata](https://www.wikidata.org) | Metadata; JSON, RDF; 300+ | API: SPARQL/REST; bulk: dumps; text: no | CC0 (structured data) | yes | unrestricted | free; query limits [U] | 1 | F | Backbone for people, works, plants, identifiers. |
| [Wikisource](https://en.wikisource.org) | General; wikitext, XML, EPUB; 70+ [U] | API: MediaWiki API; bulk: dumps; text: yes | PD or free licence per work; contributors' text CC BY-SA 4.0/GFDL | yes (fair use content banned) | allowed under licence; API etiquette applies | free; paid Enterprise; see Wikimedia API rules | 1 | F | Check each page's licence template; a user-made translation is CC BY-SA. Keep source-scan link. |
| [Common Corpus](https://huggingface.co/datasets/PleIAs/common_corpus) | AI dataset; Parquet; many | API: HF; bulk: yes; text: yes | per-document; PD or free | yes (card states commercial) | built for AI | free; n/a | 2 | F | 2.27 trillion tokens; OCR noise; citations/pages weak. Filter by licence field. Not a citation-grade source. |
| [DOAB](https://doabooks.org) | Open books; XML, CSV; many | API: OAI-PMH [U]; bulk: metadata yes; text: links | metadata CC0 [U]; books per-licence | per book | per licence | free; unknown | 2 | P | Terms URLs changed (404). Many academic OA books are BY-NC-ND. |
| [Internet Archive](https://archive.org) | General; PDF, OCR text, EPUB; many | API: yes (metadata, search, download); bulk: yes; text: yes | item-by-item; IA does not guarantee copyright status | item-by-item | Publishes a guide FOR AI agents; not a content licence | free; must send descriptive User-Agent incl. AI model | 2 | F | Terms page is script-rendered (not retrieved). Lending library is not ingestible. OCR quality varies. |
| [Library of Congress](https://www.loc.gov/apis/) | General; JSON, images; many | API: JSON/YAML; bulk: yes; text: yes | LoC generally does not own rights; item-level | item-level | unknown | free; legal page: no more than 10 requests/min by programs; API page has its own table | 2 | F | Public domain items only after rights check. |
| [OAPEN](https://oapen.org) | Open books; PDF, XML metadata; many | API: yes [U]; bulk: yes [U]; text: yes | per book | per book | per licence | free; unknown | 2 | P | Good for scholarship on traditions; keep only CC BY/BY-SA. |
| [Open Library](https://openlibrary.org/developers) | Metadata; JSON, TSV; many | API: yes; bulk: monthly dumps; text: no | IA asserts no new rights; some rights unclear | not as backend for high-traffic commercial service; use dumps | unknown | free; 3x limit if identified | 2 | F | Use for ISBN/edition matching from dumps. |
| [Open Textbook Library](https://open.umn.edu/opentextbooks/) | Education; various; English | API: OAI/JSON [U]; bulk: no; text: links | site CC BY 4.0; books vary | per book | per book | free; unknown | 2 | F | Discovery layer. |
| [Wikimedia Enterprise](https://enterprise.wikimedia.com) | Metadata; JSON, HTML; 350+ | API: yes; bulk: yes; text: yes | source licences (CC BY-SA etc.) | yes | marketed for LLM grounding | free tier; paid bespoke; QPS limits by account | 2 | F | Only if live freshness is needed. |
| [Biblioteca Digital Hispanica (BNE)](https://www.bne.es) | General (Spanish); PDF; Spanish | API: unknown; bulk: unknown; text: yes | unknown | unknown | unknown | free; unknown | 3 | B | 403. Potential for early Spanish materia medica. |
| [Biblioteca Digital Mexicana](http://bdmx.mx) | Mexico; images; Spanish, Nahuatl | API: no; bulk: no; text: images | unknown | unknown | unknown | free; unknown | 3 | P | Codices and relaciones; placeholder text on the live home page suggests weak maintenance. |
| [Digital Library of India / NDLI](https://ndl.iitkgp.ac.in) | General (India); PDF; Indic+English | API: unknown; bulk: unknown; text: links to holders | contributor-specific; unknown | unknown | unknown | free; unknown | 3 | P | NDLI home reached; no licence found. DLI scans live on IA with unreliable PD flags [U]. |
| [DPLA](https://pro.dp.la) | General; JSON; English | API: yes [U]; bulk: yes [U]; text: links | metadata CC0 [U] | metadata | unknown | free; unknown | 3 | B | 403. |
| [Europeana](https://pro.europeana.eu) | General; JSON; many | API: yes [U]; bulk: yes [U]; text: links | metadata CC0 [U]; objects vary | per item | unknown | free; unknown | 3 | B | 403. |
| [Gallica (BnF)](https://gallica.bnf.fr) | General; IIIF, OCR; French+ | API: yes [U]; bulk: yes [U]; text: yes | commercial reuse of scans historically needs a paid licence [U] | conditional [U] | unknown | free/paid; unknown | 3 | B | 403. |
| [HathiTrust](https://www.hathitrust.org) | General; OCR, images; many | API: data/biblio APIs [U]; bulk: Hathifiles metadata; text datasets on request; text: PD page view | item-level; Google-digitised volumes carry Google terms | no: datasets are non-commercial research | no explicit clause found | free/application; bulk prohibited outside approved products | 3 | S | Site returns 403 to automated fetch. Use as a bibliographic verifier, by link. |
| [LibreTexts](https://libretexts.org) | Education; HTML, PDF; English | API: no public content API [U]; bulk: no; text: yes | per page (a page checked is CC BY 4.0) | per page | unknown | free; unknown | 3 | P | Licence varies within a single book. Terms redirect loop. |
| [Smithsonian Open Access](https://www.si.edu/openaccess) | General; JSON, images; English | API: yes; bulk: yes [U]; text: objects | CC0 for designated items [U] | yes for CC0 items [U] | unknown | free; api.data.gov key [U] | 3 | B | Terms page 403; Indigenous objects may carry cultural protocols. |
| [Trove (NLA)](https://trove.nla.gov.au/about/create-something/using-api) | General; JSON; English | API: yes, by application; bulk: application; text: newspapers | NLA API terms | depends on approved use level | "AI modelling/Machine learning" reviewed at a higher level; generative training listed as no approval | free; tiered | 3 | F | Marginal relevance. |
| [Institutional Books (Harvard)](https://huggingface.co/datasets/institutional/institutional-books-hl) | AI dataset; Parquet; many [U] | API: HF gated; bulk: yes; text: yes | IDI early-access terms over PD books | no: "solely for noncommercial purposes" | AI ok if noncommercial | free, gated; n/a | 4 | F | 983,004 PD volumes; contract forbids redistribution. Contact for commercial use. |
| [OpenStax](https://openstax.org) | Education; CNXML, PDF, web; English, Spanish, Polish [U] | API: CMS/GitHub; bulk: GitHub; text: yes | CC BY-NC-SA 4.0 in 4 repositories checked (psychology, A&P, sociology, philosophy) | no for those editions | not retrieved | free; n/a | 4 | F | Widely remembered as CC BY: no longer safe to assume. Older CC BY copies need archived proof. |
| [Google Books API](https://developers.google.com/books/terms) | Metadata; JSON; many | API: yes; bulk: no; text: previews only | Google API ToS | no fee-charging apps without Google's permission | unknown | free; quota [U] | 5 | F | A paid or subscription app is blocked without written permission. |
| [HathiTrust Research Center](https://www.hathitrust.org/htrc) | General; features; many | API: yes [U]; bulk: research only; text: non-consumptive | Non-Consumptive Use Policy | no | computational research only | free/member; unknown | 5 | S | UC Berkeley guide says HTRC is suspended at end Dec 2026; not confirmed at HathiTrust. |

### 3.2 Buddhism, Indology and Dharmic traditions

| Resource | Materials · formats · languages | API / bulk / full text | Licence | Commercial | AI indexing / retrieval | Cost · limits | Tier | V | Notes |
|---|---|---|---|---|---|---|---|---|---|
| [Digital Corpus of Sanskrit](https://www.sanskrit-linguistics.org/dcs/) | Indology; CoNLL-U, SQL; Sanskrit | API: GitHub; bulk: yes; text: yes | CC BY 4.0 (GitHub data readme) | yes | allowed under licence | free; n/a | 1 | F | About 5.66M tagged words; no translations. |
| [SuttaCentral (bilara-data)](https://github.com/suttacentral/bilara-data) | Buddhism; JSON segmented; Pali + many translations | API: GitHub; bulk: yes; text: yes | CC0 (141 of 143 publication records; 1 CC BY-SA 3.0, 1 blank) | yes | legally unrestricted; licensing web page not retrieved | free; n/a | 1 | F | Best single corpus found. Legacy translations on the website are NOT all CC0. Courtesy contact advised. |
| [BDRC (BUDA)](https://www.bdrc.io/access-policies/) | Buddhism; IIIF, RDF; Tibetan+ | API: linked data/IIIF [U]; bulk: partly; text: scans, some e-text | per work; PD works free; others restricted | PD works yes | Launched open AI dataset programme Dec 2025 | free registration; 20 pages first/last if not logged in | 2 | F | Restricts some PD tantric texts at tradition-holders' request: respect. |
| [GRETIL](https://gretil.sub.uni-goettingen.de) | Indology; TEI, TXT, HTML; Sanskrit, Pali, Tamil+ | API: no; bulk: zip/GitHub; text: yes | per file; commonly CC BY-NC-SA 4.0 [U] | per file; assume no | not stated | free; n/a | 2 | P | Read TEI header per text. Sanskrit base text PD; e-text edition may not be. |
| [SARIT](https://wujastyk.github.io/SARIT-corpus/about.html) | Indology; TEI; Sanskrit | API: GitHub; bulk: yes; text: yes | per text header | per text | not stated | free; n/a | 2 | F | Includes ayurvedic Sanskrit works [U]. |
| [Ambuda](https://ambuda.org) | Indology; HTML; Sanskrit | API: unknown; bulk: unknown; text: yes | unknown | unknown | unknown | free; n/a | 3 | P |  |
| [Avesta.org](https://www.avesta.org) | Zoroastrianism; HTML; English, Avestan | API: no; bulk: no; text: yes | unknown (PD SBE translations among others) | unknown | unknown | free; n/a | 3 | P |  |
| [Jain eLibrary](https://jainelibrary.org) | Jainism; PDF; many | API: no; bulk: no; text: scans | unknown | unknown | unknown | free, login; n/a | 3 | P |  |
| [Muktabodha](https://muktabodha.org) | Indology (Tantra); PDF, e-text; Sanskrit | API: unknown; bulk: unknown; text: yes | unknown | unknown | unknown | free; n/a | 3 | B | 406. Initiatory material: cultural review. |
| [Sanskrit Documents](https://sanskritdocuments.org) | Indology; ITX, PDF; Sanskrit | API: no; bulk: no; text: yes | personal use terms [U] | unknown | unknown | free; n/a | 3 | B | 403. |
| [SAT Daizokyo](https://21dzk.l.u-tokyo.ac.jp/SAT/) | Buddhism (Chinese); TEI; Chinese | API: unknown; bulk: unknown; text: yes | unknown | unknown | unknown | free; unknown | 3 | N | Not fetched. |
| [Vedic Heritage Portal](https://vedicheritage.gov.in) | Hinduism; HTML, audio; Sanskrit | API: no; bulk: no; text: audio, text | unknown | unknown | unknown | free; n/a | 3 | P |  |
| [WisdomLib](https://www.wisdomlib.org) | Indology; HTML; English | API: no; bulk: no; text: yes | mixed; terms page not found | unknown | unknown | free; n/a | 3 | B | Aggregates copyrighted and PD translations: go to original editions. |
| [84000](https://84000.co) | Buddhism (Tibetan); TEI, JSON, EPUB; English, Tibetan | API: GitHub; bulk: yes; text: yes | CONFLICT: ToU table CC BY-ND; prose and data-tei README CC BY-NC-ND 3.0 | ask; prose asks no commercial use | ML training expressly seen as fair use; quotation is separate | free; quotas at discretion | 4 | F | Glossary, RDF and translation memory CC BY. Ask for one letter resolving the conflict. |
| [Access to Insight](https://www.accesstoinsight.org) | Buddhism; HTML; English | API: no; bulk: offline zip; text: yes | per page; mostly CC BY-NC or "free distribution" | no: "provided that you do not charge any money" | not stated | free; n/a | 4 | F | Frozen; superseded by dhammatalks/SuttaCentral. |
| [Baha'i Reference Library](https://www.bahai.org/legal) | Baha'i; HTML, DOCX; many | API: no; bulk: no; text: yes | BIC terms | "Any use for a commercial purpose requires permission" | not stated | free; n/a | 4 | F | Integrity clause: must not misrepresent intent. |
| [BaniDB](https://www.banidb.com) | Sikhism; JSON; Punjabi, English+ | API: yes; bulk: yes [U]; text: yes | site states NPOSL-3.0 | non-profit licence: ask | not stated | free; unknown | 4 | F | Scripture integrity review; modern translations in copyright. |
| [BDK America](https://www.bdkamerica.org/tripitaka-list/) | Buddhism (Chinese); PDF; English | API: no; bulk: no; text: free PDFs | copyright BDK; reuse terms not found | unknown | unknown | free PDF; n/a | 4 | P | Free download is not a licence. Strong partner target. |
| [CBETA](https://www.cbeta.org) | Buddhism (Chinese); TEI P5; Chinese | API: yes [U]; bulk: GitHub; text: yes | CC BY-NC-SA 3.0 TW | no without prior consent of CBETA and base-text owners | not stated | free; n/a | 4 | F | Some works excluded even from CC (Yinshun, Taixu). |
| [dhammatalks.org](https://www.dhammatalks.org) | Buddhism; HTML, EPUB, PDF; English, Thai+ | API: no; bulk: ebooks; text: yes | CC BY-NC 4.0 | no: owner treats "any sale" as commercial | not stated; robots bars machine transcripts | free; n/a | 4 | F | Link, or ask. |
| [Digital Sanskrit Buddhist Canon](https://www.dsbcproject.org/pages/usage-policy) | Buddhism (Sanskrit); HTML; Sanskrit | API: no; bulk: no; text: yes | noncommercial educational; rights held by sources/UWest | no | "review, indexing and word search" | free; n/a | 4 | F |  |
| [Lotsawa House](https://www.lotsawahouse.org/about/terms) | Buddhism (Tibetan); HTML, EPUB; English + 8ish [U] | API: no; bulk: no; text: yes | CC BY-NC 4.0; metadata CC0 | no | crawl "for indexing" allowed | free; reasonable use | 4 | F | Index-and-link is arguably inside the terms; quoting in a paid app is not. |
| [Shabad OS database](https://github.com/shabados/database) | Sikhism; SQLite; Punjabi+ | API: npm; bulk: yes; text: yes | code MIT; content licence not established | unknown | not stated | free; n/a | 4 | P |  |
| [gita/gita dataset](https://github.com/gita/gita) | Hinduism; JSON; Sanskrit, Hindi, English | API: GitHub; bulk: yes; text: yes | repo licence not established for translations | unknown | unknown | free; n/a | 5 | P | Code licence does not cover modern translators' rights. |
| [sacred-texts.com](https://sacred-texts.com) | Multi-tradition; HTML; English | API: no; bulk: sold/not permitted by robot; text: yes | per file; ISTA site terms | restricted: products incorporating ISTA texts in entirety need permission | bulk robots violate terms; AI not mentioned | free; robots.txt | 5 | S | 403 to fetch. Use its bibliography to find the same PD edition at Gutenberg/IA/Wikisource. |

### 3.3 Judaism, Christianity, Islam

| Resource | Materials · formats · languages | API / bulk / full text | Licence | Commercial | AI indexing / retrieval | Cost · limits | Tier | V | Notes |
|---|---|---|---|---|---|---|---|---|---|
| [bible.helloao.org](https://bible.helloao.org/docs/) | Christianity; JSON; 1,518 translations | API: yes, no key; bulk: yes; text: yes | per translation; no added terms | per translation | adds no restriction | free; none published | 1 | F | Includes PD BSB and WEB. 777 translations are BY-NC-ND: filter by licence. |
| [eBible.org](https://ebible.org) | Christianity; USFM, USFX, HTML; 1000+ [U] | API: download; bulk: yes; text: yes | PD, CC and permissions lists | per translation | not stated | free; n/a | 1 | F | WEB is PD (name trademarked [U]). |
| [Open Scriptures Hebrew Bible](https://github.com/openscriptures/morphhb) | Judaism/Christianity; OSIS XML; Hebrew | API: GitHub; bulk: yes; text: yes | text PD; morphology CC BY 4.0 | yes | allowed | free; n/a | 1 | F |  |
| [Sefaria](https://www.sefaria.org) | Judaism; JSON, TXT; Hebrew, Aramaic, English+ | API: yes + MCP; bulk: GitHub/GCS export; text: yes | per version: PD, CC0, CC BY, CC BY-SA, CC BY-NC, unknown | per version; unknown treated as BY-NC | MCP servers offered for LLMs; terms page not retrieved | free; unknown | 1 | F | Ingest only PD/CC0/CC BY(-SA). Links graph CC BY. Many flagship English versions are NC. |
| [STEPBible data](https://github.com/STEPBible/STEPBible-Data) | Christianity; TSV; Hebrew, Greek | API: GitHub; bulk: yes; text: lexicons, tagged text | CC BY 4.0 | yes | allowed | free; n/a | 1 | F |  |
| [Tanzil (Arabic text)](https://tanzil.net/docs/Text_License) | Islam; TXT, XML, SQL; Arabic | API: download; bulk: yes; text: yes | CC BY 3.0 + no changes | yes, with attribution and link | not restricted | free; n/a | 1 | F | Verbatim only; include notice.  |
| [Quran Foundation (Quran.com) API](https://api-docs.quran.foundation/legal/developer-terms/) | Islam; JSON; many | API: yes (OAuth, key); bulk: Content Sync only; text: yes | contract, updated 2026-11-20 | yes: paid apps allowed, content not resold | RAG allowed; training, fine-tuning, EVALUATING models forbidden, no exceptions | free; quotas confidential | 2 | F | Re-sync at least every 7 days; other caches max 1 week; embeddings can count as content. |
| [QuranEnc / HadeethEnc](https://quranenc.com/en/home/api) | Islam; JSON, XML; many | API: yes; bulk: yes; text: yes | republish allowed with conditions (no modification, attribution) | not addressed in text read | not stated | free; unknown | 2 | F | Ask about paid app + AI quotation. Salafi-oriented institutional selection [INTERPRETATION]. |
| [SBLGNT](https://sblgnt.com) | Christianity; XML, TXT; Greek | API: download; bulk: yes; text: yes | CC BY 4.0 [U] | yes [U] | unknown | free; n/a | 2 | N | Connection failed. |
| [AlQuran.cloud](https://alquran.cloud/terms-and-conditions) | Islam; JSON; many | API: yes; bulk: on request; text: yes | free text; translations stay with translators | text yes; translations ask | not stated | free; soft per-IP limit | 3 | F |  |
| [Corpus Thomisticum](https://www.corpusthomisticum.org) | Christianity; HTML; Latin | API: no; bulk: no; text: yes | unknown | unknown | unknown | free; n/a | 3 | P |  |
| [Ganjoor / Shamela](https://ganjoor.net) | Islam/Persian; JSON, DB; Persian; Arabic | API: Ganjoor yes [U]; bulk: yes [U]; text: yes | unknown | unknown | unknown | free; unknown | 3 | P | Sites reached; no licence established. |
| [New Advent](https://www.newadvent.org) | Christianity; HTML; English | API: no; bulk: sold CD/USB [U]; text: yes | unknown (compilation copyright [U]) | unknown | not stated | free; n/a | 3 | P | PD Catholic Encyclopedia/Fathers: source from IA/Wikisource. |
| [Quranic Arabic Corpus](https://corpus.quran.com/license.jsp) | Islam; TXT; Arabic, English | API: download; bulk: yes; text: morphology | GNU GPL | copyleft | not stated | free; n/a | 3 | F | GPL on data is awkward; link. |
| [Vatican.va](https://www.vatican.va) | Christianity; HTML; many | API: no; bulk: no; text: yes | (c) Dicastero/LEV [U] | ask | unknown | free; n/a | 3 | B | Copyright URL 404. |
| [API.Bible](https://api.bible/terms-and-conditions) | Christianity; JSON; 2,000+ [U] | API: yes; bulk: limited; text: yes | contract + publisher licences | paid commercial plan; per-Bible licence | training prohibited, incl. CC content; AI text-to-speech barred without consent; RAG not explicit | free starter/paid; 5,000 calls/month on Starter (per helloao comparison) | 4 | F | 30-day refresh duty. Needed only for NIV-class translations. |
| [CCEL](https://www.ccel.org/about/copyright.html) | Christianity; XML, PDF, EPUB; English | API: no; bulk: no; text: yes | PD editions; CCEL asserts conditions | no: "Contact us for permission ... to use them commercially" | not stated; crawl-delay 10 | free; crawl-delay 10 | 4 | F | Take identical PD texts from Wikisource/IA instead. |
| [OpenITI](https://openiti.org) | Islam; mARkdown text; Arabic, Persian | API: GitHub/Zenodo; bulk: yes; text: yes | CC BY-NC-SA 4.0 (Zenodo, 2025-12-30 release) | no | non-commercial only | free; n/a | 4 | F | Built partly from Shamela etc.: upstream rights uneven. |
| [sunnah.com](https://sunnah.com/developers) | Islam; JSON; Arabic, English, Urdu | API: yes, key on request [U]; bulk: unknown; text: yes | unknown | unknown | unknown | free [U]; unknown | 4 | B | 403. English hadith translations are largely modern copyright [U]. |
| [Tanzil translations](https://tanzil.net/trans/) | Islam; TXT, XML; 40+ [U] | API: download; bulk: yes; text: yes | "non-commercial purposes only" | no | not stated | free; n/a | 4 | F | Even older translations are listed under this notice. |
| [Usul](https://usul.ai/terms) | Islam; web; Arabic, English | API: by agreement; bulk: prohibited; text: yes | proprietary corpus terms | no | prohibits training, TDM and building embedding/retrieval systems without authorization | freemium; n/a | 4 | F | Direct peer; partner or leave alone. |
| [fawazahmed0 hadith-api](https://github.com/fawazahmed0/hadith-api) | Islam; JSON; many | API: CDN; bulk: yes; text: yes | repo licence does not prove translation rights | unsafe | not stated | free; n/a | 5 | F | Provenance laundering risk. |

### 3.4 Classics, Chinese texts, philosophy

| Resource | Materials · formats · languages | API / bulk / full text | Licence | Commercial | AI indexing / retrieval | Cost · limits | Tier | V | Notes |
|---|---|---|---|---|---|---|---|---|---|
| [First1KGreek / Scaife](https://github.com/OpenGreekAndLatin/First1KGreek) | Classics; TEI; Greek, Latin | API: GitHub; bulk: yes; text: yes | CC BY-SA 4.0 | yes, share-alike | allowed | free; n/a | 1 | F | Includes medical authors such as Galen [U]. |
| [PerseusDL canonical-greekLit / latinLit](https://github.com/PerseusDL) | Classics; TEI; Greek, Latin, English | API: CTS/GitHub; bulk: yes; text: yes | CC BY-SA 4.0 unless noted | yes, share-alike | allowed under licence | free; n/a | 1 | F | Share-alike duty on adapted text; must offer modifications back to Perseus. |
| [Kanseki Repository (Kanripo)](https://github.com/kanripo) | Chinese; Mandoku TXT; Classical Chinese | API: GitHub; bulk: yes; text: yes | CC BY-SA 4.0 [U] | [U] | unknown | free; n/a | 2 | P | Catalogue repo reached; licence not confirmed. Includes medical class texts. |
| [Internet Encyclopedia of Philosophy](https://iep.utm.edu) | Philosophy; HTML; English | API: no; bulk: no; text: yes | (c) IEP and authors | unknown | not stated | free; n/a | 3 | P |  |
| [PhilPapers](https://philpapers.org) | Philosophy; JSON; many | API: yes [U]; bulk: no; text: links | unknown | unknown | unknown | free; unknown | 3 | B | 403. |
| [Stanford Encyclopedia of Philosophy](https://plato.stanford.edu/info.html) | Philosophy; HTML; English | API: no; bulk: no; text: yes | all rights; author-retained | no | may "crawl each entry for indexing"; only non-commercial distribution | free; crawl-delay 5 | 3 | F | Link + own summary. Ask before embedding in a paid app. |
| [Chinese Text Project](https://ctext.org) | Chinese; HTML, JSON; Chinese, English | API: yes, subscription; bulk: prohibited; text: yes | site terms | unknown | Explicit notice to LLMs/robots: no authorization; corrupts data for scrapers | free/subscription; institutional | 5 | F | Never scrape; risk of silently poisoned text. |
| [Internet Classics Archive](https://classics.mit.edu/Help/permissions.html) | Classics; TXT, HTML; English | API: no; bulk: no; text: yes | (c) presentation | no | not stated | free; n/a | 5 | F | Same PD translations at Wikisource/Gutenberg. |
| [Perseus Digital Library (site)](https://www.perseus.tufts.edu) | Classics; XML, HTML; Greek, Latin, English | API: legacy; bulk: no; text: yes | Tufts; personal use | no without authorization | robots.txt bars named AI bots from texts | free; n/a | 5 | F | Do not crawl: use GitHub. |

### 3.5 Biomedical literature, scholarly graphs, evidence

| Resource | Materials · formats · languages | API / bulk / full text | Licence | Commercial | AI indexing / retrieval | Cost · limits | Tier | V | Notes |
|---|---|---|---|---|---|---|---|---|---|
| [Crossref](https://www.crossref.org) | Scholarly graph; JSON; many | API: yes; bulk: annual files; text: no | mostly CC0/facts; abstracts keep publisher copyright | yes except abstracts | not restricted | free; Metadata Plus paid; polite: 10/s DOI lookup, 3/s queries | 1 | F | Includes Retraction Watch data (CC0): use for retraction checks. |
| [MeSH](https://www.nlm.nih.gov/databases/download/terms_and_conditions_mesh.html) | Vocabulary; XML, RDF; English | API: yes; bulk: yes; text: n/a | NLM terms | yes with attribution and currency | not restricted | free; n/a | 1 | F |  |
| [OpenAlex](https://help.openalex.org/access/pricing/) | Scholarly graph; JSON; many | API: yes; bulk: quarterly snapshot; text: links; PDF cache is paid sync | CC0 data | yes, explicitly | yes (store, index, build products) | $1/day free; prepaid; Member $20/day budget; Partner from $20,000; 10/s no key, 30/s free key | 1 | F | Pricing changed in 2026; one free key per app, not per user. |
| [PMC Open Access Subset](https://pmc.ncbi.nlm.nih.gov/tools/openftlist/) | Biomedical; JATS XML, TXT; English | API: yes (Cloud, OAI, BioC, E-utils); bulk: AWS; text: yes | per article; three commercial groups | group "Commercial use allowed": CC0, BY, BY-SA, BY-ND | stated aim includes enabling machine learning | free; only listed services allowed | 1 | F | Any other automated retrieval prohibited. ND: do not adapt/translate text. Includes retractions: exclude. |
| [PubMed / E-utilities](https://pubmed.ncbi.nlm.nih.gov/download/) | Biomedical; XML; English | API: yes; bulk: baseline + daily FTP; text: abstracts | NLM data terms; "some abstracts may be protected by copyright" | yes for data with attribution and currency duties | not restricted; abstracts third-party | free; 3/s, 10/s with key [U] | 1 | F | 40M+ citations. Show freshness; no PubMed logo/endorsement. |
| [Retraction Watch data (Crossref)](https://www.crossref.org/documentation/retrieve-metadata/) | Evidence integrity; CSV; n/a | API: yes; bulk: yes; text: n/a | CC0 | yes | unrestricted | free; as Crossref | 1 | F | Run before any paper is shown. |
| [ClinicalTrials.gov](https://clinicaltrials.gov/data-api/api) | Evidence; JSON, CSV; English | API: yes v2; bulk: yes; text: records | US Government terms (page script-rendered) | [U] | unknown | free; unknown | 2 | P | A registration is not evidence of efficacy. |
| [Directory of Open Access Journals](https://doaj.org) | Scholarship; JSON, CSV; many | API: yes; bulk: yes; text: links | journal and article metadata CC0 | yes (metadata) | unrestricted metadata | free; 2 req/s, bursts of 5 | 2 | F | Use as a predatory-journal filter. |
| [Europe PMC](https://europepmc.org) | Biomedical; XML, JSON; English | API: yes [U]; bulk: yes [U]; text: OA subset | per article [U] | per article | unknown | free; unknown | 2 | B | 403. |
| [NCBI Bookshelf](https://www.ncbi.nlm.nih.gov/books/) | Biomedical; XML; English | API: E-utils/OA subset; bulk: OA subset; text: yes | per book [U] | per book | per book | free; crawl-delay 5 | 2 | B | Site serves a reCAPTCHA check to automated reads. |
| [Unpaywall](https://unpaywall.org) | Scholarly graph; JSON; n/a | API: yes [U]; bulk: yes [U]; text: links | CC0 [U] | yes [U] | unknown | free; 100k/day [U] | 2 | P | Script-rendered. Data also inside OpenAlex. |
| [arXiv](https://info.arxiv.org/help/api/tou.html) | Scholarship; PDF, TeX; English | API: yes; bulk: S3; text: yes | per paper; metadata CC0 [U] | per paper | per licence | free/AWS; 1 per 3 s [U] | 3 | F | Low relevance. |
| [bioRxiv](https://www.biorxiv.org/tdm) | Biomedical preprints; MECA/XML; English | API: yes; bulk: S3 requester-pays; text: yes | author-chosen | per preprint | TDM ok; must link back, not re-host; no redistribution | AWS fees; n/a | 3 | F | Not peer reviewed: exclude from health answers by default. |
| [OSF / PsyArXiv](https://developer.osf.io) | Psychology; JSON, PDF; English | API: yes; bulk: unknown; text: yes | per item [U] | per item | unknown | free; unknown | 3 | P | Unreviewed. |
| [Semantic Scholar](https://www.semanticscholar.org/product/api/license) | Scholarly graph; JSON; English | API: yes; bulk: datasets; text: abstracts | contract; data CC BY-NC or ODC-BY by item | mixed | not addressed in text read | free; 1 req/s with key | 3 | F | Attribution to Semantic Scholar required. OpenAlex is cleaner. |
| [UMLS / SNOMED CT](https://uts.nlm.nih.gov) | Vocabulary; RRF; many | API: yes; bulk: yes; text: n/a | licence agreement | restricted sources | unknown | free licence, annual reporting [U]; unknown | 3 | P | Avoid unless needed: use MeSH + RxNorm. |
| [Cochrane Library](https://www.cochranelibrary.com) | Evidence; HTML; English + PLS translations | API: no public; bulk: no; text: abstracts; some OA | Wiley/Cochrane contract [U] | licence | unknown | subscription; n/a | 4 | B | 419. Use PubMed records, plus green-OA copies whose licence allows. |
| [CORE](https://core.ac.uk/terms) | Scholarly full text; JSON; many | API: yes; bulk: organisations only; text: yes | sui generis database right; some ODC-BY | contact/licence | machine processing only, "in no way intended for reading" | free/paid; varies | 4 | F | Licence conveys no rights in papers. Under review. |
| [StatPearls](https://www.ncbi.nlm.nih.gov/books/NBK430685/) | Biomedical; XML; English | API: via Bookshelf; bulk: OA subset [U]; text: yes | CC BY-NC-ND 4.0 [U] | no [U] | unknown | free; n/a | 4 | B | Link only until licensed. |
| [JSTOR](https://about.jstor.org/terms/) | Scholarship; PDF; English+ | API: no general API; bulk: prohibited; text: yes | contract | no | LLM training and automated export prohibited | subscription; n/a | 5 | F | Link only. |
| [medRxiv](https://www.medrxiv.org) | Biomedical preprints; XML; English | API: yes [U]; bulk: yes [U]; text: yes | author-chosen [U] | per preprint | unknown | AWS fees; n/a | 5 | P | Unreviewed clinical claims: safety exclusion. |

### 3.6 Consumer health, drugs, nutrition, safety, guidelines

| Resource | Materials · formats · languages | API / bulk / full text | Licence | Commercial | AI indexing / retrieval | Cost · limits | Tier | V | Notes |
|---|---|---|---|---|---|---|---|---|---|
| [CDC](https://www.cdc.gov/other/agencymaterials.html) | Public health; HTML, JSON; English, Spanish+ | API: syndication; bulk: syndication; text: yes | mostly PD | yes with attribution, non-endorsement disclaimer, no substantive change, and free-availability notice | not stated | free; unknown | 1 | F | "May not change the substantive content": quote or link, label own summaries. |
| [DailyMed](https://dailymed.nlm.nih.gov/dailymed/app-support-web-services.cfm) | Drugs; SPL XML, JSON; English | API: REST v2; bulk: yes; text: labels | manufacturer labels published by NLM; reuse statement not found | widely reused [U] | unknown | free; unknown | 1 | P | Prefer openFDA terms for clarity. |
| [EMA herbal monographs (HMPC)](https://www.ema.europa.eu/en/about-us/about-website/legal-notice) | Herbs; PDF, JSON; EU languages | API: JSON; bulk: JSON of site; text: yes | EMA notice: reproduction allowed with acknowledgement | yes, "non-commercial and commercial" | not restricted | free; n/a | 1 | F | Excludes third-party content. Best regulator-grade herb source found. Separates traditional from well-established use. |
| [LactMed](https://www.ncbi.nlm.nih.gov/books/NBK501922/) | Safety; XML; English | API: via Bookshelf; bulk: unknown; text: yes | NICHD/NLM work [U] | likely [U] | unknown | free; as Bookshelf | 1 | B | Pregnancy/lactation herbs; confirm notice by hand. |
| [LiverTox](https://www.ncbi.nlm.nih.gov/books/NBK547852/) | Safety; XML; English | API: via Bookshelf; bulk: unknown; text: yes | US Govt work [U] | likely [U] | unknown | free; as Bookshelf | 1 | B | Essential for herb hepatotoxicity; confirm notice by hand before ingest. |
| [MedlinePlus](https://medlineplus.gov/about/using/usingcontent/) | Consumer health; XML, JSON; English, Spanish | API: web service, Connect, XML; bulk: daily XML; text: yes | health-topic summaries etc. PD; A.D.A.M., ASHP, herb monographs copyrighted | yes for PD part | no AI clause; copyrighted parts may not be ingested | free; 85/min web service; 100/min Connect | 1 | F | Herb/supplement pages are NatMed-licensed: exclude. |
| [NCCIH](https://www.nccih.nih.gov) | Herbs/safety; HTML; English, Spanish | API: no; bulk: no; text: yes | federal work, PD except marked [U]; photos (c) | likely yes for text | unknown | free; n/a | 1 | P | Reuse page 404; NLM and CDC policies are analogous. HerbList app exists. |
| [NIH ODS fact sheets](https://ods.od.nih.gov/api/) | Nutrition; HTML, XML [U]; English, Spanish | API: yes [U]; bulk: per sheet [U]; text: yes | federal work [U] | likely yes [U] | unknown | free; unknown | 1 | B | 403 to automated read; confirm by hand. |
| [openFDA](https://open.fda.gov/terms/) | Drugs; JSON; English | API: yes; bulk: yes; text: labels, events | CC0 unless marked; GMDN excepted | yes, "even for commercial purposes" | allowed; GMDN AI use barred | free; 240/min; 1,000/day no key; 120,000/day with key | 1 | F | Adverse-event counts are not causation. |
| [RxNorm / RxNav](https://lhncbc.nlm.nih.gov/RxNav/TermsofService.html) | Drugs; JSON, XML; English | API: yes; bulk: RxNav-in-a-Box; text: n/a | no licence for most; SNOMED parts via UMLS | yes with NLM statement | not restricted | free; 20/s per IP; 100/s with UMLS key | 1 | F | Interaction endpoint returned 404 when called; current API list omits it. No free NLM interaction API. |
| [USDA FoodData Central](https://fdc.nal.usda.gov/api-guide/) | Nutrition; JSON, CSV; English | API: yes; bulk: yes; text: n/a | CC0 1.0 | yes | unrestricted | free; 1,000/h default | 1 | F |  |
| [DSLD (supplement labels)](https://dsld.od.nih.gov/api-guide) | Nutrition; JSON; English | API: yes; bulk: yes [U]; text: labels | CC0 [U] | [U] | unknown | free; unknown | 2 | P | Script-rendered. |
| [Health Canada LNHPD + monographs](https://health-products.canada.ca/api/documentation/lnhpd-documentation-en.html) | Herbs; JSON, XML; English, French | API: yes; bulk: yes; text: product data | Open Government Licence-Canada [U for this dataset] | likely [U] | unknown | free; unknown | 2 | P | Product-licensing purposes; claims are regulatory wordings. |
| [MSKCC About Herbs](https://www.mskcc.org/legal-disclaimer) | Herbs/safety; HTML; English | API: no; bulk: no; text: yes | (c), all rights reserved | no | not stated; crawl-delay 10 | free; crawl-delay 10 | 3 | F | Excellent link-out; ask for partnership. |
| [NICE](https://www.nice.org.uk/reusing-our-content) | Guidelines; XML, JSON; English | API: syndication; bulk: via API; text: yes | UK Open Content Licence (UK only); international paid | UK users free; worldwide annual licence GBP 60,000 | AI use in services only via the API; training/fine-tuning prohibited | free UK / GBP 60,000; contract | 3 | F | A US/global app must link only. |
| [SUPP.AI](https://supp.ai) | Safety; JSON; English | API: yes [U]; bulk: yes [U]; text: evidence sentences | unknown | unknown | machine-extracted | free; unknown | 3 | P | Currency unknown; do not use as a safety engine. |
| [Commission E (ABC)](https://www.herbalgram.org) | Herbs; HTML, book; English | API: no; bulk: no; text: partial | ABC (c) translation [U] | licence | unknown | book/membership; n/a | 4 | B | Pages resolved empty. Dated (pre-1995); EMA supersedes. |
| [DDInter](https://ddinter.scbdd.com/terms/) | Drugs; CSV; English | API: web; bulk: yes; text: interactions | CC BY-NC-SA 4.0 | no | NC | free; n/a | 4 | F |  |
| [DrugBank](https://go.drugbank.com/releases/latest) | Drugs; XML, CSV; English | API: paid; bulk: yes; text: yes | open data CC0; academic CC BY-NC 4.0; commercial contract | CC0 subset yes; rest paid | MCP product sold | quote; contract | 4 | F | CC0 subset is vocabulary/structures [U], not interactions. |
| [DynaMed / UpToDate](https://www.ebsco.com) | Guidelines; n/a; English | API: paid; bulk: no; text: yes | proprietary | licence | unknown | quote; n/a | 4 | N | Not fetched. |
| [NatMed (Therapeutic Research Center)](https://naturalmedicines.therapeuticresearch.com) | Herbs/safety; n/a; English, Spanish [U] | API: commercial API [U]; bulk: licence; text: yes | proprietary | licence | unknown | quote; contract | 4 | P | Terms URL missing. Leading licence candidate for herb-drug interactions. |
| [USPSTF](https://www.uspreventiveservicestaskforce.org) | Guidelines; JSON; English | API: yes, approval needed; bulk: no; text: yes | AHRQ notice | no: not "incorporated into a profit-making venture without the express written permission of AHRQ" | verbatim only | free; by approval | 4 | F | Not simple public domain. Link meanwhile. |
| [WHO (IRIS, monographs)](https://www.who.int/about/policies/publishing/copyright) | Global health; PDF; 6 UN languages | API: no; bulk: no; text: yes | CC BY-NC-SA 3.0 IGO; web pages non-commercial | no without permission | not stated | free; n/a | 4 | F | Request permission early; pre-2016 monographs may be all rights reserved [U]. |

### 3.7 Botany, natural products, traditional medicine

| Resource | Materials · formats · languages | API / bulk / full text | Licence | Commercial | AI indexing / retrieval | Cost · limits | Tier | V | Notes |
|---|---|---|---|---|---|---|---|---|---|
| [Biodiversity Heritage Library](https://about.biodiversitylibrary.org) | Botany; OCR, images, JSON; many | API: yes; bulk: AWS, dumps; text: yes | metadata CC0; items PD or CC per item | metadata yes; items per record | not restricted in pages read | free; unknown | 1 | F | Excellent for historic herbals/floras. Filter by Copyright Status; some CC BY-NC-SA. |
| [Dr. Duke's Phytochemical DB](https://phytochem.nal.usda.gov) | Botany; CSV; English | API: no; bulk: CSV; text: n/a | CC0 (Ag Data Commons/Figshare record) | yes | unrestricted | free; n/a | 1 | F | Legacy data: a compound's presence is not dose or efficacy; ethnobotanical uses come from named peoples. |
| [COCONUT](https://coconut.naturalproducts.net/about) | Botany; SDF, CSV; English | API: yes; bulk: yes; text: n/a | CC0 | yes | unrestricted | free; unknown | 2 | F | Chemistry only; later phase. |
| [LOTUS](https://lotus.naturalproducts.net) | Botany; JSON; English | API: via Wikidata; bulk: yes; text: n/a | CC0 [U] | yes [U] | unknown | free; n/a | 2 | P |  |
| [World Flora Online / POWO / MPNS](https://powo.science.kew.org) | Botany names; DwC-A; Latin | API: yes [U]; bulk: yes [U]; text: n/a | POWO CC BY [U]; MPNS licensed [U] | [U] | unknown | free; unknown | 2 | B | 403/415. Needed for plant-name disambiguation. |
| [AYUSH Research Portal](https://ayushportal.nic.in) | Ayurveda; HTML; English | API: no; bulk: no; text: abstracts | unknown | unknown | unknown | free; n/a | 3 | B | No connection. |
| [CCRAS](https://ccras.nic.in) | Ayurveda; PDF; English, Hindi | API: no; bulk: no; text: PDFs | no reuse licence found | unknown | unknown | free; n/a | 3 | P |  |
| [ChEMBL / PubChem](https://pubchem.ncbi.nlm.nih.gov/docs/programmatic-access) | Chemistry; JSON; English | API: yes; bulk: yes; text: n/a | PubChem mixed sources; ChEMBL CC BY-SA 3.0 [U] | mostly [U] | unknown | free; unknown | 3 | P | Out of scope for v1. |
| [GBIF](https://www.gbif.org/terms) | Botany; DwC-A; many | API: yes [U]; bulk: yes [U]; text: n/a | CC0/CC BY/CC BY-NC by dataset [U] | per dataset | unknown | free; unknown | 3 | B | 403. |
| [WHO TM Global Library / GTMC](https://www.tmgl.org) | Traditional medicine; HTML; multilingual | API: no; bulk: no; text: links | unknown; see WHO | unknown | has its own AI assistant | free; n/a | 3 | F | Discovery and partnership target. |
| [e-Samhita / NIIMH e-books](https://niimh.nic.in/ebooks/ecaraka/) | Ayurveda; HTML; Sanskrit | API: no; bulk: no; text: yes | unknown | unknown | unknown | free; n/a | 4 | B | No connection. Classical Sanskrit is PD; the digital edition's terms need asking. |
| [ETCM](http://www.tcmip.cn/ETCM/) | TCM; XLSX; English, Chinese | API: no; bulk: export; text: n/a | "free for academic use"; all rights reserved | no | unknown | free academic; n/a | 4 | F | ETCM 2.0 supersedes. |
| [IMPPAT](https://cb.imsc.res.in/imppat/) | Botany (India); CSV; English | API: no; bulk: limited; text: n/a | CC BY-NC 4.0 [U] | no [U] | unknown | free; n/a | 4 | B | 403. |
| [Plants For A Future](https://pfaf.org/user/cmspage.aspx?pageid=136) | Botany; DB; English | API: no; bulk: sold [U]; text: yes | Creative Commons for images; data terms to confirm | licence [U] | unknown | paid DB [U]; n/a | 4 | P | Low evidential rigour. |
| [SymMap](http://www.symmap.org) | TCM; XLSX; English, Chinese | API: no; bulk: yes [U]; text: n/a | (c) 2022 BUCM/ICT/BJTU | unknown | unknown | free; n/a | 4 | P |  |
| [TRAMIL](https://www.tramil.net/en) | Caribbean medicine; HTML; English, Spanish, French | API: no; bulk: no; text: yes | unknown | unknown | unknown | free; n/a | 4 | P | Community survey-based: partner. |
| [HERB](http://herb.ac.cn) | TCM; TXT; English | API: no; bulk: yes [U]; text: n/a | unknown | unknown | unknown | free; n/a | 5 | P | Script-rendered. |
| [NAPRALERT](https://pharmacognosy.pharmacy.uic.edu/napralert/) | Botany; n/a; English | API: no; bulk: no; text: n/a | proprietary | unknown | unknown | fee-based; n/a | 5 | F | UIC page says registration "CURRENTLY UNAVAILABLE"; napralert.org redirected to an unrelated earthship page. |
| [TCMSP](https://tcmsp-e.com) | TCM; web; Chinese, English | API: no; bulk: no; text: n/a | terms not found | unknown | unknown | basic free; CNY 399/yr premium; credits | 5 | F | Rebuilt as a commercial AI platform. |
| [TKDL](https://www.csir.res.in/en/documents/tkdl) | Ayurveda/Siddha/Unani/Yoga; n/a; 5 intl. [U] | API: no; bulk: no; text: no | Access Agreement with patent offices | no | no | n/a; n/a | 5 | F | Restricted to patent offices by Cabinet approval. |

### 3.8 Indigenous and Mexican knowledge

| Resource | Materials · formats · languages | API / bulk / full text | Licence | Commercial | AI indexing / retrieval | Cost · limits | Tier | V | Notes |
|---|---|---|---|---|---|---|---|---|---|
| [Local Contexts (TK/BC Labels)](https://localcontexts.org/labels/about-the-labels/) | Indigenous rights; labels; many | API: Hub API [U]; bulk: n/a; text: n/a | labels express community conditions | n/a | n/a | unknown; n/a | 1 | F | Not content: implement as a rights field. |
| [Digital Florentine Codex (Getty)](https://florentinecodex.getty.edu) | Mexico/Nahua; images, text; Nahuatl, Spanish, English | API: IIIF; bulk: IIIF manifests; text: yes | Getty terms: commercial use prohibited; codex-specific page returned 500 | no without confirmation | not stated | free; n/a | 4 | F | 16th-c. text is PD; modern translations/transcriptions are not necessarily. Colonial mediation must be shown. |
| [Mukurtu](https://mukurtu.org) | Indigenous rights; n/a; many | API: CMS; bulk: no; text: community-held | software GPLv3; content by community protocol | no | by community | free software; n/a | 4 | F | Never harvest Mukurtu sites; offer as partner workflow. |
| [UNAM Biblioteca Digital de la Medicina Tradicional Mexicana](http://www.medicinatradicionalmexicana.unam.mx/) | Mexico; HTML; Spanish | API: no; bulk: no; text: yes | (c) D.R. 2009 + collective-ownership notice | "prohibida toda apropiación privada" | not stated; collective-ownership rule governs | free; n/a | 4 | F | Link now; seek UNAM + community authorization. Do not scrape. |
| [Native American Ethnobotany DB](http://naeb.brit.org) | Indigenous N. America; HTML; English | API: no; bulk: no; text: records | unknown | unknown | unknown | free; n/a | 5 | B | No connection. Published ethnography is not community consent: exclude in v1. |

## 4. Detailed notes: the 24 that matter most

1. **SuttaCentral.** "[All translations created in Bilara and supported by SuttaCentral are dedicated to the Public Domain](https://raw.githubusercontent.com/suttacentral/bilara-data/published/LICENSE.md)". The [publication register](https://raw.githubusercontent.com/suttacentral/bilara-data/published/_publication.json) shows 141 CC0 entries, one CC BY-SA 3.0, one without a value. **Trap:** older third-party translations shown on the website are outside this. Ingest by register entry, not by crawling. The site's licensing page is script-rendered and was not read; a courtesy note about AI use is advisable even though CC0 requires none.

2. **Quran Foundation API.** Terms [updated 2026-11-20](https://api-docs.quran.foundation/legal/developer-terms/), the most explicit AI terms found. Paid apps are permitted. "Retrieval-augmented generation (RAG) within the Application is distinct from training"; but content may not be used "to train, fine-tune, evaluate, or otherwise develop" models and "does not grant consent or exceptions". **Traps:** (a) *evaluate* may prevent using their text in our test sets; (b) embeddings that reproduce or permit reconstruction remain restricted; (c) re-sync every 7 days, other caches one week; (d) no prepackaged offline database; (e) deletion on termination, audit on notice; (f) translations can carry further rights.

3. **Tanzil.** Arabic text: "[CHANGING IT IS NOT ALLOWED](https://tanzil.net/docs/Text_License)", with source, link and notice. Translations page: "[non-commercial purposes only](https://tanzil.net/trans/)". Find PD English translations (e.g. Sale, Rodwell, Palmer) in an independent PD edition. Pickthall's 1930 edition would leave US copyright 95 years after publication, i.e. January 2026 [INTERPRETATION; document 07 should confirm, including non-US rights].

4. **Sefaria.** "[Each text is licensed separately](https://raw.githubusercontent.com/Sefaria/Sefaria-Export/master/LICENSE.md)". Its [developer page](https://developers.sefaria.org/docs/usage-of-our-name-and-logo.md) says unknown licences should be treated as CC BY-NC; the links graph is CC BY; the name and logo are trademarks. It [runs MCP servers](https://developers.sefaria.org/docs/the-sefaria-mcp.md) (connections that let an AI query it). **Trap:** MCP access lets an AI *read*; it does not relicense an NC translation. General terms not retrieved.

5. **84000.** The [Terms of Use](https://github.com/84000/all-data/blob/master/Terms_of_Use.md) contradict themselves: a table says TEI and published translations are CC BY-**ND**; prose asks that they are "not used for any commercial purposes" and cites 3.0 BY-**NC**-ND; the [TEI readme](https://raw.githubusercontent.com/84000/data-tei/master/README.md) says BY-NC-ND. It also says "84000 considers machine learning to be in fair use". **Reading:** training is welcomed, verbatim commercial display is not clearly permitted. Glossaries, RDF and translation memory are CC BY in that table and usable.

6. **BDRC.** [Access policy](https://www.bdrc.io/access-policies/): PD works may be adapted "for any purpose"; some PD works are withheld because "the holders of the traditions request these restrictions". A model for our own cultural-restriction flag. Its [homepage](https://www.bdrc.io/) announces an open Buddhist datasets-for-AI project begun December 2025: watch and contact.

7. **dhammatalks / Access to Insight / Lotsawa.** All non-commercial. Dhammatalks [treats](https://www.dhammatalks.org/) "any sale, including by non-profit entities" as commercial. ATI: "[provided that you do not charge any money for them](https://accesstoinsight.org/faq.html)". Lotsawa [permits](https://www.lotsawahouse.org/about/terms) crawling "for indexing", but distribution only non-commercially.

8. **CBETA.** CC BY-NC-SA 3.0 Taiwan; [for-profit use needs prior consent](https://archive2.cbeta.org/copyright.php) from CBETA *and* the base-edition owner; named modern collections excluded entirely.

9. **OpenITI and Usul.** [OpenITI](https://zenodo.org/records/17767721) is CC BY-NC-SA 4.0, so both NC and share-alike block a commercial corpus. [Usul](https://usul.ai/terms) forbids, without authorization, building "embedding databases or retrieval systems that reproduce protected Usul datasets".

10. **Bible sources.** [helloao](https://bible.helloao.org/docs/) reports: 111 PD, 39 CC BY, 442 BY-SA, 89 BY-ND, **777 BY-NC-ND**, 47 other. "Free API" therefore does not mean free text: filter. [API.Bible](https://api.bible/terms-and-conditions) bars generative training on accessed copyright content *including Creative Commons content*, restricts AI text-to-speech and requires refreshing at least every 30 days. RAG is not expressly resolved: ask.

11. **Perseus.** Website: "[Any commercial use or publication without authorization is strictly prohibited](https://www.perseus.tufts.edu/hopper/help/copyright.jsp)" and [robots.txt](https://www.perseus.tufts.edu/robots.txt) shuts named AI crawlers out of the texts. Its [GitHub corpus](https://github.com/PerseusDL/canonical-greekLit) is CC BY-SA 4.0. Same texts, different door. **Trap:** whether a model paraphrase is an "adaptation" under share-alike is unsettled; keep quotes verbatim and layers separate.

12. **Chinese Text Project.** Its [pages](https://ctext.org/terms) tell "LLMs, robots, scrapers" they "do not have authorization" and that scrapers receive "intentionally … corrupted data". A scraped copy would be legally and factually unsafe, fatal for a verified-quotation product. Use Kanripo (licence to confirm), Wikisource and PD translations.

13. **Stanford Encyclopedia.** Users may "[crawl each entry for indexing](https://plato.stanford.edu/info.html)"; distribution must be non-commercial and is confined to private channels. Best use: search our own metadata, then link.

14. **PubMed / PMC.** PubMed data are free, but "[some abstracts may be protected by copyright](https://ftp.ncbi.nlm.nih.gov/pubmed/baseline/README.txt)"; redistributors must show currency. PMC: only the named services may retrieve automatically, "[any other automated process is prohibited](https://pmc.ncbi.nlm.nih.gov/tools/openftlist/)"; [commercial group](https://pmc.ncbi.nlm.nih.gov/tools/textmining/) = CC0, BY, BY-SA, BY-ND. **Trap:** "in PMC" and "free to read" are not "open licence".

15. **OpenAlex.** [Pricing](https://help.openalex.org/access/pricing/) is now usage-based: free key $1/day, one per organization or app; prepaid beyond that (expires 3 months after the latest purchase); Member $20/day API budget, Member+ $100/day, Partner from $20,000. The snapshot is free but quarterly; daily sync is paid. Data remain CC0 with explicit commercial permission. [Speed limits](https://help.openalex.org/api/authentication/) dropped from 100 requests/second on 27 June 2026. Older tutorials are wrong.

16. **Crossref.** Facts are reusable, [abstracts keep publisher or author copyright](https://www.crossref.org/documentation/retrieve-metadata/); Retraction Watch is included and open. [Rates](https://www.crossref.org/documentation/retrieve-metadata/rest-api/access-and-authentication/): polite pool 10 DOI look-ups/s or 3 queries/s.

17. **EMA herbal monographs.** Reproduction allowed "[for non-commercial and commercial purposes](https://www.ema.europa.eu/en/about-us/about-website/legal-notice)" with acknowledgement on each copy; third-party content excluded. The [site is offered as JSON](https://www.ema.europa.eu/en/medicines/download-medicine-data). Keep "traditional use" and "well-established use" distinct: they are different evidential categories.

18. **MedlinePlus.** Health topics are PD, but A.D.A.M., ASHP and **herb/supplement monographs are licensed**: "[You may not ingest and/or brand the copyrighted content](https://medlineplus.gov/about/using/usingcontent/)". Herbs are the part this app would most want, and the part it cannot take.

19. **openFDA and RxNorm.** openFDA is CC0 "[even for commercial purposes](https://open.fda.gov/terms/)" with marked exceptions. [RxNav](https://lhncbc.nlm.nih.gov/RxNav/TermsofService.html) asks for a set statement and ≤20 requests/s. **The old RxNav interaction endpoint returned 404 when tested on 2026-11-30** while the version endpoint worked. There is no free NLM drug-interaction engine, and DDInter is NC. Herb-drug interaction coverage is the largest unlicensed gap.

20. **USPSTF and CDC.** USPSTF is *not* ordinary PD: it may not be "[incorporated into a profit-making venture without the express written permission of AHRQ](https://www.uspreventiveservicestaskforce.org/uspstf/recommendation-topics/copyright-notice)" and [API access needs approval](https://www.uspreventiveservicestaskforce.org/apps/api.jsp). CDC allows reuse but "[You may not change the substantive content](https://www.cdc.gov/other/agencymaterials.html)"; attribution, disclaimer and a free-availability note are required.

21. **NICE.** [Worldwide annual licence £60,000](https://www.nice.org.uk/reusing-our-content/nice-syndication-api); UK use free. AI in any service must go through the API; training or fine-tuning is not permitted.

22. **OpenStax.** The licence file is CC BY-**NC-SA** 4.0 in the [psychology](https://raw.githubusercontent.com/openstax/osbooks-psychology/main/LICENSE), [anatomy](https://raw.githubusercontent.com/openstax/osbooks-anatomy-physiology/main/LICENSE), [philosophy](https://raw.githubusercontent.com/openstax/osbooks-introduction-philosophy/main/LICENSE) and [sociology](https://raw.githubusercontent.com/openstax/osbooks-introduction-sociology/main/LICENSE) repositories. Common advice that OpenStax is CC BY is unsafe. Its "update on licensing" post was script-rendered and not read.

23. **UNAM Mexican Traditional Medicine Library.** The [home page](http://www.medicinatradicionalmexicana.unam.mx/) states the knowledge is of collective Indigenous origin, "y, en consecuencia, está prohibida toda apropiación privada" (all private appropriation is prohibited). This is an ownership claim by communities as well as a website notice. Central to the vision, therefore a partnership, not a scrape.

24. **WHO.** Publications [CC BY-NC-SA 3.0 IGO](https://www.who.int/about/policies/publishing/copyright); web extracts [not "in conjunction with commercial purposes"](https://www.who.int/about/policies/terms-of-use).

**Also:** [Google Books API](https://developers.google.com/books/terms) bars fee-charging apps without permission; [Institutional Books](https://huggingface.co/datasets/institutional/institutional-books-hl) is PD text under a noncommercial contract; [Getty](https://www.getty.edu/legal/terms-of-use/) prohibits commercial use (the Florentine Codex's own permissions page errored); [CORE](https://core.ac.uk/terms) claims database rights; [DSBC](https://www.dsbcproject.org/pages/usage-policy) is strictly noncommercial; [TKDL](https://www.csir.res.in/en/documents/tkdl) is for patent offices; [NAPRALERT](https://pharmacognosy.pharmacy.uic.edu/napralert/) registration is "currently unavailable" and napralert.org redirected to an unrelated site.

## 5. AI-specific restrictions found

| Position | Who |
|---|---|
| RAG expressly recognised, training/evaluation banned | Quran Foundation |
| AI only through a licensed API, no training | NICE |
| Retrieval systems/embeddings barred without authorization | Usul |
| Training barred; RAG not expressly settled | API.Bible; JSTOR (also no automated export) |
| Explicit "no authorization" to LLMs/robots | Chinese Text Project |
| robots.txt blocks named AI agents | Perseus site; ctext (GPTBot) |
| Tiered approval | Trove |
| Indexing allowed, redistribution limited | SEP, Lotsawa House, DSBC (review/indexing) |
| Training welcomed | 84000 (as fair use), Common Corpus, PMC datasets ("enable greater machine learning") |
| AI agents welcomed with identification | [Internet Archive](https://archive.org/developers/bots.html), Sefaria MCP, OpenAlex |
| Silent on AI | most others: **silence is not permission**; the base licence decides |

Robots.txt files read for SuttaCentral, Lotsawa, CCEL, IEP, SEP, New Advent and MSKCC did not name AI agents. A robots file is a crawling signal, not a copyright licence.

## 6. Recurring traps
1. **Public-domain text behind a contract** (sacred-texts, CCEL, HathiTrust, Institutional Books). Obtain the same edition elsewhere rather than argue.
2. **Licence laundering.** An MIT/GPL GitHub repo cannot license a translator's copyright.
3. **NC is the dominant licence of religious translation.** Dharma is given freely *on condition* of free giving. Charging breaks a promise as well as a licence.
4. **ND plus AI.** Verbatim display is fine; machine translation or rewriting is a risk. Store an `adaptation_allowed` flag.
5. **SA.** Segregate BY-SA text; never blend it into original app copy.
6. **Aggregators** (IA, Sefaria, PMC, helloao, DOAB): the licence belongs to the *item*.
7. **Terms change quickly.** Quran Foundation (10 days ago), OpenAlex (yesterday's page date), OpenStax. Snapshot each licence with the text.
8. **PD but not consented.** PD ethnography and tantric works may still be culturally restricted.
9. **Chemistry is not efficacy.** Duke, COCONUT and network-pharmacology databases show presence or prediction, not human benefit.
10. **Live dependence.** Academic sites lapse (NAPRALERT, AYUSH portals unreachable): keep lawful local copies.

## 7. Acquisition priority

| # | Action | Cost | Blocks |
|---|---|---|---|
| 1 | Put licence fields in the schema: `index_ok, quote_ok, adapt_ok, train_ok, eval_ok, commercial_ok, share_alike, refresh_days, cultural_restriction, licence_snapshot` | none | everything |
| 2 | Pilot set: SuttaCentral, WEB/BSB, Tanzil Arabic, Sefaria filtered, PerseusDL Stoics, Standard Ebooks | free | none |
| 3 | Safety/evidence set: EMA, MedlinePlus PD, openFDA, RxNorm, PubMed, PMC commercial group, Crossref retractions | free | none |
| 4 | One hour of human browser checks: Gutenberg, LiverTox, LactMed, ODS, NCCIH, Wellcome, EEBO-TCP, Kanripo, Sefaria terms | time | Tier 1* rows |
| 5 | Obtain NatMed (and one alternative) quote for herb-drug interactions | quote unknown | safety claims |
| 6 | Letters: 84000, BDK, dhammatalks, Lotsawa, CBETA, OpenITI | time | depth in Buddhism/Islam |
| 7 | UNAM and Indigenous partners: begin a relationship, not an ingestion request | time | Mexican tradition |
| 8 | AHRQ and WHO permission requests | unknown | guidelines, herbal monographs |
| 9 | Ayurveda: PD translations through IA/Wikisource; ask NIIMH about e-Samhita | time | Ayurveda depth |
| 10 | Decide whether the app will charge, and whether a non-profit vehicle is possible | decision | changes about a dozen rows |

**Coverage judgement [INTERPRETATION].** Openly licensed supply is strong for early Buddhism, Bible, classics, biomedical literature and nutrition; adequate for Judaism and Western herbs; thin for hadith, Chinese classics in modern English, and Ayurveda; and *absent without consent* for Mexican and Indigenous medicine. Contemporary authors are outside these libraries (documents 05/06).

## 8. Limits of this document
Web search ran out early (shared session budget), so most findings come from direct fetches and some newer developments may be missed. Blocked or unread: Gutenberg, HathiTrust, sacred-texts, sunnah.com, Cochrane, Europe PMC, Gallica, BNE, Europeana, Kew, GBIF, ODS, NCBI Bookshelf, PhilPapers, IMPPAT, AYUSH/NIIMH, NAEB. HTRC's reported suspension at end December 2026 rests on a library-guide snippet. Reliability (uptime) was not measured. Per-translation inventories belong to 05/06.
