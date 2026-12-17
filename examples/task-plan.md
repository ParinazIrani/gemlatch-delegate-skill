# Read-only planning task (example for `--task-file`)

You are a read-only planning subagent. Do not modify, create, or delete any file.
Do not run mutating commands. Another model will verify your plan against the
repository and will perform all edits itself.

Workspace: the repository selected by the gateway workspace.

Goal: replace this line with the feature, refactor, or bug fix to plan.

Constraints:
- replace with scope, compatibility, and dependency constraints.

Acceptance criteria:
- replace with the concrete checks that must pass.

1. Call `get_pending_task` with the task id from the prompt and follow its
   instructions.
2. Use read-only tools (`workspace_snapshot`, `code_outline`, `code_search`,
   `batch_read`, `git_diff`) to inspect the relevant files and surrounding
   context. Do not guess about files you have not read.
3. Return a concise, structured plan with these sections:
   - **Assumptions**: facts you inferred and facts you could not verify.
   - **Plan**: ordered steps with relative file paths and symbol names.
   - **Risks**: regressions, edge cases, migration or security concerns.
   - **Open questions**: decisions the host model or user must confirm.
   - **Verification**: concrete test/build/check commands already present in the
     repository, plus manual checks if needed.
4. Keep the plan minimal and executable. Do not propose unrelated refactors,
   destructive commands, secret access, or edits outside the stated scope.
5. Finish by calling `report_task_done` with a summary of no more than 150 words
   and `changed_files: []`.
