# Handoff — weekly model and CLI maintenance, 21 December 2026

## Current objective

Pass complete. Preserve Sol 6.1/high (xhigh for justified escalation), Sonnet
5.5/high, Hydrogen/high and the direct Sol 6.1/xhigh weekly assessor. No delegation
or rotation-state change occurred.

## What was done

Published normally to origin/main:

- `602e666`: Codex 0.179.0/Claude 2.1.353/agy 1.5.30 workflow compatibility,
  headless completion/resume/allowance guidance and current route checks.
- `1cfa7f9`: daily Hydrogen/high and new Helium high/xhigh public evidence.
- `89ef1b3`: Neon/high coverage correction after a structured final audit found
  the row missed in a truncated console summary; includes a bounded high smoke.

No recommendations changed. AA Coding Agent Index v2.1 still comprises
FrontierCode-AA 2.0, SWE-Atlas-QnA-AA and Terminal-Bench 4.1. All 94 unique
configuration objects were recovered from public RSC chart props. Eight retained
capability scores/harness versions are unchanged; displayed output/time/API-cost
means are unchanged. Astra cacheTokens/cacheHitRate changed. New
`docs/model-scores/2026-12-21.json` stores six rows: Hydrogen/high, Neon/high,
Helium/high/xhigh and revised Astra/high/xhigh, referring to the previous snapshots.
Source SHA256: `d987a1a6ff2d0f1634b70ecc89ea082f3373dc9e3ab740d06092ba4d8576b602`.
No evaluation/run dates were supplied; retrieval is not a run date.

Hydrogen/high: 37.6/54.6/59.1% implementation/repository/terminal, 92.8k output,
19.8min, $2.24 API/task. Neon/high: 41.4/59.4/64.6%, 79.9k, 23.4min, $4.10.
Both use agy 1.5.8. Helium/high: 35.1/46.0/59.6%, 58.0k, 13.8min, $1.27;
xhigh: 39.7/51.1/59.6%, 81.6k, 15.7min, $1.72, reported agy 1.6.0.
Different efforts/harnesses, API pricing and subscription allowance remain distinct.
Daily Sol 6.1/high/xhigh, Sonnet/high and agy-Sonnet matched rows remain absent.

## Current state

No binaries/dependencies deliberately installed/upgraded, accounts changed, credits
bought or paid fallback enabled. Codex app-server returned nine models in one page,
including newly offered Astra 6.3, whose default effort is low. Sol/high/xhigh and
Sonnet/high discovery pass. Codex quota and agy models/usage JSON reads pass.
Native Claude auth exit 1/loggedIn false; no inference or unattended login attempted.
Its configured agy Sonnet alternative works. agy lists Helium at low through xhigh;
neither old Argon single-model nor Argon Orchestrator is listed.

Sol/high and Astra 6.3/high smokes: MODEL_USE_OK, exit 0, turn.completed, usage,
no terminal error; seven output tokens each, 7.42s/8.19s. Codex ephemeral,
no-subagent request, read-only sandbox, legacy never-approval key, 50s deadline.
Skill-icon/state-database warnings were non-terminal. No tool events or cwd changes.
agy Hydrogen/high, Sonnet/high, Helium/high and Neon/high: MODEL_USE_OK, exit 0,
SUCCESS, usage, no early-stop reason/denials. Output tokens/wall seconds:
114/9.49, 12/9.75, 93/5.15, 106/7.33. Fresh-process Hydrogen resume recalled the
previous response with the same ID: 176 reported output tokens/6.19s (possibly
cumulative). Unknown UUID: exit 1, ERROR/reason error/not-found, zero usage/0.71s;
still echoed the requested ID. Empty temp cwd, plan mode, terminal sandbox,
35s print/50s caller deadlines. Effective model/effort were not echoed by result
events. These are route checks, not app competence. No representative app trial ran.

Only cli-codex, cli-claude, cli-antigravity and model-use were explicitly audited/
reinstalled through skillstrap across eight configured paths. Four format/static
audits passed. All 88 files, normalized bodies/supporting bytes, flat names,
commit/tree pins and 32 gh listing entries pass. Codex/Claude pin:
`1cfa7f9d12a2608a9ede19bf72ff7edd43c5049f`; Antigravity/model-use:
`89ef1b30db7aec4d29161b21190256a089535ed1`. The different pins are intentional;
unchanged Codex/Claude bodies were not reinstalled after the evidence correction.

## Important discoveries

Codex legacy effort/approval overrides still work on 0.179.0 despite deprecation.
`--no-subagents` can be overridden by multi_agent_v2 per help; require no delegation
in the assignment and assess actual activity. Piped stdin accompanying a prompt
is appended, so close it before waiting. Release review through 0.179.0 includes
JSON progress/warning events and permission fixes, not live enforcement validation.
Claude 2.1.353 introduces earlier_results; help describes system-prompt snapshot
reuse on resume. Account-switch/API migration flags are not unattended recovery.
Current fixes are installed but untested while signed out.
agy public changelog now reaches 1.5.30, matching the command. Installed 1.5.28–30
include removed-model default fallback, non-retryable quota handling, quota display,
hook and external schema-reference fixes. Do not conflate model substitution,
CLI failover and round robin; missing effective metadata remains unknown.

## Problems / blockers

Native Claude still needs user login. Do not diagnose the old November timeout as
exhausted quota or retry inference before auth changes. Astra and Helium now pass
smokes but have no representative local app assessment; do not replace workhorses.
skill-creator quick_validate.py still cannot import PyYAML. No dependency installed;
GitHub format dry-run, relative links and installer format/static audits passed.
Existing license/tag-protection advisories and grouped CLI preview directory warnings
remain; actual flat copies and listings pass.

The first Antigravity install hit a 180s caller timeout, partially updating the first
destination (including inconsistent support bytes). No owned processes remained.
One full audited retry completed in 37.39s; model-use installed in 40.24s. All copies
were subsequently verified. No partial installation or push failure remains.

## Validation and dashboard

All 42 dashboard tests passed with warnings as errors. Dashboard /healthz and home
pass; exact served HTML equals canonical rendering. Assessment 2026-12-21, all four
recommendations, repeating rotation, 12 public configurations, 72 displayed numeric
cells, harness versions and seven reason rows match. One existing 127.0.0.1 listener
PID 1940; no repair/restart. No installer/runtime or dashboard-code change required
a broader suite. GitHub publish dry-run, relative links and diff checks pass.

## Files currently being worked on

None after this separate handoff commit; trust Git status for later work.

## Relevant recent commits

`602e666`, `1cfa7f9`, `89ef1b3`; previous handoff `acba749`.

## Immediate next steps

Read memory/handoff/Git first. Compare November base, 14 December delta and latest
21 December snapshot; do not miss the new Neon/high row. Discover installed versions
without upgrading. Recheck native Claude auth once on a later run. Test changed
routes or credible challengers with bounds; retain choices absent app evidence.
Verify dashboard health and canonical content every pass, including no-change passes.

## Things not to do / re-investigate

Do not infer absence from truncated output, turn smoke results into competence or
allowance measurements, silently substitute models/efforts, change accounts, buy
credits, upgrade binaries, reinstall unchanged skills or bypass an audit. On install
timeout inspect partial files/processes and preserve logs before any bounded retry.
