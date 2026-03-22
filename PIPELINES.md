# Pipelines

## Research → Content Pipeline

This is the core automated workflow. It runs every 48 hours, produces a research digest, and generates social media content — without any human intervention.

### Trigger

A cron job fires at 9am every 48 hours, spawning **Dwight** (Research) with the task description.

### Step 1: Dwight — Research

**Input:** Trigger from cron, topic mandate (AI/agent news, last 48 hours)

**Process:**
1. Search 3+ sources per topic using `freshness:pw` (past week)
2. Classify each finding:
   - **LAUNCHED** — live and usable today
   - **ANNOUNCED** — officially announced, not yet available
   - **RUMORED** — leaked/speculated, unconfirmed
   - **UPDATED** — existing thing with a meaningful update
3. Score each on actionability, relevance, velocity
4. Drop items where all three are LOW
5. Source every claim — no source = no claim

**Output:** `intel/data/YYYY-MM-DD.json`

```json
{
  "date": "2026-03-22",
  "items": [
    {
      "title": "Claude Agent Code Export",
      "category": "LAUNCHED",
      "sources": [
        {"url": "https://anthropic.com/claude-code", "date": "2026-03-20", "credibility": "official"}
      ],
      "actionability": "HIGH",
      "summary": "Claude Code projects can now be exported as standalone scripts..."
    }
  ]
}
```

### Step 2: Sheldon — QA / Fact-Check

**Input:** Dwight's JSON output

**Process:**
1. For each claim, verify the source actually says what's claimed
2. Check for hallucinations (fabricated details, wrong dates, incorrect attributions)
3. Flag any "LAUNCHED" claims that are actually "ANNOUNCED" or vapor
4. Drop unverifiable claims — do not pass them on

**Verdict types:**
- ✅ **VERIFIED** — claim checks out, source supports it
- ⚠️ **PARTIALLY_VERIFIED** — core claim true, some details uncertain
- ❌ **FABRICATED** — claim not supported or directly contradicted by source
- 🔥 **KILL** — drop this item entirely

**Critical rule:** If any FABRICATED verdict appears, the pipeline HALTS and Oscar is notified. No content goes out with fake claims.

**Output:** `intel/qa-reports/qa-report-YYYY-MM-DD.md`

### Step 3: Rory — Content Creation

**Input:** Sheldon-verified JSON

**Process:**
1. Generate 1-3 X/Twitter posts (max 280 chars each)
2. Generate 1 LinkedIn thought leadership post
3. Generate cross-pollination brief (connecting the dots between findings)
4. Each piece follows the voice rules:
   - Hook at start
   - Value in middle
   - Question at end
   - No hashtags
   - No emoji
   - No AI-isms ("delve into", "game-changer", "excited to announce")

**Output:** `intel/content/drafts/x-post-YYYY-MM-DD.md`

### Step 4: Humanizer

**Input:** Rory's drafts

**Process:** Run through 23 AI pattern detectors and fix each:

| # | Pattern | Example |
|---|---------|---------|
| 1 | Em-dash overuse | "The model — trained on —" |
| 2 | Rule of three | "fast, accurate, and scalable" |
| 3 | "Delve into" | "Let's delve into..." |
| 4 | Vague attributions | "experts say", "researchers have found" |
| 5 | Promotional language | "groundbreaking", "revolutionary" |
| 6 | Superficial -ing analyses | "By leveraging..." |
| 7 | Negative parallelisms | "not only... but also" chains |
| 8 | Contrarian framing | "Nobody is talking about..." |
| ... | (23 patterns total) | |

**Also:** Add soul. Soulless clean text is as obvious as slop. Each piece needs a point of view.

### Step 5: Research Digest Delivery

**Input:** Verified + humanized content

**Process:** `research_digest_watcher.py` picks up the new files, formats them, and sends to Telegram.

---

## Content Creation Pipeline (Per Piece)

For ad-hoc content requests (not cron-triggered):

```
[Oscar requests content via Telegram]
    ↓
[Peggy delegates to Rory]
    ↓
[Rory drafts — follows voice rules]
    ↓
[Sheldon verifies all factual claims]
    ↓ (if fails → back to Rory for revision)
[Humanizer strips AI patterns + adds soul]
    ↓
[Peggy reviews final output]
    ↓
[Oscar approves or requests changes]
    ↓ (if approved)
[Post to LinkedIn / X]
```

---

## The Feedback Loop

Every piece of content that goes out can be traced back:

```
[X Post published]
    ↓
[Engagement tracked]
    ↓
[Dwight notes what topics resonated]
    ↓
[Next research prioritizes those angles]
```

High-engagement topics from previous digests inform Dwight's search strategy for the next run.

---

## Kill Switches

| Pipeline | Kill Condition | Action |
|----------|---------------|--------|
| Research → Content | Sheldon returns FABRICATED verdict | Halt pipeline, alert Oscar |
| Autoresearch loop | Token burn > 500k in single run | Pause and report |
| Autoresearch loop | No improvement for 5 consecutive rounds | Commit best and exit |
| All agents | Telegram message from Oscar | Current task completes, then stops |
