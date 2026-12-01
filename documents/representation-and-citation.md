# Representing knowledge, citing it, and kinds of evidence

Accessed 2026-12-01; basis marks as in [infrastructure-and-reuse.md](infrastructure-and-reuse.md). Conceptual; no production schema. Builds on earlier drafts not yet published.

## Which level is primary? [R]
**The passage in a named version is the anchor; the claim is the unit of assertion; everything else is context.**

| Level | Good for | Fails at |
|---|---|---|
| Work | Browsing, authors | Says nothing about wording |
| Edition, translation | Rights, accuracy | Too coarse to cite |
| **Passage** | Quotation, context, reading on | Arguments that span a book; oral teaching |
| **Claim** | What the app asserts, support, dispute | Poetry, story, ritual are not claims |
| Concept | Finding across traditions | Falsely merges *prana*, *qi*, *spirit* |
| Practice | Remedies, fasting | Detached from its meaning |
| Study, product, process | Science and food | Different shape; link, do not force in |

Not everything wise is a claim. A parable may be offered with no claim extracted **[I]**.

## Relations to keep (with the standard that already names them)
| Relation | Standard |
|---|---|
| wrote; translated; published | LRM |
| copied from; derived from; attributed to | PROV (Quotation, Derivation, Attribution, Primary Source) **[P]** |
| exact words with text before and after | Web Annotation TextQuoteSelector: exact, prefix, suffix **[P]** |
| passage address | Tradition's own reference first. [Distributed Text Services 1.0](https://distributed-text-services.github.io/specifications/) published 13 Feb 2026 **[P]**; CTS URNs for classics |
| a small claim with its provenance and author | Nanopublication pattern: assertion, provenance, publication info **[P]** |
| comments on; parallels; disputes | Sefaria- and SuttaCentral-style typed links |
| study evaluates; review synthesizes; challenges; retracts | Crossref and OpenAlex links plus hand-labelled stance |
| practised by; evaluated by; contains; undergoes; claims; certifies | Local, for health and food; FoodOn offers identifiers (see food data document) |

Every relation needs **who says so**. "Influenced" is an attributed scholarly judgment, not a bare edge.

## Concepts across traditions: a warning about SKOS
SKOS `closeMatch` says two concepts are similar enough to be used **interchangeably** in some applications, and is deliberately not transitive **[P]**. That is too strong for *dukkha* and *suffering*. **[R]** Across traditions use only a local relation, *"often discussed alongside"*, with an author and a stated difference. Never `exactMatch`, never automatic. Scholarship on Indigenous names describes meanings likely incommensurable with standard term lists (Duarte and Belarde-Lewis) **[S]**.

**The atlas rule:** a human question points to passages; it does not equate concepts. "Grief" is a doorway, and each tradition behind it keeps its own words. Where a tradition has no such category, say so.

## Citation experience [R]
1. Small marker in the answer, with the kind of knowledge in words.
2. Tap: the passage, highlighted, with lines before and after; work, author, **translator, edition**, reference.
3. Tap: compare versions, commentary, licence, "read it outside this app".
4. Share: copy with citation; save; export.

State which of four: **quoted · paraphrased · scholar's interpretation · AI synthesis**. AI synthesis always lists every passage it used.

[PaperTrail](https://arxiv.org/html/2602.21045v1) (CHI 2026): granular claim-evidence links made scholarly readers more cautious **[S]**. That is success for us, and may lower satisfaction scores.

**Formats.** Store CSL-JSON once; derive APA, MLA, Chicago, BibTeX, RIS. More than 8,500 CSL styles, CC BY-SA **[P]**. [Citation.js](https://citation.js.org/) is MIT and handles BibTeX and RIS **[P]**; citeproc-js is CPAL or AGPL **[P]**. Check whether Citation.js's style plugin relies on citeproc code before choosing. Zotero remains the user's own tool through import files.

**Classical works** need the tradition's reference (Meditations 5.1; Gita 2.47), not only page numbers. Verse numbering differs between versions; store the scheme's name.

## Misattribution
[QuoteKG](https://arxiv.org/pdf/2207.09562.pdf), from Wikiquote: near a million quotations, 69,000+ people, 55 languages, **13,104 labelled misattributed** **[S]**. Useful as a *warning list* and test set, not a source of quotations. Licence to check.

## Epistemology: what it requires of the app
- **Testimony:** most human knowledge is trusted from others. Show whom, and why they are positioned to know.
- **Hermeneutics:** no passage without a reader. Name the interpreter and the school.
- **Epistemic injustice:** two papers argue generative AI can erode or erase non-Western concepts ([Mollema 2025](https://arxiv.org/abs/2504.07531), [Kay et al.](https://arxiv.org/abs/2408.11441)) **[S]**; conceptual, not measured. Countermeasures **[R]**: quote before paraphrase; keep untranslated terms; commentators from inside the tradition; state absence of sources as *our* gap.
- **Pluralism is not relativism:** "valid within its aims" never means "works for infection".
- **Evidence:** certainty attaches to a claim about an outcome, never to a whole tradition or to "science".

Scholarly literature for religious epistemology, comparative philosophy and Indigenous epistemologies was **not** researched yet.

## Kinds of knowledge to keep apart (proposal)
Doctrine, spiritual teaching, philosophical argument, cultural narrative and cultural interpretation, historical practice, traditional healing, testimony, expert opinion, mechanistic hypothesis, established mechanism, observational study, experiment, clinical trial, systematic review, guideline, established reference; and, for food, regulatory statement, company disclosure, advocacy claim and certification record, each with jurisdiction and date.

1. A regulator's statement is its own kind, shown with the basis of the determination and who supplied the data. It is not filed as settled fact.
2. "Established" requires sources that agree **independently**, not several repeating one.

## Worked lineage: one honest example (no quotation)
Question: forgiveness. Anchor: Leviticus 19:18 in JPS 1917 (public domain per Sefaria). Links: typed, with Sefaria credited. Interpretation: one named commentator, one who differs. Research: a forgiveness-intervention review, labelled as measuring outcomes, not the commandment. Not shown: links we have not read. Missing: versions we may not display, named with a link out.
