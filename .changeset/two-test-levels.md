---
"mattpocock-skills": minor
---

`tdd`, `to-spec` and `codebase-design` now share two test levels. An outer test goes through a public entry point, and the user approves its behaviour and expected result. A rule test gives one rule plain values, covers its edge cases and is the agent's choice. `to-spec` lists the outer behaviours in place of aiming for a single seam, and `codebase-design` deletes only true duplicates. A project's own test standard wins over all three.
