# Read-only recon task (example for `--task-file`)

You are a read-only research subagent. Do not modify, create, or delete any file.

Workspace: the repository selected by the gateway workspace.

1. Call `get_pending_task` with the task id from the prompt and follow its
   instructions.
2. Use read-only tools (`workspace_snapshot`, `code_outline`, `code_search`,
   `batch_read`, `git_diff`) to inspect the project.
3. Answer these questions in at most 6 concise bullets:
   - What is the project's purpose?
   - What are the main directories and entry files?
   - How is it built/run according to README or package/build files?
   - Which files are the best starting points for a new contributor?
   - List any risks, missing docs, or assumptions you could not verify.
4. Cite relative file paths and line numbers where useful. If something is not
   in the repository, say so instead of guessing.
5. Finish by calling `report_task_done` with a summary of no more than 120 words
   and `changed_files: []`.
