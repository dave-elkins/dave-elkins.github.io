---
title: 'What Counts as a Methodology?'
subtitle: 'Software Methodologies: A History — Post 1'
description: 'Waterfall versus Agile is a category error. Before surveying sixty years of methods, we need four words: family, process model, framework, and practice.'
date: 2026-11-21
series: 'software-methodologies-history'
order: 1
tags: [software-history]
draft: true
---

"Waterfall versus Agile" is probably the most repeated comparison in software methodology.
It is also a category error.
Waterfall is a process model: an abstract description of how development activities are ordered.
Agile is a family of frameworks built around four values.
Comparing the two is like comparing a shape with a movement.

The mismatch is why the argument never ends.
One side pictures a rigid sequence of phases and late testing.
The other pictures stand-ups, sprints, and a manifesto.
They are not describing the same kind of thing.
Before this series can survey sixty years of methods, it needs four words.

---

## Four levels

**Family**, the widest level, is a set of shared values rather than a procedure.
Agile is the obvious example.
The 2001 Manifesto states four values and lists the methods represented at the meeting in Snowbird.
It does not tell you how long a sprint should be or who attends a review.
The predictive versus adaptive split is another distinction at this level.

**Process model** describes the abstract shape of a development process.
Sommerville's definition is a useful one.
A software process model is an abstract description of how development activities are ordered and related.
Waterfall, V-Model, Spiral, Incremental, and Prototyping all live here.
They are categories of process shape, not branded methods with a rulebook.
"Waterfall" belongs at this level.
It is a label for a family of phased depictions, applied to Royce's 1970 paper six years after he wrote it.

**Framework** is a bounded, defined approach that a team can actually adopt.
Scrum, XP, DSDM, RUP, and SAFe belong here.
The 2020 Scrum Guide calls Scrum "a lightweight framework," "purposefully incomplete," and "a container for other techniques, methodologies, and practices."
Scrum.org makes the distinction explicit in a post titled "Why is Scrum a Framework, not a Methodology?"
A framework tells you the roles, events, and artifacts.
It still leaves the technical work unspecified.

**Practice** is a single technique that plugs into a framework.
Test-driven development, behavior-driven development, pair programming, refactoring, WIP limits, and version-controlled agent rules are practices.
They are not competing methodologies.
TDD does not tell you how long a sprint is.
Scrum does not tell you how to write a test.
A working process needs both, and the practice level is where most genuine innovation happens.

If you think in classes, the hierarchy is intuitive.
Agile is the interface.
Waterfall is the abstract shape.
Scrum is a concrete implementation.
TDD is one of its methods.
The analogy is not exact, but the ordering is right.

---

## Why "methodology" is a trap

All four levels get called a methodology in ordinary conversation.
An inventory of "major software methodologies" therefore mixes a 1970 conference paper, a 2001 manifesto, a 2020 rulebook, a 1990s testing technique, and a process maturity model from Carnegie Mellon.
That is a useful index.
It is a poor map.
You cannot compare Royce's paper with the Scrum Guide and expect the comparison to tell you which one to use on Monday morning.

This series uses the four-level map.
When it discusses Waterfall, it discusses a process model.
When it discusses Scrum, it discusses a framework.
When it discusses TDD, it discusses a practice that appears inside several frameworks.
That distinction determines what "failed" means.
A framework can lose mindshare.
A practice can outlive every framework that hosted it.
A process model can be rediscovered under a new name.

---

## What this does to the familiar stories

Several standard history lessons look different once the levels are separated.
"Waterfall failed and Agile won" compares a category with a family, and usually compares the worst caricature of the first with the best case of the second.
"Scrum is a methodology" turns a deliberately incomplete framework into a complete theory of software work.
"TDD versus BDD" is a debate inside the practice layer, not a clash of life cycles.
The more useful question is not which named method won.
It is which pieces were load-bearing enough to survive a move to another layer.

That question gives this series its recurring test.
For each subject, we ask what problem it answered, how it worked, what it did well, where it broke, and why it faded or got misapplied.
Then we ask what survived.
RAD lost its brand while its timeboxes spread everywhere.
The MDA branding stalled while model-driven practice continued in safety-critical and automotive niches.
Those outcomes are more instructive than a scoreboard.

---

## The question underneath the history

Here is the question the whole sequence is building toward.
Code generation compresses implementation from weeks to hours.
Which of the four levels changes?

The short answer, developed in the final post and then in the two series that follow, is that all of them come under pressure.
Families are the most durable, because values do not depend on how fast code is produced.
Process models get reinterpreted: spec-first returns as a prompt, and risk-first prototyping becomes nearly free.
Frameworks get shorter, as fixed cadences compete with hour-long features.
Practices get automated or promoted: tests stop being a developer habit and become the contract that an agent loops against.

None of that is argued in detail here.
This series stops at the threshold, with the question intact.
The next series surveys what people are proposing in 2026.
The one after that makes a proposal of its own and gives it a concrete reference implementation, the way Agile acquired Scrum.
History first, because the proposals only make sense once you can see which old problems they are trying to solve again.

---

_This is Post 1 in Software Methodologies: A History, a three-part sequence on methodology and what changes when code becomes cheap._

## References

- Sommerville, ["Software process models"](https://doi.org/10.1145/234313.234420), ACM Computing Surveys.
- [IEEE Technology Navigator, "Software Process"](https://technav.ieee.org/topic/software-process/).
- [The 2020 Scrum Guide](https://scrumguides.org/docs/scrumguide/v2020/2020-Scrum-Guide-US.pdf).
- Scrum.org, ["Why is Scrum a Framework, not a Methodology?"](https://www.scrum.org/resources/blog/why-scrum-framework-not-methodology).
- [History of the Agile Manifesto](https://agilemanifesto.org/history.html).
- Fowler, [Test-Driven Development](https://martinfowler.com/bliki/TestDrivenDevelopment.html).
- North, [Introducing BDD](https://dannorth.net/blog/introducing-bdd).
- Evans, [Domain-Driven Design](https://www.domainlanguage.com/ddd/blue-book/).
