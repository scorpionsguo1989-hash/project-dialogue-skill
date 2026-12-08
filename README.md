# Project Dialogue Skill (Poteto Method · V1.1)

English | [简体中文](README.zh-CN.md) | [Interactive Field Guide (Web)](https://scorpionsguo1989-hash.github.io/project-dialogue-skill/) | [PDF Field Guide (EN)](docs/project-dialogue-field-guide-en.pdf)

**A 26-line progressive-disclosure agent skill inspired by Lauren Tan (`@poteto`), battle-tested across Claude Code, Codex, Antigravity, and Kimi Code — hardened with 4 real production field patches (V1.1).**

![Project Dialogue Field Guide Overview](docs/assets/field-guide-preview.png)

---

## Why Another Poteto Skill?

Most repos inspired by `@poteto` translate her posts into a static list of prompts or split them into 6–10 separate slash commands you have to memorize.

We took a different route:

1. **Single tiny entry point, lazy-loaded reference.** `SKILL.md` is ~26 lines (~550 tokens) of pure bottleneck routing. The agent only reads `references/scenarios.md` (~62 lines) when a specific scenario's details change the next move.
2. **Co-designed and verified across 4 coding agents.** Drafted, blind-reviewed, and smoke-tested across **Claude Code, Codex, Antigravity, and Kimi Code** from one canonical skill tree.
3. **Stress-tested on a live production web app — then patched (V1.1).** Synthetic tests passed on day one. Running it on a real production audit and performance refactor exposed **4 failure modes that prose-only prompt collections miss**. V1.1 bakes all four directly into the skill.
4. **Web Field Guide + Printable PDF included.** Comes with a zero-dependency interactive 4-stage × 12-scenario web cheat sheet (`docs/index.html`, ready for GitHub Pages) and a print-grade 6-page English PDF handbook (`docs/project-dialogue-field-guide-en.pdf`).

---

## Production Stress Test: What Actually Happened

We invoked `/project-dialogue` with a deliberately broad prompt (*"audit this production web app and fix what's broken"*) on a live TypeScript web codebase and CI pipeline.

| Stage | Scenario Used | Measured Outcome |
| --- | --- | --- |
| Read-only audit before asking | `#02` + `#08` | Audited live endpoints, repo history, CI logs, and data pipelines first; surfaced only 3 real business decisions instead of asking vague clarifying questions |
| Protecting existing behavior | `#05` | Read contract tests before touching chart date logic; avoided silently breaking weekend pre-release publishing rules |
| Performance refactor & rollback | `#05` + `#11` | **Test suite cut from 417.58s (local) / 334.64s (CI) → 31.30–31.98s (V1) → V2 WeakMap cache hit V8 OOM and rolled back immediately → V3 module-scoped cleanup held 20.80–21.14s across 3 repeated runs (~20× speedup)** |
| Replacing prose with machine checks | `#07` + `#12` | Found a recurring SEO title drift caused by a comment saying *"remember to update this file too"*; replaced the comment with an automated post-build test |

### The 4 Real-World Gaps V1.1 Fixed

Running on a real repo revealed four sharp edges that never showed up in synthetic benchmarks:

| # | Gap Exposed in Production | What Broke Without It | V1.1 Patch |
| --- | --- | --- | --- |
| **1** | **Stale Baseline Trap** (`#08`) | Local main worktree sat 2 months behind remote HEAD; naive "read actual files" inspected outdated code as live truth. | Check active branch, remote HEAD, and runtime target *before* trusting local files as production state. |
| **2** | **Intentional Guardrail vs. Real Bug** (`#03`) | Live crawl flagged HTTP 428 (session handshake), 401 (guest gate), 410 (anti-export block), and a retired daily feed as "broken". | Cross-check source, configs, and decision logs before filing anomalies; list excluded intentional behaviors separately. |
| **3** | **Slow-Baseline Pragmatism** (`#11`) | Running a 7-minute pre-change test suite 3× would burn 21 minutes before writing a line of code. | Pair 1 complete local baseline with matched historical CI runs for multi-minute baselines; keep 3× variance runs on fast candidates and disclose sample asymmetry. |
| **4** | **Hidden Shared Dependencies Under Broad Approval** (`Core Rule`) | User said *"fix everything you found"*, while 4 of 68 merged git worktrees hosted symlinked `node_modules` for 67 other worktrees and cron jobs. | Blanket verbal approval never overrides repo or infrastructure redlines; audit ownership and hidden symlinks before bulk deletes, land only the provably safe subset. |

---

## Quick Install

### Option 1: Universal `skills` CLI (Recommended)

Install the English skill (`project-dialogue`) or Chinese skill (`project-dialogue-zh`) into Claude Code, Codex, Cursor, Antigravity, and other `SKILL.md`-compatible agents:

```bash
# Install English V1.1 skill
npx skills add scorpionsguo1989-hash/project-dialogue-skill --skill project-dialogue

# Or install both EN + ZH skills
npx skills add scorpionsguo1989-hash/project-dialogue-skill
```

### Option 2: Claude Code Plugin Marketplace

Inside Claude Code:

```text
/plugin marketplace add scorpionsguo1989-hash/project-dialogue-skill
/plugin install project-dialogue@project-dialogue-skill
```

### Option 3: Manual Clone / Symlink (Codex, Claude Code, Antigravity, Kimi Code, Cursor)

```bash
git clone https://github.com/scorpionsguo1989-hash/project-dialogue-skill.git ~/skills/project-dialogue-skill

# Claude Code
ln -sfn ~/skills/project-dialogue-skill/skills/project-dialogue ~/.claude/skills/project-dialogue

# Codex
ln -sfn ~/skills/project-dialogue-skill/skills/project-dialogue ~/.codex/skills/project-dialogue

# Antigravity
ln -sfn ~/skills/project-dialogue-skill/skills/project-dialogue ~/.gemini/config/skills/project-dialogue

# Kimi Code
ln -sfn ~/skills/project-dialogue-skill/skills/project-dialogue ~/.kimi/skills/project-dialogue
```

### How to Invoke

- **Claude Code / Antigravity / Cursor:** `/project-dialogue <describe your current bottleneck>`
- **Codex:** `$project-dialogue <describe your current bottleneck>`
- **Kimi Code:** `/skill:project-dialogue <describe your current bottleneck>`
- **Skip it when you don't need it:** On small, crystal-clear tasks with obvious checks, just ask the agent directly — the skill explicitly tells the agent not to add ceremony when scope is already clear.

---

## The 4-Stage × 12-Scenario Field Map

You do not run all 12 steps in sequence. Start at the bottleneck you have right now (most clear daily work starts at **`#04`**):

| Stage | # | Scenario | When to Reach for It |
| --- | :-: | --- | --- |
| **01 · Frame the Problem** | `#01` | Borrow Domain Terms | Rough idea in an unfamiliar domain; learn the few terms and primary checks experts use before scoping |
| | `#02` | Restate & Ask One Question | Complex constraints; make the agent restate goal/done criteria and ask only the single highest-leverage blocker |
| | `#08` | Plain-Language Handoff *(V1.1)* | Returning mid-flight or across parallel threads; verify branch/remote baseline before summarizing real state |
| **02 · Define Done** | `#04` | **Daily Delegation (Starter)** | Clear tasks — state goal, inspectable pass criteria, hard bounds, and required proof |
| | `#05` | Baseline & Rollback Refactor | Ambitious refactors or speedups — protect existing contracts, test in a rollback boundary |
| | `#06` | Continuous Run to Finish Line | Batch cleanup or machine-verifiable loops — steer every iteration by real check output |
| **03 · Prove with Evidence** | `#03` | Read-Only Investigation *(V1.1)* | Debugging live anomalies — read real logs/code first and separate intentional guardrails from bugs |
| | `#09` | State Machine & Counterexamples | Stateful flows (orders, queues, retries) — map states and hunt concurrency/timeout failure paths before coding |
| | `#11` | Matched-Condition Benchmarks *(V1.1)* | Verifying performance claims — match cold/warm cache, report raw variance and sample disclosures |
| **04 · Compound the Lessons** | `#07` | Prune Text Rules Empirically | Bloated `AGENTS.md` / rules — turn checkable prose into scripts/lints/tests and A/B test what remains |
| | `#10` | Codify Proven Workflows | Turn an already-proven repeatable run into a reusable skill with explicit fallback notes |
| | `#12` | Mine History for Repeat Workarounds | Legacy repos full of stale comments and band-aids — audit git/incident history and pay down safely |

### Common Mid-Project Combos

- **Debugging a slow query or flaky suite:** `#03` (verify real bottleneck) → `#05` (baseline + contract protection) → `#11` (3× matched re-run) → `#10` (codify if recurring)
- **Inheriting a messy repo with "weird errors":** `#08` (confirm true branch/env baseline) → `#03` (filter intentional guardrails vs. real defects)
- **Rules file growing while bugs repeat:** `#12` (trace recurring failure pattern) → `#07` (replace prose reminder with executable check)

---

## Interactive Web Guide & Printable PDF

- **Interactive Web Cheat Sheet (EN):** Open `docs/index.html` locally or visit GitHub Pages (`https://scorpionsguo1989-hash.github.io/project-dialogue-skill/`) — zero external network requests, click-to-copy templates for all 12 scenarios, symptom triage bar, and V1.1 production case notes.
- **Interactive Web Cheat Sheet (ZH):** `docs/zh.html`
- **Printable 6-Page Field Guide (PDF, EN):** [`docs/project-dialogue-field-guide-en.pdf`](docs/project-dialogue-field-guide-en.pdf) — print-formatted A4 handbook covering the 4-stage loop, production benchmark breakdown, V1.1 patches, and all 12 copy-ready prompt patterns.

---

## Repository Layout

```text
project-dialogue-skill/
├── .claude-plugin/
│   ├── marketplace.json               # Claude Code plugin marketplace manifest
│   └── plugin.json                    # Plugin metadata
├── docs/
│   ├── index.html                     # Interactive English Field Guide (GitHub Pages entry)
│   ├── zh.html                        # Interactive Chinese Field Guide
│   ├── project-dialogue-field-guide-en.pdf  # 6-page print-grade English PDF handbook
│   └── assets/
│       └── field-guide-preview.png    # Overview visual for README
├── skills/
│   ├── project-dialogue/              # English V1.1 skill (primary)
│   │   ├── SKILL.md
│   │   ├── agents/openai.yaml
│   │   └── references/scenarios.md
│   └── project-dialogue-zh/           # Chinese V1.1 skill
│       ├── SKILL.md
│       ├── agents/openai.yaml
│       └── references/scenarios.md
├── LICENSE
├── README.md
└── README.zh-CN.md
```

---

## Attribution & License

- **Core methodology:** Inspired by **Lauren Tan (`@poteto`)** — her public posts on restating goals ([X](https://x.com/poteto/status/2104744961904394699)), empirical proof ([X](https://x.com/poteto/status/2127183911050690606)), codifying repeated errors ([X](https://x.com/poteto/status/2065261102888575028)), and her MIT-licensed [`pstack`](https://github.com/cursor/plugins/tree/main/pstack) plugin in `cursor/plugins`.
- **12-scenario numbering:** Follows the Chinese 12-scenario taxonomy published by **`@SUOHA_AI`** on 2026-12-07 ([X](https://x.com/SUOHA_AI/status/2129810628533440681)) for easy cross-reference.
- **License:** MIT applies to this repository's independent English/Chinese rewrites, progressive-disclosure skill packaging, V1.1 production field patches, interactive web field guide, and PDF handbook.
