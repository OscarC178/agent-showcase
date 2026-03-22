# Skills System

## Concept

Skills are specialized instruction sets that activate contextually — when a task matches their description, the agent reads the skill file and follows it. Skills are versioned, independently improvable, and shared across all agents.

Think of them as plug-and-play expertise modules. Instead of hardcoding "how to fact-check" into every agent, it's written once in a skill file that any agent can load.

---

## How It Works

```
[Agent receives task]
    ↓
[Scans available_skills for matching description]
    ↓ (exact match)
[Reads SKILL.md from skill directory]
    ↓
[Executes task following skill's instructions]
    ↓
[Logs skill activation to .logs/skills-activation.md]
```

**Activation criteria:** Description match, not task name. An agent doing research might load the fact-checker skill even though it's not a "fact-checking task" per se.

---

## Skill Registry

| Skill | Version | Purpose |
|-------|---------|---------|
| `humanizer` | 2.2.0 | Strip AI writing patterns, add voice |
| `fact-checker` | 1.x | Verify claims against sources |
| `research-synthesizer` | 1.0.0 | Structure raw research into intel briefs |
| `self-improving-agent` | 1.x | Log errors, corrections, improve over time |
| `oscar-voice` | 1.x | Match Oscar's writing tone |
| `content-optimizer` | 1.x | SEO and engagement optimization |
| `engineering-review` | 1.x | Code review standards |
| `systematic-debugging` | 1.x | Structured debugging methodology |

---

## Humanizer (v2.2.0) — Deep Dive

This is the most developed skill and the best example of how they work.

### What it does

Scans text for 23 known AI writing patterns and rewrites them. Patterns are grouped into:

**Structural patterns:**
- Rule of three (A, B, and C)
- Em-dash chaining
- Superficial -ing constructions ("By leveraging...")
- Negative parallelisms ("not only... but also")

**Vocabulary patterns:**
- AI buzzwords: "delve", "game-changer", "revolutionary", "pivotal"
- Vague significance markers: "stands as a testament", "underscores the importance"
- Media-claim padding: "active social media presence", "leading experts say"

**Tonal patterns:**
- Excessive hedging that feels false
- Over-structured paragraphs (every sentence same length)
- No first-person when appropriate

### The Soul Problem

Removing AI patterns is necessary but not sufficient. The skill also addresses **voicelessness** — text that's technically clean but has no human behind it.

```
❌ Clean but voiceless:
"The experiment produced interesting results. The agents generated
3 million lines of code. Some developers were impressed while
others were skeptical. The implications remain unclear."

✅ After humanizer:
"I genuinely don't know how to feel about this one. 3 million
lines of code, generated while the humans presumably slept.
Half the dev community is losing their minds, half are explaining
why it doesn't count."
```

The difference: one has a person behind it.

### Versioning

Skills use semantic versioning (`major.minor.patch`). When a pattern is missed or a new pattern is discovered, the version increments:

- **patch** — pattern fix, wording improvement
- **minor** — new pattern added, scope expanded
- **major** — breaking change to behavior

---

## Research Synthesizer — Deep Dive

### The Source Problem

AI models hallucinate facts. Web search amplifies this — a model will confidently cite a source that doesn't exist. The research synthesizer addresses this with:

**1. Source-before-claim rule:** No source = no claim. If Dwight can't find a URL, the claim doesn't make the JSON.

**2. Freshness scoring:** Claims are dated. A "launched" from 2 years ago isn't the same as one from last week.

**3. Credibility tiers:**

| Tier | Source Type | Example |
|------|------------|---------|
| 1 | Official | anthropic.com, openai.com |
| 2 | Journalism | TechCrunch, The Verge, Wired |
| 3 | Community | Hacker News, Reddit, GitHub |
| 4 | Unverified | Twitter/X, random blogs |

Claims tier 3 and below get flagged. Claims tier 4 get dropped unless corroborated by tier 1 or 2.

**4. Contradiction detection:** When sources disagree, that disagreement is itself reported. "Source A says X, Source B says Y" is more valuable than forcing a single narrative.

---

## Self-Improvement Skill

The skill that makes all the others better over time.

### The Log Layer

Every error, correction, and better-approach gets written to `.learnings/` files immediately — not remembered, not inferred, written.

```
.learnings/
├── ERRORS.md              # Command failures, exceptions, timeouts
├── LEARNINGS.md           # Corrections, best practices, knowledge gaps
├── FEATURE_REQUESTS.md    # Capabilities the system doesn't have
└── sessions/             # Per-session structured logs
    └── YYYY-MM-DD-{agent}.json
```

### The Promotion Rule

When something is learned 3+ times, it's promoted:

| Pattern | Promoted To |
|---------|------------|
| Behavioral pattern | `SOUL.md` |
| Workflow improvement | `AGENTS.md` |
| Tool gotcha | `TOOLS.md` |
| Agent capability | Agent's `SOUL.md` |

### Session Logging

After every session, a structured log:

```json
{
  "agent": "peggy",
  "date": "2026-03-22",
  "task": "MC LaunchAgent implementation",
  "outcome": "success",
  "quality_signal": "user_approved",
  "learnings": [
    "MC and gateway are independent processes",
    "launchd KeepAlive restarts Next.js dev server cleanly"
  ],
  "time_spent_estimate": "moderate",
  "skill_used": ["systematic-debugging"],
  "skill_gap": "would have used Ross more earlier"
}
```

This feeds into the weekly and monthly meta-reviews that identify systemic improvements.

---

## Installing New Skills

Skills are stored at `~/.openclaw/workspace/skills/`. Each skill is a directory with a `SKILL.md` at minimum.

```
skills/
├── humanizer/
│   ├── SKILL.md
│   ├── README.md
│   └── _meta.json
└── fact-checker/
    └── SKILL.md
```

**Via ClawdHub (community skill marketplace):**
```bash
clawdhub install humanizer
```

**Manual:**
```bash
git clone https://github.com/user/skill-name.git ~/.openclaw/workspace/skills/skill-name
```

**Publication:** Skills can be published to ClawdHub for others to use. The humanizer skill is already published.
