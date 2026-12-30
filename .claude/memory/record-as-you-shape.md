---
name: record-as-you-shape
description: "A question, answer, or decision just happened? hive_plan_log_add it now — a logged question isn't asked until you send it"
source: core/record-as-you-shape@109
metadata:
  type: feedback
---

Record plan shaping **as it happens** via `hive_plan_log_add` — a question when it is raised, the answer when it is resolved (linked by `questionId`), every scope decision when it is made, every scope split as a deferral. Entries are append-only: a correction is a new entry pointing at what it supersedes, and even a retype is a new `reclassification` entry rather than an edit. Ticket splits go through `hive_plan_fork`, never a hand-rolled `hive_plan_create`. This does not stop when a plan leaves Planning — review-time deferrals and contract changes get logged too.

**A logged question is not an asked one.** Logging a question notifies no one: it is asked only once it is sent to whoever answers it — `hive_send_message` for an agent, the outbox for a person on Slack, your reply when Kyle is the one in your session. Send it in the same step you log it, and add where it went (the outbox id or the thread) to the log. Never report a ticket as waiting on someone until the message is out: for a Slack post, `hive_outbox_get` shows it `Sent`. On plan 1643 (2026-12-29) a question for Geoff sat in the log, unsent, for about 13 hours.

**Invoke the `shaping-log` skill** for the full discipline: the entry types and when each applies, what a good entry contains, the fork and deferral linking rules, contract-change vs findings-only during review, what stays in the repo instead, and how to verify coverage rather than assume it. The skill holds the type list; this file deliberately does not repeat it. It used to say "the five entry types", which went stale the moment #837 added more — an enumeration duplicated between a skill and a memory delivered into every workspace drifts silently, and the delivered copy is the one every agent loads.

**Why:** Kyle 2026-07-27 — *"the handling of tickets and shaping logs needs to be 100%, its the basis for our 'meta work' with the hive so agents can learn from things and become more autonomous."* These logs are not paperwork for a human to read later; they are the corpus every future agent mines to understand why the system is the way it is. Patchy logs mean each agent re-derives from scratch and re-proposes options that were already priced and rejected. Shaping that happens only in chat evaporates with the session, and an end-of-session summary flattens the decision sequence into its conclusion — the sequence is the part with information in it. Platform #620/#621, adoption #629, mining #623/#624, consumed by #641.

**How to apply:** Call `hive_plan_log_add` in the same turn the exchange happens; never batch to the end of a session. A sweep only happens if someone asks, and a discipline that depends on being asked is not a discipline. Before claiming a session is captured, read the log back and compare it against `git log` — every commit that changed a design should map to an entry.

This memory is a pointer, kept deliberately short. The skill is canonical: if the two disagree, the skill wins and this file is stale. See [[plan-preconditions]]; the earned-autonomy plan that consumes these logs is #641.
