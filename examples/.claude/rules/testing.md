---
paths:
  - "src/test/**/*.java"
  - "**/*.test.ts"
  - "**/*.spec.ts"
---

# Test rules

These rules load only when Claude works with test files.

- Keep tests deterministic; no reliance on wall-clock time, random seeds, or network.
- Prefer existing fixtures and helpers over new custom setup.
- One behavior per test; name tests after the behavior, not the method.
- Assert on observable outcomes, not internal call order, unless the order is the contract.
- Run the narrowest test command that proves the change before reporting done.
