---
description: "Some work you can plan ahead, and some you cannot. A tool can help you do the work, or do it for you. These two dimensions make a matrix of four patterns, each with its tools before AI and with AI. The matrix then shows what a SaaS business could do."
title: "An AI Adoption Matrix"
tags:
- ai
- llm
- agents
- saas

search: true
toc: true
toc_label: My Table of Contents
toc_icon: cog
classes: wide
---

Some work you can plan ahead, and some you cannot. A tool can help you do the work, or do it for you. These two dimensions make a matrix of four patterns. This post goes through the tools for each pattern, before AI and with AI, and then shows what a SaaS business could do.

## 1. The two dimensions

When do you know what to do? Who does the work?

### 1.1 Plan and do, or go and see

In *plan and do* work, you know what to do before you start. The work can be written down as a plan and then carried out. Running payroll is plan-and-do work.

In *go and see* work, you find out what to do as you go. Each move depends on what the last one found, so no plan can be written. Debugging is go-and-see work.

### 1.2 Augment or automate

A tool *augments* when it helps you do the work, better and faster. A spreadsheet augments its user.

A tool *automates* when it does the work for you, so that you can do something more important. A payroll system automates the pay run.

### 1.3 The four patterns

A *pattern* is one kind of work with one kind of help. Two kinds of each give four patterns, and together they form the matrix.

The patterns do not depend on technology. Technology decides what the tools for each pattern can do.

## 2. Before AI

By AI I mean language models. Before them, a tool could only do what someone had prepared for it. A programmer wrote the code. A robotic process automation (RPA) robot followed screen actions that someone had defined. A chatbot matched your message to a list of intents, and gave a fallback reply when nothing matched.

You can only prepare what you can plan. So these tools automated plan-and-do work, and almost nothing else.

| | Augment (helps you do it) | Automate (does it for you) |
| --- | --- | --- |
| **Plan and do** | Business applications, sold today mostly as software as a service (SaaS) | Scripts, IFTTT rules, RPA robots |
| **Go and see** | Search engines, debuggers | Almost none. The work went to another person. |

A business application holds the plan: the fields, their order, the checks. You do the parts that could not be prepared, such as reading a letter.

Scripts, rules and robots run a plan on their own. IFTTT, launched in 2011, is named after its rule: "if this, then that". You write the rule once, and after that an event starts each run.

A search engine or a debugger helps with go-and-see work. It makes each move faster, but you decide the next one.

Almost nothing could do go-and-see work for you. A chess program could, but only inside rules that someone had written out in full. Everyday work such as debugging has no such rules, so it went to another person.

## 3. With AI

A language model does not need everything prepared. It can read and write ordinary language, such as a letter. And it can decide what to do next from what it has just found.

| | Augment (helps you do it) | Automate (does it for you) |
| --- | --- | --- |
| **Plan and do** | An assistant inside the application: the model fills in the form, and you approve it | An AI workflow: a fixed pipeline where models do part of the work |
| **Go and see** | An interactive agent, such as a coding agent: it explores, and you steer | An autonomous agent: you give it a goal and limits, and it returns the result |

A *workflow* is a plan that a tool carries out. The idea is far older than AI: a script is a workflow, and so is an RPA robot. An *agent* decides its next move as it goes. Anthropic draws [the same line](https://www.anthropic.com/engineering/building-effective-agents) for language models.

So the tools change in every pattern.

Where you do the work, the tool now does more of it. In a business application, the model reads the letter and fills in the form, and you approve. A coding agent explores the code while you steer.

Where a plan runs on its own, it can now cover more work. An IFTTT rule could only start from an event that software could detect, and end in an action that software could perform. With a model in the rule, the event can be a letter that must be read, and the action a reply that must be written.

A *software factory* is a workflow of this kind. It is a fixed pipeline, with agents inside its stages, that turns a specification into tested code.

And a tool can now do everyday go-and-see work for you. An agent takes a goal and limits, works through a problem that nobody planned, and returns the result.

## 4. The work decides the pattern

The answers to the two questions decide the pattern, and the pattern decides the tool.

### 4.1 Work that can be planned

If you can plan the work, plan it and use a workflow. You can test a plan before it runs. An agent costs more, and its results vary more. Keep agents for work that cannot be planned.

### 4.2 Work that needs a person

Some work needs a person. Only you hold the information, or no automatic check can replace your judgement, or only you have the authority to approve. A tool can help with this work, but it cannot do it for you.

All other work can be automated. Be careful with judgement: when nobody looks at each case, only an automatic check will catch a mistake.

## 5. What the matrix says to a SaaS business

A SaaS business can use the matrix for its own development and for its product.

| | Augment (helps you do it) | Automate (does it for you) |
| --- | --- | --- |
| **Development** | Developers work with coding agents | A software factory turns a specification into tested code |
| **Product** | An assistant helps clients use the platform | The platform finishes the work when an event occurs |

The order is the same for both. Augment first, so that a person catches the mistakes. Count how often they change what the tool produced. When they rarely do, and a check can take their place, automate. How long this takes depends on your own error rates, and only measuring will tell you.

### 5.1 Development

A coding agent augments a developer. The agent explores, and the developer steers. For go-and-see work such as debugging, that is the right pattern.

But much of development repeats. Code is written, tested and reviewed in the same order every time. That order can be written down as a pipeline. Once tests can replace the developer's review, a change can pass through the pipeline without a developer. That is a software factory.

### 5.2 Product

A SaaS product is a coded process with screens, where clients do what the code cannot. A model can now do much of that. So the product can both augment and automate.

To augment, put an assistant inside the platform. It answers questions and fills in forms, and the client approves. This suits work that still needs the client.

To automate, let the platform do the rest of the work itself, started by an event. IFTTT did this: if this happens, then do that. A document arrives or a payment fails, and the work is done before the client would have started.

## 6. Conclusion

The four patterns do not depend on AI. AI changes what the tools in each pattern can do, most of all in go-and-see work. The questions stay the same. Can the work be planned? Does it need a person?
