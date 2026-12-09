# Antigravity delegation

The [agy Codex port](https://github.com/Liam-McLaughlin-GH/antigravity-plugin-codex) supplies independent Gemini Neon and Carbon runs. Use a discovered standalone skill when the user requests agy or authorizes this delegation. If the skill is unavailable, continue the local playbook and report the missing model coverage. Keep private inputs within the user's authorized provider scope.

| At this point in the playbook | Invoke | Poteto's decisive check |
| --- | --- | --- |
| An investigation or feature decision has competing options | `$agy-investigate` with the question, constraints and relevant source observations | Use `$how` to verify current behavior. Test the assumption that changes the recommendation. |
| A support symptom has competing explanations | `$agy-support` with the symptom, observed evidence, source context and alternatives | Obtain the distinguishing observation from the authorized source. |
| A bug has a reproducer and implementation is authorized | `$agy-fix` with the recorded head, bounded task and focused test command | Inspect the complete patch including new files. Recheck the provider head, apply in a clean checkout and run the reproducer again. |
| A feature or UI change needs a QA matrix | `$agy-qa` with build, actors, diff and expected behavior | Execute the relevant browser, request, persistence and provider checks. Record which ran. |
| A PR handoff has an exact base and head | `$agy-review` with those revisions | Verify each finding against the same source or test. Record human or required provider reviews separately. |
| Babysitting uncovers a new CI failure | `$agy-ci` with comparable branch and base job logs | Run the smallest check that distinguishes a branch regression from a base failure. Routine polling needs no model calls. |

For background review or fix work, use `$agy-start` and retain the job ID and revisions in the existing handoff. At pickup use `$agy-status` and `$agy-result`. Use `$agy-resume` for an interrupted job or partial pair. Verify both successful receipts and the input SHA before reporting paired coverage. Keep narrowed retries explicit. The parent owns verification and external writes.

For example, for a localized route returning 404, the frontend playbook first identifies the owning route and expected destination. Give `$agy-fix` that route, the failing test and the source head. Open the original localized URL against the changed build to establish whether the redirect actually works.
