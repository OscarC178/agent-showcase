# AI Agent Orchestration Showcase

*A working multi-agent system that researches, validates, and publishes content — entirely autonomously.*

---

## The Problem This Solves

I was spending hours every week doing the same research → fact-check → draft → edit → post loop manually. So I built a squad of specialized agents that do it for me, around the clock.

This repo documents the architecture, pipelines, and patterns that make it work. Not a demo or a toy — a system that runs in production, handles failures gracefully, and gets better over time.

---

## What It Does

The system monitors AI/agent news continuously, fact-checks everything before it goes public, generates content in my voice (not AI slop), and publishes to LinkedIn and X — all without me touching it.

When something breaks, it alerts. When it makes a mistake, it logs it and doesn't repeat it. When it succeeds, it records why.

---

## Architecture Overview

```
┌─────────────────────────────────────────────────────────┐
│                    MISSION CONTROL                       │
│              (Task Queue + Agent Orchestration)          │
└──────────┬──────────────┬──────────────┬──────────────┘
           │              │              │
    ┌──────▼──────┐ ┌─────▼─────┐ ┌─────▼─────┐
    │  DWIGHT     │ │  SHELDON  │ │   RORY    │
    │  Research   │ │   QA /    │ │  Content  │
    │  Intelligence│ │ Fact-check│ │  Creation │
    └──────┬──────┘ └─────┬─────┘ └─────┬─────┘
           │              │              │
           └──────────────┴──────────────┘
                          │
                    ┌─────▼─────┐
                    │  HUMANIZER│
                    │  + VOICE  │
                    └───────────┘
                          │
                    [LinkedIn / X]
```

---

## The Agents

| Agent | Role | Specialty |
|-------|------|-----------|
| **Dwight** | Research | Web search, source verification, freshness scoring |
| **Sheldon** | QA | Fact-check everything before it leaves the system |
| **Rory** | Content | X posts, LinkedIn articles, cross-pollination |
| **Harvey** | Strategy | Breaks down complex requests into executable plans |
| **Ross** | Engineering | Code reviews, automation, infrastructure |
| **Peggy** | Chief of Staff | Orchestrates everything, delegates, follows up |

---

## Key Patterns

### 1. The Validation Loop

No content goes public without passing through Sheldon first. Dwight's research feeds into Sheldon, Sheldon's verified output feeds into Rory. A claim without a source is killed at the gate.

```
Dwight → [Raw Intel] → Sheldon → [Verified Claims] → Rory
                ↓
         [Unverified claims dropped]
```

### 2. The Humanizer (post-processing)

Before any content posts, it runs through a humanizer that strips 23 known AI writing patterns: em-dash overuse, rule of three, "delve into," promotional language, vague attributions, and more. The result sounds like a person wrote it, not a language model.

### 3. The Autoresearch Loop

The system ran 30 rounds of self-improvement on its own code. Each round: generate a change → test it → log the result → commit if better. No human in the loop after round 0. The loop has a kill switch and tracks token burn.

### 4. Skill System

Agents load specialized skill files on demand. Skills are versioned, have clear scope, and are activated by context (not hardcoded). When a skill improves, the new version propagates to all agents automatically.

### 5. Memory & Continuity

Daily memory files log what happened. Long-term memory holds curated learnings. After every session, a structured log captures: what was attempted, what failed, what worked. The system wakes up each day knowing where it left off.

### 6. Reliability Patterns

Two independent LaunchAgent plists manage the gateway and Mission Control — separate processes, separate restarts. A health check cron pings both every 5 minutes. If either goes down, it alerts and restarts automatically.

---

## Pipelines

### Research → Content Pipeline

```
1. Cron trigger (Dwight, every 48h)
   ↓
2. Dwight researches → intel/data/YYYY-MM-DD.json
   ↓
3. Sheldon QA → intel/qa-reports/qa-report-YYYY-MM-DD.md
   ↓ (pass only)
4. Rory drafts X post + cross-pollination
   ↓
5. Humanizer cleans output
   ↓
6. Research digest sent to Telegram channel
```

### Content Creation Pipeline (per piece)

```
Rory drafts → Sheldon verifies claims → Humanizer strips AI patterns
    ↓
Voice filter applied (Oscar's tone: direct, no fluff, opinionated)
    ↓
QA check: Does it sound like a human? Does it have a take?
    ↓
[If no → back to Rory for revision]
    ↓
Post to LinkedIn / X
```

---

## Self-Improvement in Practice

Errors don't just get fixed — they get categorized and traced back to root causes.

| Error Type | Where Logged | What Happens |
|------------|-------------|--------------|
| Command fails | `.learnings/ERRORS.md` | Ross reviews, files fix |
| User correction | `.learnings/LEARNINGS.md` | Peggy updates relevant agent SOUL |
| Missing capability | `.learnings/FEATURE_REQUESTS.md` | Harvey plans addition |
| Better approach found | `.learnings/LEARNINGS.md` | Promoted to AGENTS.md or SKILL.md |

Patterns that repeat 3+ times get promoted to persistent memory. The system learns.

---

## Example Output

See `artifacts/research-digest.md` for a recent research digest — the actual output from the pipeline, showing how raw findings are structured, sourced, and formatted for publication.

---

## What I'd Build Next

1. **Film-to-Marketing pipeline** — Extract clips from AI-generated film, auto-cut social cuts, publish. (Architecture designed, awaiting footage decision.)
2. **Obsidian integration** — Push daily intel into a personal knowledge base for long-term research memory.
3. **Client onboarding workflow** — Notion → intake form → DocuSign → finance notification. Full automation for a small agency.

---

## About Me

I'm Oscar. I've been building AI agent workflows for the past few months, treating it as both a proof-of-concept for potential employers and a genuine productivity system for myself.

I'm particularly interested in:
- Multi-agent orchestration and the coordination problems that come with it
- Making AI output actually sound human
- Reliability engineering — making agents that don't just work, but keep working
- The gap between "demo" and "production" in AI systems

This repo is part of a portfolio demonstrating that I understand the hard parts.

---

*Built with [OpenClaw](https://github.com/openclaw/openclaw) — an open-source AI agent framework.*
