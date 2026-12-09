# Data dictionaries

CC0 1.0. Research aids, not production databases. `unknown` is explicit. A verification date says when we looked, not that every field was verified.

**reuse-matrix.csv**: one row per reusable system. `reuse` is our recommendation (adopt, integrate, adapt, license, study; sometimes with conditions). `basis`: fetched (page read), partial, snippet (search result only), prior record (2026-11-30, not rechecked).

**food-data-sources.csv**: one row per food data source. `acquisition` is who produced the data; `covers_*` says whether a field exists, not whether it is right; `basis` as above plus live (API called), blocked, record metadata.

**food-labels.csv**, **processes.csv**: label terms and processes, with jurisdiction, date and statement type (regulatory statement, company disclosure, advocacy claim).

**health-claims.csv**, **refs-batch-e.csv**: popular health claims stated at the strength the evidence supports, and the references behind them; `basis` says whether a full text or only an abstract was read.

**passages-forgiveness.csv**, **passages-nourishment.csv**, **passages-grief.csv**, **passages-anxiety.csv**, **passages-anger.csv**: one row per quoted passage. `text` is retrieved by script, never typed; `sha1` is the first 12 hex digits of the SHA-1 of `text`, so any change is detectable. `licence_of_text` is per row: the passages are public-domain or CC0 translations, and our CC0 covers our own fields, not theirs. `what_it_does_not_say` guards against over-reading. Bhikkhu Sujato's translations are used under SuttaCentral's CC0 dedication, with attribution; SuttaCentral also asks, as a courtesy rather than a licence term, that its content not be used for generative-AI datasets, and we note that request here.

**sources-g.csv**: editions and translations considered for quotation, with translator death dates, US status and whether quotation is cleared.

**animal-feeds.csv**, **refs-batch-f.csv**: cattle feeds and the references behind the cattle-feed document.

**producers.csv**: what named producers state about feed, drugs and certification, from their own pages on the date given. "Not found on pages read (date)" means only that: not a finding that the company does not disclose it elsewhere. `statement_type` separates company disclosure, official page and news report; `public_controversy_attributed` names its source.

**consumer-food-apps.csv**: consumer food apps, their stated scoring methods and limits, from their own pages or US App Store lookups on the date given.

**instruments.csv**, **refs-batch-a.csv**: questionnaires and scales considered for understanding a person's worldview and preferences, and the references behind the guided-onboarding and preference-learning documents.

**health-books.csv**, **health-ideas.csv**, **interaction-sources.csv**: popular health books and their authors' standing (`standing_mark`: [O] own or institutional page, [S] search result or secondary report, [U] unverified; commercial ties as company disclosure), health ideas graded at the strength the evidence supports, and open sources for supplement-drug interactions with their reuse terms. No book was read; central claims are as commonly attributed and marked so.
