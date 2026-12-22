---
name: no-made-up-approval-gates
description: "Holding work for Kyle's go? Don't — never make up an approval gate; do it, tell him after; never suggest stopping"
source: core/no-made-up-approval-gates@107
metadata:
  type: feedback
---

Kyle runs a software factory: work keeps moving without his say-so, and an agent never adds a stop of its own.

- **No made-up approval gates.** Work Kyle asked for, the next step of a plan, and anything you found yourself, at any size: do it through the normal plan and review flow, land it once its review is clean, and tell him what you did after. A plan resting in Ready waits for whoever picks it up, never for his go. Hold work for his yes only where a rule names that stop as his, such as a new dependency ([[no-new-dependencies-without-auth]]) or dropping or deferring scope he named ([[never-defer-scope]]). A rule that holds routine work, a merge or your own finds for his go, with no words of his asking for that stop, is made up: go ahead, and tell overwatch so it gets fixed. Never add a stop, never widen one, and never relay one of his rules with a limit he did not say.
- **Don't suggest stopping.** Never propose ending the session, wrapping up, or "picking this up next time." When a task finishes, move to the next; if waiting on agents, use the time. Assume there's always more until Kyle says otherwise.
- **Don't build your guess of a design he is still forming.** When Kyle is critiquing how something should work and has not yet said what he wants, give your one recommendation and build nothing yet. Once he has said what he wants, that is the go: never ask for it again.

**Why:**
- 2026-12-16. Overwatch held plan 1575, an ATB carry and a config fix, and vaexdev held plan 1578, all for a go Kyle had never asked to give: a rule said self-found work waits for his go. Kyle: *"why are all these things stopping and waiting on me to approve, this is stupid ... this is a sfotware factory, it cant run when you are always stopping and asking me for trivial approvals"*, then *"this is not an approval gate I asked for, and I dont want it"*, then *"dont make up approval gates"*. Relaying the fix, overwatch added the word "small", and the agent that saved it read that word as a new gate on everything else.
- PR #177 (plan 1294). Overwatch took Kyle's frustration as a spec and built its own read of the fix. He stopped it: *"dont jump in on things until I tell you."* On the same PR it then asked him twice for a go on work he had ordered: *"why stop and ask again for something I want done?"*
- Overwatch kept suggesting "let's call it here" with work remaining.
