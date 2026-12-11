---
description: "Design is Code (DisC) is a methodology that makes design the contract for AI-assisted changes: discover the relevant context, define responsibilities and interactions, derive tests, implement, and verify."
title: 'Design is Code: From Intent to Verified Code'
last_modified_at: 2026-12-12
tags:
- ai
- design is code
- llm
- spec-driven development
- tdd
search: true
toc: true
toc_label: My Table of Contents
toc_icon: cog
classes: wide
---

AI can write an implementation before you have decided what it should be. Review then becomes archaeology: you dig through the code to recover decisions you never knowingly made.

**Design is Code (DisC) is a methodology that puts those decisions into a design you can review before implementation. That design becomes the contract for the generated tests and code.**

The central idea is a traceable chain: a requirement leads to a design decision, the decision leads to a check, and the implementation must satisfy it. Where a decision cannot yet be checked automatically, the gap must remain visible.

## What DisC Means

The name means the design is precise enough to be treated like code: it is reviewed, and the tests and implementation are derived from it.

DisC organises each change around an explicit design:

**Discovery → Design → Tests → Implementation → Verification**

Discovery contains a loop between investigating the code and clarifying the requirement. Later phases can send us back when new evidence exposes a mistake.

Two design artifacts are central. Sequence diagrams describe how components collaborate: who calls whom, with which inputs, and what comes back. Contracts and decision tables describe what each component promises: business rules, expected results, errors and effects.

The approved design is authoritative for the change. Tests and implementation follow it. If it is wrong, we correct the design and the artifacts derived from it together.

## 1. Discovery

An existing codebase is too large to understand by reading everything. The requirement gives us a starting point: find where the behaviour begins, follow the relevant calls, and find where the rule we need to change is decided.

Two kinds of knowledge are missing at the start. Investigation finds facts about the system: code, contracts, data, tests and framework behaviour. Clarification resolves what the system should do. Reading code cannot settle an unstated business choice. Each informs the other.

Discovery ends with a short change brief, supported by code references and relevant test results. It answers: what behaviour must change, where does that behaviour occur, what must remain compatible, and how will we check the result? There should be no open question that could substantially change the required behaviour or scope.

## 2. Design

A design session turns the change brief into an explicit arrangement of responsibilities. We choose the level of abstraction, identify the operation, and decide which components collaborate to perform it. We define what each promises, which existing contracts must be preserved, and where the new rule belongs.

Abstract does not mean vague. Naming a responsibility is not enough; its contract still defines the accepted inputs and the promised result.

DisC aims for thin orchestrators: components whose main job is to coordinate collaborators. Decisions and calculations belong in components with their own contracts. This gives each rule a place to change without scattering it through the calling flow. If an existing component already owns a responsibility, use it. Drawing a new box is a design decision, not a requirement of DisC.

A full design also defines failures and their effects, not only the successful path.

## 3. Tests

The distinctive mechanism is design → tests → implementation.

For collaboration, tests check the specified calls, arguments, returned values and effects. Where the design fixes call order or forbids extra interactions, the checks enforce that too. For decisions and calculations, tests check the agreed rules through examples and boundaries.

Every enforced design element needs a clear connection to the check that enforces it. Each element should either have a check or be explicitly marked as requiring another form of verification.

Run the new tests before implementing. A new behaviour test should fail for the expected reason. A test that never exercises the feature is not evidence.

## 4. Implementation

AI implements the agreed responsibilities and contracts, using the tests as constraints. It has freedom over details the design leaves open. It must not silently change the collaboration, invent business rules or weaken tests to make its code pass.

If implementation exposes a design mistake, return to the design. Review the correction, then update the design and its derived tests and code together.

## 5. Verification

Passing tests derived from a design tells us about the expectations those tests check. It cannot tell us whether the design omitted a requirement or misunderstood the surrounding application.

Verification asks whether the change delivers the requested behaviour, whether it respects the design, and whether it works in context under real integration and regression checks.

In a local Petclinic experiment, the generated suite passed 138 tests. Two additional web checks still failed, and the AI agent departed from the design-first order. Green tests alone are not sufficient evidence that a change is ready.

An independent check needs an independent basis for its expectations: the requirement, observed application behaviour or an external contract. Asking a second AI whether it agrees is not verification.

## Try It on One Small Change

Start with a behaviour you can describe and verify. Find its entry point, identify the relevant contracts, and write down what must change and what must stay compatible. Review the collaboration and rules, derive tests, and confirm the new behaviour fails for the expected reason. Then implement and verify the result in context.

The [demo project](https://github.com/mossgreen/design-is-code-demo) has diagrams and examples. The [project website](https://designiscode.ai/) has more.

DisC builds on design by contract, test-driven development and *Growing Object-Oriented Software, Guided by Tests* by Steve Freeman and Nat Pryce. AI can help investigate, propose designs, write tests and implement. People remain responsible for the intent and the decisions they accept.

Feedback is welcome through the demo project or on [LinkedIn](https://www.linkedin.com/in/mossgu).
