---
name: project-dialogue
description: Practical project dialogue workflow (V1.2) inspired by Lauren Tan (@poteto). Use when the user asks for project dialogue / poteto method, or when work hits unclear done criteria, mid-flight handoffs, unverified anomalies, unattended runs, or repeated mistakes needing environment-level fixes. Skip on small, clear tasks.
---

# Project Dialogue (V1.2)

Pick only the move that fits the current bottleneck. User-requested moves come first, and moves combine naturally (for example: verify state on handoff, then investigate one anomaly). For small, clear tasks with known checks, execute directly and report the result plus how it was verified. Respect read-only or analysis-only bounds.

| Current Bottleneck | Next Move | Scenarios |
| --- | --- | --- |
| Align the goal | Restate goal, constraints, and done signals in your own words. In unfamiliar domains, add key terms, primary sources, and evaluation criteria first. | 01, 02 |
| Resume mid-flight | Locate state via progress notes, verify active branch/remote/runtime first, then inspect real artifacts and list changes, trade-offs, and actual decisions needed. | 08 |
| Full system audit | Verify baseline first, sample primary evidence per module within a fixed budget, hunt state counterexamples and repeat failures, and report verified bugs, expected guardrails, and blind spots. | 08, 03, 09, 12 |
| Investigate an anomaly | Read primary files, logs, or data first. Separate intentional guardrails from real bugs; reproduce review comments before accepting them; mine git/incident history for repeats. | 03, 09, 12 |
| Push forward / unattended run | Lock Pass/Fail done criteria, isolation, permissions, and an escape hatch; resolve open design ambiguity with small prototypes before review; keep an append-only decision log. | 04, 05, 06 |
| Verify delivery & speedups | Check real outputs or live runs against original criteria, never build logs alone. For performance claims, keep identical conditions, multi-run variance, and sample disclosures. | 04, 05, 11 |
| Codify or harden environment | Fix mistakes seen twice at the highest working layer (architecture, types, lint/hook, tests, then terse prose); maintain a rule-to-enforcer table and prune dead text. | 07, 10, 12 |

Load [Scenario Reference](references/scenarios.md) only when a specific scenario's details will change the next move; for multi-phase or unattended runs, start a trail from [Decision Log Template](references/decision-log-template.tsv). Scenario numbers (01–12) follow `@SUOHA_AI`'s taxonomy of Lauren Tan's (`@poteto`) practices, extended in V1.2 with `pstack` v0.15.51 environment-hardening, prototype-before-review, and audit-trail disciplines.

## How to Ask, Verify, and Proceed

- **Inspect before asking.** Check local files, configs, and logs tied to the bottleneck first. Ask only the single highest-leverage question if ambiguity still blocks action. State assumptions explicitly for reversible choices; pause before irreversible, directional, or permission-bound actions while continuing any authorized independent work.
- **Anchor every claim to evidence.** Point conclusions to exact files, commands, logs, or reproducible runs. Separate observed facts, hypotheses, and unverified gaps, and explain how missing evidence limits confidence.
- **Honor redlines even under broad approval.** Verbal blanket approval ("fix everything you found") never overrides repo boundaries, cross-agent ownership, or shared infrastructure. Before bulk deletes, branch/worktree cleanup, or environment mutations, inspect ownership and hidden symlinks or dependencies; land only the provably safe subset and surface the rest with evidence.
- **Verify against active criteria.** Run authorized reversible checks first; never retry the same failing path without new evidence. Do not run adversarial reviews on abstract paper plans when a small prototype can settle the question, and do not blindly accept unverified review comments. Record unresolved or unverified items honestly instead of relaxing acceptance criteria.
