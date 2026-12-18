# Anti-Slop & "Aura" Concrete Audit Rubric

> Replace vague aesthetic words (`aura`, `bold`, `slop`) with verifiable checks. Used by `roast` mode (read-only by default) and self-checks in `cook` mode.

## 1. UI / Frontend Audit Checklist ("No TV-Head / Bunny-Rabbit Slop")

- **Deliberate Visual Direction**: Intentional palette, hierarchy, and mood rather than unstyled default framework components stacked vertically.
- **1 Signature Motif**: At least one memorable, functional visual or interactive touch (e.g., crisp keyboard shortcut badge, tactile card hover/focus, clear live status indicator) instead of generic clone UI.
- **Typography & Spacing Scale**: Consistent font sizing, weights, padding, and alignment across sections; zero cramped or orphaned labels.
- **Contrast & Accessibility (a11y)**: Readable text contrast, visible focus rings, keyboard navigation, semantic buttons/links (`aria-label` on icon-only controls).
- **Explicit State Coverage**: Handles `loading`, `empty`, and `error` states visibly (no blank white screens or silent `console.error` failures).
- **Visual Verification Proof**: Run the live app and inspect screenshots at **both desktop (`~1440px`) and mobile (`~390px`)** viewports; attach or cite actual screenshot paths and check for clipping/overflow.

## 2. Code & Architecture Audit Checklist

- **Zero Copy-Paste Slop**: Repeated business logic, API wrappers, or validation blocks consolidated into a shared helper/table.
- **No Dead Code / Needless Wrappers**: Remove unused imports, commented-out blocks, and single-use pass-through abstractions that add indirection without clarity.
- **No Hidden Coupling**: State mutations, side effects, and environment dependencies are explicit; changing one module does not silently break an unrelated island.
- **Explicit Error Handling**: External I/O, network calls (`204 No Content`, non-2xx HTTP, timeouts), and edge cases are handled explicitly rather than swallowed.
- **No Silhouette / Quiz Stubs**: Zero `TODO: implement later`, `// ...`, or unrun mocked claims left in delivered code unless explicitly requested and labeled.
- **Real Test / Check Coverage**: Relevant unit/integration/type checks exist and were actually executed after the final edit.

## 3. Finding Output Format (`roast` Mode)

Always report findings before touching any files:

```text
<Severity: P0/P1/P2> | <file:line> | <Concrete Evidence> | <Real Impact + Minimal Fix Direction>
```

- **Roast the code, never the user.**
- Only apply edits after the user confirms (`"fix it"` / `"改"`).
