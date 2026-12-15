### Showpass backend fix

Use the agy fix route after identifying the failing service behavior and focused check. See [Antigravity delegation](../references/agy.md).

Use for scoped Django or backend work in `web-app`, including API behavior,
calculations, reports, tasks, data repair scripts, and backend CI failures.

1. Confirm the checkout path, Bitbucket remote, branch, and dirty state. Keep
   the user's active checkout intact. Use an isolated checkout for PR fixes,
   branch conflicts, or concurrent work.
2. Read the checkout's `AGENTS.md` and relevant architecture, standards, and
   domain docs. Follow workspace rules and do not inspect `web-k8s` unless the
   user grants permission for it in this turn.
3. Trace the real request/task/data flow through callers, models, services,
   serializers, and side effects. For financial, permission, or data repair
   paths, identify the trust boundary and exact record scope before editing.
4. Keep the change within the reported behavior and preserve existing API
   contracts, money/data safeguards, and error handling.
5. Verify with the narrowest relevant backend check that the user authorized.
   Check the original failing path and nearby callers when the blast radius
   requires it. State database, provider, and Production limitations plainly.
6. Review the final diff for unrelated edits and prepare a backend PR handoff
   using the current web-app template and title format. Keep local checks,
   Bitbucket CI, review, and deployment as separate states.

## Current service contracts

Read the checkout's `.agents/skills/service-rail/SKILL.md`. Its boundary/error,
consistency/lock/effect, and pattern references own the detailed contract.
Keep independently invoked services, queries, policies, and provider handlers
in their own single-class modules. File count alone is not a refactoring goal.
Use linear domain steps and explicit normalized values instead of request
objects or mutable per-call service state. Boundary-only task enqueueing stays
lock-free; the worker owns domain locks. Verify the operation against the
current Service Rail contract before applying these rules to legacy paths.

## Service design for Liam's PRs

Prefer a named service class with one clear public method for a business operation.
Keep related behavior together so a reviewer can follow the workflow from the call site.
When cases share a workflow but have different rules, pass a case-specific handler
to the service. A single service class is enough when the operation has one set of rules.

For example, in `VenueJournalService().record(PurchaseCompleted(basket))`, the writer
owns locking, venue ordering, and duplicate handling. The purchase handler decides
eligibility and builds the entry. A future refund handler should be able to reuse
the writer without adding a refund branch to `record()`.

Do not stage, commit, push, merge, run Production scripts, or claim manual QA
unless the user authorized that exact action. For a support hotfix, follow
[Showpass hotfix](./hotfix.md) as the outer workflow.

Reply with repo/branch, backend flow traced, files changed, checks actually
run, residual risk, and next action.
