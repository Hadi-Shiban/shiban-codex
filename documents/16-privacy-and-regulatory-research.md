# 16. Privacy and Regulatory Research
Phase F research. Accessed 2026-11-30 unless noted. **Legal research, not legal advice.** "Applies?" is a research judgment for counsel to confirm. Safety design is in [14](14-medical-safety.md); copyright is in 07/15.

**Method limits.** The shared search budget was exhausted partway. After that only known official pages were fetched, so developments from roughly July–November 2026 may be missed. Marked *(snippet)* = search summary only; *(secondary)* = law-firm or NGO summary; [UNVERIFIED] = not confirmed. Statutes were read via an extraction tool unless noted; enrolled texts of Nevada AB 406, Utah HB 452, Oregon SB 1546, Mexico's 2025 law, FDA's wellness guidance and FPF's app-store chart were read directly.

## 1. Bottom line
1. **Being "educational" helps but exempts the app from little.** It likely stays outside HIPAA and can probably stay outside FDA device regulation *if* it avoids symptom assessment, personalised treatment, dosing and interaction checking. It is likely **inside** FTC Act §5, consumer-health-data laws, sensitive-data laws, Apple's rules, and possibly several companion-chatbot laws.
2. **The biggest surprise is the companion-chatbot laws.** Persistent memory plus human-like conversation, two core differentiators, match the wording of some of them. [Washington](https://lawfilesext.leg.wa.gov/biennium/2025-26/Htm/Bills/Session%20Laws/House/2225-S.SL.htm) (effective **1 Jan 2027**, private suits via Consumer Protection Act) covers a system with adaptive human-like responses that "is able to sustain a relationship across multiple interactions". Design as though covered: the duties are modest and good practice.
3. **The profile is sensitive data on two axes: belief and health.** Both are special-category in [GDPR Art. 9](https://gdpr-info.eu/art-9-gdpr/) ("religious or philosophical beliefs") and in [Mexico's law](https://www.diputados.gob.mx/LeyesBiblio/pdf/LFPDPPP.pdf). Even inferring health counts as "collecting" in [Washington](https://app.leg.wa.gov/RCW/default.aspx?cite=19.373.010). Best answer: keep the profile on the device.
4. **AI supplier contracts may bind before regulators do.** See section 6. Gemini's API terms look unsuitable for this product as described; Anthropic and OpenAI limit personalised medical advice.
5. **[RECOMMENDATION] v1: US only, 18+, English (with Spanish safety content), no health tracking, no HealthKit, no symptom checker, no third-party analytics, profile on device, submitted by a legal entity.**

## 2. Feature choices that change regulatory status
| Feature | Effect | Recommendation |
|---|---|---|
| Reading, search, general explanation | FDA lists reference and general patient-education software among [non-device examples](https://www.fda.gov/medical-devices/device-software-functions-including-mobile-medical-applications/examples-software-functions-are-not-medical-devices) | Keep |
| Relaxation, sleep, stress, "qi energy" wellness content | Fits [general wellness](https://www.fda.gov/media/90652/download), revised 6 Jan 2026. Wellness claims for named diseases allowed only where lifestyle role is generally accepted | Keep claims general; don't import tradition-specific disease claims into marketing |
| Symptom input → possible conditions | On FDA's [enforcement-discretion list](https://www.fda.gov/medical-devices/device-software-functions-including-mobile-medical-applications/examples-software-functions-which-fda-will-exercise-enforcement-discretion) for simple checklists, i.e. *may be a device*. Generative version is less predictable | **No** |
| Enter herb + drug → interaction | Named on the same list, for reporting what literature says | Not in v1. Static cards only; ask counsel |
| Dosing | Device risk; Apple 1.4.2 requires approved entities for drug dosage calculators | **No** |
| Condition-specific programme ("for anxiety disorder") | Outside general wellness (FDA example: "helps treat an anxiety disorder") | **No** |
| Personalised recommendation to patient | FDA's clinical-decision-support exemption is for professionals; [FDA page](https://www.fda.gov/regulatory-information/search-fda-guidance-documents/clinical-decision-support-software) says policies still apply to patient/caregiver software | **No** |
| "Therapy", "counselling", "AI healer/guide/therapist" | Illinois, Nevada, Utah, California and others | Never in UI, persona, metadata or ads |
| Mood/symptom/habit/cycle tracking, HealthKit | Turns on FTC breach rule, Apple 5.1.3, more state health-data duties | **No** in v1 |
| Companion persona, unprompted emotional check-ins, streaks | Moves toward companion laws | **No** persona; no unsolicited emotional questions |
| Memory on server | Health/belief data store; breach, subpoena, GDPR | On device |
| Selling herbs, affiliates, ads | FTC, FDA, data-sale rules | **No** |
| Under-18 access | Minor duties, provider rules, app-store acts | 18+ |
| EU/UK launch | GDPR, AI Act, MDR/UK MDR | Defer |
| Licensed clinicians in-app | Telehealth, HIPAA, licensure | Defer |

**Intended use is judged by everything said about the app**, including UI, App Store text and marketing. FDA's wellness guidance excludes products whose "labeling, advertising, user interface, or functionality" references specific diseases, clinical prompts or treatment guidance. [INTERPRETATION] A conversational app discussing diseases cannot rely on that guidance alone; it also leans on the patient-education category. This combination for an LLM is **unresolved**: FDA's Aug 2026 [discussion paper on generative-AI devices](https://www.fda.gov/medical-devices/digital-health-center-excellence/considerations-regulation-generative-ai-enabled-medical-devices-discussion-paper-and-request) (comments closed 19 Oct 2026) is not policy, and its page does not address general-purpose models. An advisory committee considered generative-AI mental-health devices on [6 Nov 2025](https://www.orrick.com/en/insights/2025/11/fdas-digital-health-advisory-committee-considers-generative-ai-therapy-chatbots-for-depression) *(snippet)*. No FDA action against an educational wisdom chatbot was found; the search was not exhaustive.

## 3. Requirements table
Column 4: **L** = legal/contractual requirement if triggered; **S** = recommended safeguard; **C** = needs counsel.

### Apple
| Requirement | Applies? | Trigger | Type | Source |
|---|---|---|---|---|
| 1.4.1 medical apps: greater scrutiny; remind users to check with a doctor | Likely | Health information | L | [Guidelines](https://developer.apple.com/app-store/review/guidelines/) |
| 1.4.2 drug dosage calculators | Unlikely | Dosing | L | same |
| 1.1.6 false information ("for entertainment" doesn't cure) | Likely | All | L | same |
| 1.2 AI content: filter, report, contact | Depends (text names "AI content creation apps"; unclear for private chat) | Generated content | L/S | same |
| 2.1 complete build, working reviewer access | Yes | Submission | L | same |
| 3.1.1 in-app purchase for digital unlocks; US storefront may link out without entitlement | Yes if paid | Subscription | L | same |
| 4.1–4.2 no copycat name/UI; useful and app-like | Yes | Wizard101-inspired onboarding: mechanic only | L | same |
| 5.1.1(v) usable without login if no account features; in-app account deletion | Yes | Accounts | L | same |
| **5.1.1(ix)** regulated fields *or requiring sensitive user information* should be submitted by a legal entity, not an individual developer | **Likely** | Belief/health profile | L | same |
| **5.1.2(i)** disclose sharing with third-party AI and obtain explicit permission **before** | **Yes** | Any cloud model call | L | same |
| **5.1.3(i)** no ads/data mining of health data; **(ii) no personal health information in iCloud** | Depends; plan as yes | Health fields, even self-entered (scope = C) | L/C | same |
| 5.2.1 rights to third-party material | Yes | Texts | L | same |
| Age rating questionnaire incl. medical/wellness; must count chatbot output; answers were due 31 Jan 2026 | Yes | All apps | L | [Apple](https://developer.apple.com/news/?id=ks775ehf) |
| Rating effect: Health/Wellness topics → 9+; Medical/treatment info infrequent → 13+, frequent → **16+**; developer may set higher | Yes | Content | L | [Definitions](https://developer.apple.com/help/app-store-connect/reference/app-information/age-ratings-values-and-definitions) |
| Regulated-medical-device declaration (EEA/UK/US) if Health & Fitness/Medical category **or** "frequent" medical content; "No" is a valid answer | Likely | Category/rating | L | [Apple help](https://developer.apple.com/help/app-store-connect/manage-app-information/declare-regulated-medical-device-status); since [26 Mar 2026, existing apps by early 2027](https://macrumors.com/2026/03/26/app-store-medical-device-status) *(snippet)* |
| Further age-rating declarations from 16 Nov 2026, due 12 Jan 2027 | Likely | All apps | L | *(snippet; [Apple news](https://developer.apple.com/news/), not fetched)* |
| Declared Age Range and related APIs where law requires; required even for 18+ apps there | Yes | TX, UT, LA, others | L | [Apple Q&A](https://developer.apple.com/support/age-assurance/), [dates](https://developer.apple.com/news/?id=f5zj08ey) |

Choosing "Education" or "Books" to avoid the device declaration would not work if the age rating is answered honestly as frequent medical content.

### US federal
| Requirement | Applies? | Trigger | Type | Source |
|---|---|---|---|---|
| FD&C Act device rules | Unlikely if section 2 limits hold; **depends** | Intended use | C | section 2 |
| FTC Act §5 and §12: no deception/unfairness; health claims need competent and reliable scientific evidence | **Yes** | Any US consumer app/claims | L | [FTC health guidance 2022](https://www.ftc.gov/business-guidance/resources/health-products-compliance-guidance) |
| Testimonials and endorsements | If used | Marketing, influencers, advisers | L | same; Endorsement Guides not separately checked |
| AI-claims enforcement ("Operation AI Comply", later cases) | Yes as risk | Overclaiming accuracy, "verified", "expert" | L/S | Specific orders not fetched [UNVERIFIED]; June 2026 report says FTC leadership favours deception cases and a cautious approach to chatbots ([MLex](https://www.mlex.com/mlex/artificial-intelligence/articles/2493030), *snippet*) |
| FTC 6(b) study of companion chatbots | Not addressed to us | Policy signal | S | [FTC Sept 2025](https://www.ftc.gov/news-events/news/press-releases/2025/09/ftc-launches-inquiry-ai-chatbots-acting-companions) *(snippet)*; report expected 2027 *(snippet)* |
| **Health Breach Notification Rule** (16 CFR 318) | **Depends** | Record of identifiable health info with technical capacity to draw from multiple sources and managed for the individual. FTC example: diet app combining user entries with an API | L/C | [FTC](https://ftc.gov/business-guidance/resources/complying-ftcs-health-breach-notification-rule-0) |
| → if covered: "breach" includes unauthorised *disclosure*, e.g. to an SDK; notify people ≤60 days; FTC/media at 500+; up to $53,088/violation as stated | | | L | same |
| HIPAA | Unlikely | Working for a provider/insurer | C | [FTC/HHS tool](https://www.ftc.gov/business-guidance/resources/mobile-health-apps-interactive-tool) |
| COPPA (amended; compliance date 22 Apr 2026) | Unlikely if 18+ general audience; depends on marketing/art | Directed to <13 or actual knowledge | L | [FTC FAQ](https://www.ftc.gov/business-guidance/resources/complying-coppa-frequently-asked-questions), [FR](https://www.federalregister.gov/documents/2025/04/22/2025-05904/childrens-online-privacy-protection-rule) |
| Federal preemption of state AI law | **Not in force as far as found** | — | C | Dec 2025 executive order lacks preemptive force by itself and reserves child safety ([Ropes & Gray, Mar 2026](https://www.ropesgray.com/en/insights/alerts/2026/03/examining-the-landscape-and-limitations-of-the-federal-push-to-override-state-ai-regulation), *snippet*); bills in draft mid-2026. **No Nov 2026 status found** |
| GUARD Act (bar minors from AI companions) | Pending | — | C | Committee 22–0, [30 Apr 2026](https://www.hawley.senate.gov/senator-hawleys-guard-act-to-protect-kids-from-ai-chatbots-passes-committee-unanimously/) *(snippet)*; later status unknown |

Wizard-school onboarding is a COPPA fact to manage: whimsical, game-like art can make an app look "directed to children". Use an adult visual register and a **neutral age screen** (free date entry, no "I am over 18" nudge).

### Health-data and privacy states
| Law | Applies? | Trigger and duty | Private suit? | Source |
|---|---|---|---|---|
| **Washington My Health My Data** | **Likely** | Any size doing business in WA. Health data includes inferences; "collect" includes infer. Consent or necessity for the requested service; separate consent to share; separate policy. Small businesses since 30 June 2024 | **Yes**, via CPA | [definitions](https://app.leg.wa.gov/RCW/default.aspx?cite=19.373.010), [consent](https://app.leg.wa.gov/RCW/default.aspx?cite=19.373.030), [enforcement](https://app.leg.wa.gov/RCW/default.aspx?cite=19.373.090). First suit Maxwell v. Amazon 2025; outcome unknown |
| **Nevada SB 370** (NRS 603A) | Likely | Similar; narrower ("uses to identify" health status) | No | [NRS 603A](https://www.leg.state.nv.us/NRS/NRS-603A.html) |
| **Connecticut** | Likely | Consumer-health-data controllers have no size threshold; consent; no sale without consent; processor contract | AG | [CT AG](https://portal.ct.gov/ag/sections/privacy/the-connecticut-data-privacy-act). Page gives 35,000 threshold otherwise; July 2026 changes not verified |
| **Virginia** CPA subd. 85 | Depends | Reproductive/sexual health information needs consent | [UNVERIFIED] | [§59.1-200](https://law.lis.virginia.gov/vacode/title59.1/chapter17/section59.1-200/) |
| **California CCPA** | Unlikely at first (thresholds) | Sensitive PI covers health and religious/philosophical belief [UNVERIFIED this session] | Limited (breach) | Counsel |
| **California CMIA** | Depends | Can reach apps that maintain medical information for individuals [UNVERIFIED this session] | Yes | Counsel; avoid storing medical information |
| **NY Health Information Privacy Act** | Pending/unknown | First bill vetoed 19 Dec 2025; revised A10357/S9269 reached governor's desk by July 2026 *(snippet)* | Unknown | [HIPAA Journal](https://www.hipaajournal.com/new-york-health-information-privacy-act/), [ATA letter](https://www.americantelemed.org/wp-content/uploads/2026/07/ATA-Action-NY-HY-HIPA-Veto-Letter.pdf) |
| ~20 general state privacy acts | Depends on thresholds | Consent for sensitive data (health, religion); assessments. **Texas, and others with low thresholds, need review** | Mostly no | Counsel |

### AI, mental-health and companion laws
Table source where not otherwise linked: [Fenwick, Oct 2026](https://www.fenwick.com/insights/publications/chatbot-compliance-wave-californias-new-law-not-only-one-watch) *(secondary; 18 laws, 16 states)*.

| Law | Status | Applies? | Key point |
|---|---|---|---|
| **California SB 243** | In force 1 Jan 2026 | **Depends** | Human-like, "capable of meeting a user's social needs", sustains relationship across interactions ([§22601](https://california.public.law/codes/business_and_professions_code_section_22601)). Exclusion list includes "productivity and analysis related to source information", but only if the bot is *only* for such uses. Duties: AI notice where misleading, published suicide protocol, minor measures ([§22602](https://california.public.law/codes/business_and_professions_code_section_22602)); annual reporting from July 2027; private action |
| **California SB 1119 (Adam's Law)** | 1 Jan 2027 *(secondary)* | Depends | Features reasonably likely to reach minors: risk assessment, age assurance, audits; private action. Enrolled text not retrieved |
| **California AB 489** ([§4999.9](https://california.public.law/codes/business_and_professions_code_section_4999.9)) | In force | **Yes, as limit** | No terms implying licensed human care in ads **or functionality**; each use separate violation |
| California AB 3030 | In force since 2025 [UNVERIFIED] | Unlikely | Provider patient communications |
| **Washington HB 2225** | 1 Jan 2027 | **Likely** | Broad. Notice at start and every 3 h; crisis protocol incl. eating disorders; public counts. Education carve-out is narrow (curriculum tools, no open-ended companionship). CPA suits |
| **Oregon [SB 1546](https://olis.oregonlegislature.gov/liz/2026R1/Downloads/MeasureDocument/SB1546/Enrolled)** | 1 Jan 2027 *(date secondary)* | Less likely | Needs relationship simulation by memory **and** unprompted emotional questions **and** personal dialogue. "Solely" education excluded. $1,000/violation |
| **Colorado [HB26-1263](https://leg.colorado.gov/bills/hb26-1263)** | Duties 1 Jan 2027 | **Likely** | Any public AI that primarily simulates conversation: age estimation, AI disclosure, self-harm protocol, AG reporting, no professional-equivalence claims |
| Colorado AI Act | **Replaced** by SB 26-189, signed 14 May 2026, effective 1 Jan 2027 | Unlikely | Consequential decisions only ([Goodwin](https://www.goodwinlaw.com/en/insights/publications/2026/06/alerts-technology-fs-colorado-enacts-law-repealing-replacing-landmark-ai-act), *snippet*) |
| **New York** companion law | In force 5 Nov 2025 | Depends | AI disclosure, crisis protocol; AG only. Statute page unreachable. S9008C minors act 1 Jan 2027 |
| Rhode Island, Connecticut SB 5 | 1 Jan 2027 | Depends | Crisis and disclosure |
| Hawaii SB 3001 | 14 July 2026 | Depends | Same plus no provider claims |
| Georgia, Idaho, Iowa, Nebraska | 1 July 2027 | Depends | Conversational-AI safety acts |
| Maine LD 1727 | In force | Yes if misleading | AI disclosure |
| **Illinois WOPR Act** (P.A. 104-0054) | In force | **Boundary** | No AI therapy; ≤$10,000 per violation; exempts religious counselling, peer support, public self-help/education not purporting to be therapy ([Holland & Knight](https://www.hklaw.com/en/insights/publications/2025/08/new-illinois-law-restricts-use-of-ai-in-mental-health-therapy)). Official definition of religious counselling refers to **clergy or other religious leaders** *(snippet)*; an AI should not rely on it |
| **Nevada [AB 406](https://archive.leg.state.nv.us/Session/83rd2025/Bills/AB/AB406_EN.pdf)** | In force | **Boundary** | No explicit/implicit claim to provide mental-health care; no system "specifically programmed" to do so; ≤$15,000; self-help carve-out if not purporting to be care |
| **Utah [HB 452](https://le.utah.gov/Session/2025/bills/enrolled/HB0452.pdf)** | In force | **Depends** | Covers generative chat similar to confidential therapy communications that a supplier represents *or a reasonable person would believe* can help "manage or treat mental health conditions". If covered: can't share input; HIPAA-style processor terms; ad limits; AI notice. 2026 HB 438 outcome unknown |
| Tennessee SB 1580 | 1 July 2026 | Limit | No claim to be qualified mental-health professional; private action |
| New Hampshire HB 143 | In force | Minors | Liability for harmful communications to a child |
| **Texas TRAIGA** [HB 149](https://capitol.texas.gov/tlodocs/89R/billtext/html/HB00149F.htm) | In force 1 Jan 2026 | Limit | No AI *intentionally* aimed at inciting self-harm; health disclosure is on providers; AG only, 60-day cure |

### App-store age laws
[FPF chart, 2 June 2026](https://fpf.org/wp-content/uploads/2026/06/FPF-Legislation-TX-UT-LA-App-Store-Accountability-Act-Comparison-Chart.pdf), read directly.

| State | Status | Developer point |
|---|---|---|
| **Texas SB 2420** | Enforceable: Fifth Circuit stayed the injunction (June 2026) and the Supreme Court declined to disturb it ([report](https://www.nbcdfw.com/news/local/supreme-court-allows-texas-age-verification-law-for-mobile-apps-to-stand/4045443/?amp=1), *snippet*); merits pending | Age rating for app and each purchase with reasons; use age signal; notice of significant changes; consumer suits via DTPA; good-faith reliance on store signal protected |
| **Utah** SB 142/HB 498 | Parts 6 May 2026; **developer duties and enforcement 6 May 2027** | Private suit by minor/parent, greater of actual or $1,000 |
| **Louisiana** HB 570/HB 977 | FPF: **1 July 2027**; Apple says new accounts handled from **1 July 2026**. Conflict unresolved, perhaps the 2026 amendment | AG only, 45-day cure |
| Alabama | 1 Jan 2027 *(snippet)* | Similar |

An 18+ rating does not remove the API duty, per Apple. "Significant change" (e.g. changing the age rating or monetisation) can trigger re-consent duties.

### International (if launched)
| Regime | Applies if | Key point |
|---|---|---|
| **EU GDPR** | Offered to people in the EU | Art. 9 explicit consent for belief and health; DPIA near-certain; representative; transfer mechanism; Art. 22 only if solely automated significant decisions (unlikely) |
| **EU AI Act** | EU placement | AI-interaction notice [Art. 50(1), 2 Aug 2026](https://artificialintelligenceact.eu/article/50/). Omnibus (Reg. (EU) 2026/1744, in force 27 July 2026) moved stand-alone high-risk to **2 Dec 2027** and product-embedded to **2 Aug 2028** ([White & Case](https://www.whitecase.com/insight-alert/eu-ai-omnibus-enters-force-amending-ai-act), *snippet*; [Cuatrecasas](https://www.cuatrecasas.com/en/global/intellectual-property/art/council-eu-approves-digital-omnibus-ai) adds **2 Dec 2026** end of a marking grace period). Not automatically high-risk; emotion inference or device status would change that |
| **EU MDR** | Medical purpose | Rule 11 software class can be higher than in the US. Not researched to source |
| **UK** | UK launch | [ICO](https://ico.org.uk/for-organisations/uk-gdpr-guidance-and-resources/accountability-and-governance/data-protection-impact-assessments-dpias/when-do-we-need-to-do-a-dpia/): AI plus sensitive data → DPIA. [MHRA](https://www.gov.uk/government/publications/medical-devices-software-applications-apps) treats symptom checkers as possible devices. Online Safety Act chatbot scope not researched |
| **Canada** | Canadian users | [PIPEDA](https://www.priv.gc.ca/en/privacy-topics/privacy-laws-in-canada/the-personal-information-protection-and-electronic-documents-act-pipeda/pipeda_brief/) for commercial/cross-border; Quebec separate |
| **Mexico** | Mexican users (natural market for curanderismo) | [2025 LFPDPPP](https://www.diputados.gob.mx/LeyesBiblio/pdf/LFPDPPP.pdf): health, religious, philosophical and moral beliefs sensitive (Art. 2 VI); express **written** consent by signature or authentication mechanism (Art. 8); sensitive databases must be justified; authority is the Secretaría Anticorrupción y Buen Gobierno |
| **Brazil** | Users there | [LGPD](https://www.planalto.gov.br/ccivil_03/_ato2015-2018/2018/lei/l13709.htm) extraterritorial; religious conviction sensitive; Apple blocks 18+ downloads without adult confirmation |
| Australia, Singapore | Users there | Apple adult confirmation for 18+ apps since 24 Feb 2026 |

## 4. Data map and design consequences
| Data | Sensitivity | Where | Sent to AI supplier? | Retention |
|---|---|---|---|---|
| Spiritual, cultural, philosophical profile | Special category | **Device only**, encrypted, optional, per-field delete | Only short derived instructions per request, with consent; never raw profile | User-controlled |
| Health/diet/medicine/pregnancy entries | Health | **Prefer not to collect**; if safety flags, device only; exclude from iCloud/CloudKit (and settle backup treatment) | Minimum, per turn | User-controlled |
| Conversation text | Often both | Device; server memory-only relay | **Yes, unavoidable for cloud AI**: name supplier, get explicit permission first | No server copy; supplier log terms disclosed |
| Memory/inferences | Special category once inferred | Device; shown and approved before saving | Relevant snippet only | Expiry + delete all |
| Retrieval queries, embeddings | Reveal interests | Best on device; otherwise no user ID, no logs | Maybe | None |
| Crisis/safety events | Extremely sensitive | Aggregate daily **counts** only (meets counting duties) | No | Counts; no user link |
| Support/incident report | High | Opt-in, separate store, restricted | No | 90 days proposed, subject to legal hold |
| Account | Low–moderate | **None in v1** or Sign in with Apple | No | Delete in app |
| Purchases | Low; app itself may imply belief/health | StoreKit | No | Legal minimum |
| Crash/analytics | IDs + event names leak | First-party, no content, no ad ID, **no third-party SDKs** | No | 30 days proposed |
| IP/location | Moderate | Not logged beyond abuse control; coarse region on device | No | Short |
| Age signal | Moderate | Range only, device | No | Minimum |

**Keep off servers:** profile, memory, health facts, medicines, pregnancy, conversation history, belief inferences, crisis text, precise location, contacts.

**Consequences**
1. Four just-in-time consents, each refusable: (a) third-party AI, (b) sensitive profile, (c) memory, (d) sharing a report. Reading works if all are refused.
2. Separate consumer-health-data policy page (Washington/Nevada), plus privacy policy. No consent by dark pattern.
3. Device-only means **lost phone = lost memory**: offer user-initiated encrypted export, and tell users. Apple's iCloud health-information rule makes ordinary CloudKit sync a question for counsel/Apple.
4. "Private" claims must be exact: cloud model text leaves the phone. Misstating this is the easiest §5 violation to commit.
5. Server relay needs processor contracts, no-training terms, short or zero retention, access control, encryption, deletion tests, incident plan.
6. A relay key or app attestation should identify the *installation*, not the person; don't send stable user IDs to suppliers unless required for abuse handling.
7. **Conflict:** SB 1119 reportedly requires three-year preservation after serious self-harm *(secondary)*, and audits need evidence; that cuts against no-log design. 18+ and scope analysis matter.
8. Children's data: block and delete if known.
9. Legal process: what is not held cannot be compelled.

## 5. Baseline to build regardless of scope (covers most companion/AI statutes)
AI notice at onboarding, start of each session, every three hours, and when asked · published evidence-based suicide/self-harm/eating-disorder protocol · crisis referrals with hotlinks · annual aggregate counts · no human/licensed claims · no manipulative engagement or simulated feelings · report button and contact · age screen + Declared Age Range · no sale, ads or affiliate use of data · dated records of testing. Wording and reporting formats differ by state: **C**.

## 6. AI supplier terms flowing down
| Supplier | Terms found | Consequence |
|---|---|---|
| **Anthropic** [policy effective 12 Nov 2026](https://www.anthropic.com/legal/aup) | "High-risk AI Recommendation" in *Medical* (diagnosis, treatment, medication, interpreting symptoms for triage, mental-health treatment) needs a **qualified human's review before delivery** plus disclosure. Not covered: general education not applied to the individual, wellness (sleep, stress, nutrition, exercise), fixed rules with no model judgment. Consumer chatbots must disclose AI. [Minors guidelines](https://support.claude.com/en/articles/9307344-responsible-use-of-anthropic-s-models-guidelines-for-organizations-serving-minors) if <18 | Compatible only with the 14 tier design. Personalised health answers are not. Fixed safety cards fit the "fixed rule" carve-out [INTERPRETATION] |
| **OpenAI** [effective 20 Nov 2026](https://openai.com/policies/usage-policies/) | No tools giving others "tailored advice that requires a license" without licensed professional involvement; no credentials claim; minors limits | Same |
| **Google Gemini API** [terms](https://aistudio.google.com/docs/terms) | No use "to provide medical advice"; API clients not directed at or **likely accessed by** under-18s; unpaid tier may train on and have humans read inputs | Highest contract friction; never use unpaid tier with user text |
| On-device Apple models | Terms not researched here (see 11–13) | Reduces sharing; weaker safety must be tested |

Terms change often (two changed this month). Assign monthly review; retain copies. Confirm retention, zero-retention eligibility, sub-processors and data location in the contract, not marketing.

## 7. Liability and insurance
- **Product liability.** In *Garcia v. Character Technologies* the court allowed most claims to proceed and did not accept, at that stage, that chatbot output was protected speech; a [settlement in principle](https://storage.courtlistener.com/recap/gov.uscourts.flmd.433581/gov.uscourts.flmd.433581.242.0_2.pdf) followed in Jan 2026 ([Bloomberg Law](https://news.bloomberglaw.com/litigation/character-ai-google-agree-to-settle-teen-chatbot-harm-lawsuits), *snippet*). No precedent-setting verdict found; status of *Raine v. OpenAI* unknown.
- Section 230 protection for generated text is doubtful and untested enough to plan without. [INTERPRETATION, C]
- Quoting published books generally differs from generating tailored advice. [INTERPRETATION, C] This supports quotation-first answers.
- Liability waivers may not bar injury, statutory or wrongful-death claims. [C]
- **Insurance to price before beta:** technology E&O, cyber/privacy, media liability, general/products, D&O if investors. Ask for **written confirmation** that generative AI, bodily injury, health information and regulatory penalties are not excluded. Availability and price unknown.
- Form an LLC or corporation before submission: Apple 5.1.1(ix) and personal exposure.
- Clinician reviewers: contract scope, licensure limits, indemnity and their own coverage.

## 8. Ranked counsel questions
1. Is this a companion chatbot/conversational AI service under WA HB 2225, CA SB 243, CO HB26-1263, NY, and others? Which features would take it out? Is nationwide baseline compliance cheaper than classification?
2. With tiers in 14, is any function an FDA device? Specifically: static herb-drug cards triggered by typed drug names; seek-care prompts; condition-named education by an LLM.
3. Which health-data laws apply at zero revenue, and is device-only profile + transient relay "collection" in WA, NV, CT? Is an AI supplier a processor, or is it "sharing" needing separate consent?
4. Does the FTC Health Breach Rule apply to a device-held profile with a cloud relay? What if analytics or HealthKit is added?
5. Are AI-generated answers "advertising/claims" needing substantiation, or protected editorial content? How should traditional-use content be framed?
6. Boundary with therapy laws: does contemplative support for grief, anxiety or relationships breach IL, NV, UT, TN, CA? May the app use "guide", "companion", "healing"?
7. Does Apple's iCloud rule cover self-entered diet, belief or medicine flags, backups and encrypted export?
8. Is 18+ with Declared Age Range and a neutral screen sufficient for TX, UT, LA, AL, CO age estimation? Does game-like onboarding undermine it?
9. Product-liability theory, arbitration/waiver enforceability, insurance exclusions, entity choice.
10. Supplier terms: who bears indemnity, and is each tier permitted in writing?
11. Duty-to-warn or reporting obligations after a crisis disclosure; preservation duties vs no logs.
12. CMIA and CCPA status; general state privacy thresholds; reproductive-health questions after *Dobbs*.
13. Community-authorised or Indigenous material: contractual and data-sovereignty duties (see 15).
14. If Mexico or EU next: written consent mechanism, DPIA, representative, device classification.

## 9. Watch list and unknowns
1 Jan 2027 (WA, OR, CO, CT, RI, NY, CA SB 1119, AL, CO ADMT) · 12 Jan 2027 Apple ratings · early 2027 Apple device declarations · 6 May 2027 Utah · 1 July 2027 (GA, ID, IA, NE, LA per FPF; CO and CA reports) · FTC 6(b) report · FDA generative-AI policy · federal preemption and GUARD Act · NYHIPA · Fifth Circuit merits.

**Not verified:** Nov 2026 federal preemption status; CA SB 1119 text; NY statute text; Utah HB 438; Maxwell v. Amazon outcome; CCPA/CMIA/AB 3030 text; Virginia remedies; Connecticut July 2026 changes; EU MDR; UK Online Safety Act; Louisiana date conflict; Operation AI Comply details.
