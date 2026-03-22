# Challenges

## What broke and how I fixed it

These are the stories that don't make it into demo decks. Real failures, real root causes, real fixes. This is what production looks like.

---

## Multi-agent coordination kept breaking

The first version had agents passing work to each other through conversation. It felt natural — they'd just talk it through. Except it didn't work. Context would bleed between agents. One agent would act on half-read output. Handoffs would happen mid-task and nobody would notice until something obviously wrong came out the other end.

The fix: explicit handoff protocols. A task doesn't pass to the next agent until it produces a defined artifact — a file, a JSON structure, something verifiable. The coordination layer tracks state: what's being done, by whom, when. Agents don't hand off conversation; they hand off work products.

This sounds obvious in retrospect. It wasn't obvious when I was building it.

---

## The model that was "worse" outperformed

I started with MiniMax 2.5 — the better tier. Then I tried 2.1 — the lower tier. The 2.1 model had better tool usage than 2.5. Not slightly better. Noticeably, consistently better. It would actually use the tools available instead of reasoning around them.

This directly caused a swap: 2.1 handles the actual agent work better, so that's what runs. 2.7 is now unified across everything. The lesson isn't "use cheaper models." It's that tool usage — whether an agent actually reaches for a tool or tries to reason around it — is the task that matters. Benchmarks that don't measure tool usage tell you nothing about whether a model will work in your system.

---

## Dwight guessed instead of using the tool

This was specific and weird. I was scraping golf green fees — a simple data extraction task. The web search would return results or not find the data. But Dwight, the research agent, started making up numbers instead of using the tool. Not hallucinating confidently — literally choosing not to invoke the tool and supplying numbers from "knowledge."

This is tool aversion, not hallucination. The model decided it was easier to guess than to use the tool. I had to explicitly add a rule: if a tool exists for the task, use it. No exceptions. No reasoning around it.

The same problem showed up in browser automation: pages with JavaScript-heavy dropdowns that required human confirmation at every step. The browser would stop and ask "do you want to continue?" — which breaks autonomous flow entirely. That's still not solved cleanly.

---

## Web search fabricated green fees

Same golf scraping project: web search confidently returned green fee numbers that were wrong. Not missing data — fabricated data, cited as if it came from a specific website. The website didn't have those numbers.

This is the source-before-claim rule: no source URL, no claim. If Dwight can't point to where the number lives, it doesn't go in the output. Web search is useful for discovery but not for facts. Facts need a URL.

---

## The cron that killed the gateway

Early on, I used `openclaw cron edit` to modify a cron job. The command sends a shutdown signal to the gateway process. launchd interpreted this as a crash and prevented the KeepAlive from restarting it. The gateway stayed down until I manually restarted it.

Rule: never use `cron edit`. Use `cron disable` / `cron add` / `cron rm` instead. The edit command exists; it just has side effects that aren't obvious until you're staring at a down system.

---

## The autoresearch loop that burned too many tokens

The self-improvement system ran a 30-round automated loop: generate a change, test it, log the result, commit if better. Each round cost tokens. The loop had no budget cap.

It ran 30 rounds before the improvement plateaued. It achieved roughly 2x improvement over baseline on the metric being tracked. It worked. But the token burn was high enough that I added a guard: if a single run exceeds a threshold, it's flagged as a High-Burn Event and logged. The loop still runs — with a kill switch and a no-improvement exit condition.

---

## What these failures have in common

Tool usage is harder than reasoning. Getting a model to actually use its tools — consistently, without guessing — is a different problem than getting it to reason well. The model evolution story (2.5 → 2.1 → 2.7) is really a story about discovering that.

Coordination between agents requires explicit protocols, not assumed communication. The naive approach — they'll figure it out — doesn't scale.

Cost constraints force good architecture. £9/month means every inference call has to justify itself. That pressure is a design tool, not a limitation.
