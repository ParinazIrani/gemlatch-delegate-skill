# Read-only review task (example for `--task-file`)

You are an independent read-only code reviewer. Do not modify, create, or delete
any file. Do not run mutating commands.

Workspace: the repository selected by the gateway workspace.

Review focus: replace this line with the change set, files, or feature to review
(for example: authentication middleware, payment retry logic, a recent diff).

1. Call `get_pending_task` and follow its instructions.
2. Use read-only tools to inspect the relevant files and surrounding context.
3. Report findings grouped by severity:
   - **Blocker**: correctness/security bug or data loss risk.
   - **Should fix**: likely bug, race, regression, or missing test.
   - **Question**: assumption worth confirming.
4. For each finding, include: relative file path and line, what is wrong, why it
   matters, and a minimal suggested direction (do not apply it).
5. If you find no blockers, say so explicitly and list what you checked.
6. Finish by calling `report_task_done` with a concise summary and
   `changed_files: []`. Never invent files or line numbers.
