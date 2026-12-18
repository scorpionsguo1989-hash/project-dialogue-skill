# Project Dialogue Scenario Reference (V1.2)

Read only the scenario numbers pointed to by [SKILL.md](../SKILL.md).

## Attribution & Primary Sources

- **Lauren Tan (`@poteto`)** shared the practices of restating goals, demanding empirical proof, fixing repeated mistakes via the inverse pyramid of trust, auditing unstructured agent text, prototyping before adversarial review, and keeping reviewable overnight decision trails ([Restating goals](https://x.com/poteto/status/2104744961904394699) · [Empirical proof](https://x.com/poteto/status/2127183911050690606) · [Codifying repeated errors](https://x.com/poteto/status/2065261102888575028) · [Text audit](https://x.com/poteto/status/2128595523787431957) · [Adversarial review bounds](https://x.com/poteto/status/2117437607940681849) · [Official pstack](https://github.com/cursor/plugins/tree/main/pstack)).
- **@SUOHA_AI** organized early practices into 12 Chinese scenarios ([Original thread](https://x.com/SUOHA_AI/status/2129810628533440681)). This reference preserves the 01–12 numbering, keeps V1.1 production field patches (`03`, `06`, `08`, `11`), and integrates V1.2 engineering upgrades (`03`, `05`, `06`, `07`, `08`, `10`, `12`).

## 01 | Borrow Domain Terms Before Scoping

When a user has a rough idea in an unfamiliar area, surface the handful of domain terms that materially change the outcome and explain them in plain language. Name the primary sources an expert checks first, the concrete checks they add, and how quality is judged—then rewrite the request within the original scope.

## 02 | Restate Goal & Ask One High-Leverage Question

Restate the goal, constraints, and done signals in your own words after reading local context. If local files cannot resolve a blocking ambiguity, ask only the single question that changes the next move the most. For reversible assumptions, state the rationale and proceed with the authorized parts.

## 03 | Investigate Anomalies with Primary Evidence *(V1.1/V1.2)*

When diagnosing an issue, start from real files, logs, responses, or data while respecting read-only boundaries. Before reporting anomalies, check source code, configs, and decision records to separate intentional guardrails (auth gates, rate/export blocks, retired endpoints) from real defects, and list excluded expected behaviors briefly so they are not misfiled as bugs. Sample primary sources even when a receipt claims "reviewed, no change." Report observed facts, plausible causes, and missing evidence separately, citing exact paths or reproducible outputs.

**V1.2 (Reproduce review comments before adopting):** Never accept human or bot review comments blindly—they mix real bugs with noise. Keep only findings confirmed by rerunning or primary evidence, and note which comments were discarded and why.

## 04 | Define Clear Done Conditions for Daily Delegation

Make the goal, inspectable pass criteria, and hard boundaries explicit. Deliver with actual command outputs, screenshots, sampled checks, or before/after diffs. Verify against any existing user criteria and state uncovered areas plainly.

## 05 | Push for Ambitious Refactors & Prototype Before Review *(V1.2)*

Before refactoring, accelerating, or auditing broadly, verify what actually slows the system down, surface implicit assumptions, and list behaviors that must not break. Measure a baseline first, test runnable candidates inside a clean rollback boundary, and pick winners solely by matched-condition results and regression checks.

**V1.2 (Prototype before adversarial review):** Running adversarial reviews on pure abstract paper plans wastes context and invites fabricated risks. When there is no precedent or open technical ambiguity exists, build a small isolated prototype (or 2–3 competing prototypes) to settle open questions first, then review concrete code and empirical outputs.

## 06 | Continuous Runs & Unattended Contracts *(V1.1/V1.2)*

Extract the target scope, tests, or acceptance rules before looping. Let each real check dictate the next step; fix or roll back recoverable failures inside scope. If the same path fails repeatedly with no new evidence, record the failed/blocked/unverified state and move to remaining independent items. For open-ended audits, set dimensions and a sampling budget up front (at least one primary proof per dimension) and list uncovered areas as blind spots.

**V1.2 (Unattended / overnight contract & decision log):** Before running unattended across phases, lock four contract pieces: (1) an inspectable Pass/Fail finish line, (2) an isolated workspace or worktree (never share one worktree across parallel agents), (3) explicit pre-approved permissions vs hard stops, and (4) an escape hatch to stop and explain if truly blocked. Record forks, checks, reverts, and blockers in an append-only 6-column TSV using [decision-log-template.tsv](decision-log-template.tsv) (`ts`, `phase`, `decision`, `why`, `evidence`, `result` — pointers only in `evidence`, supersede mistakes with new rows instead of editing history).

## 07 | Audit, Demote Prose & Prove Rule Value *(V1.2)*

Audit all unstructured agent-facing text (rules, skills, specs) and their byte footprints in four steps:
1. **Inventory & classify:** Delete prose that restates code or references disabled hooks/tools; convert mechanically enforceable rules into scripts, types, lints, hooks, or tests before deleting prose; keep only concise irreducible judgment calls.
2. **Climb the inverse pyramid:** Fix repeat issues at the highest working layer (architecture -> types -> lint/hook naming the fix -> behavior tests -> terse prose), proving every new check fails on a real historical mistake.
3. **Keep a rule-to-enforcer table:** Pair each hard rule with what enforces it, and delete rules once the mistake becomes structurally impossible so prompt/skill budgets stay lean.
4. **Blinded ablation eval:** Test remaining text on 1–2 representative real tasks across full/slim/minimal setups with a pre-registered prune rule, and drop text that adds no measured gain.

## 08 | Verify True Baseline & Hand-Back Audit *(V1.1/V1.2)*

Locate context from progress notes, summaries, or history, then cross-check against real files, diffs, or live outputs. Before treating local files as current truth, verify the active branch, remote HEAD baseline, and runtime target so a stale worktree or old cache is never mistaken for production. Summarize in plain language what changed, why key trade-offs were chosen, what remains unknown, and which options with evidence actually need human approval.

**V1.2 (Unattended hand-back audit):** Before handing back a long or unattended run, audit every decision-log row against real artifacts and run transcripts (add missed forks; supersede wrong claims rather than editing history). When authorized on high-stakes work, run an independent/cross-model pass over the trail and end with an explicit `Attention` list of items worth human eyes.

## 09 | Map State Transitions to Hunt Counterexamples

Before modifying stateful flows (orders, approvals, queues, sync jobs), map all states, transition guards, and failure exits. Stress-test applicable concurrency, retries, and timeouts to write out concrete failure paths (such as which retry causes duplicate notifications). Verify with real traces or reproducible cases and name untested paths.

## 10 | Codify Proven Repeatable Workflows *(V1.2)*

Capture workflows only after they have actually succeeded end-to-end and will be reused. With user authorization, save a guide or local skill specifying inputs, tools, decision gates, steps, and verification checks. Limit triggers and guarantees to paths actually exercised; mark unseen edge cases as unverified and note fallback behavior separately. For actively maintained apps, prioritize building and maintaining a project-local runtime verification skill with a user-POV feature map.

## 11 | Verify Speedups Under Matched Conditions *(V1.1)*

Match inputs, hardware/runtime, metrics, warm-up state, and cold/warm cache behavior before comparing versions. Run repeated measurements and report raw numbers, run count, variance, and any skipped critical branches. When a pre-change baseline takes several minutes per run, pair a single complete local baseline with matched historical CI logs instead of burning 20+ minutes, keep repeated variance runs on the fast candidate, and disclose the sample asymmetry explicitly.

## 12 | Mine History & Fix the Environment *(V1.2)*

Inspect git history, reverts, incidents, review comments, and workaround comments to group mistakes into classes (a class counts once it happens twice). Stop relying on chat reminders or appending another prose bullet: escalate each class through `07`'s inverse pyramid to fix the environment (architecture, types, lint/hook with concrete fix guidance, or regression tests), proving the new check catches the real past failure.

## Combining Scenarios Mid-Project

- **Handoff + weird live behavior:** Run `08` first to confirm the true branch/production baseline, then `03` to inspect anomalies while filtering out intentional guardrails and noisy review comments.
- **Daily build + open design + performance claim:** Anchor scope with `04`, settle open design via a small prototype under `05`, and prove any speedup with `11`.
- **Unattended long run:** Lock the four-part contract and TSV trail under `06`, then audit the trail against artifacts and present `Attention` flags under `08`.
- **Recurring manual reminders:** Group the pattern via `12`, then move enforcement up the pyramid and prune redundant prose via `07`.
