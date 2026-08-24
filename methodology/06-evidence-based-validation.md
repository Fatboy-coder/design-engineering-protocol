# Evidence-Based Validation

**Maturity:** Provisional

**Cycle stage:** applies to every stage

## Purpose

State the single principle every other methodology page in this protocol depends on: when a
theoretical model, an aesthetic assumption, or a "should be fine" guess disagrees with what is
actually measured, tested, or independently verified, **the measurement wins.** The assumption
gets corrected — never the other way around — and the discrepancy gets recorded so it isn't
silently reintroduced by someone who wasn't there for the original finding.

## Method

1. **Every non-trivial visual or behavioral change ships only after passing an independent,
   automated check suited to the artifact** — not just "looks correct in review." What that check
   is depends on what's being shipped: a machine-readable encoding needs an independent decoder; a
   color/contrast change needs a measured contrast ratio in every theme; an interactive flow needs
   a real (scripted or manual) run-through, not a static screenshot of its resting state.
2. **A theoretical tolerance or published budget is a starting hypothesis, not a shipping
   ceiling.** If a system has a known theoretical safety margin, treat the real, measured margin as
   authoritative once it's actually been tested — the theoretical number may be significantly more
   conservative, or significantly less safe, than reality.
3. **"Passes" and "verified" are claims that require a re-runnable check behind them.** A person or
   agent asserting something was validated should be able to point to the exact command, tool, or
   test that produced that result — not to a recollection of having looked at it once.
4. **When a discrepancy between theory and measurement is found, document where the corrected
   value lives and why**, so the next person (or agent) who touches that area doesn't have to
   rediscover the same gap from scratch, and doesn't accidentally revert to the theoretical value
   because it "looks more principled."
5. **A decorative simplification of something that must remain machine- or human-readable is a
   hypothesis, not a given.** Simplifying the visual form of anything that carries information
   (a status indicator, a machine-readable code, a data label) can silently reduce how reliably
   that information is actually received — verify it didn't, don't assume elegance and
   correctness are the same thing.

## Anti-patterns this method prevents

- Shipping a change because it "should obviously still work" without running the check that would
  actually confirm it.
- Trusting a textbook or spec's theoretical tolerance over a real measurement taken against the
  actual, current implementation.
- Re-litigating a previously-corrected assumption because the correction wasn't written down
  anywhere a future contributor would see it.

## Output

This principle has no template of its own — it's the standard every other methodology page's
validation step is held to. Cite it directly ("per evidence-based validation") when a design
decisions document, implementation brief, or comparison record needs to justify why a claim is
backed by a measurement rather than an assumption.
