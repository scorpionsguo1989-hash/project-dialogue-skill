# Project Dialogue Scenario Reference (V1.1)

Read only the scenario numbers pointed to by [SKILL.md](../SKILL.md).

## Attribution & Primary Sources

- **Lauren Tan (`@poteto`)** shared the foundational practices of restating goals and problems, demanding empirical proof, observing repeated errors before codifying rules, and shipping executable checks ([Restating goals](https://x.com/poteto/status/2104744961904394699) · [Empirical proof](https://x.com/poteto/status/2127183911050690606) · [Codifying repeated errors](https://x.com/poteto/status/2065261102888575028) · [Official pstack in cursor/plugins](https://github.com/cursor/plugins/tree/main/pstack)).
- **@SUOHA_AI** organized those practices into 12 Chinese scenarios on 2026-12-07 ([Original thread](https://x.com/SUOHA_AI/status/2129810628533440681)). This reference keeps the 01–12 numbering for cross-lookup, rewrites every item into executable engineering actions, and incorporates V1.1 production field patches (`03`, `08`, `11`, and core boundary discipline).

## 01 | Borrow Domain Terms Before Scoping

When a user has a rough idea in an unfamiliar area, surface the handful of domain terms that materially change the outcome and explain them in plain language. Name the primary sources an expert checks first, the concrete checks they add, and how quality is judged—then rewrite the request within the original scope.

## 02 | Restate Goal & Ask One High-Leverage Question

Restate the goal, constraints, and done signals in your own words after reading local context. If local files cannot resolve a blocking ambiguity, ask only the single question that changes the next move the most. For reversible assumptions, state the rationale and proceed with the authorized parts.

## 03 | Investigate Anomalies with Primary Evidence *(V1.1 Hardened)*

When diagnosing an issue, start from real files, logs, responses, or data while respecting read-only boundaries. **Before reporting anomalies, check source code, configs, and decision records to separate intentional guardrails (auth gates, rate/export blocks, retired endpoints) from real defects, and list excluded expected behaviors briefly so they are not misfiled as bugs.** Report observed facts, plausible causes, and missing evidence separately, citing exact paths or reproducible outputs.

## 04 | Define Clear Done Conditions for Daily Delegation

Make the goal, inspectable pass criteria, and hard boundaries explicit. Deliver with actual command outputs, screenshots, sampled checks, or before/after diffs. Verify against any existing user criteria and state uncovered areas plainly.

## 05 | Push for Ambitious Refactors with Baseline & Rollback

Before refactoring, accelerating, or auditing broadly, verify what actually slows the system down, surface implicit assumptions, and list behaviors that must not break. Measure a baseline first, test runnable candidates inside a clean rollback boundary, and pick winners solely by matched-condition results and regression checks.

## 06 | Run Continuously Toward an Explicit Finish Line

Extract the target scope, tests, or acceptance rules before looping. Let each real check dictate the next step; fix or roll back recoverable failures inside scope. If the same path fails repeatedly with no new evidence, record the failed/blocked/unverified state and move to remaining independent items. Audit against the real finish line before closing.

## 07 | Prune Text Rules & Keep What Proves Its Worth

Audit existing rules against actual evidence of repeated failures. Trim prose that code already expresses, turn machine-checkable rules into scripts, types, lints, or tests, and keep human-judgment guidelines terse with clear criteria. To verify whether text rules help, run the same representative task with and without them.

## 08 | Verify True Baseline Before Resuming Mid-Flight *(V1.1 Hardened)*

Locate context from progress notes, summaries, or history, then cross-check against real files, diffs, or live outputs. **Before treating local files as current truth, verify the active branch, remote HEAD baseline, and runtime target so a stale worktree or old cache is never mistaken for production.** Summarize in plain language what changed, why key trade-offs were chosen, what remains unknown, and which options with evidence actually need human approval.

## 09 | Map State Transitions to Hunt Counterexamples

Before modifying stateful flows (orders, approvals, queues, sync jobs), map all states, transition guards, and failure exits. Stress-test applicable concurrency, retries, and timeouts to write out concrete failure paths (such as which retry causes duplicate notifications). Verify with real traces or reproducible cases and name untested paths.

## 10 | Codify Proven Repeatable Workflows

Capture workflows only after they have actually succeeded end-to-end and will be reused. With user authorization, save a guide or local skill specifying inputs, tools, decision gates, steps, and verification checks. Limit triggers and guarantees to paths actually exercised; mark unseen edge cases as unverified and note fallback behavior separately.

## 11 | Verify Speedups Under Matched Conditions *(V1.1 Hardened)*

Match inputs, hardware/runtime, metrics, warm-up state, and cold/warm cache behavior before comparing versions. Run repeated measurements and report raw numbers, run count, variance, and any skipped critical branches. **When a pre-change baseline takes several minutes per run, pair a single complete local baseline with matched historical CI logs instead of burning 20+ minutes, keep repeated variance runs on the fast candidate, and disclose the sample asymmetry explicitly.**

## 12 | Mine History for Repeated Workarounds

Inspect git history, incidents, and past reviews for recurring workarounds and stale comments that explain known failures. List cleanup candidates explicitly, apply small authorized steps, and prove every fix against the original failure case plus regression checks.

## Combining Scenarios Mid-Project

- **Handoff + weird live behavior:** Run `08` first to confirm the true branch/production baseline, then `03` to inspect anomalies while filtering out intentional guardrails.
- **Daily build + performance claim:** Anchor scope with `04`, protect contracts with `05`, and prove the speedup with `11` before claiming victory.
- **Recurring manual reminders:** Spot the pattern via `12`, then replace prose reminders with an automated check via `07`.
