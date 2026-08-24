# Acceptance Checklist

<!-- See methodology/04-implementation-brief.md. A generic pre-done checklist — adapt the
     specific commands/tools to the product, but keep every category. -->

- [ ] Build succeeds.
- [ ] Typecheck succeeds (if applicable to the stack).
- [ ] Full automated test suite passes — record the actual count, not "tests pass."
- [ ] Verified in the real, running environment — not just in a unit test. If a UI change, this
      means an actual browser/device/interpreter, scripted or manual, not a static render.
- [ ] Every interactive/open/expanded state checked, not just the resting state.
- [ ] Evidence captured (screenshots, logs, command output) and referenced by path in the
      comparison record.
- [ ] Written comparison against every acceptance criterion completed — see
      `COMPARISON_TEMPLATE.md`.
- [ ] No unresolved console/runtime errors introduced.
- [ ] Reviewed / signed off before reaching a shared branch, per the project's own gate.
