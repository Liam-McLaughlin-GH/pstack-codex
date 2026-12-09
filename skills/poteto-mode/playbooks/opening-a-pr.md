### Opening a PR

Use the agy review route once the base and head are fixed. See [Antigravity delegation](../references/agy.md).

This is the handoff at the end of another playbook. It prepares a review
package. It does not silently grant remote write access.

Worktree:

- Work in the isolated checkout named by the user. Keep unrelated dirty files
  out of the patch.
- Use a fresh local branch or worktree when branch ownership is unclear.
- Do not reset, remove, or apply a patch over another user's checkout.

Commits:

- Keep commits small and ordered. Each commit should tell one part of the
  story and pass its focused check.
- Stage named files only. Keep local audit trails out of the tree unless the
  reviewer needs them.
- Before a commit, run the prose and comment checks requested by the project,
  including `$technical-writing`, `$unslop`, and `$no-comments` when those
  skills are available. Record `NOT RUN` with the missing capability when one
  is unavailable.

Review package:

- Use a conventional imperative title such as type(scope): subject.
- The body contains Why, Scope, Tradeoffs when needed, Blast Radius, and
  Verification. List real commands and outcomes.
- Attach screenshots or videos only when the matching surface produced them.
  A missing surface is BLOCKED, not a fabricated artifact.

Forge gate:

1. Resolve the selected forge adapter before any remote operation. A local
   fake adapter is the default in tests.
2. A local review package is ready when the local diff, exact head SHA, checks,
   and proposed body are recorded. Preparing it does not require forge
   authorization.
3. Push, PR create, ready, edit, comment, merge, auto-merge, and deployment
   are separate operations on the remote surface. They require authorization for the exact
   operation and must be explicitly authorized individually. One authorization does not
   imply the others.
4. If a remote operation lacks authorization, return its canonical external
   status as `NOT RUN`. Carry `local_handoff_ready: true` when the local
   package is complete. Do not leave a watcher or retry loop active.

UNSUPPORTED-SEAM: no implicit forge, PR, video, or deployment adapter exists.
The local handoff is the safe fallback.

At final handoff, release the task branch for checkout in the user's IDE. In a linked
worktree you created for the task, confirm the expected branch is checked out,
all task changes are committed, and `git status --porcelain` is empty. Once
all work using that checkout has finished, run `git switch --detach` there.
Verify with `git worktree list --porcelain` that the branch is free. Leave the
user's checkout alone. If edits or ongoing work keep the branch occupied,
report the branch, worktree path, and reason.

Reply with worktree state, ordered commits, title and body path, checks,
authorization state, and the next operation.
