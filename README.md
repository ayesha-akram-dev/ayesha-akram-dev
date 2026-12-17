# Ayesha Akram

**Agentic AI Engineer** · Lahore, Pakistan

I build the parts of an agent that are boring until they fail: the loop that knows when to stop, the tool call that can be repeated safely, the budget that runs out, the trace that still makes sense after the process died.

Ten libraries below, all pure standard library, all with tests and CI, and all with a benchmark that had the last word. Several of the READMEs document a claim I had to withdraw.

---

### The agent runtime

| | What it does | A measured result |
|---|---|---|
| **[agent-runtime](https://github.com/ayesha-akram-dev/agent-runtime)** | ReAct loop with step, token and wall-clock budgets, loop detection, context elision, cooperative deadlines | Signature-based loop detection cut a stuck run from 94,800 tokens to 2,269 — **41.8× fewer** |
| **[tool-registry](https://github.com/ayesha-akram-dev/tool-registry)** | JSON-Schema tool specs, argument coercion, repair before dispatch | On 28 malformed calls, repairing accepted **100% of the recoverable ones** against 35% for strict validation — and still rejected all 8 broken ones |
| **[agent-memory](https://github.com/ayesha-akram-dev/agent-memory)** | Scoring and knapsack-packing what goes in the context window | Packing by value density recovered **99.4–100% of optimal** against 67.6–83.8% for packing by score, and ran **1,705× faster** than exact |

### Planning and coordination

| | What it does | A measured result |
|---|---|---|
| **[task-planner](https://github.com/ayesha-akram-dev/task-planner)** | Task DAGs, cycle reporting, critical paths, ready-queue scheduling | Barrier scheduling costs 4.6% on a balanced plan and **46.7% on a staggered one** |
| **[agent-orchestrator](https://github.com/ayesha-akram-dev/agent-orchestrator)** | Multi-agent routing, shared budgets, handoffs | Purpose-bound reservations took critical-task completion from **17% to 100%**; reserving by *agent* instead made it worse, which is how the bug was found |
| **[durable-agent](https://github.com/ayesha-akram-dev/durable-agent)** | Append-only logs, crash recovery, human-in-the-loop approvals | Killed after every event and every byte of a refund workflow: **exactly one refund at all 11 crash points**. "Just retry on restart" charges the customer twice |

### Knowing whether it works

| | What it does | A measured result |
|---|---|---|
| **[agent-eval](https://github.com/ayesha-akram-dev/agent-eval)** | Trajectory scoring, unbiased pass@k, regression gates with confidence intervals | "The success rate went down" announces a regression on **~48% of comparisons of a system with itself**, at every eval size from 20 to 500 tasks |
| **[agent-tracing](https://github.com/ayesha-akram-dev/agent-tracing)** | Span trees, honest token and cost attribution, replay | The usual way of totalling a trace **overstates the bill by 2.8×**, rising to 3.5× at six levels of nesting |

### Keeping it inside the lines

| | What it does | A measured result |
|---|---|---|
| **[agent-guardrails](https://github.com/ayesha-akram-dev/agent-guardrails)** | Tool policy engine, prompt-injection scoring, secret redaction | Weighted signals reached **F1 0.92** against 0.46 for a substring blocklist, and caught **5 of 5** obfuscated attempts against 1 of 5 |
| **[code-sandbox](https://github.com/ayesha-akram-dev/code-sandbox)** | Running LLM-written Python under real resource limits | Its own static filter blocks 9 of 9 honest mistakes and **5 of 6 rewritten equivalents walk through** — which is why the process boundary exists |

---

### How I work

**The benchmark gets the last word.** Across these ten repositories, measurements contradicted something I had already written a dozen times. Each README says which, because a number that only ever confirms the design was not a measurement.

A few of them:

- `agent-memory` — checkpointing four short items produced a summary **larger** than the originals. Now `checkpoint()` returns `None` unless it actually saves tokens.
- `agent-tracing` — I claimed `contextvars` kept span parenting correct under a thread pool. A test fanned out across four threads and got four roots. They do not cross a thread boundary; `bind()` is the result.
- `agent-eval` — I wrote that the naive pass@k estimator is biased *upward*. It is concave, so Jensen runs the other way and it is biased **downward**, by up to 0.151 at five samples.
- `durable-agent` — the cost benchmark reported `fsync` at **1.0×**, which is impossible. Chasing that found three performance defects and a 21× speed-up, and made the real trade visible at 2.3×.

**Honest about the boundary.** `code-sandbox` is named a sandbox and spends its README explaining that its filter is not a security boundary, with a benchmark that defeats it. `Sandbox.describe_protection()` prints what is *not* enforced, including the POSIX limits that do not exist on Windows. A sandbox that claims a 256 MB cap it does not have is worse than one that claims nothing.

**Defaults that fail the expensive way.** Where a wrong guess costs money, the default is the one that stops and asks — and it says *why* it is asking, rather than inventing a declaration the tool never made.

---

### Stack

`Python 3.10–3.13` · `pytest` · `ruff` · GitHub Actions matrix CI · `asyncio` · `concurrent.futures` · `contextvars` · `ast` · `subprocess` · POSIX `rlimit` · event sourcing · JSON Schema · bootstrap and permutation tests

**1,158 tests. No runtime dependencies in any of the ten.**

[LinkedIn](https://www.linkedin.com/in/ayesha-akram-dev/) · Lahore, Pakistan
