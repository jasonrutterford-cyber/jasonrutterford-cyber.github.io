---
title: "Do you have a vision for how your AI tools deliver better business outcomes?"
subtitle: "Most large organisations have the pieces. Few have drawn how they fit together for the person doing the job."
date: 2026-12-15
cover: /assets/img/posts/a-vision-for-your-ai-tools/cover.png
image: /assets/img/posts/a-vision-for-your-ai-tools/cover.png
cover_alt: "A person at a whiteboard with five empty boxes, drawing the first line between two of them."
description: "Most large organisations have a data layer, AI tools, a design system and some governance. Few have drawn how they work together for the person doing the job. The five pieces, the three routes AI arrives by, why context has to travel, and the one question to ask."
tags: [AI, Leadership, Experience architecture, Strategy]
---

I've noticed that most large organisations now have the fundamentals in place. There's a data layer, often with curated data packages. There are AI tools, usually several. There's a design system. There's some form of AI governance. Individually, each of these is a sensible investment.

<!--more-->

What I rarely see is a picture of how they work together to get someone's job done. Not an architecture diagram, which shows how the systems connect to each other. A picture of how a person, doing a real job, moves through all of it: where the data comes from, which tool they're in, what it knows about them, what it hands over and to whom.

Without that picture, it's hard to say whether the money is going to the right places. You can say each piece is working. You can't say the whole thing is.

## The five pieces

When I draw it out, there are five parts to the environment AI needs around it.

**1. Data, curated around the jobs people do.** The data layer usually exists, and it's usually organised around where the data came from: the finance system's tables, the HR system's tables, the operations system's tables. A person approving a purchase needs the supplier, the contract terms, the budget line and the delivery status, which live in four systems. If the data is packaged by source, the AI has to go and assemble that every time, and it will get it wrong some of the time. If it's packaged around the job, the AI gets what it needs in one place and so does the person.

**2. The AI tools themselves.** The models, the assistants, the agents, whichever you've bought or built. It's also the least differentiating. Everyone has access to the same models. What differs is what you've taught them and what you've connected them to.

**3. A strategy for how those tools work together.** One view of the experience across all of them. Which assistant a person starts in. What happens when a question is better answered somewhere else. Whether they're handed across or left to work it out. Most organisations have a strategy per tool. Few have one for the set.

**4. A design system that works inside AI.** Most design systems were built for screens: buttons, forms, tables, the spacing between them. Generated and conversational experiences need their own rules. How does the AI show its confidence? What does "I'm not sure, ask a person" look like, and is it the same in every tool? Without this, every AI feature looks and behaves differently, and people stop trusting the ones that look unfamiliar.

**5. Governance for the experience.** Not just the governance of the model, which legal and security will insist on. The governance of the experience: principles for designing with AI, how you measure whether it's working for the person and the business, and a view on which kind of experience fits which kind of task. Some jobs want a conversation. Some want the AI to run in the background and tell you when it's done. Some want it inside the tool you already use. Those are different experiences with different costs and failure modes, and somebody has to choose, job by job, rather than inherit the choice from whichever vendor got there first.

Most organisations have something in each of those five boxes. The gap is between the boxes.

![The environment AI needs, as four layers: the person and the job on top; where they meet it, as one experience across every tool; the three routes the tools arrive by; and data packaged around the job underneath. Governance of the experience runs down the left; context travels through all four layers on the right.](/assets/img/posts/a-vision-for-your-ai-tools/ai-environment-layers.png)

## Three routes, usually all at once

In practice, AI arrives in a large organisation by three routes, and most are taking all three at the same time.

- **Buying the general assistants.** Copilot, ChatGPT, Claude. Licensed widely, used for everything and nothing in particular, sitting in the tool where people now spend most of their day. Powerful, general, and unaware of your processes until someone teaches them.
- **Building your own.** Agentic experiences inside your own applications, built by your teams or a partner, tied to your data and your processes. Specific, expensive, and only as good as the understanding of the job that went into them.
- **Buying platforms that already have AI in them.** Workday, ServiceNow, Salesforce and the rest, each shipping its own assistant, its own agents, its own idea of how the conversation should go. Good at their own domain, blind to everything outside it.

Each route makes sense on its own, and each will be defended by the people who chose it. The challenge is that a person doing one job now meets all three. The HR platform's assistant answers one question, the general assistant another, and something you built answers a third, and none of them know about each other. Nobody designed that. It happened one purchase at a time.

![A person at a desk with three speech bubbles coming at them from three directions: a chat bubble, a gear, and a building.](/assets/img/posts/a-vision-for-your-ai-tools/three-assistants.png)

## Context has to travel

There's a problem underneath the three routes that is easy to miss: how does context pass between them?

A person explains their situation to one assistant. They move to the next tool, and it knows nothing. The platform's agent has their record but not what they just asked. Something you built has the process but not the conversation. Every handover drops what the last tool knew, and the person carries it across themselves, again.

Context isn't a feature of one tool. It's a principle for the whole environment: who the person is, what they're trying to do, what's already been said and decided, and where they are in the process has to be understood everywhere the work happens. If it isn't, each tool is clever on its own and the experience as a whole is forgetful. That is the part no vendor will solve for you, because it sits between them.

## The two gaps I see most often

**The first is where you start.** A lot of organisations start from what the tools they already have can do, and work forwards. The alternative is to start from the jobs to be done and what the future process should look like, and work back to the data each job needs and the tool that best serves it. If you start from the tools, the data never gets curated against the jobs, the experience model gets chosen by default, and the AI ends up answering questions nobody was asking.

**The second is buying tools one at a time.** Each one is justified on its own, by its own business case, to its own sponsor. Nobody is deciding how the front ends fit together for the person using them, or whether the tool chosen is even the right model of experience for the task. A capable tool in the wrong place doesn't add much. It isn't the tool that's wrong. It's that nobody chose where it should live.

## A made-up example

Take an airline's crew scheduling team. Not a real one; the pattern is what matters.

They have a general assistant on every desktop, licensed last year. The rostering platform has just shipped its own AI agent. And an internal team has built an agent that answers crew queries about their rosters, because that was the loudest complaint.

A scheduler gets a disruption: a crew member calls in sick. They ask the rostering agent for replacements. It gives three names. They switch to the general assistant to draft the messages, and have to re-explain the situation. The crew query agent, meanwhile, is telling the replacement crew member their roster hasn't changed, because it reads from a different place. Three AI tools, all working, and the scheduler is doing the joining up by hand, in a hurry, at five in the morning.

Now the same scene with the picture drawn first. The job is "cover a disruption". The data it needs is packaged around that job: crew availability, qualifications, rest rules, contact details, in one place. The experience model is chosen: the AI runs in the background, finds the options, drafts the messages, and brings the scheduler one decision in the tool they're already in. Context travels: when the scheduler approves, every assistant that crew member might ask already knows. The design system makes the approval look the same as every other AI decision they make. The governance says this is a background job with a human decision point, measured by time to cover and errors per hundred disruptions.

Same tools. Same money, roughly. Different outcome, because somebody drew how the pieces fit before anyone was asked to use them.

## What the picture gives you

One page that shows the jobs people do, the data each job needs, the tools that serve them, how those tools present themselves to the person, how context moves between them, and the rules and measures around all of it.

![Two people at a table looking down at a one-page picture of five connected pieces.](/assets/img/posts/a-vision-for-your-ai-tools/one-page-picture.png)

It isn't complicated to draw. Pick three jobs that matter and trace each one across the five pieces. Where the line is unbroken, you've invested well. Where it breaks, you've found where the next pound goes, and it's rarely another tool.

It is uncomfortable, because it shows where the investments don't connect. That discomfort is the point; it's cheaper on paper than in production.

## The question to ask

Are we investing in AI in the right places?

If your team can't answer that from a single picture, the picture is the next piece of work. Not another tool.
