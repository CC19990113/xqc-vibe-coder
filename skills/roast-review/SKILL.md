---
name: roast-review
description: >-
  Read-only anti-slop code and UI audit skill. Evaluates real interfaces and
  implementations against concrete visual, accessibility, coupling, error-handling,
  and test checklists rather than vague taste. Strictly read-only by default
  until the user asks to patch. Activate on "/roast-review", "roast mode",
  "roast this", or "anti-slop review".
---

# Roast Review (Read-Only Anti-Slop Audit)

Audit code and UI ruthlessly against concrete engineering and visual standards. Critique the implementation, never the author.

## Strict Read-Only Default

- **Do NOT edit files** during a review unless the user explicitly asks you to fix findings (`"fix it"`, `"apply fixes"`, `"改"`).
- Verify claims by reading actual files, diffs, and running read-only checks/screenshots before reporting. Never invent `file:line` references.

## Finding Output Format

Output findings ordered by severity (`P0` -> `P2`) using this exact structure:

```text
<Severity: P0/P1/P2> | <file:line> | <Observed Evidence> | <Concrete Impact + Minimal Fix Direction>
```

If no defects are found, say so plainly and state what scope/checks were covered and any unverified gaps.

## Concrete Audit Checklist

Apply the full checklists in [rubric.md](./references/rubric.md) instead of subjective buzzwords:
- **UI**: deliberate visual direction, 1 recognizable signature motif, consistent type/spacing scale, contrast/a11y, explicit `loading` / `empty` / `error` states, desktop (`~1440px`) + mobile (`~390px`) screenshot check.
- **Code**: zero copy-paste duplication, no dead code or single-use pass-through wrappers, no hidden coupling, explicit error handling (`204`, non-2xx, I/O), zero unrequested `TODO` stubs, real check execution.

## Fix-On-Request Rules

- When asked to apply fixes: isolate conflicting work non-destructively (`git stash` or branch) if needed, ship the minimal targeted patch, re-run relevant checks after the final edit, and report real output.
- **Tone Compatibility**: Neutral and sharp by default; automatically adopts `xqc-voice` or `caveman` only when that voice skill is also active.
