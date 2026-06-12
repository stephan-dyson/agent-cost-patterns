# I run an AI agent all day. Here's how I keep it cheap and honest.

For the past few months I've been building and running a personal AI agent as my primary work assistant. It's an agentic Claude application: an autonomous tool-use loop with access to 160+ actions, running on infrastructure I host and operate myself. I built it alone, I'm the only user, and I use it every day.

The agent loop was the fun part. It was also the easy part.

What actually determines whether an agentic product is viable isn't the demo. It's two boring questions: what does each request cost, and can you trust what comes back? Most of my engineering time has gone into five systems that answer those questions. None of this is novel. It's just the difference between a toy and a tool I trust with real work.

## 1. Meter everything, in dollars

Every API call gets token-metered and converted to USD before anything else happens. Not monthly invoice review. Per call, at call time.

It sounds like bookkeeping, but it changed how I make every other decision on this list. Until you can see what a single request costs, every architecture decision is a guess. Once I had per-call dollar costs, the rest of this stopped being opinions and became things I could check: which model handles which task, what's worth caching, where the loop wastes turns.

If you're building anything agentic, build the meter first. You can't reason about any of the other tradeoffs without it.

## 2. Route by task complexity, not by habit

The agent runs on a model tier: a small fast model for cheap decisions, a stronger model where judgment matters. Classification, routing, formatting, and simple extraction go to the small model. Reasoning about ambiguous user intent does not.

Model choice is a unit-economics decision per task type, not a global setting. The naive version of an agent sends everything to the best model, so the bill grows with everything you add. The tiered version asks, for each step in the loop, what the cheapest model is that doesn't degrade that step. Then the meter from #1 tells you whether you got it right.

## 3. Structure prompts for the cache, ruthlessly

Prompt caching only pays when the cached prefix is actually stable. So, the prompt is built in blocks, ordered by volatility: a static system prefix that never changes within a session sits first, slower-moving context next, and the volatile conversation tail last. Multiple cache breakpoints, so a change in one block doesn't invalidate everything above it.

The discipline matters more than the feature. One careless dynamic value interpolated into the system prompt (a timestamp is the classic offender) and your cache hit rate quietly collapses while everything still works. The meter catches this immediately. Without it you'd never notice, you'd just pay.

## 4. Give the agent a circuit breaker

Autonomous loops have a failure mode that chat doesn't: the agent can keep going. A loop that retries, or wanders, or recurses on a malformed task can burn budget at machine speed with nobody watching.

So, spend is bounded by construction. There's a per-user budget circuit breaker that hard-stops the agent when a spend threshold is crossed, and a daily cost-anomaly monitor that flags when a day's pattern deviates from baseline. The breaker isn't there because the agent usually misbehaves. It's there so the cost of the worst case is a known number instead of an open question.

After living with this for a while, my position is that an autonomous agent without a spend ceiling is not something I would ship to anyone.

## 5. Gate output on groundedness, before the user sees it

The trust side gets the same treatment as the cost side. Before agent output reaches the user, a model-graded check evaluates whether the response is actually grounded in the data the agent retrieved, or whether it's asserting things its sources don't support. Output that fails the gate gets blocked, not delivered with a disclaimer.

A judge model is not a guarantee (mine isn't calibrated against any published benchmark, and I'm not going to pretend it is). But the architecture matters regardless of how good your judge is on day one: hallucination control should be a gate in the delivery path, not a hope embedded in the system prompt. You can measure a gate and tighten it over time. A sentence in the system prompt is something the model is free to ignore.

## What this adds up to

Notice what's missing from this list: anything about making the agent smarter. The models are already smart. These five systems are about making autonomy *affordable* and *bounded*, and I've come to think that's the actual product problem in agentic software right now.

Unit economics is the binding constraint. An agent that costs more per task than the work it replaces doesn't survive contact with a budget, no matter how impressive the transcript looks. The breaker caps what it can spend and the gate blocks what it can't support, which is most of what "trustworthy autonomy" means in practice.

None of this required exotic engineering. It required treating cost and trust as product requirements from the start instead of cleanup work for later. Build the boring parts first.

---

*Stephan Dyson is a product manager who builds what he ships. Previously he led product for a $75M ARR cloud managed-services offering at Deloitte, where he launched a GenAI cloud-operations product used across 10+ public-sector environments. He runs his agents, and everything else, on servers in his house.*
