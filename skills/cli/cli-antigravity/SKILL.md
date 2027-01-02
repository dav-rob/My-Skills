---
name: cli-antigravity
description: Run Google Antigravity CLI (agy) from another AI or script, discover available model and effort combinations, and return structured completion, quota and error feedback.
---

# Antigravity CLI

Use `agy`, not an editor launcher or `gemini`. Inspect `command -v agy`,
`agy --version`, `agy --help`, `agy models`, and `agy agents` as needed.
Most behaviour below was verified on 1.3.3 (2026-10-12). The stream-json protocol, model
listing, exit statuses and `--json-schema` behaviour were re-checked on 1.4.0 on 2026-10-16.
The CLI updates itself between runs, so record `agy --version` with every run and re-verify
after a change. Inference uses cached authentication; report an auth error to the caller
instead of opening an unattended login flow.
On 2027-01-01, 1.6.4 help, model listing and `agy usage` JSON were rechecked. Bounded
Hydrogen/high and Sonnet/high JSON smokes and exact-ID Hydrogen resume passed.
Unknown-ID rejection last passed on 1.6.1 on 28 December.
On 2027-01-02, the already-installed 1.6.7 passed catalog and usage discovery.
Its stream-json init echoed the explicitly selected Hydrogen/high and Neon/high
slugs. Effective reasoning effort was not separately echoed.

## Model and effort

`agy models` returns model slugs and display names. Many slugs already include
the effort, for example `gemini-3.8-flash-high`. Choose an offered combination,
then use `--model "$model_slug"`; `--effort "$effort"` can also express the
requested effort. Don't combine contradictory suffix/effort values: the CLI rejects
that itself, with exit 1 and an `ERROR` envelope before any inference (re-checked on
1.4.0). From 1.3.4 the changelog says `--model` also accepts a base model name without
`--effort` and picks that model's default thinking level; report that effort as unknown
unless the result states it. Verify the pair with a small non-mutating headless request
when exact support is uncertain.
The 1.5.31 notes change non-default family selection to use server-configured
effort defaults rather than always medium; explicit effort and saved family
choices still apply. Continue pinning an exact slug and effort.

The 1.5.30 parser advertises `none`, `low`, `medium`, `high`, `xhigh`, `max`, while
the 1.4.0 catalog offered low/medium/high variants (some families only low/high).
Newer catalogs can offer more: the 1.5.21 listing here offered Hydrogen and Neon
at low/medium/high/xhigh, and Sonnet 5.5 at low/medium/high. On 21 December,
1.5.30 also lists Helium at low/medium/high/xhigh, but no longer lists the
previously seen Argon Orchestrator. An Orchestrator is a different configuration
from a single model. The 1.5.12/1.5.13
notes also add Neon for API-key, ADC and enterprise-gateway routes; that does not
authorize changing authentication or enabling paid API access. Discover the active
route rather than assuming either catalog applies. Parser acceptance is not model support. Do not infer GPT-6.1 Sol
availability from a Codex/Cursor catalog or invent model variants. Reject or
report unsupported pairs rather than silently falling back. Report the selected
slug and effort separately to the caller.
The 2 January 1.6.7 catalog offers Hydrogen, Neon and Helium through
xhigh and Sonnet 5.5 through high; Sonnet 5.6 is absent from this route.

## Headless invocation

```sh
agy --print "$prompt" --model "$model_slug" --effort "$effort" \
  --output-format json --print-timeout 10m --dangerously-skip-permissions </dev/null
```

Run in the intended working directory. The bypass flag supports authorized YOLO
work and approves all tools, including writes and commands. `--mode` offers `plan`,
`accept-edits` and (from 1.3.5, per the changelog) `auto`, which approves edits and safe
commands but reviews commands that would leave the sandbox; `auto` was not tested
headless. `--mode plan` adds planning instructions; don't treat it as an enforced
read-only boundary.
The 1.5.7 release notes make Auto the default where available, including headless
runs without a saved mode. Select the mode explicitly when its behavior matters.
From 1.5.14, Auto can read outside the workspace without asking; 1.5.16 also
allows outside-workspace writes inside a version-controlled repository or changes
that only add content. Sensitive paths, replacement outside repositories, explicit
ask/deny rules and organization review requirements retain their restrictions.
Auto therefore does not confine file access to the working directory.
`--sandbox` restricts terminal execution and does not grant browser/tool approval.
Use permissions appropriate to the authorized task; don't silently widen global
allow rules to fix a headless denial. Successful inference alone doesn't establish
authenticated browser, Keychain or locked-screen GUI access.
Explicit deny rules and enterprise requirements for human review can still block
actions under the bypass flag (1.5.2); it is not authority to override them.
From 1.6.2, a saved `allow` no longer overrides a matching `ask` rule without
conversation approval. The 1.6.3 notes fix a startup race between the bypass flag,
admin controls and sandbox settings; remote permission presets take precedence.
These permission edges were release-reviewed, not exercised by no-tools smokes.
For bounded standalone work on 1.6.0+, pass `--no-server` as in the 1.6.4 checks.
The new shared server can intentionally outlive a caller; do not stop an existing
shared service as worker cleanup. Its default is off, but saved settings may differ.

For progress, use `--output-format stream-json`. To send prompts over stdin,
also set `--input-format stream-json`, omit `--print`, and serialize one NDJSON
message per turn with a JSON encoder:

```json
{"event":"user","message":{"content":"Reply with exactly: CLI_SMOKE_OK"}}
```

For one turn, write the message plus a newline and close stdin; the CLI finishes
that turn before exiting. For multiple turns, consume the current `result` before
sending the next message. Drain stdout and stderr while running; permission
notices can appear on stderr even when a response succeeds.

Set `--print-timeout` explicitly: this installed help reports default `0s`
(unbounded), despite documentation describing five minutes. Also enforce an
external deadline and reap owned children on cancellation. Pass arguments as an
array, not interpolated shell code. Close stdin unless intentionally maintaining
a streaming session.
On 1.6.6+, pass a nonnegative timeout. On 1.6.7, a negative duration stops with
exit 2 before inference. Exit 2 also applies when print flags precede `models`
or `agents`; run discovery subcommands separately from print mode.

For a local, unattended edit with a known test command, use `accept-edits`,
terminal sandboxing and an exact, session-only `permissions.allow` command rule
via `--settings`. Tell the worker to use native file tools for discovery and
reserve the terminal for that command. Explicit ask/deny rules still matter.
`--settings '{"useG1Credits":false,"modelProvider":""}'` keeps a subscription
invocation off AI-credit overage and the direct Gemini API provider.

Save `conversation_id` durably as soon as it appears on an `init` event, in
`step_update.conversation_id`, or in the terminal `result`, together with the working
directory, selected model/effort and active CLI profile. Retain it on timeout,
cancellation or parser failure; missing later metadata must not erase it.
Resume that exact ID with `--conversation`, after inspecting partial work.
From 1.5.16, `-r` and `--resume` are aliases, also advertised by 1.5.18 help.
Verify the returned `conversation_id` matches the requested ID before accepting a
resume. Before 1.5.20, headless runs could silently start a new conversation for
an unknown ID with exit 0. On 1.5.21, an unknown UUID returned exit 1, `ERROR`,
`finished_reason: "error"` and a not-found diagnostic with zero reported usage;
a valid resume retained its ID and recalled the preceding turn. An error can
still echo the requested ID, so ID equality alone does not establish success.
The 1.5.24 changelog reports a separate fix for print/interactive launches
automatically resuming unrelated interrupted conversations in the background.
That fix is included in installed 1.5.30, but this recovery edge was not induced;
a temporary working directory alone does not establish saved-session isolation.
The 1.5.28 notes report falling back to an available default when a resumed
conversation's previous model has left the catalog. For an exact-model resume,
rediscover the ID, pass it explicitly and inspect effective-model metadata when
available. Missing metadata leaves the effective model unverified. This provider
fallback is distinct from the manager's round robin and CLI-route failover;
the removed-model edge was not induced on installed 1.5.30.
From 1.6.4, new headless runs are hidden from Remote Control lists, notifications
and search until continued interactively or through ACP. `Show Headless Sessions`
controls their visibility in local `/resume` and Agent View, but exact-ID resume
and `--continue` remain unfiltered. A missing list entry does not establish that
history is absent; keep the captured ID. The exact-ID path was rechecked on 1.6.4;
the visibility settings were not changed or tested.
Read [follow-up.md](references/follow-up.md) for web access or schema-based resume, and
[structured-output.md](references/structured-output.md) before passing `--json-schema` or
relying on `structured_output`: a schema Gemini rejects fails every run.

## Feedback and limits

For JSON require exit 0 and `status: "SUCCESS"`. Extract `response`,
`conversation_id`, `usage`, `finished_reason` and any `error`. From 1.4.11,
`finished_reason` identifies an early stop: `print_timeout`, `interrupted`, or
`error`; it is omitted on normal completion. An early-stop reason makes a partial
answer timed out, interrupted or failed even if another field looks successful.
Preserve unknown reasons as incomplete rather than assuming success.
Other statuses, missing/malformed
JSON, cancellation and deadline expiry are failures or incomplete runs.
For stream-json the terminal envelope is `event: "result"` with the result under
`result`; this differs from Claude/Cursor's `type: "result"`. Intermediate
`step_update` events are progress only. Also inspect `denied_actions` and stderr:
1.3.3 returned exit 0 and `SUCCESS` with an empty response when required web reads
were denied. Preserve the provider outcome separately and report the task as
blocked/incomplete when a required action was denied. Assess unrelated denials
against the requested outcome rather than failing every warning automatically.
On 1.6.7, both Hydrogen/high and Neon/high returned exit 0, `SUCCESS`, an empty
response and a command denial in a bounded app task. A fresh pair with an exact
unit-test command grant and native file tools completed with no denials. Both
patches passed the independent acceptance checks. Review the task outcome and
denials alongside the terminal result.

Exit statuses seen on 1.4.0: 0 success; 1 a rejection by the CLI before any request
(invalid or contradictory model/effort, unknown `--agent`); 2 a print-mode usage error
such as `--print` with `--prompt-interactive`; 3 a provider request error returned with
an `ERROR` envelope (for example an invalid schema). Read the envelope, not the code alone.
The changelog (`agy changelog`, checked 2026-11-23) adds that 1.3.3 reports an
individual quota limit at once and words an expired sign-in as `Authentication expired.
Please log back in.`, that 1.3.6 cancels and retries a model request that stalls for five
minutes (so a run can take longer without failing), and that headless `-p` runs skip
subagent questions.
The published 1.5.0 notes report exit 3 plus an `AGY_ERROR` line and stderr
diagnostic when `--print-timeout` terminates background tasks; without an explicit
timeout print mode waits for that work. Exit 3 alone therefore does not establish
a provider error. In 1.5.5, shutdown after printing a result is bounded to 30
seconds; retain the external deadline and require process exit as well as a result.
The 1.5.13 notes fix JSON/stream-json results retaining an earlier attempt's
`ERROR` after a successful built-in retry. Assess the terminal envelope after
retries; an intermediate error is not necessarily the final outcome. This retry
case was not induced in the 1.5.18 smoke checks.
The 1.5.22 changelog fixes a terminal run error being overwritten by an older
conversation error in `result.error`. On older versions, preserve exit status,
`finished_reason`, the envelope and stderr together; do not diagnose the current
failure from `result.error` alone. The fix is included in installed 1.5.30, but
the stale-error case was not induced in the checks below.

Return `status`, `exit_code`, `model`, `effort`, `session_id` (conversation ID),
`usage`, `answer`, `error`, `finished_reason`, and retry/reset timing when reported. In a continued
session counters may be cumulative; don't sum cumulative results or double-count
thinking tokens included in output. Missing counters are unknown, not zero.

From 1.5.22, `agy usage --output-format json` reads allowance without starting a
conversation; this command was checked on 1.5.25. It returns a CLI-command report,
not a model-result envelope. Older versions can use `agy --print /usage`.
The 1.5.28 notes fix absent remaining counts being reported as zero; on older
versions a zero alone cannot establish exhaustion. The 1.5.29 notes also fix
interactive quota displays mistaking missing or count-based data for exhaustion;
1.5.30 fixes empty informational-only usage reports. Honor explicit limit errors
and preserve missing allowance as unknown. Don't send CLI-handled
slash commands in `--input-format stream-json`. Treat token usage and remaining
model quota/credits separately. Classify explicit quota/resource-exhausted,
rate-limit, context/output limit, invalid-model/effort, invalid request or schema
(`INVALID_ARGUMENT`, code 400: no retry helps until the request changes), authentication,
and network errors; preserve unknown errors rather than diagnosing every failure as
“out of tokens”. From 1.5.28, `NON_RETRYABLE_QUOTA_EXCEEDED` fails immediately
instead of being retried as transient rate limiting; preserve that distinction.
Honor reset/backoff and bound retries. Inspect partial edits
before another attempt; don't induce exhaustion, spend credits or switch accounts
to test recovery.
The 1.5.32 notes classify `third-party quota reached` as hard exhaustion even
without structured metadata; preserve an explicit diagnosis rather than retrying
it as a transient rate limit.
From 1.6.3, unavailable-model errors stop without retrying. Print mode marks TLS
certificate and unavailable-model errors non-retryable, and timeouts retryable.
That field does not authorize another attempt outside the caller's deadline or
retry budget. None of these failures was induced locally.

## Sources and verified scope

[Official headless guide](https://antigravity.google/docs/cli/headless/)
and [CLI reference](https://antigravity.google/docs/cli/reference).
Release-reported updates checked 2026-11-23: [1.4.11, 30 October](https://antigravity.google/docs/changelog/#rel-cli-1.4.11),
[1.5.0, 4 November](https://antigravity.google/docs/changelog/#rel-cli-1.5.0),
[1.5.2, 6 November](https://antigravity.google/docs/changelog/#rel-cli-1.5.2),
[1.5.5, 10 November](https://antigravity.google/docs/changelog/#rel-cli-1.5.5),
[1.5.7, 12 November](https://antigravity.google/docs/changelog/#rel-cli-1.5.7),
and [1.5.8, 13 November 2026](https://antigravity.google/docs/changelog/#rel-cli-1.5.8).
Reviewed 2026-11-30: [1.5.13, 19 November](https://antigravity.google/docs/changelog/#rel-cli-1.5.13),
[1.5.14, 20 November](https://antigravity.google/docs/changelog/#rel-cli-1.5.14),
and [1.5.16, 24 November 2026](https://antigravity.google/docs/changelog/#rel-cli-1.5.16).
Reviewed 2027-01-02 against `agy changelog` and the
[public 1.6.7 notes, 31 December 2026](https://antigravity.google/docs/changelog/#rel-cli-1.6.7).
Version 1.6.5 reports faster headless streaming, model quota-bucket metadata for
custom status lines and quota lookup after a profile email lookup fails. Version
1.6.6 reports retaining known resume IDs in early error envelopes, classifying
location eligibility failures as non-retryable and handling symlinked workspaces
in accept-edits mode. Version 1.6.7 improves content-filter diagnostics and
workspace-write decisions in Auto. Its swarm prompt discourages automatic
model switching after quota errors. These release-reported edges were not
induced. Version 1.6.2 reports
print-mode error/near-immediate-completion hang fixes, slash commands honoring
`--print-timeout`, and preserving an explicit `--model` after other setting changes.
Version 1.6.4 also reports rejecting incompatible shared servers and falling back
to standalone mode if the server is signed out or cannot be verified. These edges
were reviewed, not induced; the checks use `--no-server` and explicit model/effort.
Version 1.6.1 reports
fixes for print cancellation leaving tasks/pipes open, headless commands probing
`/dev/tty`/tmux, and queued follow-ups ignoring model/config changes. Those failure
edges were not induced; keep external deadlines and process cleanup.
In 1.5.25, user/workspace `PreToolUse` execution errors fail open;
intentional denial must exit 0 with `{"decision":"deny"}`. Organization-required
hooks remain fail-closed. The 1.5.27 notes fix hook denials on tools lacking static
permission resources; 1.5.30 makes exit-0 JSON with no `decision` use normal
permission checks. A broken local hook is not an enforced restriction.
On 1.6.4, Hydrogen/high and Sonnet 5.5/high returned `MODEL_USE_OK`, exit 0,
`SUCCESS`, usage and no early-stop reason or denied actions. Output tokens/wall
seconds: 177/9.33 and 12/5.88. Exact-ID Hydrogen resume recalled the previous
response (246 reported output tokens/6.53s; counters may be cumulative).
On 1.6.1, an unknown UUID returned exit 1, `ERROR`, reason `error`, not-found and zero usage
in 0.41s, while still echoing the ID. Checks used empty temporary workspaces,
`--no-server`, plan mode, terminal sandboxing, 35s print timeouts and 50s caller
deadlines. Workspaces remained empty.
Effective model/effort were not echoed. These checks establish connectivity and
tested resume cases, not app competence, file permission enforcement, background
recovery isolation or future subscription allowance.
Verified model listing, a `gemini-3.8-flash-high`/`high` JSON success, and invalid
effort returning exit 1 plus `status: "ERROR"`. Streaming success, `/usage`, and
a contradictory model/effort pair failing before inference were also verified.
On 1.3.3, stdin streaming, exact-ID resume in a fresh process, denied web actions,
authorized public web reads, and temporary/persistent web follow-up were verified.
See the follow-up reference for the limited structured-output observation.
On 1.4.0 (2026-10-16), model listing, stdin streaming with `--json-schema` through a real
eight-minute research run, the exit statuses above and the schema behaviour in the
structured-output reference were verified. `/usage`, exact-ID resume, denied-action
handling and remote control were not re-checked on 1.4.0.
Actual exhaustion and locked-screen GUI operation weren't verified.
