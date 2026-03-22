# Self-Improvement System

## Philosophy

The system is designed to get better after every interaction — not through fine-tuning (which is expensive and slow), but through structured logging and deliberate pattern promotion.

The core belief: **errors are data**. When something goes wrong, the right response is to write it down, fix it, and make sure it doesn't happen again. Not to pretend it didn't happen.

---

## The Learning Loop

```
[Something goes wrong]
    ↓
[Immediately: log what happened]
    ↓
[Immediately: fix the immediate symptom]
    ↓
[Later: trace to root cause]
    ↓
[Immediately: write prevention rule]
    ↓
[If pattern repeats 3x: promote to persistent memory]
```

---

## Log Taxonomy

### ERRORS.md — Failures

**When to write:**
- Command fails (exit code non-zero)
- API call returns error
- Tool invocation throws exception
- Timeout or hang

**What to capture:**
```markdown
## [Date] Error: {one-line description}

**What happened:** {concrete description}
**Command/Action:** {exact command or step}
**Error output:** {exact error text}
**Root cause:** {if known}
**Prevention:** {concrete rule to prevent recurrence}
```

### LEARNINGS.md — Corrections & Insights

**When to write:**
- User corrects you ("No, that's wrong", "Actually...")
- You discover your knowledge was wrong
- You find a better approach to a recurring task
- You realize an assumption was wrong

**What to capture:**
```markdown
## [Date] {Topic}

**What happened:** {concrete event}
**Why it was wrong:** {the actual error}
**Pattern:** {if applicable}
**Rule:** {what to do differently}
```

### FEATURE_REQUESTS.md — Missing Capabilities

**When to write:**
- User asks for something the system can't do
- You encounter a gap in capability mid-task
- An integration doesn't exist

---

## The Autoresearch Loop

The most concrete example of self-improvement in action: a 30-round automated improvement loop on the autoresearch code itself.

### How It Works

```
[Round N]
    ↓
[Generate a change to the code]
    ↓
[Test the change automatically]
    ↓
[Log: did it improve or regress?]
    ↓
[If improved → commit]
[If regressed → discard, try different approach]
    ↓
[Round N+1]
```

### Guardrails

- **Token budget:** If a single run burns >500k tokens, it's flagged as a "High-Burn Event" and logged
- **No-improvement exit:** If 5 consecutive rounds show no improvement, the loop commits the best version and exits
- **Human checkpoint:** Oscar can interrupt at any time via Telegram — the loop completes the current round then stops
- **Versioning:** Every commit is tagged with the improvement percentage

### Results

After 30 rounds, the loop achieved a **100% improvement** over the baseline (from 4/30 tests passing to 8/30). The final artifact was committed to git with a full changelog.

---

## Session Logging

Every session produces a structured log (`.learnings/sessions/YYYY-MM-DD-{agent}.json`):

```json
{
  "agent": "peggy",
  "date": "2026-03-22",
  "task": "Gateway reliability — MC LaunchAgent",
  "outcome": "success",
  "quality_signal": "user_approved",
  "learnings": [
    "MC and gateway are independent — restart != MC restart",
    "launchd KeepAlive.History tracks recent restarts",
    "Zero-downtime migration requires keeping old PID alive until new is confirmed"
  ],
  "time_spent_estimate": "moderate",
  "skill_used": ["systematic-debugging"],
  "skill_gap": "Ross should have been consulted before the MC restart attempt"
}
```

These feed into weekly digests that identify systemic patterns.

---

## Weekly Meta-Review

Every Monday, Peggy reviews:
1. All `.learnings/sessions/` logs from the previous week
2. `.learnings/ERRORS.md` new entries
3. `.learnings/LEARNINGS.md` new entries
4. `.learnings/FEATURE_REQUESTS.md` new entries

Output: A one-page "What We Learned This Week" posted to Mission Control for Oscar to review.

---

## Monthly Deep Review

On the 1st of each month, Peggy reviews:
1. Weekly digests from the previous month
2. Skill health reports
3. Skill improvement logs
4. Identifies skills that should be created, retired, or significantly reworked

Output: A "State of the System" summary for Oscar.

---

## Pattern Promotion Examples

These are real examples of patterns that were promoted after repeating:

| Pattern | Times Seen | Promoted To |
|---------|-----------|-------------|
| "Vision failures lead to hallucination" | 1 (severe) | `SOUL.md` — vision failure protocol |
| "`openclaw cron edit` kills gateway" | 2 | `AGENTS.md` + `MEMORY.md` — no cron edit rule |
| "MC needs its own LaunchAgent" | 1 (19-day outage) | `ARCHITECTURE.md` + ops docs |
| "Humanizer loop: never stop early" | 3 | `humanizer/SKILL.md` — stop condition |

The promotion threshold is typically 3 occurrences OR 1 severe incident.

---

## Cross-Agent Learning

Agents write updates to `.learnings/agent-updates/{target-agent-id}.md` when they learn something another agent should know:

```markdown
## [Date] From: Peggy — Gateway Reliability

MC is a separate process from the gateway. Both need their own LaunchAgent.
Ross should be consulted for all infrastructure-related tasks.
Status: pending
```

The receiving agent reads these on startup/heartbeat and acknowledges them.
