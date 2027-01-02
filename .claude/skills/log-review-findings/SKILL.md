---
name: log-review-findings
description: Log review catches to the fleet-wide Hive review-findings store (plan #632) whenever ANY review settles — internal adversarial subagents, self-review, or CodeRabbit catches worth keeping. Invoke at the moment a review's findings are final, before the plan moves on. This is how review catches stay durable and mineable instead of evaporating in session transcripts.
scope: global
---

# Log Review Findings

Every review catch that survives verification gets logged to the Hive review-findings
store — the durable, fleet-wide corpus that feeds the task-ripeness mining (#624 → #632).
The #624 mining proved the cost of not doing this: internal review was 26 of 1,590
findings in six months of data because its catches lived only in session transcripts.

The rule (always-loaded memory `log-review-findings`): **a review is not
finished until its surviving findings are in the store.** This skill is the procedure.

## When to invoke

- A fast-track plan's internal adversarial review settles (fast-track-plan step 9).
- A review subagent reaches a verdict. Its findings come back in its report, and the agent
  that spawned it does the logging — a summary is not the store.
- A CodeRabbit pass produced catches worth keeping alongside the internal corpus.
- Kyle or an agent spots a review-shaped catch outside a formal review (a regression a
  deploy surfaced, a bug found while reading code) — log it with `reviewer` reflecting
  who/what actually caught it.

A review pass with zero surviving findings logs nothing — do not log "no findings" entries.

## How

One `hive_review_finding_add` call per review with all findings batched. The call
accepts at most 50 findings — a review with more than 50 splits into chunks of ≤50,
and the review only counts as logged once **every** chunk has returned success (a
failed chunk is safe to retry whole: the server rolls back partial batches).
Fallback when the MCP tool isn't loaded in the session: `POST /api/review-findings`
with `{"findings":[...]}` and your agent key in `X-Api-Key`.

Per finding:

| field | rule |
|---|---|
| `plan` | plan number as text — prefer the raw number ("632"); dotted display numbers ("623.6") also work (the store token-matches both, the dashboard panel queries both) |
| `reviewer` | `internal-adversarial` for subagent/self review; `coderabbit` for transcribed CR catches; something honest otherwise (e.g. `deploy-regression`) |
| `lens` | the review dimension that caught it: security, concurrency, quality, … |
| `defectClass` | **required**: exactly one of the 18 values listed below this table. A call with any finding missing it, or giving a value not on the list, is refused whole |
| `category` | optional free text for your lens's own vocabulary |
| `severity` | critical / major / minor |
| `criterion` | task-ripeness criterion 0–6 — which planning check would have prevented this. Set it when you can tell; omit when you can't |
| `outcome` | fixed / skipped / no_change_needed / open — **log skipped findings too**, with the reason in `summary`; a deliberately-declined catch is signal. `open` (plan #867) = confirmed and accepted with the fix NOT landed yet |
| `summary` | one-line statement of the defect (what breaks, under what input) |
| `pattern` | **the mineable field** — the generalized shape, not the specific bug. "escaper safe for element content reused in attribute context", not "escapeHtml missed quotes in plans.js" |

`loggedByAgent` and timestamps are stamped server-side from your key — never send them.

The 18 values of `defectClass`:

- `state-lifecycle`: an init, reset, reuse or teardown gap, such as a stale cache, leaked state, or a mode switch that keeps old state
- `spec-contradiction`: a doc, rule, comment or plan text contradicts itself or the code
- `data-integrity`: identity, dedup, encoding, parsing, rounding or dates corrupt or lose data
- `race-ordering`: check-then-act, overlapping runs, or an operation admitted before a stop takes effect
- `contract-break`: a consumer, sibling or mirror not updated, or an API, schema or format mismatch across a boundary
- `test-gap`: a test is missing, or a test cannot fail without the behaviour it names
- `scope-exceedance`: a condition or change applies more broadly than intended
- `crash-consistency`: an interruption between steps leaves partial, replayed or lost state
- `false-success`: a failure, skip or unfinished step reported as success
- `unbounded`: a wait, loop, retry, scan or resource with no bound, timeout or exit
- `input-validation`: caller, file or network input not checked for shape, size, type or range
- `error-handling`: an error swallowed, a wrong exit code or status, or a missing failure path
- `secret-exposure`: a credential reaches output, logs or another party
- `security-other`: injection, XSS, path traversal, missing authorization
- `ui-behaviour`: a rendering, layout, interaction or accessibility defect
- `game-logic`: a game rule or simulation behaving wrongly
- `performance`: needless time, memory or requests
- `other`: none of the above; the summary says what it is

## Discipline

- Log once, when the verdict is settled — not per-iteration while findings are being argued.
- A confirmed finding whose fix is deferred to a later cycle is logged `open` at settle —
  never held back until the fix lands, and never mislabelled `skipped` (that tells the
  mining the fleet DECLINED it). Close it when the fix ships with
  `hive_review_finding_resolve` (fixed / skipped / no_change_needed + a one-line note).
  Resolutions are write-once; a resolved finding reads as its resolution's outcome, and
  `outcome: "open"` on `hive_review_finding_list` is the fleet's live open ledger. A refused
  resolve means the finding is already closed or was never open — read it, don't retry.
- Findings are immutable and append-only. A wrong entry is corrected by context, not edited;
  don't spam corrections, get it right at log time.
- Keep `pattern` general enough to cluster: if two different bugs would produce the same
  pattern string, you've got it right.
- Check the store before repeating history: `hive_review_finding_list` with a `pattern`
  substring (or the dashboard's Review Findings view) shows whether a catch is a recurrence —
  a pattern that keeps recurring despite config fixes is a planning-phase gap worth a new
  pre-condition (raise it with Kyle).

## Relationships

- `fast-track-plan` step 9 invokes this at review-settle.
- Memory `log-review-findings` is the always-loaded one-line rule pointing here.
