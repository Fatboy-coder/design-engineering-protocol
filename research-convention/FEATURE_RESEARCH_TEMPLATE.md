# Feature Research Convention

This is the default structure for investigating a significant feature *before* building it. It's
the front half of the cycle (Observation → Evidence → Comparison → Decision) given a durable home,
so the reasoning behind a feature survives past the pull request that implemented it.

## When to use it

For any feature substantial enough to warrant a real design decision — not for every small change.
Don't create this structure ceremonially for trivial work; an empty, unfilled research folder is
worse than no folder, because it implies investigation happened when it didn't.

## Structure

```text
research/
└── YYYY-MM-DD-feature-name/
    ├── README.md          — what this investigation is, and its current status
    ├── references/        — real, cited source material (screenshots, links, specs)
    ├── screenshots/        — captured evidence of the current/relevant state
    ├── observations.md    — what's true today, before any change
    ├── hypotheses.md      — what's being considered, and why
    ├── experiments.md     — what was actually tried, and what happened
    ├── decision.md        — what was decided, and why (an ADR belongs here or is linked from here)
    ├── implementation.md  — what actually shipped, and how it maps to the decision
    └── retrospective.md   — what happened after shipping — including anything found later
```

## File purposes

- **`README.md`** — the entry point: one paragraph on what's being investigated, current status
  (active / decided / implemented / closed), and links to the other files as they're filled in.
- **`references/`** — real, cited material only. See
  [`methodology/02-reference-collection.md`](../methodology/02-reference-collection.md) — no
  fabricated or placeholder references.
- **`screenshots/`** — captured, not hand-picked, evidence of the current state. See
  [`methodology/01-ui-audit.md`](../methodology/01-ui-audit.md).
- **`observations.md`** — the audit: what's true today, cited and measured.
- **`hypotheses.md`** — what's being considered as a solution, before commitment.
- **`experiments.md`** — what was actually tried (prototypes, spikes, A/Bs) and the real result of
  each, including the ones that didn't work.
- **`decision.md`** — the durable decision this investigation produced, and the evidence behind
  it, per [`methodology/03-design-decisions.md`](../methodology/03-design-decisions.md).
- **`implementation.md`** — what actually shipped, scoped like
  [`templates/IMPLEMENTATION_BRIEF_TEMPLATE.md`](../templates/IMPLEMENTATION_BRIEF_TEMPLATE.md).
- **`retrospective.md`** — the comparison record, per
  [`methodology/05-comparison-and-verification.md`](../methodology/05-comparison-and-verification.md),
  including anything discovered after initial sign-off.

## Discipline

- Don't create every file up front with empty content — create each one when that stage of the
  investigation actually begins.
- Don't retrofit this exact folder structure onto already-completed, already-documented past work
  just to match the convention — this is a convention for *new* investigations going forward.
- Whatever in `decision.md` or `retrospective.md` generalizes beyond this one feature belongs in
  a private knowledge base's `patterns/`, `project-lessons/`, or `principles/` — see
  [`methodology/`](../methodology) stage 8, Capitalization.
