---
# Path-scoped rule. Loads only when Claude touches files matching the globs below.
# Omit "paths" to make the rule always-on.
paths:
  - "[glob, for example src/main/**/*.java]"
  - "[another glob, optional]"
---

# [Rule title]

> Short, imperative rules that apply to the matched files. Keep it focused on one concern.

- [Rule 1]
- [Rule 2]
- [Rule 3]

## Examples (optional)
- Prefer: [good pattern]
- Avoid: [anti-pattern]
