---
description: Set up specsta in this repository — write .specsta.yml and the first onboarding docs
---

Load the `specsta` skill.

1. If `.specsta.yml` exists, show it and stop unless asked to change it.
2. Detect the spec tool. v0.1 supports OpenSpec only: `openspec/` must exist
   and the `openspec` CLI must run. Otherwise stop and say what is missing.
3. Propose `check` from the project's own scripts (package.json, Makefile, CI
   config). Ask for `check`, `branch` (default `{change}/{group}`) and `docs`
   (default `docs/onboarding`) in one round, showing the proposals.
4. Write `.specsta.yml`:

   ```yaml
   version: 1
   adapter: openspec
   check: "<answer>"
   branch: "<answer>"
   docs: <answer>
   review:
     verify: true
     rounds: 1
   ```

5. Run `check` once and report the result. A red check is reported, not fixed.
6. If the docs folder has no `index.html`, spawn the `specsta:reporter` agent
   for the first version (`references/report.md`, *First version*).
7. Commit both on a branch `specsta/init` and open a pull request. Never merge.
