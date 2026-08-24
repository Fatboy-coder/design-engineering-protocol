# UI Audit

**Maturity:** Provisional

**Cycle stage:** Observation → Comparison

## Purpose

Establish what an interface actually is today — not what it's remembered to be, not what it was
designed to be — before deciding what to change. An audit exists to replace vague instructions
("make it modern," "make it premium") with specific, evidence-backed problems.

## Method

1. **Capture the current state with a script, not by hand.** Use an automated, repeatable capture
   (a headless browser script, a CLI screenshot tool) across every meaningfully different state:
   each primary breakpoint, each theme/color-scheme, and — critically — any interactive state that
   only exists while open (a dropdown's expanded popup, a modal, a hover/focus state). A closed
   `<select>` and its open popup can look completely different; audit both.
2. **Record what already works, first.** List the things the audit confirms are correct and should
   not be relitigated. This bounds the audit and prevents an unrelated redesign from creeping in
   under the same pass.
3. **Record each confirmed problem with:**
   - an evidence citation (which captured artifact shows it — never "I recall that...");
   - a measured value where one exists (an actual pixel size, contrast ratio, percentage — not an
     adjective);
   - a severity tier (see below);
   - a root cause (why it happens, not just what's visible) where knowable.
4. **Tier every problem by severity, not by ease of fixing:**
   - **Functional / accessibility defects** — the interface is objectively broken (fails a
     contrast check, crashes, silently loses data, unreadable in an open/expanded state). These
     always outrank visual preference.
   - **Primary-object presentation** — the interface's central object is undersized, mispositioned,
     or competing with secondary elements for attention.
   - **Polish** — everything else: labeling, minor visual weight, secondary micro-interactions.
5. **Close with an explicit "not a problem in this pass" section.** State plainly what the audit
   is *not* flagging, even if it could theoretically be improved, so the next stage (the brief)
   inherits a bounded scope instead of an open-ended wish list.

## Anti-patterns this method prevents

- Auditing only the resting/closed state of interactive controls and missing defects that only
  exist while open.
- Recording a problem as a feeling ("this looks dated") instead of a measured, cited fact.
- Letting "while we're in here" scope creep turn an audit into an unbounded redesign brief.

## Output

A single audit document, using [`templates/UI_AUDIT_TEMPLATE.md`](../templates/UI_AUDIT_TEMPLATE.md),
that a design-decisions pass and an implementation brief can both be written against.
