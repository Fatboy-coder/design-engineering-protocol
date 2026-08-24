# Design Decisions

**Maturity:** Validated

**Cycle stage:** Decision

## Purpose

Record the durable rules a product's interface follows, separately from any single implementation
brief. A decisions document should still be correct and referenced long after the brief that
prompted it has shipped — it's the thing checked *before* the next UI change, not a record of the
last one.

## Method

Write each of the following as an explicit, named section. Independent products converging on
this same shape (independently, without copying from each other) is exactly why it belongs here
rather than being reinvented per project:

1. **Product personality.** A short, specific list of what the product should and should not feel
   like. Specific enough to rule things out ("precise, not playful") rather than generic enough to
   apply to anything ("modern, clean").
2. **Primary object.** What the interface's single most important object is, and what visual
   weight it should receive relative to supporting UI.
3. **Spacing scale.** A small, closed set of spacing values, not ad hoc numbers invented per
   component. New values are chosen from this list; a value outside the list needs a recorded
   reason.
4. **Radius scale.** Same discipline as spacing: a small, closed set, categorized by what kind of
   element uses each value.
5. **Typography scale.** One (or a deliberately small number of) type family, a defined size scale,
   and a rule for how weight (not just color) creates hierarchy.
6. **Color roles, not raw values.** Define semantic roles (surface, text-primary, accent, success,
   warning, danger, and so on) and let components reference the role — never let raw hex values
   scatter through component code as the source of truth.
7. **Material rule.** If the product uses any elevated/translucent/glass treatment, state exactly
   where it's allowed (containers, cards) and where it's forbidden (anywhere legibility of text or
   controls would be put at risk by an inconsistent backing surface).
8. **Motion rule.** What motion is allowed to communicate (a state change, not decoration), a
   duration range, an explicit list of disallowed patterns (looping/bouncing/decorative motion),
   and a commitment to respect reduced-motion preferences.
9. **Accessibility baseline.** Every interactive control needs a visible, tested state for more
   than just "resting" — focus, open/expanded, error — and a tested contrast ratio in every
   supported theme, not just the default one.

## Anti-patterns this method prevents

- A decisions document that's really just a changelog of one implementation pass, discarded once
  that pass ships.
- Component code hardcoding raw color/spacing values because "the decisions doc doesn't cover this
  specific case" — the scale/role system should be exhaustive enough that it does.
- Treating accessibility as a separate, optional checklist instead of a stated baseline every
  future decision inherits.

## Output

A decisions document, using
[`templates/DESIGN_SYSTEM_TEMPLATE.md`](../templates/DESIGN_SYSTEM_TEMPLATE.md), filled in with
the product's actual chosen values — the filled-in document stays in the product's own repository,
never here.
