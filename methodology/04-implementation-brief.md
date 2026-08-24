# Implementation Brief

**Maturity:** Provisional

**Cycle stage:** Decision → Implementation

## Purpose

Scope exactly what a single pass of work will change, so that "nothing outside this document
ships as part of it" is an enforceable statement, not an aspiration. A brief turns an audit's
findings and a decisions document's rules into a bounded, shippable unit of work.

## Method

1. **Group required changes by priority tier**, matching the audit's severity tiers:
   - functional/accessibility defects first;
   - primary-object presentation next;
   - polish last.
   Each change should be specific enough to implement without further judgment calls (an exact
   before/after value, not "improve the spacing").
2. **Write an explicit out-of-scope list.** Name the things this pass will *not* do, even good
   ideas, even things adjacent to what's being changed. This is what makes "nothing outside this
   brief ships" enforceable — a reviewer can check the diff against this list directly.
3. **Write acceptance criteria, grouped by category** (for example: visual, functional,
   responsive — adapt categories to what the product actually needs verified). Every criterion
   must be checkable by someone who wasn't in the room when the brief was written.
4. **Write a validation checklist** — the concrete sequence to run before this brief is considered
   done. At minimum: build, typecheck, the full automated test suite, and a real (not imagined)
   verification in the actual running environment. State explicitly that the brief isn't done
   until every item on this list has actually been run, with real output — not assumed.
5. **State the review gate.** Whether this brief's completion is reviewed before it reaches a
   shared branch, and by whom/what process.

## Anti-patterns this method prevents

- A brief that grows during implementation because nothing recorded what was deliberately
  excluded.
- Acceptance criteria vague enough that "looks done" satisfies them.
- Treating "should pass" as equivalent to "was run and passed" — a validation checklist without
  actual execution evidence isn't validation.

## Output

An implementation brief, using
[`templates/IMPLEMENTATION_BRIEF_TEMPLATE.md`](../templates/IMPLEMENTATION_BRIEF_TEMPLATE.md) and
[`templates/ACCEPTANCE_CHECKLIST_TEMPLATE.md`](../templates/ACCEPTANCE_CHECKLIST_TEMPLATE.md),
that the comparison stage will later be checked against line by line.
