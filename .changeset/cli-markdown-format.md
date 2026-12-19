---
"releaseproof": minor
---

Add `--format markdown` to `releaseproof check`, printing the same Markdown report the GitHub Action writes to its job summary (without the run link). `--json` remains an alias for `--format json`, and `--report` keeps writing JSON regardless of format.
