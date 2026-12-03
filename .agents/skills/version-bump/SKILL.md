---
name: speedrun-version-bump
description: >-
  Ensures the @version header in Speedrun.user.js is incremented when making
  changes that have not yet been pushed to the remote repository. Always activate
  before or when editing Speedrun.user.js.
---

# Speedrun Version Bump

Whenever you modify `Speedrun.user.js`, ensure the `// @version` metadata header is incremented if the current version has already been pushed.

## Procedure

1. **Check the current pushed version vs. local version:**
   Run:
   ```bash
   git show origin/main:Speedrun.user.js | grep -m1 "@version"
   grep -m1 "@version" Speedrun.user.js
   ```
   (If on a branch tracking another upstream, compare against `@{u}` or `origin/main`.)

2. **Decide whether to increment:**
   - **Same version as `origin/main`:** Increment `// @version` in `Speedrun.user.js` (e.g., `1.169` → `1.170`).
   - **Already incremented relative to `origin/main`** (either in the working tree or in an unpushed local commit): Do **not** increment it again unless the user explicitly asks.

3. **Preserve formatting:**
   Keep the exact spacing of the userscript header line, e.g.:
   ```js
   // @version      1.170
   ```
