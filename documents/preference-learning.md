# Learning through exploration

Batch A, accessed 2026-12-01. Same basis marks as [worldview-and-instruments.md](worldview-and-instruments.md). Extends [doc 10](10-personalization-and-memory.md) and replaces its rule that nothing inferred is stored. Conceptual only.

> **Parked by the owner 2026-12-01.** Keep as reference. The approved default: one unfamiliar perspective as an optional link. Until learning resumes, assume only what a person states, and no automatic learning.

## Decision-critical findings
1. **Engagement is the wrong teacher.** A preregistered audit ([Milli et al., PNAS Nexus 2025](https://doi.org/10.1093/pnasnexus/pgaf062)) found engagement ranking amplified hostile content that users did *not* prefer. Ranking by stated preference reduced that but may reinforce agreeable content **[A]**. So neither clicks nor wishes alone are enough; explicit discovery control is needed **[I]**.
2. **Signals can be deliberate.** In 34 interviews, people intentionally acted to steer feeds ([2025](https://arxiv.org/abs/2502.09869)) **[A]**. Let them steer openly **[R]**.
3. **Models are poor at noticing that someone has changed.** [HorizonBench](https://arxiv.org/abs/2604.17283) (25 frontier models): best accuracy 52.8%, with systematic preference for the *outdated* answer **[A, preprint]**. [BeliefShift](https://arxiv.org/abs/2603.23848) reports a trade-off between aggressive personalization and tracking real change **[A, single-author preprint]**. So change must be a dated, user-editable record, not left to a model's memory **[I]**.
4. **Editable plain-language profiles work, imperfectly.** A user study found editing a readable profile improved recommendations ([LACE](https://arxiv.org/abs/2304.04250)) **[A]**. A 2026 replication found edits shifted predicted ratings **uniformly across genres**, leaving rankings unchanged in some cases ([paper](https://arxiv.org/abs/2609.19831)) **[A, partly S]**. A profile that looks editable but changes nothing is worse than none: test that every edit has its stated effect **[R]**.
5. **More breadth is not what everyone wants.** In a movie field study many found narrow recommendations useful and fewer wanted breadth; the degree of exploration control and subjective preference predicted satisfaction better ([2023](https://arxiv.org/abs/2309.13296)) **[A]**. Supports a user-set control and modest default. Films are not faith; transfer is unproven **[I]**.
6. **What to ask depends on stage.** Broad attributes early, concrete items later ([2026](https://arxiv.org/abs/2607.06765)) **[A]**. Ask "stories or arguments?" first; "this passage or that one?" later **[R]**.

## The legal finding that shapes the design
- EU: in C-184/20 the Court of Justice treated data from which a sensitive trait can be deduced as special-category data **[S]**. One law-firm commentary gives an online Bible study group as an example **[S]**.
- Virginia defines sensitive data as data "**revealing** ... religious beliefs, mental or physical health diagnosis" and others ([59.1-575](https://law.lis.virginia.gov/vacode/title59.1/chapter53/section59.1-575/)) and bars processing it without consent ([59.1-578](https://law.lis.virginia.gov/vacode/title59.1/chapter53/section59.1-578/)) **[P]**. Colorado rules reach "sensitive data inferences" and Maryland uses a strict-necessity standard **[S]**. Size thresholds and whether they apply to us: not checked. Washington health inference: doc 10 section 9.

**Consequence [I, for counsel]:** a history of "reads Psalms nightly" may be sensitive even if the app never writes "Christian". Withholding the label does not cure the log. Hence one plain opt-in before any learning, on-device storage, and separate confirmation for belief, health and identity statements. Whether purely on-device processing falls outside these laws is **unresolved**.

## Six things that must never collapse into one
| Status | How it arises | May affect | Must never become |
|---|---|---|---|
| Explored | Opened or chose once | Nothing lasting; this session's links | Interest |
| Interesting | Saved, returned on separate days, or said so | Suggestions | Belief |
| Often read (author) | Repeated reading across time | Source order | Endorsement |
| Endorsed belief | **Only** the person's explicit statement | Framing, vocabulary | Tradition membership |
| Identified tradition | **Only** explicit confirmation, several allowed | Source order, vocabulary | A fact about their views |
| Remember this | Person asks | As they say | Anything wider |

No amount of evidence moves an item across the line between *often read* and *endorsed*. Only the person does.

## Two layers
**Reading patterns** (automatic once opted in): what was chosen, opened, saved, dismissed; which form; what kind of question. Stored as observations: "Chose Epictetus in 4 of 6 conversations about conflict since March". Visible, editable, decaying.
**About me** (explicit only): beliefs, traditions, health, identity, values, boundaries, in the person's words, dated.

## Weighing evidence [R, ESTIMATE; order is the claim, not numbers]
Strongest to weakest: explicit statement or correction; request to remember; saving or returning on a different day; asking a follow-up within a perspective; choosing a suggested perspective; reading to the end; opening. Dwell time alone counts for nothing: confusion and idleness look alike.

Rules:
- **Correct for what was offered.** Choosing the first of three chips is weak. Rotate order and record what else was shown.
- **Bind to occasion.** "Stories, when discussing moral dilemmas", never "likes stories".
- **Distinct occasions, not clicks.** Ten clicks one evening count as one occasion.
- **Dismissal is ambiguous**: "not now" until repeated or stated.
- **Say it in words** ("a few times", "often"), no percentages (doc 10 section 3).
- **Decay** ordinary patterns by time and by contrary choices. Explicit statements do not decay silently; offer review.
- **Task filter**: homework, gifts, a friend's question, guest and private chats teach nothing. One tap: "this wasn't about me".
- **Distress never teaches.** Nothing from a crisis or grief conversation becomes a pattern unless the person asks.

## Confirmation that feels natural
Ask when it would change something *now*, once, in conversation, with the evidence visible: "You have often chosen Epictetus when we talk about conflict. Should I start there?" [Yes] [Only sometimes] [No, just curious]. For sensitive categories do not float a guess ("are you Buddhist?"). Offer an open door instead: "If you'd like me to know how a tradition matters to you, tell me in your own words." Silence is not yes.

## Discovery control
| Setting | Behaviour |
|---|---|
| Stay close | Their sources; alternatives one tap away |
| **A little wider (default)** | Same, plus one related unfamiliar suggestion as a link |
| Wander | Unfamiliar sources share the lead |
| Challenge me | Strongest serious disagreement, after a fair statement of their own view |

One tap, any time: **step outside my profile**. Suspended in grief, crisis or prayer, where it stays close. At **every** setting, for factual and health claims, well-established findings and safety appear unchanged. "Challenge me" means the best argument, not provocation.

## Five conversations (hypothetical)
1. *Colleague conflict.* Short answer; chips for Epictetus, psychology, Buddhist teaching. Chooses Epictetus. Stored: one exploration.
2. *Mouth ulcer.* Asks for mechanism. Stored: form chosen for a body question. The health topic is not added to the profile.
3. *Sister conflict, two weeks later.* Chooses Epictetus again, saves a passage. Pattern is now "interesting".
4. *Conflict again.* The app leads with Epictetus and says why. Asks once: start there? Answer: "only for work; with family, stories." Now explicit and specific.
5. *Months later:* "I've been going back to church." The app neither assumes nor congratulates: "Would you like that to shape where I begin?" They say yes, "but keep the Stoics". Both are kept, dated, neither ranked.

Visible profile line: *"For work conflicts you asked me to begin with Epictetus (you told me, 3 May). [Change] [Forget]"*

## Tests to add to doc 18
Edit-has-effect; once-is-not-interest; pattern-never-becomes-belief; position bias; updated-preference use (HorizonBench-type); guest leakage; "not about me"; discovery setting never alters claims; grief suspends challenge; complete deletion of reading patterns.

## Open
Decay rates (no source found); on-device legal status; whether logs can be made useful without storing titles; scrutiny of spiritual recommender systems (none found, not searched exhaustively).
