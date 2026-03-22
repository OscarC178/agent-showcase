# What I Built

## The Problem

I was spending hours every week doing the same loop: research → fact-check → draft → edit → post. Manually. On my phone, mostly, which meant a lot of copying text between apps, losing context, and forgetting where I'd saved things.

I wanted a squad of agents to handle it. But here's what nobody tells you: running a multi-agent system as a single human is its own coordination problem. Agents run in parallel. I run on one phone. When something finishes, I need to know — without having to check constantly. When something breaks, I need to see why. When I want to give an agent a quick instruction, I don't want to spin up a full orchestration session and pay inference costs for a two-line message.

The agents are the workers. But someone has to design how the human interfaces with them. That's the part I actually built.

---

## The Coordination Layer

The system isn't just "agents do things." It's "I designed how I talk to a squad without losing my mind."

**Mission Control** is the hub — a dashboard where I can see what's in flight, what's pending, what's failed. I can talk to one agent directly without triggering the full orchestration. That's the inference optimization: a quick question to Dwight costs me a fraction of a full session because I'm not spinning up the whole chain.

**Telegram** is where output lands on mobile. Research digests, draft content, system alerts — pushed to a separate channel so my main chat stays clean. I've had this running for over two months in a research thread. At my desk, I click linked deliverables. On the move, I get Telegram push. The delivery mechanism matches my context, not the agents'.

**Linked deliverables** are how I review from desktop. Rather than scrolling through chat history, a task produces a file — a research digest, a content draft, a QA report — and I read it as a document. Clean. Searchable. No context bleed between topics.

This is the meta layer: I'm not just running agents, I'm designing the interface between a multi-agent system and a single human with one attention span. That's the AI PM role made concrete.

---

## The Inference Problem

The naive approach would be: run everything through the main session, let the orchestrator handle it all. But inference costs compound. A squad that talks to each other excessively burns through context and money fast.

So I built explicit handoff protocols. Agents don't chatter to each other unnecessarily. Information is passed at defined checkpoints. The coordination layer mediates — if Dwight finishes research, the output goes to a file, not a conversation. Sheldon checks it. Rory picks it up. Nobody's paying inference to be polite.

This constraint — £9/month total AI budget — forced every architectural decision. I can't afford to be sloppy with context. Every message has to earn its tokens.

---

## What It Produces

The system monitors AI and agent news continuously. Dwight researches, Sheldon verifies, Rory drafts, the humanizer strips AI patterns, and output goes to LinkedIn or X — all on a schedule, without me touching it.

I've published one piece so far: a LinkedIn post about a Padel booking bot I built in an hour. The content pipeline worked end-to-end on that one. More outputs are in the works.

The research thread has been running for over two months — a separate Telegram channel that keeps main chat clean and gives me full visibility on everything the system is reading and producing.

---

## The Agents

- **Dwight** — Research. Web search, source verification, freshness scoring. Occasionally needs to be reminded to use his tools instead of guessing.
- **Sheldon** — QA. Fact-checks everything before it leaves the system. A claim without a source gets killed at the gate.
- **Rory** — Content. X posts, LinkedIn articles. Generates in my voice, not AI slop.
- **Harvey** — Strategy. Breaks down complex requests into executable plans.
- **Ross** — Engineering. Code reviews, automation, infrastructure.
- **Peggy** — Chief of Staff. Orchestrates everything, delegates, follows up.

---

## What I'd Do With More Budget

If cost weren't a constraint: a lite model for orchestration, an opus model for heavy thinking, and Perplexity or Gemini Pro for research. The current setup works — MiniMax 2.7 handles everything at £9/month — but the trade-off would shift.

That's a recurring theme: constraints forcing good design. The budget is the design pressure that made the coordination layer actually good instead of just conceptually sound.
