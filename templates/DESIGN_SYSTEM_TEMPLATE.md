# [Product] — Design Decisions

<!-- See methodology/03-design-decisions.md for the method behind this template. Durable rules,
     separate from any one-off implementation brief. -->

## Product personality

[Product] should feel: [3–6 specific adjectives].
It should not feel: [3–6 specific adjectives it should be distinguishable from].

## Primary object

[What is the single most important object in this interface, and what visual weight should it
receive relative to supporting UI?]

## Spacing scale

```text
[value]    [what it's for]
[value]    [what it's for]
...
```

## Radius scale

```text
[value]    [what kind of element uses this]
...
```

## Typography

Family: [font stack].

Scale:

```text
[size]   [what uses it]
...
```

[Rule for how weight, not just color, creates hierarchy.]

## Color roles

Semantic tokens, not raw values referenced directly in components:

```text
[role name]    [what it's for]
...
```

## Material rule

[If applicable: where an elevated/translucent/glass treatment is allowed, and where it is
explicitly forbidden and why.]

## Motion

[What motion is allowed to communicate.]
**Durations:** [ranges, by context].
**Not allowed:** [explicit disallowed patterns].
Respect `prefers-reduced-motion` (or platform equivalent).

## Accessibility baseline

[What every interactive control must have — visible states beyond resting, tested contrast per
theme — and the rule for when a new control is allowed to ship.]
