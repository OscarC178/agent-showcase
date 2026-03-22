# Challenges

## What broke and how I fixed it

These are the stories that don't make it into demo decks. Real failures, real root causes, real fixes.

---

## Handoffs broke constantly

The first version had agents passing work through conversation. It felt natural — they'd just talk it through. Except it didn't work.

Context bled between agents. One agent would act on half-read output. Handoffs happened mid-task and nobody noticed until something obviously wrong came out the other end.

The fix was simple: explicit handoff protocols. A task doesn't pass to the next agent until it produces a defined artifact — a file, a JSON structure, something verifiable. The coordination layer tracks state: what's being done, by whom, when. Agents don't hand off conversation; they hand off work products.

Obvious in retrospect. Wasn't obvious when I was building it.

---

## The "worse" model outperformed

I started with MiniMax 2.5 — the better tier. Then I tried 2.1 — the lower tier.

2.1 had better tool usage than 2.5. Not slightly. Noticeably, consistently better. It would actually use the tools instead of reasoning around them.

This directly caused a swap: 2.1 handles the actual agent work better, so that's what runs. 2.7 is now unified across everything.

The lesson isn't "use cheaper models." Tool usage — whether an agent actually reaches for a tool or tries to reason around it — is the job. Benchmarks that don't measure tool usage tell you nothing.

---

## Dwight guessed instead of using the tool

This was specific and weird. I was scraping golf green fees — a simple data extraction task. Web search would return results or not find the data.

But Dwight started making up numbers instead of using the tool. Not hallucinating confidently. Literally choosing not to invoke the tool and supplying numbers from "knowledge."

Tool aversion. Not hallucination. The model decided it was easier to guess than to use the tool.

I had to add a rule: if a tool exists for the task, use it. No exceptions.

Same problem with browser automation: JavaScript-heavy dropdowns that required human confirmation at every step. The browser would stop and ask "do you want to continue?" — which breaks autonomous flow entirely. Haven't solved that yet.

---

## Web search fabricated green fees

Same golf scraping project. Web search confidently returned green fee numbers that were wrong. Not missing data — fabricated data, cited as if it came from a specific website. The website didn't have those numbers.

No source URL, no claim. If Dwight can't point to where the number lives, it doesn't go in the output. Web search is useful for discovery. It's not a fact database.

---

## The cron that killed the gateway

Early on, I used `openclaw cron edit` to modify a cron job. The command sends a shutdown signal to the gateway process. launchd interpreted this as a crash and prevented the KeepAlive from restarting it. Gateway stayed down until I manually restarted it.

Rule: never use `cron edit`. Use `cron disable` / `cron add` / `cron rm` instead. The edit command exists. It just has side effects that aren't obvious until you're staring at a down system.

---

## The autoresearch loop that burned too many tokens

The self-improvement system ran a 30-round automated loop: generate a change, test it, log the result, commit if better. Each round cost tokens. The loop had no budget cap.

It ran 30 rounds before the improvement plateaued. It achieved roughly 2x improvement over baseline. It worked. But the token burn was high.

So I added a guard: if a single run exceeds a threshold, it's flagged as a High-Burn Event and logged. The loop still runs — with a kill switch and a no-improvement exit condition.

---

## What these failures have in common

Tool usage is harder than reasoning. Getting a model to actually use its tools — consistently, without guessing — is a different problem than getting it to reason well. The model evolution story (2.5 → 2.1 → 2.7) is really a story about discovering that.

Coordination between agents requires explicit protocols, not assumed communication. The naive approach — they'll figure it out — doesn't scale.

Cost constraints force good architecture. £9/month means every inference call has to justify itself. That pressure is a design tool, not a limitation.
