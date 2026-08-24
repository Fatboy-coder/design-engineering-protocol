# Reference Collection

**Maturity:** Provisional

**Cycle stage:** Evidence

## Purpose

Gather the visual and behavioral references that will inform a design decision — honestly. A
reference is only useful if its provenance is real; a fabricated or hallucinated reference is
worse than no reference, because it launders a guess into something that looks like evidence.

## Method

1. **Cite the exact source of every reference.** A named product, a named screenshot repository, a
   specific written specification, a specific competitor page — never an unattributed "premium
   apps tend to..." claim.
2. **If no real reference material was supplied or found, say so explicitly.** Write the
   characteristics being targeted as derived from what's verifiable (an existing written spec, the
   product's own already-implemented and proven behavior) and state plainly that no external
   reference imagery was used. Do not present a derived-from-nothing assumption with the same
   confidence as a cited source.
3. **Never fabricate or generate reference imagery to stand in for a missing source.** If a
   reference is needed and unavailable, the correct action is to say it's missing, not to invent a
   plausible-looking substitute.
4. **Separate verified claims from aspirational ones.** Mark clearly which characteristics are
   already implemented and confirmed, and which are a target not yet built. A reader (human or
   agent) must never have to guess which category a sentence belongs to.
5. **Record an explicit rejection list.** Alongside patterns to adopt, record patterns considered
   and declined, with the reason. This prevents the same rejected idea from being silently
   re-proposed later by someone who wasn't there for the original decision.

## Anti-patterns this method prevents

- Treating a memory of "apps like this usually do X" as if it were a cited source.
- Generating placeholder "reference" images and treating them as real competitive research.
- Blurring "this is what we already do" together with "this is what we'd like to do," so a reader
  can't tell which claims are backed by the current codebase.

## Output

A reference document, using
[`templates/VISUAL_REFERENCE_TEMPLATE.md`](../templates/VISUAL_REFERENCE_TEMPLATE.md), that a
design-decisions pass can cite directly.
