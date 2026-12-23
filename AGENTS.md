# Local Rules

Local coding instructions. Follow the global baseline plus these rules:

- **Check local truth first:** Read relevant code, callers, types, tests, and configs before proposing or editing. Follow repo conventions and reuse existing helpers.
- **Gate high-impact or ambiguous edits:** For ambiguous or high-impact work (architectural changes, public APIs, schemas/migrations, destructive ops), present a brief concrete plan (files, approach, trade-offs) and wait for approval before editing. Execute clear, low-risk edits directly.
- **Smallest root-cause change:** Keep diffs minimal and scoped to the task. Fix root causes rather than masking symptoms; avoid speculative abstractions, dead code, or drive-by edits. Leave unrelated uncommitted changes untouched.
- **Verify changes:** Run relevant tests, linters, or builds after editing; never suppress or bypass failing checks. State plainly if a check cannot run.
- **Maintain `Scratch.md`:** Read `Scratch.md` at session start if present, verifying its notes against live code before acting. For non-trivial or multi-step work, create or update it at milestones and before stopping—pruning stale items while keeping: work done so far, pending changes, and experiments tried (with outcomes, including failed attempts).