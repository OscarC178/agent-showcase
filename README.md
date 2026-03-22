# AI Agent Orchestration — Oscar's Showcase

I was doing the same loop manually every week: research, fact-check, draft, edit, post. On my phone, mostly. Copying text between apps, losing context, forgetting where I'd saved things.

So I built a squad of agents to handle it. What I didn't expect: the hardest part wasn't the agents. It was designing how one human stays on top of a parallel system running around the clock.

---

## The System

The squad runs on a Mac Mini in my homelab. Dwight researches. Sheldon fact-checks. Rory drafts. Peggy orchestrates. Harvey plans. Ross handles engineering. They work in sequence: research → QA → content → humanizer → publish. The humanizer strips 23 known AI writing patterns so output sounds like a person wrote it.

One published output so far: a [LinkedIn post about a Padel booking bot](/.openclaw/workspace/intel/content/drafts/linkedin-padel-ai-post.md) — the system generated it, I reviewed it, it went live.

---

## The Model Story

I started with Gemini Pro 2.5, pivoted due to cost. Moved to MiniMax 2.5, then swapped to 2.1 — because 2.1 had *better tool usage* than 2.5, despite being the lower tier. Benchmarks don't measure whether a model actually reaches for its tools. Tool usage is the job.

MiniMax 2.7 is now unified across everything. Total AI spend: £9/month. That budget constraint forced every architectural decision. Every inference call has to earn its tokens.

---

## What Broke

**Handoffs.** The naive approach — agents pass work through conversation — bleeds context and breaks constantly. The fix was simple: don't hand off conversation; hand off artifacts. Define what gets produced at each stage. Track state in the coordination layer.

**The "worse" model won.** MiniMax 2.1 beat 2.5 on tool usage. I had to discover this empirically. Tool aversion — a model choosing to guess instead of using a tool — is a different problem than hallucination.

**Browser automation hits a wall.** Pages with clickable dropdowns, confirmation dialogs mid-flow — the autonomous pipeline breaks. Haven't solved this yet.

**Web search makes stuff up.** Dwight would return green fee numbers that were confident and cited — and completely wrong. No source URL, no claim. Web search is useful for discovery; it's not a fact database.

---

## The Coordination Layer

The meta insight: the system isn't just "agents do things." It's "I designed how a human interfaces with a squad."

Mission Control lets me talk to one agent without spinning up the full orchestration session — cheaper inference for quick questions. Telegram delivery means I can review output on mobile without checking constantly. Linked deliverables let me read at a desk without scrolling chat history. The delivery mechanism matches my context, not the agents'.

Research lives in a separate Telegram thread that's been running for over two months. When I'm on the move, I get push. At my desk, I read the doc. That's the AI PM role — system designer for the interface between multi-agent infrastructure and one human attention span.

---

## More Detail

- [What I Built](/WHAT_I_BUILT.md) — the system, the coordination layer, the inference optimization
- [Challenges](/CHALLENGES.md) — specific failures, root causes, and fixes

## About Me

I'm Oscar. I've been building AI agent workflows for the past few months, treating it as both a proof-of-concept and a genuine productivity system. I'm interested in multi-agent orchestration, making AI output sound human, and the gap between demo and production in AI systems. This repo is part of a portfolio demonstrating that I understand the hard parts.
