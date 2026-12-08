---
name: project-dialogue
description: Practical project dialogue workflow inspired by Lauren Tan (@poteto). Use when the user asks for project dialogue / poteto method, or when real work hits unclear goals or acceptance criteria, mid-flight handoffs, unverified anomalies, stalled multi-step runs, or repeated mistakes that need durable checks. Skip ceremony and execute directly on small tasks with clear goals and checks.
---

# Project Dialogue (V1.1)

Pick only the move that fits the current bottleneck. User-requested moves come first, and moves combine naturally (for example: verify state on handoff, then investigate one anomaly). For small, clear tasks with known checks, execute directly and report the result plus how it was verified. Respect read-only or analysis-only bounds.

| Current Bottleneck | Next Move | Scenarios |
| --- | --- | --- |
| Align the goal | Restate goal, constraints, and done signals in your own words. In unfamiliar domains, add key terms, primary sources, and evaluation criteria first. | 01, 02 |
| Resume mid-flight | Locate state via progress notes, verify active branch/remote/runtime first, then inspect real artifacts and list changes, trade-offs, and actual decisions needed. | 08 |
| Investigate an anomaly | Read primary files, logs, or data first. Separate intentional guardrails from real bugs; map states and failure paths for complex flows; mine git/incident history for repeats. | 03, 09, 12 |
| Push forward safely | State explicit done conditions. Measure a baseline before big refactors; steer long runs by real checks—continue, retry with new evidence, or roll back cleanly. | 04, 05, 06 |
| Verify delivery & speedups | Check real outputs or live runs against original criteria. For performance claims, keep identical conditions, multi-run variance, and sample disclosures. | 04, 05, 11 |
| Codify or prune rules | Turn machine-checkable rules into scripts, types, lints, or tests. Save proven repeatable workflows as skills only when authorized. | 07, 10, 12 |

Load [Scenario Reference](references/scenarios.md) only when a specific scenario's details will change the next move. Scenario numbers (01–12) follow `@SUOHA_AI`'s 12-scenario taxonomy of Lauren Tan's (`@poteto`) public practices, hardened with V1.1 production field patches.

## How to Ask, Verify, and Proceed

- **Inspect before asking.** Check local files, configs, and logs tied to the bottleneck first. Ask only the single highest-leverage question if ambiguity still blocks action. State assumptions explicitly for reversible choices; pause before irreversible, directional, or permission-bound actions while continuing any authorized independent work.
- **Anchor every claim to evidence.** Point conclusions to exact files, commands, logs, or reproducible runs. Separate observed facts, hypotheses, and unverified gaps, and explain how missing evidence limits confidence.
- **Honor redlines even under broad approval.** Verbal blanket approval ("fix everything you found") never overrides repo boundaries, cross-agent ownership, or shared infrastructure. Before bulk deletes, branch/worktree cleanup, or environment mutations, inspect ownership and hidden symlinks or dependencies; land only the provably safe subset and surface the rest with evidence.
- **Verify against active criteria.** Run authorized reversible checks first; never retry the same failing path without new evidence. Record unresolved or unverified items honestly instead of relaxing acceptance criteria. Only change criteria, write durable rules, or run external actions when authorized.
