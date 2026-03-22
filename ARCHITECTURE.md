# System Architecture

## Overview

The system is built on **OpenClaw** — an open-source AI agent framework — extended with a custom multi-agent squad, skill system, and orchestration layer. It runs on a single Mac Mini (my homelab), managed by two LaunchAgent plists and a cron-based health checker.

---

## Process Architecture

```
┌─────────────────────────────────────────────────────────┐
│                    LAUNCHD                               │
│         (macOS service manager — keeps processes alive) │
└────────────────────┬───────────────────────────────────┘
                     │
        ┌────────────┴────────────┐
        │                         │
┌───────▼────────┐       ┌────────▼────────┐
│  openclaw      │       │  Mission Control │
│  Gateway       │       │  (Next.js)       │
│  (port 18765)  │       │  (port 4000)     │
└────────┬───────┘       └────────┬─────────┘
         │                         │
         │   ┌─────────────────────┘
         │   │    WebSocket (WS)
         │   │
┌────────▼───▼─────────────────────────────┐
│         MISSION CONTROL                   │
│  Task queue, agent state, activity log    │
│  Telegram routing, cron scheduling        │
└───────────────────────────────────────────┘
         │
         ├──────────────────────────────┐
         │                              │
┌────────▼────────┐           ┌─────────▼────────┐
│   PEGGY          │           │   SPECIALIST      │
│   Chief of Staff │──────────▶│   AGENTS          │
│                  │           │   Dwight          │
│  - Orchestrates  │           │   Sheldon         │
│  - Delegates     │           │   Rory            │
│  - Reviews       │           │   Harvey          │
│  - Escalates     │           │   Ross            │
└──────────────────┘           └──────────────────┘
```

---

## Mission Control

Mission Control (MC) is the orchestration layer. It's a Next.js app that provides:

- **Task queue** — Work is assigned as tasks with status, assignee, and deadline
- **Activity log** — Every agent action is recorded with a timestamp
- **Agent routing** — Telegram messages route to the right agent based on context
- **Deliverable tracking** — Output files are attached to tasks for traceability
- **Workspace isolation** — Each agent has its own workspace directory

### MC API Endpoints Used

```
GET    /api/tasks              — List all tasks (filtered by agent, workspace)
POST   /api/tasks              — Create a new task
PATCH  /api/tasks/{id}         — Update task status
POST   /api/tasks/{id}/deliverables — Attach output file to task
GET    /api/tasks/{id}/activities — Check for comments, feedback, handoffs
POST   /api/tasks/{id}/activities/{aid}/responses — Agent responds to feedback
```

---

## Gateway vs Mission Control

These are **two separate processes** and both must be running:

| | Gateway | Mission Control |
|-|---------|----------------|
| **What it does** | Routes AI agent sessions, manages WebSocket connections | Task queue, agent orchestration, Telegram routing |
| **Port** | 18765 (internal) | 4000 |
| **Managed by** | `ai.openclaw.gateway.plist` | `ai.openclaw.mission-control.plist` |
| **Restart command** | `openclaw gateway restart` | `launchctl load ~/Library/LaunchAgents/ai.openclaw.mission-control.plist` |

**Critical insight:** Restarting the gateway does NOT restart MC. They are independent. Both need their own LaunchAgent.

---

## Data Flow

### Research Pipeline (automated, cron-triggered)

```
[HollyAI Cron @ 9am / 48h]
    ↓
[Dwight — Research Agent]
    ↓ writes intel/data/YYYY-MM-DD.json
    ↓
[Sheldon — QA Agent]
    ↓ writes intel/qa-reports/qa-report-YYYY-MM-DD.md
    ↓ (if pass)
[Rory — Content Agent]
    ↓ writes intel/content/drafts/x-post-YYYY-MM-DD.md
    ↓
[Humanizer + Voice Filter]
    ↓
[Research Digest Bot]
    ↓ sends to Telegram channel
```

### Ad-hoc Request Flow

```
[Oscar via Telegram]
    ↓
[Peggy — Chief of Staff]
    ├▶ [Harvey — Planner] if complex/multi-step
    │       ↓ writes plans/{task}/plan.md
    │       ↓ Peggy reviews → Oscar approves
    │
    ├▶ [Dwight] if research
    ├▶ [Rory] if content
    ├▶ [Ross] if engineering
    └▶ [Monica] if nutrition/fitness
```

---

## Workspaces

Two workspaces isolate concerns:

| Workspace | Agents | Purpose |
|-----------|--------|---------|
| `marketing-self-promotion` | Dwight, Rory, Sheldon | Content creation, research |
| `default` | Ross, Monica, Harvey, Peggy | Infrastructure, planning, nutrition |

---

## File Structure

```
~/.openclaw/workspace/
├── AGENTS.md              # Squad structure, delegation rules, chains
├── SOUL.md                # Peggy's personality and operating rules
├── TOOLS.md               # Integration notes (Gmail, Calendar, browser)
├── MEMORY.md              # Long-term curated memory
├── memory/
│   ├── YYYY-MM-DD.md      # Daily session logs
│   ├── active-tasks.md    # Crash recovery — what's in progress
│   └── lessons.md         # Mistakes and corrections
├── intel/
│   ├── data/              # Dwight's research outputs (JSON)
│   ├── qa-reports/        # Sheldon's verification reports
│   └── content/drafts/    # Rory's draft content
├── skills/
│   ├── humanizer/         # Strip AI writing patterns
│   ├── fact-checker/      # Source verification
│   ├── research-synthesizer/
│   ├── self-improving-agent/
│   └── ...
├── plans/                 # Harvey's execution plans
├── .learnings/
│   ├── ERRORS.md
│   ├── LEARNINGS.md
│   ├── FEATURE_REQUESTS.md
│   └── sessions/         # Per-session structured logs
└── scripts/
    └── research_digest_watcher.py
```

---

## Reliability Architecture

```
[Cron — every 5 minutes]
    ↓
[Health check script]
    ├─ Ping Gateway (port 18765)
    └─ Ping MC (port 4000)
            │
            ├─ [Gateway down] → launchctl restart gateway plist + Telegram alert
            └─ [MC down] → launchctl restart MC plist + Telegram alert
```
