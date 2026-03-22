# What I Built

## The Problem

I was spending hours every week doing the same loop: research → fact-check → draft → edit → post. Manually. On my phone, mostly — copying text between apps, losing context, forgetting where I'd saved things.

I wanted a squad of agents to handle it. But here's what nobody tells you: running a multi-agent system as a single human is its own coordination problem. Agents run in parallel. I run on one phone. When something finishes, I need to know without checking constantly. When something breaks, I need to see why. When I want to give a quick instruction, I don't want to spin up a full orchestration session and pay inference costs for a two-line message.

The agents are the workers. But someone has to design how the human interfaces with them. That's the part I actually built.

---

## The Coordination Layer

The system isn't just "agents do things." It's "I designed how I talk to a squad without losing my mind."

**Mission Control** is the hub — a dashboard where I can see what's in flight, what's pending, what's failed. I can talk to one agent directly without triggering the full orchestration. A quick question to Dwight costs a fraction of a full session.

**Telegram** is where output lands on mobile. Research digests, draft content, system alerts — pushed to a separate channel so main chat stays clean. Running for over two months.

**Linked deliverables** are how I review from desktop. A task produces a file — research digest, content draft, QA report — and I read it as a document. Clean. Searchable.

This is the meta layer: designing the interface between a multi-agent system and a single human with one attention span. That's the AI PM role made concrete.

---

## The Inference Problem

The naive approach: run everything through the main session, let the orchestrator handle it all. But inference costs compound fast.

So I built explicit handoff protocols. Agents don't chatter to each other unnecessarily. Information passes at defined checkpoints. The coordination layer mediates — if Dwight finishes research, output goes to a file. Sheldon checks it. Rory picks it up. Nobody's paying inference to be polite.

£9/month total AI budget. That constraint forced every architectural decision. Every message has to earn its tokens.

---

## What It Produces

The system monitors AI and agent news continuously. Dwight researches, Sheldon verifies, Rory drafts, the humanizer strips AI patterns, output goes to LinkedIn or X — on a schedule, without me touching it.

One published piece so far: a LinkedIn post about a Padel booking bot. The content pipeline worked end-to-end.

---

## The Agents

- **Dwight** — Research. Web search, source verification, freshness scoring. Occasionally needs to be reminded to use his tools instead of guessing.
- **Sheldon** — QA. Fact-checks everything before it leaves the system.
- **Rory** — Content. X posts, LinkedIn articles. Generates in my voice, not AI slop.
- **Harvey** — Strategy. Breaks down complex requests into executable plans.
- **Ross** — Engineering. Code reviews, automation, infrastructure.
- **Peggy** — Chief of Staff. Orchestrates everything, delegates, follows up.

---

## What I'd Do With More Budget

If cost weren't a constraint: a lite model for orchestration, an opus model for heavy thinking, Perplexity or Gemini Pro for research. The current setup works — MiniMax 2.7 handles everything at £9/month. But the trade-off would shift.

Constraints forcing good design. The budget is the pressure that made the coordination layer actually good.
