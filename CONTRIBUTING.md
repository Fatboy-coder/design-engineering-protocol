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

## The bar for a new methodology page or template

A new page here should reflect a process that's already been **independently reinvented in more
than one product** — that convergence is the evidence it's actually generic, rather than one
project's preference dressed up as a method. If you're adding something based on a single
project's experience, it likely belongs in that project's own docs, or as a pattern in a private
knowledge base, until a second independent case confirms it generalizes.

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
