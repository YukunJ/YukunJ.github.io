---
permalink: /blogs/ai_reflect
title: "Attitudes Toward AI: Reflections at the End of 2026"
excerpt: "A personal reflection on how my relationship with AI has evolved, how it is changing the way engineers work and grow, and what skills will matter in an AI-driven future."
author_profile: false
---

Today is December 20, 2026. Over the course of this year, AI adoption has spread rapidly across industries, significantly reshaping how individual practitioners work—including me. I want to take some time to reflect on my own journey, the attitudes I've developed, and the questions I'm still trying to answer.

First, let me make my position clear: AI is here to stay. It will be part of our lives as engineers going forward, and there is no turning back. We need to adapt and learn to make the best use of it, or risk falling behind. I know that's a blunt way to put it.

## My Journey: From Tool to Teammate

My own journey with AI began in late 2024, during my second year of working full-time. At the time, the company had just introduced an internal web-based version of ChatGPT. Essentially, you could type in a technical question and get an answer, but there was no meaningful integration with our day-to-day workflow yet. I remember having to copy and paste sanitized code snippets into the chat window just to give the model enough context.

By late 2025 and early 2026, things had changed dramatically with Claude Code and the emergence of more capable agentic workflows.

Initially, I was reluctant to embrace AI. I had little trust in its capabilities, along with an unexamined sense of confidence that there must be aspects of engineering—shaped by my own experience—that AI simply could not replicate. But my attitude gradually changed through four phases:

**Phase 1 — AI as a code reviewer**

Even when Claude became capable of reading through our entire trading system codebase and had sufficient context, I still designed and wrote all the code myself. I mainly used Claude for code reviews before submitting my changes for human review.

**Phase 2 — AI as a task executor**

I started offloading one-off, low-risk tasks, such as data analysis or debugging a failed post-processing job, to Claude. I was generally impressed by its capabilities.

**Phase 3 — AI as a thought partner**

I began discussing design decisions with Claude whenever I had to make them. I would listen to its suggestions, weigh the pros and cons, and use the discussion to refine my own thinking. At this stage, I started treating Claude more like a capable coworker.

**Phase 4 — AI as an implementation partner**

This is where I am today. I give Claude a description of the project at hand, along with a few key design considerations and constraints. I then review and validate its proposed design. Once I'm satisfied, I ask Claude to come up with a step-by-step execution plan.

I let Claude handle most of the scaffolding and test files, while still writing the critical components myself.

Admittedly, I may already be the bottleneck preventing AI from reaching its full potential. I still hold on to a significant portion of the implementation work rather than fully delegating it.

## What I've Observed: AI and the Growth of Engineers

A few observations have stood out to me over the past year.

**1. AI dramatically accelerates junior engineers' onboarding.**

I've been mentoring new graduates and assigning onboarding tasks this year. Some of these tasks, despite their seemingly simple nature, would have taken me at least a week to complete back when I first joined in 2023, simply because of all the cross-module dependencies and system complexity involved.

Now, new graduates can often finish similar tasks within just a day or two with AI assistance.

**2. However, junior engineers' growth seems to plateau earlier.**

This is more of an impression based on my own observations than a definitive conclusion.

In the past, it might have taken a junior engineer a year to reach an 8 out of 10 in terms of understanding the system. Today, a new hire might reach a 6 out of 10 within just a month, but their understanding seems to plateau there or improve much more slowly afterward.

Perhaps there is no silver bullet for developing deep engineering expertise. AI can help people acquire information and complete tasks much faster, but building intuition, understanding trade-offs, and developing the ability to solve unfamiliar problems independently still require sustained effort and experience.

## My Own Bottlenecks: Control, Trust, and Delegation

**1. My obsession with control.**

As I described in Phase 4, I still have a strong desire to write the critical components myself. This may be holding back how much I can delegate to AI.

I need to overcome this tendency, or find other ways to establish the psychological sense of control and security that I currently get from writing the code myself.

This becomes even more pronounced when working with a relatively new codebase or system, where I have less prior context and therefore less confidence in, and trust toward, whatever Claude proposes.

Perhaps the real challenge is not simply learning to delegate more, but learning how to trust a process that allows AI to execute work without requiring me to personally control every implementation detail.

**2. Learning to manage projects at a larger scale with AI.**

I also need to figure out how to use AI to manage projects with a much broader scope.

In other words, how do I leverage AI to become a more effective technical leader, rather than continuing to fight through every problem on my own?

So far, most of my AI usage has focused on individual engineering tasks and implementation. I want to explore how agentic workflows can help with project decomposition, coordination, progress tracking, and technical decision-making across an entire project.

## Looking Ahead: What Makes an Engineer Valuable?

This brings me to the ultimate question I want to explore next year.

Suppose I had unlimited resources and access to 100 AI agents. What would be the most valuable contribution I could make as a human engineer to make those agents as productive as possible?

What abilities should I develop that would allow me to effectively direct, coordinate, and leverage such a large pool of AI agents?

I suspect the answer will have less to do with writing code and more to do with things like identifying the right problems, setting priorities, making sound architectural decisions, evaluating outcomes, and taking ownership of the final result. But I don't yet have a complete answer.

This is something I want to figure out and deliberately develop in the coming year. I believe the ability to effectively leverage AI agents will become an increasingly important differentiator for engineers in the years ahead.

---

**Disclaimer:** I initially wrote this article entirely on my own, without any AI assistance (with plenty of grammatical errors and typos, of course). I then asked ChatGPT to correct the errors and polish the wording.