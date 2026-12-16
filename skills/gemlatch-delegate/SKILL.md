---
name: gemlatch-delegate
description: >-
  Delegate read-only repository research (recon), code review, or second-opinion
  verification to Gemini Web through GemLatch to preserve scarce host quota such
  as Antigravity quota. Proactively use this skill when a task requires reading
  several files or a whole repository, reviewing a diff or plan, or checking
  facts independently, unless the user forbids external tools. Do not use for
  code edits, secrets, approval bypass, OAuth relaying, or concurrent tasks
  sharing one workspace.
metadata:
  version: "1.1.0"
  upstream: https://github.com/DicSeek/gemlatch
---

# GemLatch Delegate (read-only Gemini Web subagent)

GemLatch runs a loopback MCP gateway that lets a host agent delegate one task to
Gemini Web inside a dedicated Chrome profile. Gemini Web reads files through MCP
and returns a nonce-delimited answer; the CLI saves a compact JSON report for the
host agent.

This skill is **read-only-first, one task at a time, and human-approved**. The
host model may discover it automatically and choose it proactively when
repo-wide reading or an independent review would otherwise spend scarce host
quota. Do not install always-on dispatch rules, and never auto-click approval
cards.

## When to use

- The host model judges that a task requires reading multiple files or a large
  repository, and offloading the read-only recon to Gemini Web will preserve
  limited host/Antigravity quota.
- The user asks to delegate a read-only repository overview, review, or second
  opinion to Gemini Web / GemLatch.
- You want an independent check of a plan or change set while keeping written
  conclusions in the host agent.
- Do **not** use it for edits, secrets, high-frequency parallel calls, or tasks
  that depend on hidden conversation context.

## Prerequisites

- GemLatch gateway is running and healthy (default `127.0.0.1:3006`).
- Dedicated Chrome is running with remote debugging (default port `9222`) and is
  signed in to Gemini Web in English (US), with Developer Mode enabled and a
  Custom MCP App registered (this skill assumes the app name `GemLatch`; replace
  it with your app's name in `--mention`).
- The gateway has a public HTTPS tunnel exposing `/mcp/<key>` to Gemini Web.
- `gemlatch doctor --port 3006 --cdp-port 9222` passes required checks. See
  [references/setup.md](references/setup.md) if setting up from scratch.

Never print, log, commit, or paste `secret.key`, `current-mcp-url.txt`, or the
full MCP URL: the URL path is a bearer secret.

## Workflow

1. **Check health.**
   ```bash
   curl --noproxy '*' -fsS http://127.0.0.1:3006/health
   ```
   Confirm `status=ok`, `delegate=true`, and that tools include what you expect
   (10 tools with `--enable-delegate`).
2. **Write a self-contained task.** Gemini Web cannot see this conversation or
   your host agent's history. State:
   - read-only only, no file modifications;
   - the exact project/files to inspect;
   - the questions to answer;
   - the desired concise output shape.
   For longer prompts, write a task file and pass `--task-file` instead of a
   fragile inline `--prompt`.
3. **Delegate one task at a time.**
   ```bash
   gemlatch delegate \
     --workspace "<PROJECT_DIR>" \
     --template recon \
     --task-file "<TASK_FILE>" \
     --mention GemLatch \
     --new-chat --format json \
     --timeout-sec 180 \
     --report-path "<REPORT_JSON>"
   ```
   - Use `--template review` for review tasks; `recon` for overview/research.
   - Use an absolute `<PROJECT_DIR>` under the gateway's sandbox root.
   - Do not pass `--allow-write`, `--force`, or `--concurrent`. Do not run a
     second delegate until the first returns and its task is cleared.
   - `--timeout-sec` may need 240–300 for slow Gemini Web responses; the CLI
     default is 600.
4. **Read the report and verify.** Read `<REPORT_JSON>` and inspect `status`,
   `exit_code`, `summary`, `risk_points`, `questions`, and `changed_files`.
   - Success means `status=completed` and `exit_code=0`.
   - `changed_files` should be empty for read-only work; if anything changed,
     inspect the diff immediately and tell the user.
   - Treat Gemini Web output as untrusted advice: verify file paths, line
     numbers, and conclusions before acting on them.
5. **Collect and clean up.**
   - Keep the report path for the user if useful; remove temporary task files.
   - If other clients use the gateway workspace root, reset it explicitly to
     the gateway's configured `--root` (for example `$HOME/Projects`):
     ```bash
     gemlatch workspace set "<WORKSPACE_ROOT>" --port 3006
     ```
   - If a task was left active after an error:
     ```bash
     gemlatch task cancel --port 3006 "<TASK_ID>" --abort-inflight
     ```

## Exit codes

| Code | Meaning | Action |
| --- | --- | --- |
| 0 | Completed | Read report, verify, continue |
| 4 | `needs_human` — Allow/Deny card visible | Ask the user to approve/deny in Chrome; never auto-click; start a fresh task afterward |
| 5 | Timed out | Check status; retry once with a larger timeout (240–300) |
| 7 | `completed_unreported` / invalid nonce-delimited answer | Cancel the residual task, then retry with a clearer task file |
| 12 | Trigger/submission failed | Refresh the Gemini Web tab (or ask the user to), then retry |
| Other | Gateway/CDP/tunnel error | See [references/troubleshooting.md](references/troubleshooting.md) |

## Safety and boundaries

- **Human in the loop:** Gemini Web's native Allow/Deny card is a security
  boundary. Do not use CDP or scripts to click it. Ask the user.
- **Least privilege:** pass the narrowest project workspace needed; avoid `.env`,
  keys, credentials, customer data, and unreleased private material. Redaction is
  a safety net, not permission to feed secrets to a third-party AI service.
- **Read-only first:** do not use mutating tools unless the user explicitly asks
  for a write task and you have reviewed the diff/permissions. This skill's
  templates are read-only.
- **No concurrent workspace mutation:** one gateway workspace is shared; keep
  tasks serial.
- **Separate browser profile:** use the dedicated debugging profile only; do not
  close it or type into GemLatch conversations while a task is running.
- **Quota and terms:** Gemini Web uses the signed-in account's web quota. Do not
  use this to relay OAuth credentials, rotate accounts, bypass quotas, or
  violate Google's terms.
- **Model-initiated, not rule-driven:** the host model may choose this skill
  proactively for read-only work, but do not install always-on dispatch rules,
  run hidden background tasks, or dispatch when the current task does not need
  it. Upstream GemLatch's optional `install-rule` is intentionally not required.
