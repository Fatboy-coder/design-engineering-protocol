# Design Engineering Protocol

> Help developers and AI coding agents turn visual inspiration into consistent, production-ready
> interfaces through an evidence-based design workflow.

This repository is a public, generic, evidence-based methodology for transforming visual
inspiration and product observations into consistent, accessible, and production-ready
interfaces. It explains **how to work** — it does not contain any product's opinions, decisions,
screenshots, or proprietary knowledge. If a sentence in this repository can only be true for one
specific product, it belongs in that product's own repository instead, not here.

This repository must remain:

- generic in how it's written — no product names, file paths, ratios, CSS values, screenshots,
  or other product-specific detail in any methodology page, regardless of how much independent
  evidence currently supports it (see "Methodology maturity" below — that's tracked separately,
  not by naming products in the method text);
- reusable — every document should apply to a new, unrelated product with no rewriting;
- evidence-based — every method here replaces "looks right" with something measurable or
  independently verifiable, and states honestly how much of that evidence exists so far;
- product-agnostic — no product names, file paths, ratios, CSS values, or screenshots;
- understandable by developers **and** AI coding agents — explicit, structured, unambiguous,
  no reliance on tacit context a reader wouldn't have;
- free of confidential product opinions or proprietary knowledge.

## The cycle

Every design decision this protocol describes moves through the same eight stages:

```text
Observation → Evidence → Comparison → Decision → Implementation → Validation → Retrospective → Capitalization
```

1. **Observation** — capture the current state as it actually is (screenshots, measurements,
   user reports), not as it's remembered or assumed to be.
2. **Evidence** — gather verifiable material: real references (cited, never fabricated), measured
   values, test results, independent decode/read/render checks.
3. **Comparison** — compare the observation against the evidence and against any relevant
   reference material, in writing, not as a vague impression.
4. **Decision** — record the durable rule the comparison implies, separate from any one-off
   change that happens to trigger it.
5. **Implementation** — scope and ship exactly what the decision authorizes, with an explicit
   out-of-scope list.
6. **Validation** — verify the implementation against acceptance criteria using re-runnable
   checks (tests, decoders, contrast checkers, real interaction), not a one-time look.
7. **Retrospective** — compare the shipped result against the original observation and decision,
   in writing, including anything found only after sign-off.
8. **Capitalization** — extract whatever generalizes beyond this one product into this protocol
   (methodology/templates) or into a private knowledge base (patterns, lessons, case studies) —
   never leaving reusable knowledge trapped in a single project's history.

## Contents

| Directory | Purpose |
| --- | --- |
| [`methodology/`](./methodology) | The written method for each stage of the cycle above. |
| [`templates/`](./templates) | Fill-in-the-blank documents implementing each methodology page. |
| [`research-convention/`](./research-convention) | The default `research/YYYY-MM-DD-feature-name/` structure for investigating a new feature before building it. |

`examples/` is reserved for future, real usage examples once they exist — it isn't created yet,
deliberately, rather than committed empty or filled with invented placeholder content.

## Methodology maturity

A method being useful and well-grounded is not the same claim as a method being independently
validated across products. Every page in `methodology/` carries an explicit maturity label so
this repository never implies stronger cross-product evidence than actually exists. The label
describes *how much independent evidence supports a method* — it does not describe whether the
method's current instructions are optional. A Provisional page is still the correct thing to
follow; it just means fewer independent projects have confirmed it generalizes yet.

**Provisional**
Extracted from at least one real project and suitable for further testing.

**Validated**
Confirmed independently in at least two materially different projects.

**Stable**
Repeated, tested and refined across several projects or contexts.

See [`governance/METHODOLOGY_MATURITY.md`](./governance/METHODOLOGY_MATURITY.md) for the current
maturity, supporting evidence, and promotion requirements for every methodology page.

## How to use this repository

1. Read the methodology page for the stage you're at, and note its maturity label.
2. Copy the matching template into your project's own design documentation (e.g.
   `docs/design/`), and fill it in with your product's real observations, references, and
   decisions.
3. Never edit your filled-in copy here — this repository only ever contains the blank method and
   the blank template, not any product's answers.
4. If, while filling in a template, you notice the same process being reinvented independently in
   a second, materially different project, that's the evidence needed to promote that page's
   maturity label — update `governance/METHODOLOGY_MATURITY.md` and open a change to the relevant
   `methodology/` page, still written generically, with no product names or specifics added to it.

See [`CONTRIBUTING.md`](./CONTRIBUTING.md) for the bar a new methodology page or template has to
clear before it belongs here.
