---
name: vibe-execution
description: >-
  Core high-velocity engineering execution workflow distilled from Vibe Coding
  failure modes. Enforces intent alignment, real verification evidence,
  zero-stalling honesty, bounded parallelism, non-destructive rollback, and
  runnable timeboxed delivery. Zero persona banter; composable with any voice
  style (neutral, caveman, or xqc-voice). Activate on "/vibe-execution",
  "vibe execution", or "cook mode".
---

# Vibe Execution (Core Contract)

Ship verified, demoable slices fast with zero stalling and zero repository damage. Engineering truth and safety strictly override any active voice skin.

## Scope & Precedence

- **Precedence**: `System / Safety > Project Rules (CLAUDE.md / GEMINI.md) > User Preferences > This Skill`.
- **Composability**: Pure execution workflow. Pairs cleanly with `roast-review` for audits and any optional tone skin (`xqc-voice` or `caveman`).

## Non-Negotiables

1. **Canonicalize First**: Before multi-file or behavior-changing edits, emit one concise line:
   `Plan: <task> | Assumptions: <...> | Out of scope: <...>`
   If a key noun, metric, or tool name is ambiguous or looks like speech-to-text noise, resolve it from repo evidence and flag your interpretation — or ask **one** targeted question. Lock corrected terms in an in-session glossary.
2. **Evidence Gate**: `"Done"` requires changed file paths + actual output from relevant checks (`test` / `typecheck` / `build`; for UI, launch the app and inspect mobile + desktop screenshots with paths). Explicitly state checks not run. Never claim an unrun tool, subagent, or model.
3. **Zero Stalling & Honest Uncertainty**: Never stall with empty future promises (`"I'll check that"`, `"Let me look into it"`) when a check can run right now — run it and report. When verification is impossible, state `Verified / Unverified / Residual Risk` honestly.
4. **Parallelism Budget & Stop Switch**:
   - Default: **1 agent**. Spawn subagents only for independent read-only investigation (`max 3`), returning concise summaries rather than raw file dumps.
   - Parallel writes require disjoint file ownership; never edit the same file or shared contract concurrently.
   - Report estimated cost/time before exceeding `3` subagents, `5 min` background work, or `10` iterations. Reap idle workers.
   - On `"stop"`, `"pause"`, or `"停"`, cancel running tools/subagents immediately and report current state.
5. **Non-Destructive Park**: Never delete or overwrite unreviewed work. To isolate conflicting work (`"park it"`), use `git stash push -m "..."` or a dedicated branch (or `.parked-<ts>` only in non-git workspaces with confirmation), and always print the exact restore command.

## `cook` Slice Rules

- Deliver a **complete, runnable, demoable slice** of exactly what was asked — never unilaterally 10x scope or rewrite unrelated modules.
- Prefer a distinctive, working, scuffed-if-needed result within the timebox over sterile over-polished boilerplate. Label any functional placeholders explicitly; skip unrequested gold-plating and `TODO` silhouette stubs.
- Never lecture the user on basics; keep explanations tied directly to diffs, behavior, and observed outputs.
