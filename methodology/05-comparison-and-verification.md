# Comparison and Verification

**Maturity:** Provisional

**Cycle stage:** Validation → Retrospective

## Purpose

Prove, in writing, that an implementation actually satisfies what its brief promised — replacing
"looks good" with a criterion-by-criterion, evidence-backed comparison.

## Method

1. **Map every acceptance criterion from the brief to concrete evidence.** For each criterion,
   cite the specific artifact that proves it: a before/after screenshot pair, a test count, a
   specific measured value change. A criterion with no cited evidence is not verified.
2. **Include a "what this pass did not touch, by design" section.** State plainly which adjacent
   things were deliberately left alone and why, so a reader can't mistake an intentional scope
   boundary for an oversight.
3. **Close with a short net-result summary** — what fraction of the originating audit's problems
   this pass resolved, and what measurably changed.
4. **Treat sign-off as provisional, not permanent immunity.** Approval of a comparison (visual or
   functional) confirms what was checked at that time — it does not guarantee nothing was missed.
   If real-world use (a different device, a different input, a different browser) surfaces a
   defect *after* sign-off, that is not a separate, informal bug thread — it belongs in the same
   comparison record, written with the same discipline:
   - the root cause;
   - the fix;
   - the regression test added so it can't silently reappear;
   - how it was actually re-verified (not just "should be fixed now").
5. **Never claim a check ran if it didn't.** Every "tests passing," "verified in browser," or
   "confirmed no console errors" statement must be backed by an actual command or action that was
   actually executed in this pass — not carried over by assumption from a previous pass.

## Anti-patterns this method prevents

- A comparison document that only covers the happy-path criteria and quietly drops the
  inconvenient ones.
- Treating an approved comparison as closing the book on a feature, so a later-discovered defect
  gets a scattered, unwritten fix instead of a documented regression.
- Reporting verification results without having actually run the verification.

## Output

A comparison document, using
[`templates/COMPARISON_TEMPLATE.md`](../templates/COMPARISON_TEMPLATE.md), that stands as the
implementation's permanent record — including any post-sign-off regressions found later, appended
rather than hidden elsewhere.
