# Contributing

## What belongs here

This repository holds **method**, not opinions, decisions, or knowledge. Before adding or
changing anything, check which of these three places it actually belongs:

| If it's... | It belongs in... |
| --- | --- |
| A generic process any product could follow | here (`methodology/`, `templates/`) |
| A pattern, principle, or lesson learned from a real product (yours or someone else's) | a private design-knowledge repository |
| A specific product's actual decisions, values, screenshots, or history | that product's own repository |

A quick test: if a sentence names a product, a file path, a specific ratio, a specific hex value,
or a specific bug, it does not belong in this repository.

## Methodology maturity

Every methodology page carries an explicit `**Maturity:**` label near its top, and a matching
entry in [`governance/METHODOLOGY_MATURITY.md`](./governance/METHODOLOGY_MATURITY.md). Three
levels, in order:

**Provisional**
Extracted from at least one real project and suitable for further testing.

**Validated**
Confirmed independently in at least two materially different projects.

**Stable**
Repeated, tested and refined across several projects or contexts.

A maturity label describes how much independent evidence currently supports a method — it never
describes whether the method's instructions are optional. Do not soften or hedge a page's
procedural instructions because its maturity is Provisional; write the method as the correct
thing to do, and let the maturity label (not the wording of the method itself) carry the caveat
about how much cross-product evidence backs it so far.

## The bar for a new methodology page or template

The bar for *adding* a page is lower than the bar for calling it settled:

- **To add a page at all**, it needs to be extracted from at least one real project's actual
  practice, not invented from first principles or assembled from general opinion. It starts
  labeled Provisional and stays there until further evidence accumulates. If you're adding
  something with no real project behind it yet, it doesn't belong here yet — write it up as a
  hypothesis in a private knowledge base's `experiments/` instead.
- **To relabel a page Validated**, the same process needs to have been arrived at
  independently — not copied from this repository — in a second, materially different project.
  Record that evidence in `governance/METHODOLOGY_MATURITY.md` before changing the label; don't
  promote a page on the strength of a second project merely *adopting* this repository's template,
  since that's convergence caused by copying it, not independent confirmation.
- **To relabel a page Stable**, it needs to have been repeated, tested, and refined across
  several projects or contexts over time — not just confirmed twice.

Never claim convergence, independent validation, or universality in a methodology page's own text
— that claim belongs only in `governance/METHODOLOGY_MATURITY.md`'s evidence entries, phrased with
the actual count and category of supporting evidence, not asserted as a given.

## Writing for both humans and AI coding agents

This repository is meant to be read and followed by developers and AI coding agents alike. That
means:

- explicit, structured section headers — not prose that depends on reading everything in order;
- no reliance on shared tacit context ("as usual," "the normal way") — spell it out;
- concrete, checkable statements over vague guidance ("cite the evidence artifact" rather than
  "be thorough");
- templates use `[bracketed placeholders]`, not filled-in examples from a real product — a filled
  example belongs in that product's own repository, not as a sample here.

## What not to do

- Don't fabricate a reference, case study, or example to fill a gap. An honestly incomplete
  section is better than a plausible-looking invented one — see
  [`methodology/02-reference-collection.md`](./methodology/02-reference-collection.md).
- Don't add confidential or product-specific detail "just this once." If a rule can't be stated
  without naming a product, it isn't a rule for this repository yet.
- Don't create ceremonial empty folders. Structure exists here to be used, not to look complete.
