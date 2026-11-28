# Software methodologies history — draft article list (Series 1)

> **Status:** First draft with length decision, 2026-11-21. Working titles and angles, not final copy.
> **Built from:** [series-harvest.md](series-harvest.md) (vetted sources, genealogy, corrections) and `claude_chat.md` Turn 2 (the original 17-post outline).
> **Scope:** Series 1 of three. It tells the history of software methodologies from the 1950s to the present (2026). It stops at the threshold of AI-native methods. It does not survey current AI-native thought (Series 2) or propose a methodology (Series 3).
> **Claim discipline:** Follow [series-harvest.md §5.6 and §5.7](series-harvest.md#56-corrections-to-claims-in-the-chats). Where the harvest flags a claim as contested or unverified, the post must say so rather than repeat the chat's shorthand. The "why it failed" angle is a narrative device, not a verdict.

## Decision: 14 posts (2026-11-21)

The publication plan is **14 posts**. The existing flagship history series, _Legible by Design: The Long Search_, runs 11 posts, so 14 keeps this series comparable in scale while retaining every post with strong sourcing. The three thinnest-research entries from the first draft are folded into neighbours rather than written as standalone posts.

| Publish order | Draft post | Working title                                                    |
| ------------: | ---------: | ---------------------------------------------------------------- |
|             1 |          0 | What counts as a methodology?                                    |
|             2 |          1 | Waterfall and V-Model: the model that was never linear           |
|             3 |          2 | Spiral and RUP: risk first, then ceremony                        |
|             4 |          3 | RAD, prototyping, and the timebox                                |
|             5 |          5 | Scrum: cadence you can count on                                  |
|             6 |          6 | XP: the practices behind the slogan                              |
|             7 |          7 | Kanban and Lean: flow instead of iterations                      |
|             8 |          9 | Scaling Agile: SAFe, LeSS, Nexus, DA                             |
|             9 |         10 | Shape Up and dual-track: shaping as its own job                  |
|            10 |         11 | DevOps to DevSecOps: the pipeline becomes the process            |
|            11 |         13 | Techniques that outlived their methods: TDD, BDD, DDD            |
|            12 |         14 | Model-driven development: the executable spec that almost was    |
|            13 |         15 | Measuring and choosing: process improvement and product thinking |
|            14 |         16 | The threshold: code gets cheap                                   |

Folded material:

- Draft 4 (Agile in context) becomes the opening section of publish 5 (Scrum).
- Draft 8 (rest of Agile) becomes short asides in publish 5–7.
- Draft 12 (platform engineering) becomes a closing section of publish 10 (DevOps to DevSecOps).

Draft numbers stay as-is in the cards below; publish numbers are the ones used in article frontmatter. The schema requires `order` to be a positive integer, so former draft 0 becomes publish order 1. The series key `software-methodologies-history` is reserved for the drafts; add it to `src/data/series.ts` only when the first post is promoted out of `draft: true`.

## The three-series split

| Series                      | Question it answers                     | Owns                                                                                       | Hands off                                                              |
| --------------------------- | --------------------------------------- | ------------------------------------------------------------------------------------------ | ---------------------------------------------------------------------- |
| **1. History (this draft)** | How did we get here, and what survived? | Waves up to 2026; what each reacted against; what faded; what persisted                    | "Code is cheap; intent and verification are scarce" as an open problem |
| **2. Current thought**      | What are people proposing now?          | SDD, harness engineering, ASE, AI-DLC, vendor playbooks, benchmarks, early evidence        | A map of the live options and their weak evidence                      |
| **3. A modern SDLC**        | What would I do about it?               | A named methodology plus a concrete reference implementation, in the Agile → Scrum pattern | The decision guide (team size, regulation, uncertainty, cadence)       |

Series 1 should therefore **not** end with a synthesis post or a "how to choose" post. Both depend on Series 3. Its job is to deliver the reader to the threshold with the right questions, already armed with the taxonomy from the first post.

## Narrative spine

The series is a genealogy, not a catalog. Each act is an answer to the previous act's failure, and every post should name what it was reacting against and what it left behind.

| Act                      | Difficulty it answered                                     | What it left unresolved                                                    |
| ------------------------ | ---------------------------------------------------------- | -------------------------------------------------------------------------- |
| I. The predictive era    | Wanted structure and predictability                        | Late feedback; brittle when requirements shift                             |
| II. The Agile turn       | Heavy process, late feedback, absent customer              | Ritual without substance; flow methods weak on planning                    |
| III. Scale and shaping   | Agile did not fit large organizations                      | Reintroduced the ceremony Agile rejected                                   |
| IV. The pipeline         | Handoff walls between Dev and Ops                          | Tool sprawl; the "DevOps team" anti-pattern                                |
| V. Cross-cutting threads | Quality, ambiguity, traceability, measurement, product fit | Techniques are not methods; models did not become compilers; metrics drift |
| VI. The threshold        | Code generation collapses from weeks to hours              | Intent, specification, verification, and review become the constraint      |

A recurring test keeps the history honest: **what survived?** RAD's brand died but its timeboxes lived on; MDA's brand stalled but model-driven practice persisted in niches. That test also sets up the later series — the worthwhile question is not "did this method win?" but "which pieces are still load-bearing?"

## Per-post template

Use the same beats throughout, from `claude_chat.md` Turn 2 with one addition:

1. Origin and the problem it reacted to
2. How it works (short)
3. Strengths
4. Weaknesses
5. Why it faded, failed, or gets misapplied
6. **What survived** — the pieces still in use elsewhere
7. Handoff — the question this leaves for the AI-native series

Post 0 is the exception: it establishes the taxonomy and the template instead of following it.

## Quick index

|   # | Working title                                                    | Act            | Tier       |
| --: | ---------------------------------------------------------------- | -------------- | ---------- |
|   0 | What counts as a methodology?                                    | Orientation    | Core       |
|   1 | Waterfall and V-Model: the model that was never linear           | I — Predictive | Core       |
|   2 | Spiral and RUP: risk first, then ceremony                        | I — Predictive | Core       |
|   3 | RAD, prototyping, and the timebox                                | I — Predictive | Add        |
|   4 | The lightweight revolt: Agile in context (2001)                  | II — Agile     | Add        |
|   5 | Scrum: cadence you can count on                                  | II — Agile     | Core       |
|   6 | XP: the practices behind the slogan                              | II — Agile     | Core       |
|   7 | Kanban and Lean: flow instead of iterations                      | II — Agile     | Core       |
|   8 | The rest of Agile: Crystal, FDD, DSDM, ASD                       | II — Agile     | Trim first |
|   9 | Scaling Agile: SAFe, LeSS, Nexus, DA                             | III — Scale    | Core       |
|  10 | Shape Up and dual-track: shaping as its own job                  | III — Scale    | Core       |
|  11 | DevOps to DevSecOps: the pipeline becomes the process            | IV — Pipeline  | Core       |
|  12 | Platform engineering: taming tool sprawl                         | IV — Pipeline  | Trim first |
|  13 | Techniques that outlived their methods: TDD, BDD, DDD            | V — Threads    | Add        |
|  14 | Model-driven development: the executable spec that almost was    | V — Threads    | Add        |
|  15 | Measuring and choosing: process improvement and product thinking | V — Threads    | Trim first |
|  16 | The threshold: code gets cheap                                   | VI — Threshold | Core       |

**Tier key:** Core = the spine readers expect. Add = makes the history coherent. Trim first = fold into a neighbouring post if the series runs long. See [Trim options](#trim-options).

## Draft posts

### 0. What counts as a methodology?

- **Job:** Settle the vocabulary before the survey starts. Four levels, widest first: family (Agile) → process model (Waterfall, Spiral, V-Model) → framework (Scrum, XP, DSDM, SAFe) → practice (TDD, WIP limits).
- **Key move:** "Waterfall vs. Agile" compares a process-model category with a family of frameworks — partly a strawman. That is why the argument never ends.
- **Anchors:** harvest card 0 and [§5.1 taxonomy rows](series-harvest.md#51-foundations-and-agile-family).
- **Handoff:** If code becomes cheap, which of the four levels changes, and which stay put?
- **Research status:** Taxonomy settled; no further work needed.

### 1. Waterfall and V-Model: the model that was never linear

- **Job:** Read Royce (1970) in full and dismantle the cartoon. His baseline had successive-phase feedback; he warned that a single pass "is risky and invites failure," then proposed five risk reducers — design first, document heavily, do it twice (pilot), plan testing, involve the customer. Bell & Thayer named the "waterfall" in 1976. The V-Model adds verification pairing to the same phased shape.
- **Tone constraint:** Real misreading, easy to overcorrect. Royce kept phases and heavy documentation; he is not an Agile pioneer. V-Model origins are contested — state the tenets, not a founding story.
- **Anchors:** harvest card 1, [§5.1](series-harvest.md#51-foundations-and-agile-family), [§5.6](series-harvest.md#56-corrections-to-claims-in-the-chats).
- **Handoff:** Upfront specs become the prompt; Royce's "do it twice" reads as an early argument for cheap prototypes. But the fast feedback loop is new.
- **Research status:** Strongest-sourced post in the series.

### 2. Spiral and RUP: risk first, then ceremony

- **Job:** Boehm's risk-driven iteration as the answer to late risk discovery; the Unified Process / RUP as the industrial cousin that promised tailoring but collapsed under ceremony.
- **Key move:** Separate the durable idea (risk-first prototyping, iterative elaboration) from the packaging (roles, artifacts, tailoring overhead).
- **Anchors:** harvest card 2, [§5.1](series-harvest.md#51-foundations-and-agile-family).
- **Handoff:** Risk-first prototyping is nearly free now. Which risks are worth a prototype when generation is cheap?
- **Research status:** Gap flagged in the harvest — needs a primary-source pass on the Spiral → RUP lineage and original cost drivers.

### 3. RAD, prototyping, and the timebox

- **Job:** James Martin's 1991 RAD, JAD/JRP workshops, timeboxes, incremental prototypes, reusable components, 4GL/CASE tooling. The ancestors of Agile.
- **Why the brand faded (in ranked order):** absorption into DSDM and Agile; narrow fit and scalability; sustained user-involvement burden; modeling and maintainability risk; CASE/4GL hype failure. Do not claim a verified market collapse.
- **What survived:** Timeboxes, short iterations, working prototypes, frequent delivery, close user collaboration, integrated testing. The tooling ideology did not.
- **Anchors:** harvest card 3 and [§5.1 RAD rows](series-harvest.md#51-foundations-and-agile-family).
- **Handoff:** "The tooling is finally here" is too narrow. Faster generation relaxes the tooling constraint, not the fit, user-involvement, or maintainability constraints.
- **Research status:** Deep dive done. Martin's primary text remains inaccessible; 60–90 days is secondary-sourced.

### 4. The lightweight revolt: Agile in context (2001)

- **Job:** A short hinge post. The 1990s "lightweight methods," the Snowbird 2001 meeting and its 17 authors, the four values, and the participating methods that became the family.
- **Key move:** Agile was a family before it was a brand. This is where the taxonomy from post 0 pays off.
- **Anchors:** harvest card 0 / Agile Manifesto row in [§5.1](series-harvest.md#51-foundations-and-agile-family).
- **Handoff:** Families survive by being loose; frameworks make them executable. Series 3 will need both.
- **Research status:** Primary sources verified. Consider folding into post 5 if the series runs long.

### 5. Scrum: cadence you can count on

- **Job:** 1995 OOPSLA origin, empiricism, roles and events, the claim to be a "lightweight framework" and a "container for other techniques." Strengths: cadence and accountability. Failures: cargo-cult rituals and "ScrumBut."
- **Anchors:** harvest card 4, [§5.1](series-harvest.md#51-foundations-and-agile-family).
- **Handoff:** Two-week sprints may be too slow when a feature takes hours — but does cadence have value independent of feature duration? The harvest lists this as an open gap.
- **Research status:** Solid; the cadence question remains open.

### 6. XP: the practices behind the slogan

- **Job:** C3 origin; pair programming, TDD, refactoring, continuous customer involvement, small releases. Why the cultural demands were the real barrier, and why the practices leaked into nearly every later method.
- **Tone constraint:** Pair-programming evidence is genuinely mixed — do not sell it as settled.
- **Anchors:** harvest card 5 and [§5.1 XP row](series-harvest.md#51-foundations-and-agile-family).
- **Handoff:** The AI as pair; tests become the contract for generated code. Which XP practices survive when the pair is an agent, and who owns refactoring?
- **Research status:** Solid.

### 7. Kanban and Lean: flow instead of iterations

- **Job:** WIP limits, visualization, flow, evolutionary change; Lean's seven principles including eliminate waste and decide as late as possible; Scrumban as the pragmatic hybrid.
- **Weakness:** Deliberately light on planning and project-level forecasting.
- **Anchors:** harvest card 6 and [§5.2 rows](series-harvest.md#52-scaling-hybrid-devops-techniques-process-product-emerging).
- **Handoff:** The bottleneck moves from writing to review, so WIP limits on review matter. How do you measure review WIP when agents write and humans review?
- **Research status:** Solid; the review-WIP question is open.

### 8. The rest of Agile: Crystal, FDD, DSDM, ASD

- **Job:** Roundup. Crystal as a property-based family sized by team; FDD's five processes and 1997 origin; DSDM created in 1994 to build quality into RAD; Highsmith's adaptive/collaborative framing.
- **Key move:** Explain mindshare, not just features — what each got right, why each lost the branding war.
- **Anchors:** harvest card 7 and [§5.1 rows](series-harvest.md#51-foundations-and-agile-family).
- **Handoff:** Mostly a caution about branding vs. practice; no strong AI angle claimed.
- **Research status:** Tenets sourced; strengths/weaknesses still need writing. First trim candidate.

### 9. Scaling Agile: SAFe, LeSS, Nexus, DA

- **Job:** The enterprise appeal and the heavyweight-process irony. Include the Spotify model here as a case study, with Kniberg's own warning against copying it as a framework.
- **Tone constraint:** "Heavyweight ceremony" is a critique, not a neutral description. Attribute it.
- **Anchors:** harvest card 8 and [§5.2 rows](series-harvest.md#52-scaling-hybrid-devops-techniques-process-product-emerging).
- **Handoff:** If teams shrink, does scaling shrink with them? The harvest marks claims about shrinking teams as unevidenced — pose it as a question.
- **Research status:** Framework facts solid; evidence on team-size change missing.

### 10. Shape Up and dual-track: shaping as its own job

- **Job:** Appetites, betting, six-week cycles; dual-track's two kinds of work (not two teams), with the term traced to Desiree Sy's 2007 paper.
- **Key move:** The first mainstream method to treat shaping/discovery as a discipline with its own output rather than a prelude to tickets.
- **Anchors:** harvest card 9 and [§5.2 rows](series-harvest.md#52-scaling-hybrid-devops-techniques-process-product-emerging).
- **Handoff:** Appetites and shaping fit well, since shaping becomes the highest-value human work.
- **Research status:** Sources verified; strengths and weaknesses still need writing.

### 11. DevOps to DevSecOps: the pipeline becomes the process

- **Job:** One post for the family — Continuous Delivery, DevOps, SRE, GitOps, DevSecOps. The handoff wall as the enemy; automation as the answer; error budgets, declarative/reconciled infrastructure, and security in the loop.
- **Weakness:** Tool sprawl and the "DevOps Team Silo" anti-pattern.
- **Anchors:** harvest card 10 and [§5.2 rows](series-harvest.md#52-scaling-hybrid-devops-techniques-process-product-emerging).
- **Handoff:** Guardrails and automated verification become the main defense against bad generated code. This is the strongest historical bridge to Series 2.
- **Research status:** Solid. DevOps Handbook and DoD DevSecOps Fundamentals were blocked during verification; use the verified alternatives.

### 12. Platform engineering: taming tool sprawl

- **Job:** Internal developer platforms, golden paths, cognitive load — the 2020s answer to the sprawl that DevOps created. Mob/ensemble programming can appear here as the people-side footnote if a better home is not found.
- **Anchors:** harvest card 14 and [§5.2 rows](series-harvest.md#52-scaling-hybrid-devops-techniques-process-product-emerging).
- **Handoff:** A platform is a harness for humans; agents will need one too.
- **Research status:** Needs its own evidence pass. Second trim candidate.

### 13. Techniques that outlived their methods: TDD, BDD, DDD

- **Job:** Why these plug into methodologies rather than replace them. Red–green–refactor; Given/When/Then as executable acceptance criteria; bounded contexts and ubiquitous language. Formal methods as the far end of the same precision spectrum, with a brief nod.
- **Anchors:** harvest card 11 (non-MDD parts) and [§5.2 technique rows](series-harvest.md#52-scaling-hybrid-devops-techniques-process-product-emerging).
- **Handoff:** Tests and specs as the binding contract for generated code.
- **Research status:** Primary sources verified; short post, low research cost.

### 14. Model-driven development: the executable spec that almost was

- **Job:** The deep dive the harvest already supports. Define MDE / MDD / MDA; OMG's 1997 UML/MOF and 2001 MDA promise of "once and only once"; the 2003 MDA Guide's automation claims; then the reality check — Whittle et al. (450 practitioners, 22 interviews): whole-system generation rare, typical gains 20–30% and offset by training and organizational change, only two MDA users; Hutchinson et al.: ~40% integration problems, ~35% synchronization effort, 74% needed training, 44% found UML too complex.
- **What survived:** SCADE, AUTOSAR, SysML 2, DSLs and language workbenches, model-based testing.
- **Tone constraint:** "Failed because generators were brittle" is too simple — generator quality was one factor among tool sprawl, skills, scoping, round-trip/versioning, and ROI. The MDA _branding_ stalled; MDE practice persisted.
- **Anchors:** harvest card 11 and [§5.2 MDD rows](series-harvest.md#52-scaling-hybrid-devops-techniques-process-product-emerging).
- **Handoff:** Are models and specs finally getting a flexible compiler? The LLM4MDE evidence is early — 86 studies, mostly model generation, few on code generation, weak baselines. Pose the question; do not answer it here.
- **Research status:** Richest research in the series. Keep the claim discipline.

### 15. Measuring and choosing: process improvement and product thinking

- **Job:** A paired roundup of two management-layer responses. CMMI, Six Sigma, PSP/TSP: reduce variation, mature the process, measure. Lean Startup, Design Thinking, JTBD, OKRs: make sure the thing is worth building at all.
- **Key move:** Both were answers to "we got efficient at the wrong thing." One optimized consistency; the other optimized choice.
- **Tone constraint:** Cite ISO/IEC/IEEE 12207:2026 by its current edition. SAFe-style criticism does not apply here, but avoid treating maturity models as neutral.
- **Anchors:** harvest cards 12 and 13, [§5.2 process/product rows](series-harvest.md#52-scaling-hybrid-devops-techniques-process-product-emerging).
- **Handoff:** When building is cheap, deciding what to build is the constraint. AI makes metrics collection cheap — but do the metrics still measure the right thing?
- **Research status:** Sources verified; strengths/weaknesses need writing. Third trim candidate — alternatively split into two posts by promoting the product half.

### 16. The threshold: code gets cheap

- **Job:** End the history, do not start the survey. Karpathy's February 2025 "vibe coding" post as a dated event; the 2025–26 shift to agentic coding, harnesses, and early vendor playbooks as _things that happened_. The Red Hat "three-month wall" and Osmani's "70% problem" are practitioner arguments, so label them as such.
- **Closing move:** Implementation compresses from weeks to hours. The bottleneck moves to intent, specification, verification, and review. Every durable idea in this series — spec-first, risk-first, tests-as-contract, flow limits, guardrails, shaping, building the right thing — is now in play at once. What would a methodology built for that look like?
- **Anchors:** harvest cards 14–16, [§4](series-harvest.md#4-cross-cutting-themes-for-the-ai-native-series), [§5.3](series-harvest.md#53-ai-native-research-and-commentary).
- **Handoff:** Explicit pointer: Series 2 maps what people are proposing; Series 3 proposes one and makes it concrete.
- **Research status:** Keep it brief. Depth belongs to Series 2; proposal belongs to Series 3. Do not carry over the corrected-but-unverified claims in [§5.7](series-harvest.md#57-do-not-cite-without-further-proof).

## Trim options

**Resolved:** the 14-post plan above is in force. The notes below record the reasoning for future revisions.

If 17 posts is too long, cut in this order:

1. **Drop post 8** (rest of Agile) — distribute one-line asides into posts 5–7. The chat flagged this as the easiest fold.
2. **Fold post 4** (Agile in context) into the opening of post 5, or into post 0's taxonomy. The manifesto still gets its date and its four values.
3. **Fold post 12** (platform engineering) into post 11 as a closing section, with mob programming in post 16.
4. **Split or drop post 15** — keep the product half, fold CMMI/Six Sigma/PSP-TSP into a short "measurement" section of post 11 or 14.

That yields a 13–14 post core. Do **not** cut post 1, 3, 11, 14, or 16: they carry the misreading correction, the ranked RAD explanation, the strongest bridge to AI-native guardrails, the research depth, and the series handoff.

## Open decisions

1. ~~**Length:** 17 posts, or the 13–14 post trimmed core?~~ **Resolved:** 14 posts; see the decision table above.
2. **Where "present" ends:** Recommendation: include 2025–26 as history in post 16, but stop before surveying solutions. Starting Series 2 at the same point keeps the trilogy seamless.
3. **Does the Agile Manifesto get its own post?** Recommendation: yes in the full version, first fold in a trim. It is the historical midpoint and the clearest example of a family becoming a brand.
4. **How deep should the MDD post go?** Recommendation: keep the deep dive. It is the best-researched cautionary tale in the harvest and the one that sets up Series 3 most directly.
5. **Where does "how to choose" live?** Recommendation: Series 3. A decision guide that predates the proposed methodology would need rewriting.
6. **How hard to push "why it failed"?** Recommendation: use "why it faded / what survived" as the standing question. Several of the chat's failure stories (Royce, RAD, MDD, SAFe) needed correction in the harvest.

## Research to finish before drafting

From [series-harvest.md §6](series-harvest.md#6-areas-needing-further-research), scoped to this series:

- Primary-source pass on Spiral → RUP lineage and original cost drivers (post 2).
- Authoritative sources for the DevOps Handbook and DoD DevSecOps Fundamentals; confirm the original Spotify PDF directly (posts 9, 11).
- Write tenets / strengths / weaknesses / genealogy for V-Model, Crystal, FDD, DSDM, ASD, the scaling frameworks' specifics, the DevOps-family distinctions, CMMI / Six Sigma / PSP-TSP, the product-oriented approaches, platform engineering, and mob programming (posts 1, 8, 9, 11, 12, 15).
- RAD follow-up: Martin's primary text, CASE/4GL market data (post 3).
- Explicitly out of scope here: evidence for SDD, harness improvements, the "human 20%" framing, and replacement metrics for agentic work. Those belong to Series 2 and 3.
