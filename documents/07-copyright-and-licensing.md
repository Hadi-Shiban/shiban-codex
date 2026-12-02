# 07. Copyright and Licensing

Accessed 2026-11-30 unless noted. **Research, not legal advice.** Labels: **[FACT]** confirmed at the cited source; **[INTERPRETATION]** our reading; **[UNVERIFIED]** background knowledge or a source we could not open; **[RECOMMENDATION]** our advice. The shared web-search quota ran out partway through; items affected are marked and listed in section 12.

Jargon, once: **RAG** (retrieval-augmented generation) means the app stores texts, finds relevant passages, and hands them to an AI model that answers from them. An **embedding** is a list of numbers representing a passage's meaning, used to find it. **PD** is public domain. **TDM** is text and data mining. **MDL** is a group of federal cases handled together.

---

## 1. Short answer

1. **The app can be built lawfully and cheaply today on public-domain, CC0 and CC BY texts.** The limit there is quality and modernity, not legality.
2. **In-copyright books cannot safely be ingested without permission.** No appellate court has ruled on whether retrieval-style AI over unlicensed books is fair use. The signals available are unfavourable to retrieval as distinct from *training* (section 4). A solo developer should not be the test case.
3. **The famous "AI training is fair use" rulings do not cover this app.** They concern training, largely where no infringing output was alleged. This app stores specific works and shows them to users.
4. **Buying a Kindle or print book gives reading rights, not a right to build a commercial service from it** (section 8).
5. **Modern authors can still be present**: catalogue records, links to buy or borrow, short attributed facts about their ideas, and, where they agree, written permission. Direct permission from a few authors, estates or small presses is the realistic path. Large collective licences are not priced or packaged for a small app, on the evidence found.
6. **Free online does not mean free to ingest.** Four separate questions apply to every file: the work, the translation, the edition and notes, and the website's contract. A fifth, community permission, is in [15](15-cultural-responsibility.md).

---

## 2. Eight activities that the law treats differently

"Using a book with AI" is not one act. US analysis unless stated.

| Activity | What physically happens | Law / status | Uncertainty | Rule for this app [RECOMMENDATION] |
|---|---|---|---|---|
| **Metadata catalogue** (title, author, subject, our own description) | Facts recorded | Facts and ideas are not protected; copied blurbs, covers and reviews are | Low | Allowed for any book; write our own descriptions |
| **Indexing for search** | Whole text copied internally; user sees links or tiny snippets | Full copying for search was fair use in [Authors Guild v. Google](https://www.copyright.gov/fair-use/summaries/authorsguild-google-2dcir2015.pdf) because snippets were not "a substantial substitute"; similarly [HathiTrust](https://en.wikipedia.org/wiki/Authors_Guild,_Inc._v._HathiTrust) | Medium; depends on lawful copies, security and no substitution | Not for in-copyright works without licence. Our product is not a book finder |
| **Storing complete texts** | Persistent copy on a server | A reproduction, separately actionable. [Bartz](https://www.copyright.gov/fair-use/summaries/Bartz-v-Anthropic-PBC-787-F-Supp-3d-1007-ND-Cal-2025.pdf): scanning *purchased print* books for an internal library, not redistributed, was fair; keeping *pirated* copies was not. [Hachette v. Internet Archive](https://en.wikipedia.org/wiki/Hachette_v._Internet_Archive): lending whole scanned books to the public was not fair | High beyond Bartz's facts | PD, CC0, CC BY, or contract only |
| **Embeddings** | Whole text copied to compute vectors; vectors stored, normally beside the text | Computing them copies the work. No ruling found on whether vectors alone are a copy or derivative work | High | Treat as having the same rights status as the source text. Delete together |
| **Retrieving** | Passage copied into the model's prompt | Copyright Office: both stored-database and live-web RAG "involve making reproductions" ([Part 3, pp. 30–31](https://www.copyright.gov/ai/Copyright-and-Artificial-Intelligence-Part-3-Generative-AI-Training-Report-Pre-Publication-Version.pdf)) | High; live in the OpenAI MDL and Perplexity cases | Cleared texts only |
| **Quoting** | Verbatim words shown | No safe word count exists in US law. Short quotation with comment is commonly fair; a quotation-delivery service is weaker | Medium | Unlimited for PD/CC BY. Otherwise only hand-placed, editorial quotations, or a contract |
| **Summarizing** | Own-words rendering | Ideas are free; close retelling may not be. Judge Stein allowed a claim that detailed plot summaries infringe novels, while treating *factual* news summaries differently ([IPWatchdog](https://ipwatchdog.com/2025/10/28/openai-loses-bid-dismiss-multi-district-class-action-chatgpt-outputs/)); Judge McMahon let "substitutive summaries" proceed ([Loeb](https://www.loeb.com/en/insights/publications/2025/11/advanced-local-media-llc--v-cohere-inc)). Both are pleading-stage | Medium to high | Idea-level description of modern works, brief and pointing to the book; no chapter-by-chapter retellings |
| **Training / fine-tuning** | Weights changed using the text | Fair use in two 2025 district rulings (Bartz, Kadrey); not fair in Ross (3d Cir. 2026, non-generative) | High and changing | Do not train or fine-tune on third-party text. Not needed |
| **Redistributing** | Users can download or read whole works | Core reproduction/distribution right | Low: needs PD or licence | Reader view only for PD and properly licensed works |

**Why PD changes everything.** For a true PD text all nine rows are open under copyright. Only contract terms, trademark and cultural ethics remain.

---

## 3. Case law, status at 30 November 2026

### US, most relevant first

| Case | Status | What it does and does not say for a RAG app |
|---|---|---|
| **Thomson Reuters v. Ross** (3d Cir., No. 25-2153) | **Affirmed 29 Sept 2026**; opinion by Judge Montgomery-Reeves ([Haynes Boone](https://www.haynesboone.com/news/alerts/third-circuit-rejects-fair-use-for-rosss-copying-of-westlaw-headnotes), [Ballard Spahr](https://www.ballardspahr.com/insights/alerts-and-articles/2026/10/third-circuit-addresses-fair-use-in-ai-training-but-leaves-generative-ai-questions-unresolved)). ROSS counsel said they intend to seek Supreme Court review (Courthouse News, snippet only); no petition verified | First federal appellate ruling on AI-training fair use. Short editorial headnotes are protected. Copying them for an AI tool that gave users *only public-domain judicial passages* was not fair. It recognised a licensing market for AI training. It expressly distinguished generative AI, Bartz and Kadrey. **Lesson: editorial notes, headings, abstracts and commentary wrapped around a PD text are protected and dangerous even if never displayed** [INTERPRETATION] |
| **In re OpenAI MDL** (S.D.N.Y., Judge Stein; includes NYT v. Microsoft/OpenAI and Authors Guild v. OpenAI) | **Undecided.** Class plaintiffs' summary-judgment motion 4 Sept 2026 ([Authors Guild](https://authorsguild.org/ai-licensing/), snippet). Book and news reply briefs in by 21 Nov; **news plaintiffs' separate motion on RAG and outputs dated 25 Nov 2026 (Dkt. 2636, heavily redacted)** ([case blog](https://chatgptiseatingtheworld.com/2026/11/26/news-plaintiffs-file-their-summary-judgment-motion-on-rag-and-outputs-v-openai/)). Microsoft argues grounding is fair use ([Law360](https://www.law360.com/articles/2521569), snippet). A US government brief supports fair use for *training* ([Bloomberg Law](https://news.bloomberglaw.com/litigation-finance/news-outlets-ask-court-to-ignore-doj-view-in-ai-copyright-suit), snippet) | Likely to yield the first major US merits ruling on grounding/RAG. **Watch item no. 1** |
| **Advance Local v. Cohere** (S.D.N.Y., 14 publishers) | Partial motion to dismiss **denied 13 Nov 2025**. No later merits ruling found | Substitutive summaries are plausibly infringing; RAG retrieval supports a secondary-liability claim; a trademark claim over hallucinated articles under a publisher's name survived ([Loeb](https://www.loeb.com/en/insights/publications/2025/11/advanced-local-media-llc--v-cohere-inc)). **Invented quotes attributed to a real brand are a trademark risk too** |
| **Dow Jones v. Perplexity; Britannica/Merriam-Webster v. Perplexity** (S.D.N.Y.) | Pending; discovery. Sept 2026 order compels RAG index and log production in Britannica ([ACEDS](https://aceds.org/the-ai-company-is-the-evidence-now-what-britannica-v-perplexity-teaches-about-rag-and-ual-discovery-aceds-blog/), snippet; [Wikipedia](https://en.wikipedia.org/wiki/Perplexity_AI)). No merits ruling found | Closest facts to a reference-answer product. Claims target the *index* (input) and the answer (output) separately |
| **Bartz v. Anthropic** (N.D. Cal.) | June 2025 mixed ruling; **$1.5bn settlement finally approved 20 July 2026** ([Authors Guild](https://authorsguild.org/news/court-grants-final-approval-anthropic-copyright-settlement/)) | Training fair; print-to-digital of purchased books fair because not redistributed; pirated library not fair. Outputs were not at issue. The settlement releases *past* conduct through 25 Aug 2025, does not release output claims, and is not precedent or a licence |
| **Kadrey v. Meta** (N.D. Cal.) | June 2025: fair use on that record ([Copyright Office summary](https://www.copyright.gov/fair-use/summaries/Kadrey-v-Meta-Platforms-Inc-788-F-Supp-3d-1028-ND-Cal-2025.pdf)). Torrent-distribution claim still active, autumn 2026 (snippet; no trial date found) | Depended on no meaningful output of the books. Warned that "market dilution" could defeat fair use on a better record |
| **Cox v. Sony** (US Supreme Court) | **Decided 25 Mar 2026** ([Wikipedia](https://en.wikipedia.org/wiki/Cox_Communications,_Inc._v._Sony_Music_Entertainment)) | Contributory liability needs intent: inducement, or a service tailored to infringement. Helps a genuine user-upload feature; not one marketed for "upload the bestsellers" [INTERPRETATION] |
| **Warhol v. Goldsmith** (2023) | Final | New meaning alone does not make a use fair where purpose overlaps and use is commercial ([opinion](https://www.law.cornell.edu/supremecourt/text/21-869)). "We explain it conversationally" is not by itself a defence |
| **Hachette v. Internet Archive** (2d Cir. 2024) | Final; no Supreme Court petition | Whole-book access substituting for licensed ebooks is not fair, even non-profit |
| **Authors Guild v. Google** (2015); **HathiTrust** (2014) | Good law | Strongest pro-indexing authority, built on search plus unhelpful snippets and lawful, secured copies |
| **Angwin v. Superhuman (Grammarly "Expert Review")**, S.D.N.Y. 1:26-cv-02005 | Filed 11 Mar 2026; feature withdrawn the same day ([Wikipedia](https://en.wikipedia.org/wiki/Grammarly)). Current status not verified | Simulating real authors' advice, living or dead, without consent. **Directly on point for any "talk to author X" feature** |

### Copyright Office report, Part 3 (pre-publication, May 2025)
[FACT] RAG "is less likely to be transformative where the purpose is to generate outputs that summarize or provide abridged versions of retrieved copyrighted works… as opposed to hyperlinks" (p. 47; PDF p. 51). RAG can cause market substitution because outputs "may be more likely to contain protectable expression, including derivative summaries and abridgments" (p. 63; PDF p. 67). It is persuasive, not binding. We did not find confirmation that it has been finalised.

### Outside the US

| Place | Position |
|---|---|
| **EU: Like Company v Google (CJEU C-250/25)** | **Not decided. Advocate General's opinion 3 Nov 2026** ([Court](https://curia.europa.eu/site/jcms/p1_1000088866/en/); [text](https://courthousenews.com/wp-content/uploads/2026/11/like-company-v-google-ireland-limited-cjeu-ag-opinion.pdf)). Proposes: RAG is *not* covered by the TDM exception (¶179); transient retrieval copies may be covered by the temporary-copy exception if access was lawful and the source's expression is not recognisable in the answer to the point of replacing the original (¶¶180–189, 229); silence or no robots.txt is **not** implied consent (¶¶223–228); a provider that installs reasonable output safeguards should not answer for occasional slips (¶222); linked, unrecognisable multi-source synthesis should be free (¶234). Non-binding and about the press-publisher right |
| — consequence | The helpful part rests on *transient* copies (¶182). **A persistent pre-built library of unlicensed EU works does not fit it** [INTERPRETATION] |
| **EU DSM Art. 3 / Art. 4** | Art. 3 covers research organisations, not us. [Art. 4](https://www.legislation.gov.uk/eudr/2019/790/article/4) allows TDM of *lawfully accessible* works, unless rights are "expressly reserved", e.g. machine-readably; copies kept only as long as needed. If the AG is right it does not help retrieval anyway |
| **Germany: GEMA v OpenAI** (Munich, 11 Nov 2025) | Memorised lyrics in a model infringe; appeal reported pending ([tracker](https://www.taylorwessing.com/en/campaigns/de/2025/ai-and-copyright-tracker), snippet). [GEMA v Suno](https://www.simmons-simmons.com/en/publications/cmszvaaz6003oug849s2sqawl/gema-v-suno-ai-key-eu-decision-on-ai-training-outputs-and-copyright), 31 July 2026: similar, the provider rather than the prompting user is responsible; not final |
| **UK: Getty v Stability** | Getty lost most of the 2025 trial; Court of Appeal heard the "infringing copy" issue in Nov 2026, decision expected spring/summer 2027 ([BCLP](https://www.bclplaw.com/en-US/events-insights-news/key-ai-appeal-court-hearing-getty-v-stability-ai-flags-ai-model-training-and-use-conflicts-and-uk-v-eu-v-us-differences.html)) |
| **UK statute** | [March 2026 report](https://www.gov.uk/government/publications/report-and-impact-assessment-on-copyright-and-artificial-intelligence/report-on-copyright-and-artificial-intelligence): opt-out exception no longer the preferred option; no legislation found. Commercial TDM has no exception |
| **Japan** | Art. 30-4's broad freedom does **not** cover RAG that aims to output creative expression of the input; Art. 47-5 may, for minor incidental uses ([Agency for Cultural Affairs overview, slide 8](https://www.bunka.go.jp/english/policy/copyright/pdf/94055801_01.pdf), May 2024, non-binding) |
| **Mexico** | Very long terms (commonly stated as life + 100) [UNVERIFIED], plus the 2022 collective-heritage law with rules on making heritage available electronically: see [15](15-cultural-responsibility.md) |

---

## 4. Established, uncertain, recommended

**Settled enough to rely on**
- Reproducing a whole protected work is prima facie infringement unless excused or licensed.
- PD text is free to copy, embed, quote, sell and adapt. A new translation or annotation protects only what was added ([17 USC 103(b)](https://www.law.cornell.edu/uscode/text/17/103)).
- Pirated sources are poison: Bartz treated retention of pirated copies as unfair even though the training was fair.
- In-copyright whole-work delivery to the public needs a licence.

**Uncertain**
- Fair use of RAG over unlicensed books; the status of embeddings; how much summary is too much; whether an AI-licensing market weighs against fair use (Ross yes for headnotes; Kadrey and Bartz no); territorial reach; ToS enforceability over PD scans; whether responses from a model's *training memory* of a modern book create liability for the app.

**Direction of travel** [INTERPRETATION]: training is trending permissive for lawfully acquired text; retrieval, summaries and substitution are trending cautious; acquisition method matters everywhere; licensing is becoming normal. All of these point to cleared sources.

**Recommendation**: do not rely on fair use for the corpus. Keep fair use only as backup for small, human-chosen quotations.

**Model-memory point** [RECOMMENDATION]: even with a clean library, the AI model may "know" a modern bestseller. Instruct and test it not to reproduce or systematically retell in-copyright works, and not to show any quotation that fails an exact match against a stored, cleared text. This is also the anti-fabrication rule in `CLAUDE.md`.

---

## 5. Public-domain rules

### United States ([Cornell chart](https://guides.library.cornell.edu/copyright/publicdomain))

| Published | Status in 2026 |
|---|---|
| Before 1931 | PD |
| 1931 | **PD on 1 January 2027** (95 years) |
| 1931–1963, US, with notice, **not renewed** | PD. Renewal was rare for books (Cornell cites a 1961 study: 7%), but must be searched and the search kept |
| 1931–1977, US, no notice | PD |
| 1964–1977 with notice | 95 years |
| 1978 onward | Generally life + 70 (see chart for notice and corporate rules) |
| Unpublished | Life + 70: authors who died before 1956. Unknown or corporate: created before 1906 |

**Foreign works: two traps**
- **URAA restoration.** Foreign works that fell into the US PD for missing formalities were automatically restored if still protected at home on the relevant date, usually 1 Jan 1996; term is the full US term ([Circular 38b](https://www.copyright.gov/circs/circ38b.pdf)). So "not renewed" does **not** clear a foreign 1931–1977 book.
- **Twin Books.** In the Ninth Circuit (California etc.), a pre-1978 foreign-language work published abroad without notice may count as unpublished, giving life + 70 even where the date looks old (Cornell notes this).

**Elsewhere**: usually life + 70. In 2026 that clears authors who died in 1955 or earlier; on 1 January 2027, 1956. US-PD does not mean PD in Europe, Mexico or India. App Store territory choice is therefore a copyright control.

**[RECOMMENDATION] The "double-clear" rule for version one:** accept automatically only if **(a) published before 1931 AND (b) every contributor (author, translator, editor, annotator, illustrator) died in 1955 or earlier.** This clears the US, the life + 70 countries, and mostly sidesteps Twin Books. Anything else goes to manual review, or US-only.

### Layers to check separately
1. **Original work**: ancient, PD.
2. **Translation**: its own copyright and its own date. This is the usual failure. A 1990s translation of an ancient text is fully protected.
3. **Critical edition / transcription / reconstruction**: emendations and arrangement may be protected; rules vary (some EU states protect scientific editions) [UNVERIFIED by country].
4. **Introduction, notes, commentary, headings, index**: protected if recent. Strip them.
5. **Scan or OCR**: faithful copying of a PD work creates no new US copyright in images of art ([Bridgeman](https://en.wikipedia.org/wiki/Bridgeman_Art_Library_v._Corel_Corp.), a district ruling); hand-corrected encoding and markup may carry a licence.
6. **Website contract**: see next.

### Contract restrictions over PD material
Copyright being gone does not cancel an agreement you made with a site. The Copyright Act's legislative notes preserve parties' ability to contract ([17 USC 301 notes](https://www.law.cornell.edu/uscode/text/17/301)). Enforceability of click-through terms against PD copying is **uncertain**; do not spend money finding out.

| Source | Known issue | Verified? |
|---|---|---|
| Project Gutenberg | Free US-PD texts; the *trademark* licence imposes conditions (including royalties) on commercial use under the Gutenberg name, usually avoided by removing Gutenberg branding and licence; asks robots not to crawl the site | [UNVERIFIED] site returned 503 twice |
| HathiTrust / Google-digitized scans | Non-commercial request on Google-digitized PD scans; no bulk download without agreement | [UNVERIFIED] 403 |
| Internet Archive | Access terms; mixed-rights uploads; in-copyright lending books are off limits | [UNVERIFIED] page text not readable |
| Sacred-texts.com | Compilation and own-file terms | [UNVERIFIED] 403 |
| Sefaria | Per-version licences. Example: Mishnah Chagigah lists Koren-Steinsaltz **CC BY-NC**, community translation **CC0**, Kulp **CC BY** ([API](https://www.sefaria.org/api/texts/Mishnah_Chagigah.2.1?context=0)) | Yes. Filter version by version; site terms not readable |
| 84000 (Tibetan canon) | **CC BY-NC-ND 4.0** on the translation checked ([Toh 381](https://84000.co/translation/toh381)) | Yes. Not usable in a paid app without permission |
| SuttaCentral | Believed CC0 for its own translations; mixed for legacy ones | [UNVERIFIED] page not readable; see `06-source-registry.csv` |

Per-source decisions belong in 06 (not released); if it conflicts with this table, whichever row was verified at source controls.

---

## 6. Creative Commons and open access

CC grants permission where copyright requires it and adds nothing where it does not ([CC FAQ](https://creativecommons.org/faq/)). CC's AI guidance is framed around training and is openly conservative ([CC](https://creativecommons.org/using-cc-licensed-works-for-ai-training-2/)). Applying it to RAG is our interpretation.

| Licence | Store + embed | Retrieve + quote | AI summary or paraphrase | Paid app | Verdict |
|---|---|---|---|---|---|
| **CC0 / PD mark** | Yes | Yes | Yes | Yes | Preferred. Credit anyway. A PD *mark* is a claim, not a warranty |
| **CC BY** | Yes | Yes, with attribution, licence link and change notice. CC calls linking each RAG output to the specific work "ideal" | Yes; mark as adapted | Yes | Preferred |
| **CC BY-SA** | Yes; collections do not become SA | Verbatim: yes, keep SA notice | If the output is an *adaptation* that is shared, SA obligations may attach to it. A short factual answer may not be an adaptation; a rewritten chapter likely is | Yes, commercial allowed | Use with care: quote verbatim in a separated block, label the licence, do not transform long passages, accept SA on any adapted text. Do not apply DRM-like limits to it |
| **CC BY-NC (-SA)** | CC's conservative reading: every stage must avoid commercial gain | Same | Same | **No**, if "primarily intended for or directed toward commercial advantage". Ads, subscriptions and arguably a free funnel app count | Exclude, or ask for written permission (often granted) |
| **CC BY-ND** | Private copies and format shifting allowed | Unaltered excerpts generally fine | Sharing an adaptation is prohibited; AI paraphrase, abridgement or translation is risky | Yes for verbatim | Verbatim-only or exclude. Adds engineering for little |
| **CC BY-NC-ND** | — | — | — | No | Exclude without permission |
| **"Open access" with no licence** | Free to read only | — | — | — | Treat as all rights reserved. Link |

Also: CC covers only what the licensor owns (inserted quotations and images may not be covered); it does not license privacy, publicity or moral rights; save a dated copy of the licence page.

**App Store wrinkle** [INTERPRETATION]: CC forbids technical measures restricting licensed rights. CC says login access is generally fine. Keep a visible source link so anyone can get the original freely.

---

## 7. Ways to obtain content, compared

| Route | Cost | Legal certainty | Effort | Fit |
|---|---|---|---|---|
| Public domain (double-clear) | Near zero plus checking time | High | Medium | **Core of v1** |
| CC0 / CC BY | Zero | High | Low | **Core of v1** |
| CC BY-SA | Zero | Medium | Medium | Selective |
| Metadata + own description + link | Near zero | High | Low | **All modern books** |
| External linking (publisher, library, WorldCat, author's site) | Zero | High; do not frame or deep-copy; check affiliate terms | Low | **All modern books** |
| Author / estate / small-press partnership | Modest: advance or revenue share; often goodwill | High if the grantor really holds the rights | Medium to high per deal | **Best route to modern voices** |
| Authorized excerpts (fixed passages) | Low to moderate, per excerpt | High | Medium | Good first ask: 10–30 passages are easier to grant than a whole book |
| Publisher agreement, full text | unknown; usually minimum guarantees | High | High; the publisher may not hold AI rights | Later |
| Licensed collections / collective licences | Mostly unpublished | High within scope | High | Later, if at all |
| Retrieval APIs (publisher-run) | unknown | High within terms | Medium | Later; scholarly and news focus today |
| User-provided documents | Build cost | Medium | High | Phase 3, private only |
| Unlicensed ingestion "under fair use" | Litigation risk. US statutory damages up to $150,000 per work if wilful [UNVERIFIED at source] | Low | — | **Never** |

### Commercial AI-licensing market, November 2026

| Offering | What it is | Useful to us? |
|---|---|---|
| **CCC AI Systems Training License** | Voluntary, non-exclusive collective licence for AI systems for *external* use; one of four CCC AI options ([ppc.land](https://ppc.land/ccc-launches-four-ai-licensing-options-including-pay-per-use-for-universities/)). CCC's other AI rights are internal-use. RAG coverage, catalogue, eligibility, price: **unknown** (copyright.com returned 403) | Ask. Mostly scholarly and professional content |
| **CLA (UK) Generative AI** | Developed with PLS and ALCS for "training, fine-tuning and retrieval augmented generation" ([2025](https://cla.co.uk/development-of-cla-generative-ai-licence/)); now an enquiry-form product listing RAG and an indemnity ([page](https://cla.co.uk/cla-products/ai-solution/for-businesses/)). Price unknown; final terms not found | Ask. Examples target internal enterprise use |
| **Created by Humans** | Book-author marketplace: **training, reference, transformative** rights ([site](https://www.createdbyhumans.ai/)); non-exclusive Authors Guild partner. Catalogue, price, small-buyer access: unknown | **Most relevant inquiry**: "reference" is our use |
| **Microsoft Publisher Content Marketplace** | Grounding licences, publisher-set terms, usage-based; pilot, onboarding demand partners via form ([Microsoft, Feb 2026](https://about.ads.microsoft.com/en/blog/post/february-2026/building-toward-a-sustainable-content-economy-for-the-agentic-web)). Book publishers not confirmed | Watch |
| **Amazon marketplace** | Reported as planned, Feb 2026 ([TechCrunch](https://techcrunch.com/2026/02/10/amazon-may-launch-a-marketplace-where-media-sites-can-sell-their-content-to-ai-companies), snippet). No launch found | Watch |
| **ProRata / Gist** | 50/50 revenue share with mainly news publishers; widget for publishers' own sites (snippets). Book-publisher deals not confirmed | Model to imitate, not a supplier |
| **HarperCollins–(reportedly) Microsoft, 2024** | $5,000 per title, split 50/50, three years, select backlist nonfiction, *training* only, opt-in ([Authors Guild](https://authorsguild.org/news/harpercollins-ai-licensing-deal/), snippet) | Price anchor only. Output rights cost differently |
| **Wiley / Taylor & Francis** | Wiley AI Gateway since Oct 2025, MCP-reachable ([Wiley](https://newsroom.wiley.com/press-releases/press-release-details/2025/Wiley-Launches-Interoperable-Platform-to-Power-Scientific-Discovery-in-Worlds-Leading-AI-Technologies/default.aspx), snippet); Wiley AI revenue reported $49m FY2026 ([CASRAI](https://casrai.org/news/scholarly-publisher-ai-licensing-deals-2026), snippet). Small-developer terms unknown | Possible later science layer; see [04](04-digital-libraries-and-apis.md) |
| **RSL 1.0** | Machine-readable licence file. Separates `search`, `ai-index` (inclusion in an AI retrieval index), `ai-input` (RAG/grounding) and `ai-train` ([spec](https://rslstandard.org/rsl)) | **Honour it.** Good vocabulary for our own rights fields |

**Who holds the right to say yes?** The Authors Guild says rights not expressly granted stay with authors and that publishers should get express consent, but it also notes RAG/reference uses "fall more squarely" within publishers' subsidiary rights ([guide, rev. Nov 2025](https://authorsguild.org/advocacy/artificial-intelligence/ai-licensing-what-authors-should-know/)). Its [model clauses](https://authorsguild.org/advocacy/artificial-intelligence/ai-model-clauses/) list "RAG Summary" and "Chat with a book" as separate rights, with suggestive 50/50 author–publisher splits; "chat with a character" 80–90/10–20. **Practical: ask both author and publisher, and get both in writing.** That the market now names "chat with this book" as a licensable right weakens any argument that it is free.

**Suggested permission terms** [RECOMMENDATION]: named work and edition; non-exclusive; storage + embedding + retrieval + quotation up to X words per answer and Y% overall + summary; no training; named AI processors, with no-training and limited-retention terms; attribution and buy link; author approval of sample answers; audit log; 30-day withdrawal with deletion of text and vectors; fee or pro-rata share by retrievals; grantor warrants ownership; territory and term.

---

## 8. Ebooks, DRM and personal copies

- Kindle content is "licensed, not sold"; users may not circumvent DRM ([terms, last updated 21 Oct 2026](https://digprjsurvey.amazon.com/csad/help/node/201014950); the host is an Amazon mirror, so confirm on amazon.com). The page as read had no explicit AI/TDM clause; the limited licence already excludes our use.
- US law separately bans DRM circumvention (17 USC 1201). The TDM exemption covers researchers at non-profit higher-education institutions, for research and teaching ([37 CFR 201.40(b)(5)](https://www.law.cornell.edu/cfr/text/37/201.40)). Not us.
- Print: Bartz found destructive scanning of *purchased print* books fair for an internal library, at trial-court level, with no public output. Showing users the content is a different use. Do not build on it.

---

## 9. Trademarks, publicity, personas

- **[FACT]** The Grammarly/Superhuman feature imitating living and deceased experts drew a class action and was withdrawn the same day, March 2026 (section 3).
- The **NO FAKES Act** was still a bill in committee at last check ([Wikipedia](https://en.wikipedia.org/wiki/NO_FAKES_Act), page dated May 2026). State right-of-publicity and digital-replica laws vary, and some protect the deceased (e.g. California Civ. Code 3344.1) [UNVERIFIED; page blocked].
- **[RECOMMENDATION] Rules:** no emulation of living authors, by voice, face, first person or "in the style of". No first-person simulation of *any* real or sacred figure, including long-dead ones (also [15](15-cultural-responsibility.md)). Say "In *The Four Agreements*, Ruiz proposes…" not "Don Miguel says to you…". Use author names only to identify works, never as a feature or in marketing. No covers or publisher logos without permission. No wording implying endorsement. Do not use trademarked programme names as app feature names. Run a trademark search on the app name, and do not adopt the trade dress of the questionnaire that inspired onboarding.

## 10. Apple
[Guidelines](https://developer.apple.com/app-store/review/guidelines/) **[FACT]**: 5.2 "only includes content that you created or that you have a license to use"; 5.2.1 no protected third-party material without permission; **5.2.2** if the app displays or monetizes a third-party service's content, you must be *specifically permitted* under its terms, with authorization provided on request; **1.1.5** bars "inaccurate or misleading quotations of religious texts"; 5.1.2(i) requires disclosure and explicit permission before sharing personal data with third-party AI (see [16](16-privacy-and-regulatory-research.md)). **Keep a rights binder ready for App Review. Rule 1.1.5 makes verified quotation a distribution requirement, not just a nicety.**

## 11. User-provided documents
A user asking questions of their own file is a better-positioned, private use, but the operator still copies it, sends it to an AI vendor, and charges. [RECOMMENDATION] If ever built: private per-user store; no sharing, pooling or cross-user retrieval; no DRM removal; DRM-free files only; user attestation; no "bring your bestsellers" marketing (Cox intent test); deletion on demand; terms, [DMCA 512(c)](https://www.law.cornell.edu/uscode/text/17/512) agent registration and repeat-infringer policy. Whether 512(c) covers AI transformation of uploads is uncertain. On-device processing lowers exposure. Not for v1.

---

## 12. Staged acquisition strategy [RECOMMENDATION]

| Stage | Content | Rough cash cost [ESTIMATE] | Gate to next |
|---|---|---|---|
| **0. Rights register** | One record per *edition*; evidence files; no ingestion | $0 | Two people can independently reach the same verdict on 20 samples |
| **1. Clear core** | 30–60 works: double-clear PD + CC0 + CC BY, read-through by a human, notes stripped; modern books as metadata + links | $0–300 | Counsel reviews register and app copy |
| **2. One-hour counsel review** | Questions below; trademark search; US-only vs wider launch | $500–3,000 | Launch |
| **3. Ask nicely** | Written permission from NC-licensed projects (84000, Sefaria translators, university projects), then 3–5 authors, estates or small presses for fixed excerpts | $0–5,000 | 2+ signed |
| **4. Reference deals** | Created by Humans inquiry; author–publisher "RAG" rights; revenue share | unknown | Revenue justifies |
| **5. Reassess** | After S.D.N.Y. RAG ruling, CJEU judgment, Ross cert outcome | — | — |

**Monitoring:** quarterly check of the OpenAI MDL, Perplexity, Cohere, C-250/25, Getty (CA), Ross cert; annual 1 January PD refresh.

### Per-source clearance checklist
1. Exact edition: title, author, translator, editor, publisher, year, place, and the file's URL.
2. Death year of every contributor, with source.
3. First publication date and country; translated from what; any earlier publication.
4. If 1931–1963 US: renewal search saved. If foreign and 1931 or later: URAA analysis.
5. Notes, introduction, headings, illustrations: PD, licensed, or stripped?
6. Licence text: version, URL, dated screenshot. Who granted it, and could they?
7. Host site's terms, robots.txt, RSL or TDM reservation; commercial, bulk and AI clauses; API terms.
8. Trademark or branding conditions.
9. **Cultural gate ([15](15-cultural-responsibility.md)): living community? sacred or initiatory? collected without consent? Any red = stop.**
10. Permitted acts recorded separately: store / embed / retrieve / quote (max words) / summarize / display full / train (always no).
11. Territories.
12. Attribution string and link.
13. File hash, ingestion date, reviewer, next review date, deletion procedure (text + vectors + caches + backups).
14. Verdict: green / amber / red, with reason.

### Decision table

| Situation | Verdict |
|---|---|
| Pre-1931, all contributors died ≤1955, clean transcription, no restrictive terms, no cultural flag | **Green: full use** |
| CC0 / CC BY 4.0 from the actual rights holder, no cultural flag | **Green with attribution** |
| Pre-1931 but a contributor died after 1955 | **Amber: US-only, review Twin Books** |
| 1931–63 US, documented non-renewal | **Amber: US-only, keep the search** |
| Foreign 1931–77 "not renewed" | **Red** until URAA cleared |
| Published 1931 | **Red until 1 Jan 2027**, then rerun |
| Ancient text, modern translation | **Red for text**; find PD/CC translation; metadata + link |
| PD scan with non-commercial or no-bulk terms | **Amber**: get the same text elsewhere, or permission |
| CC BY-SA | **Amber: separated verbatim quotes** |
| CC NC or ND, or free-to-read without licence | **Red without permission; link** |
| Modern book (Ruiz, Tolle, Hanh, Kabat-Zinn, …) | **Metadata, short own-words description, link; excerpts by contract** |
| Library-lending or shadow-library copy; Kindle file | **Red, always** |
| Legally PD, culturally restricted ethnography | **Red** by policy ([15](15-cultural-responsibility.md)) |
| US federal government work | **Green**, checking third-party inserts and cultural flags |

### Questions for counsel
1. Does keeping the corpus to PD/CC0/CC BY leave material residual copyright exposure, especially from model memory of in-copyright books?
2. How brief must idea-level descriptions of modern books be? Review five samples.
3. Is our BY-SA handling (verbatim blocks, paraphrase alongside) defensible? Are AI answers "adaptations"?
4. Are Gutenberg, HathiTrust, Internet Archive and Google Books terms binding on us when we obtain PD text? Cheapest clean source?
5. Twin Books exposure for pre-1931 foreign works if the developer or users are in the Ninth Circuit.
6. Launch territories: US only, or life + 70 as well? Mexico specifically, including the 2022 heritage law's reach over a foreign operator.
7. Is a free app with later subscription "NonCommercial" at any stage?
8. Terms with the AI vendor: no training, retention, indemnity scope (do indemnities exclude RAG inputs?).
9. Entity (LLC), media/IP insurance, DMCA agent.
10. Author-name use in search, categories and marketing; state publicity laws.
11. Template excerpt licence: warranty, withdrawal, vector deletion.
12. App name and lotus/book mark clearance.

### Not verified
Copyright.com pages; HathiTrust, Internet Archive, Gutenberg, sacred-texts and SuttaCentral terms; Angwin docket; Ross cert petition; Kadrey trial date; NO FAKES after May 2026; final CLA terms; Japan beyond the 2024 overview; any merits ruling issued after searches stopped. Autumn 2026 OpenAI filings rest on one specialist blog plus snippets.
