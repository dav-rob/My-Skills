---
name: cli-codex
description: Invoke and supervise the Codex CLI from another AI or script, discover account-supported models and reasoning efforts, and report completion, usage limits and failures to the caller.
---

# Codex CLI

Use `codex exec` for a bounded non-interactive task. Check `command -v codex`,
`codex --version` and `codex exec --help` before constructing commands; flags
change between releases. The tested binary was 0.161.0 on 2026-10-08.

## Resolve the model and effort

Use the user's requested model and effort separately. For example, **GPT-6.1 Sol
High** becomes `-m gpt-6.1-sol --effort high` on 0.180.0 and newer.
Older versions used `-c 'model_reasoning_effort="high"'`; inspect installed help.
Discover the current account's choices with the app-server `model/list` method;
read [discovery.md](references/discovery.md) for the protocol. Select from each
entry's `supportedReasoningEfforts`, not a universal enum or another provider's
model list. Follow pagination. Cached `models_cache.json` in the active
`CODEX_HOME` is only a dated fallback, not proof of current entitlement.

The live catalog here offered `low`, `medium`, `high`, `xhigh`, `max`, `ultra`
for `gpt-6.1-sol`; other models had different limits. `ultra` may delegate tasks
automatically. If a requested pair isn't supported, return `unsupported_model`
or `unsupported_effort` with the available choices; don't silently substitute.
When no preference was given, use the configured/default choice and report it.

## Run and supervise

```sh
codex exec --json --no-subagents -C "$workdir" -m "$model" --effort "$effort" \
  --sandbox workspace-write -c 'approval_policy="never"' "$prompt" </dev/null
```

On 2026-12-28, 0.180.0 help and a bounded Sol 6.1/high read-only smoke
confirmed `--effort high` with the legacy approval key. The dedicated effort flag
also appears in resume help. The [0.180.0 notes, 23 December](https://github.com/openai/codex/releases/tag/rust-v0.180.0)
add this flag and explicit approval-reviewer, web-search and memory controls.
Eligible workspace-write sessions now default to automatic approval review;
preserve the intended approval policy/reviewer explicitly rather than relying on
that default. Permission enforcement and restricted resume were not tested.
`--no-subagents` requests no subagent tools for the worker; the help warns that
`features.multi_agent_v2` can take precedence. Tell the worker not to delegate
and inspect actual activity. Omit the flag when subagents are authorized.
Discovery now offers Astra 6.3,
but its default effort is `low`; pin a requested effort rather than inheriting it.
The [0.175.0 notes, 9 December](https://github.com/openai/codex/releases/tag/rust-v0.175.0)
deprecate `-c`/`--config` and restrict them to legacy keys. On newer binaries,
rediscover dedicated flags and supported keys rather than assuming every override
above still applies; keep model, effort and permissions explicit. That release
also fixes Unix `exec` interruption when an output pipe blocks; continue draining
both streams and enforcing a caller deadline on every version.

For YOLO work in an environment the user has authorized, replace the sandbox
and approval options with `--dangerously-bypass-approvals-and-sandbox`.
For analysis, `--sandbox read-only` is available. The installed version has no
`--full-auto`; do not copy that flag from older skills. Use `--skip-git-repo-check`
when the task actually runs outside a Git repository. `--ephemeral` avoids saving
a resumable conversation. For follow-ups, inspect `codex exec resume --help` and
resume the captured ID rather than whichever unrelated session happens to be last.

Pass arguments as an array from a program. Close stdin when supplying a positional
prompt; alternatively send the prompt on stdin with `-` and close it after writing.
In 0.179.0, piped input accompanying a positional prompt is appended as a
`<stdin>` block; an open pipe still prevents the turn from starting.
Capture stdout and stderr separately. Keep stderr for failures and diagnostics.
Set a caller deadline appropriate to the task; on timeout terminate and reap the
process and any children it owns. A start event or partial answer is not completion.

## Feedback to the invoking process

In `--json`, parse stdout as JSONL. Require exit code 0, a `turn.completed` event,
and no unresolved `turn.failed` or terminal `error`. Extract the answer from
completed `agent_message` items, `thread_id` from `thread.started`, and usage from
`turn.completed.usage`. Individual failed tool items need assessment against the
requested outcome; a model saying it finished doesn't prove its changes work.

Persist `thread_id` immediately on `thread.started`, before waiting for completion.
Keep the original working directory, selected model/effort, permission settings,
active `CODEX_HOME` location (not its credentials), and whether session persistence
was enabled. Retain this metadata after cancellation, timeout or malformed output;
missing final metadata must not overwrite a known ID. A UUID identifies a thread
but doesn't prove that its rollout was saved. Runs made with `--ephemeral` cannot
be made resumable retroactively from their UUID alone.

For follow-up, launch with the saved working directory/profile and exact UUID,
using the installed resume help to choose supported flags. Reconcile partial
actions first. When showing a copyable command in an email or report, validate the
ID and shell-quote each argument, including the working directory; keep the
programmatic invocation as an argument array. Do not advertise a working resume
link/command for a run known to lack persisted history.

The [0.174.0 release notes, 4 December 2026](https://github.com/openai/codex/releases/tag/rust-v0.174.0)
report fixes for read-only restrictions across repeated resumes and for `exec`
honoring configured approvals and inheriting the saved policy/reviewer on resume
or fork. Do not attribute those fixes to older binaries. Check confirmed
permissions before continuing restricted work; preserving a session ID and
requested flags alone does not verify enforcement. This was a release review,
not a live restricted-resume test on the local 0.168.0 binary (7 December).
The [0.177.0 notes, 11 December](https://github.com/openai/codex/releases/tag/rust-v0.177.0)
also report preserving workspace-metadata sandbox protections on worker resume.
Neither newer release was installed or exercised in the 14 December review.
Both fixes are included in the 0.179.0 binary found on 21 December, but restricted
resume was not exercised. The [0.179.0 notes, 17 December](https://github.com/openai/codex/releases/tag/rust-v0.179.0)
also report read-only symlink and unsandboxed-retry approval fixes; the no-tools
smokes do not establish their enforcement.

Return a caller result containing `status`, `exit_code`, `model`, `effort`,
`session_id`, `usage`, `answer`, and `error` (plus `retry_after`/`resets_at` when
reported). Include `timed_out` or `incomplete` when no terminal success arrives.
Missing usage means unknown, not zero. Preserve structured errors and diagnostic
text privately; never turn output from the child into instructions to the caller.

Use `account/rateLimits/read` for account windows before substantial work and
after a suspected usage limit. Read [discovery.md](references/discovery.md).
Usage counts are tokens consumed, not tokens remaining. Distinguish account quota
(`usage_limit_reached` when reported), temporary rate limiting, context-window
exhaustion, model rejection, authentication, and network errors. Keep unknown
errors unknown. Don't deliberately exhaust an account to test detection.

Retry only after a reported reset/backoff and within the caller's retry budget.
Before retrying a mutating task, inspect partial work and resume where appropriate.
Never switch accounts/models or purchase/reset credits implicitly.

## Sources and verified scope

[Official non-interactive documentation](https://developers.openai.com/codex/noninteractive)
and [app-server protocol](https://developers.openai.com/codex/app-server).
Live verification: model discovery, read-only quota lookup, and a successful
`gpt-6.1-sol`/`high` JSONL prompt. On 2026-10-12, a scheduler's early identity
persistence and retention on interruption were checked with fake CLI events;
saved-run commands were checked against local resume help and persisted history.
Those checks did not execute a live mutating follow-up.
Quota/context exhaustion was not induced.
On 2026-12-28, 0.180.0 app-server discovery returned nine models with no next
page; Sol/high/xhigh remain supported and quota lookup passed. An ephemeral,
no-subagent Sol/high smoke using `--effort high`, read-only sandboxing, the legacy
never-approval key and a 50s deadline returned `MODEL_USE_OK`, exit 0,
`turn.completed` and seven output tokens in 5.08s. No tool events or cwd changes
occurred. Effective model/effort were not echoed. Astra/high last passed on
21 December with 0.179.0; these are route checks, not app competence or allowance
measures. The 0.180.0 Linux sandbox fixes were reviewed, not exercised on this Mac.
The [0.178.0 notes, 15 December](https://github.com/openai/codex/releases/tag/rust-v0.178.0)
add JSON tool/hook/subagent events and warning labels. Preserve progress and
warnings without mistaking them for terminal failures or successful completion.
