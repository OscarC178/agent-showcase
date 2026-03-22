# AI Agent Orchestration — Oscar's Showcase

I was spending hours every week doing the same loop manually: research, fact-check, draft, edit, post. So I built a squad of agents to do it instead. What I didn't expect was that the hardest part wouldn't be the agents — it would be designing how a single human stays on top of a parallel system running around the clock.

This repo documents what I built, what broke, and what I learned from both.

---

## The System

The squad runs on a Mac Mini in my homelab. Dwight researches. Sheldon fact-checks. Rory drafts. Peggy orchestrates. Harvey plans. Ross handles engineering. They work in sequence through a pipeline: research → QA → content → humanizer → publish. The humanizer strips 23 known AI writing patterns so output sounds like a person wrote it, not a language model.

The published output so far is a [LinkedIn post about a Padel booking bot](/.openclaw/workspace/intel/content/drafts/linkedin-padel-ai-post.md) — the system generated it, I reviewed it, it went live. One piece published. The pipeline worked end-to-end.

---

## The Technical Spine

The model story is where it gets honest. I started with Gemini Pro 2.5, pivoted due to cost. Moved to MiniMax 2.5, then swapped to 2.1 — because 2.1 had *better tool usage* than 2.5, despite being the lower tier. Benchmarks don't measure whether a model actually reaches for its tools. Tool usage is the task that matters in an agentic system.

MiniMax 2.7 is now unified across everything. Total AI spend: £9/month. That budget constraint forced every architectural decision. I can't afford to be sloppy with context — every inference call has to earn its tokens.

---

## What I Learned the Hard Way

Multi-agent coordination required explicit handoff protocols. The naive approach — agents pass work through conversation — bleeds context and breaks at handoffs. The fix was simple: don't hand off conversation; hand off artifacts. Define what gets produced at each stage. Track state in the coordination layer.

The model that was "worse" outperformed. MiniMax 2.1 beat 2.5 on tool usage, which is the job. I had to discover this empirically. Tool aversion — a model choosing to guess instead of using a tool — is a different problem than hallucination, and you solve it differently.

Browser automation hits a wall on JavaScript-heavy pages. Dropdowns that require clicks, confirmation dialogs mid-flow, slow page loads — the autonomous pipeline breaks. This is a real gap that hasn't been cleanly solved yet.

Web search fabricates facts. Dwight would return green fee numbers that were confident and cited — and completely wrong. The rule: no source URL, no claim. Web search is useful for discovery; it's not a fact database.

---

## The Coordination Layer

The meta insight: the system isn't just "agents do things." It's "I designed how a human interfaces with a squad." Mission Control lets me talk to one agent without spinning up the full orchestration session — cheaper inference for quick questions. Telegram delivery means I can review output on mobile without checking constantly. Linked deliverables let me read at a desk without scrolling chat history. The delivery mechanism matches my context, not the agents'.

Research lives in a separate Telegram thread that's been running for over two months. When I'm on the move, I get push. At my desk, I read the doc. That's the AI PM role — system designer for the interface between multi-agent infrastructure and one human attention span.

---

## More Detail

- [What I Built](/WHAT_I_BUILT.md) — the system, the coordination layer, the inference optimization
- [Challenges](/CHALLENGES.md) — specific failures, root causes, and fixes

## About Me

I'm Oscar. I've been building AI agent workflows for the past few months, treating it as both a proof-of-concept and a genuine productivity system. I'm interested in multi-agent orchestration, making AI output sound human, and the gap between demo and production in AI systems. This repo is part of a portfolio demonstrating that I understand the hard parts.
