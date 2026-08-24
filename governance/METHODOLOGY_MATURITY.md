# Methodology Maturity — Evidence Register

The generic three-level maturity model (Provisional / Validated / Stable) is defined in
[`README.md`](../README.md#methodology-maturity) and
[`CONTRIBUTING.md`](../CONTRIBUTING.md#methodology-maturity) — this document doesn't restate the
model, it records the actual evidence behind each methodology page's current label.

This register may name the repositories that supplied evidence, since which product contributed a
lesson is not itself confidential. It does not reproduce those products' proprietary details,
ratios, values, code, or screenshots — those stay in the product's own repository or in
13DevLab's private design-intelligence repository.

---

## `methodology/01-ui-audit.md`

**Maturity:** Provisional
**Independent project contexts:** 1
**Repositories:** qr-studio
**Evidence category:** A single project's audit practice — capturing current state via scripted
(not hand-picked) evidence, separating "what already works" from cited, severity-tiered problems,
and closing with an explicit non-problems section.
**Required for promotion to Validated:** A second, materially different project independently
producing an audit with a comparable structure (scripted evidence capture, severity tiering,
explicit scope boundary) without having copied this page as a starting point.
**Last review date:** 2026-08-06

## `methodology/02-reference-collection.md`

**Maturity:** Provisional
**Independent project contexts:** 1
**Repositories:** qr-studio
**Evidence category:** A single project's reference-honesty practice — citing sources explicitly,
declining to fabricate reference imagery when none was supplied, and separating verified from
aspirational claims.
**Required for promotion to Validated:** A second, materially different project independently
practicing the same source-honesty discipline in its own reference-gathering process.
**Last review date:** 2026-08-06

## `methodology/03-design-decisions.md`

**Maturity:** Validated
**Independent project contexts:** 3
**Repositories:** qr-studio, oneclickpdf, railradar
**Evidence category:** Three independently authored design-system documents (a QR rendering
engine, a document-conversion product, and a transit-reliability product — materially different
domains), each written without reference to the others, converging on the same category shape:
product personality, a closed spacing/radius/typography scale, semantic color roles rather than
raw values, a material (glass/elevation) rule, a motion rule, and an accessibility baseline.
**Required for promotion to Stable:** Continued reuse and refinement across further projects or
contexts over time — not just a third and fourth independent case, but evidence the structure held
up and was iterated on rather than only re-derived once each.
**Last review date:** 2026-08-06

## `methodology/04-implementation-brief.md`

**Maturity:** Provisional
**Independent project contexts:** 1
**Repositories:** qr-studio
**Evidence category:** A single project's implementation-brief practice — priority-tiered required
changes, an explicit out-of-scope list, acceptance criteria grouped by category, and a pre-done
validation checklist requiring actual executed evidence.
**Required for promotion to Validated:** A second, materially different project independently
structuring a brief the same way (priority tiers, explicit exclusions, categorized acceptance
criteria, an execution-backed validation checklist).
**Last review date:** 2026-08-06

## `methodology/05-comparison-and-verification.md`

**Maturity:** Provisional
**Independent project contexts:** 1
**Repositories:** qr-studio
**Evidence category:** A single project's comparison-record practice — mapping every acceptance
criterion to cited evidence, an explicit "what this pass did not touch" section, and treating
sign-off as provisional by appending post-approval regressions to the same record rather than
starting an untracked separate thread.
**Required for promotion to Validated:** A second, materially different project independently
producing a comparison record with the same discipline, including how it handles a defect found
after sign-off.
**Last review date:** 2026-08-06

## `methodology/06-evidence-based-validation.md`

**Maturity:** Provisional
**Independent project contexts:** 1
**Repositories:** qr-studio
**Evidence category:** A single project's stated principle that measured/tested results override
theoretical or aesthetic assumptions, backed by two concrete internal cases where a measured
result corrected a theoretical one.
**Required for promotion to Validated:** A second, materially different project independently
demonstrating the same discipline — a theoretical or assumed value being corrected by an actual
measurement in its own domain, not the same case restated.
**Last review date:** 2026-08-06
