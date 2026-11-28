---
title: 'Waterfall and V-Model: The Model That Was Never Linear'
subtitle: 'Software Methodologies: A History — Post 2'
description: 'Winston Royce warned that a single pass "is risky and invites failure," then added five risk reducers. The waterfall that was taught left them out.'
date: 2026-11-21
series: 'software-methodologies-history'
order: 2
tags: [software-history]
draft: true
---

The most famous software process model was never called waterfall by the person who described it.
Winston Royce's 1970 paper, _Managing the Development of Large Software Systems_, does not contain the word.
Royce also did not advocate the strictly linear march from requirements to code to test that now carries his name.
He is not an Agile pioneer in disguise, either.
He proposed a phased process, heavy documentation, and a warning that later readers mostly dropped.
That combination is worth reading closely, because most arguments about what is wrong with waterfall are arguments about a cartoon.

---

## Two steps, then seven figures

Royce starts with the case he considers safe.
For a small program built by one or two people for their own use, two steps are enough.
Analysis comes first, then coding.
The program is short enough to hold in your head, and nothing is hidden behind a customer contract.

Large customer systems are a different problem.
Figure 2 in the paper adds two levels of requirements analysis, a program design step, testing, and operations.
Figure 3 adds feedback between successive phases.
Royce's own hope is that the iteration stays local: "hopefully, the iterative interaction ... is confined to successive steps."

Then comes the turn that gets quoted without its context.
"I believe in this concept, but the implementation described above is risky and invites failure."
Testing is the first point in the sequence where timing, storage, and input/output are actually experienced.
Failures discovered there force changes back upstream to the design and the requirements.
Figure 4 shows iterations that "are never confined to the successive steps."
Royce's estimate for a first-of-a-kind system is a cost overrun of up to 100 percent.

This is not a rejection of phases.
It is a warning that a single pass with late testing is dangerous.

---

## The five risk reducers

Royce spends the rest of the paper making the phased approach survivable.
His five remedies are worth listing in full, because the story of waterfall is largely the story of what got left behind.

1. **Program design comes first.** Put a preliminary design phase ahead of analysis so storage, timing, and data-flux constraints are settled early. Write an overview document.
2. **Document the design.** Royce wants "quite a lot" of documentation and says "the first rule of managing software development is ruthless enforcement of documentation requirements." Early on, he writes, "documentation is the specification and ... is the design."
3. **Do it twice.** For a first-of-a-kind system, plan a second version that concentrates on the critical areas. Build a pilot model, "the entire process done in miniature." His example is a ten-month pilot inside a thirty-month project.
4. **Plan, control, and monitor testing.** Use independent test specialists, have a second party scan code visually, exercise every logic path, and do not use the computer to catch simple errors.
5. **Involve the customer.** Get formal commitment at points before final delivery instead of discovering disagreement at acceptance time.

Notice what these have in common.
Four of the five are early feedback mechanisms or early commitments.
The pilot is a prototype.
Customer involvement is a feedback loop.
Planned testing is a feedback channel with a date on it.

---

## How the label stuck

Royce never calls his process waterfall.
The term appears in 1976, six years later, in a paper by Bell and Thayer on software requirements.
Over time the phased baseline was redrawn, simplified, and taught as a linear sequence.
Saravanos's 2025 survey finds academic depictions with three different sets of five phases, none matching Royce's seven figures.
It notes that the paper's second and third models, linear and then with feedback, are the versions usually labelled waterfall.
The survey's conclusion is blunt: Royce did not advocate a strictly linear process.

The correction is real, but it is easy to overcorrect.
Larman and Basili found that many people "incorrectly view Royce's paper as the paragon of single-pass waterfall" and that his iterative step "has been lost in most descriptions," yet they also call his approach "clearly not classic IID," meaning iterative and incremental development.
Walker Royce said his father "was always a proponent of iterative, incremental, evolutionary development" and described the waterfall figure as "the simplest description" that "would not work for all but the most straightforward projects."
Royce kept the phases.
He kept the documentation requirement.
What disappeared was the feedback, the pilot, and the warning.

---

## The V-Model

The V-Model is the close relative in this story.
It pairs each development phase on the way down with a verification or validation level on the way up.
Requirements correspond to acceptance testing.
System design corresponds to system testing.
Detailed design corresponds to unit testing.
The shape makes an important point visible: testing is planned alongside the work it tests, not squeezed in at the end.

Its origins are contested, with credit variously given to Boehm and to work at Hughes Aircraft and the FAA, so this post will not tell a founding story.
The tenets are what matter.
The weakness is also inherited from the phased baseline.
The V-Model is very good at verifying that you built the system correctly.
It is much less helpful when the requirements themselves are wrong, because a perfectly verified wrong requirement is still a failure in use.

---

## Strengths, weaknesses, and what survived

The model took hold for good reasons.
It gives structure and predictability to stable, regulated work.
It creates a shared vocabulary for phases and deliverables.
It fits contractually, because you can point to a document and a milestone.
Where requirements really are stable and the cost of failure is high, a disciplined phased process is still a reasonable choice.

The weakness is late feedback when requirements are not stable.
A change discovered during testing propagates back through design and analysis.
The practical failure was not Royce's thinking but its teaching: the single-pass version became the standard and the five risk reducers became optional.
Documentation survived as ceremony while its purpose, settling constraints early, was forgotten.

So what survived?
Phased planning in regulated and contract-driven projects.
Verification planning that starts before code exists.
The idea that you should settle storage, timing, and interface constraints before you write the bulk of the system.
Prototyping for first-of-a-kind work.
And, most importantly, the feedback loops that Royce tried to add back.
The phases are the container.
The feedback is the load-bearing part.

---

## Handoff

Upfront specification is back, but in a different form.
The spec becomes the prompt, and the feedback loop is no longer measured in months.
Royce's "do it twice" reads, in 2026, like an early argument for cheap prototypes: build the small version first, learn where the risk is, then spend the real effort.
His documentation rule raises the harder question.
If the executable artifact is generated in an hour and the test suite is the contract, what does documentation need to be for?
Those questions belong to the two series that follow this one.
For now, the useful correction is simpler: waterfall was never quite what its critics attacked, and the parts worth keeping were the parts that got dropped.

---

_This is Post 2 in Software Methodologies: A History._

## References

- Royce, [Managing the Development of Large Software Systems](https://github.com/tpn/pdfs/raw/master/Managing%20the%20Development%20of%20Large%20Software%20Systems%20-%201970%20(waterfall).pdf) (1970).
- Larman & Basili, [Iterative and Incremental Development: A Brief History](https://www.cs.umd.edu/~basili/publications/journals/J90.pdf).
- Bell & Thayer, [Software Requirements: Are They Really a Problem?](https://mosaicprojects.com.au/PDF-Gen/software_requirements_are_they_really_a_problem.pdf) (1976).
- Saravanos, [A Brief History of the Waterfall Model](https://arxiv.org/abs/2510.03894) (2025).
- SEI, [Using V Models for Testing](https://www.sei.cmu.edu/blog/using-v-models-for-testing).
