# Handoff — weekly model and CLI maintenance, 28 December 2026

## Current objective

Pass complete. Preserve Sol 6.1/high (xhigh for justified escalation), Sonnet
5.5/high, Hydrogen/high and direct Sol 6.1/xhigh weekly assessment. No delegation,
rotation-state changes, binary/dependency upgrades, login/account changes, paid
fallback or unrelated skill edits.

## What was done

Published normally to origin/main:

- `dee9fc3`: Codex dedicated effort flag and approval-default guidance; Claude
  alias migration while keeping explicit 5.5; agy effort, standalone/shared-server,
  hard-quota and headless lifecycle compatibility.
- `99d7730`: current capability/efficiency tables and selection reasons, plus
  eight-row `docs/model-scores/2026-12-28.json` public-data delta.

AA v2.1 benchmarks unchanged: FrontierCode-AA 2.0, SWE-Atlas-QnA-AA and
Terminal-Bench 4.1. Recovered 107 configurations from 109 chart objects, with no
conflicting duplicate scores/means/versions. Source HTML SHA256:
`d9e482824f2b447e7b4a21157151ba9b44eea7df47eee76a28b23b43b1469d69`.
Compare the November base, December 14, December 21 and new December 28 snapshots.

Neon/high repository understanding changed to 59.7%; Neon/xhigh terminal work is
65.7%, with reported API cost now $9.96/task. Hydrogen capability scores stay;
updated high output/time/API cost: 93.0k/19.0min/$2.25, xhigh: 198.0k/32.0min/$4.42.
No explanation for each board revision or evaluation/run dates was supplied.

Added selected fallback-enabled Sonnet 5.6 high/max and Opus 5.6 high/xhigh.
Implementation/repository/terminal percentages: Sonnet high 51.1/51.6/58.1,
max 49.9/54.3/67.7; Opus high 53.7/57.8/64.6, xhigh 54.5/58.1/66.7.
Output/minutes/API dollars: 39.9k/17.6/1.00, 145.5k/42.1/3.93,
37.2k/18.2/2.06, 59.8k/24.3/3.11 respectively. These are not pure-model results.
AA reports Claude 2.1.351 for Sonnet and 2.1.348 for Opus, earlier than the public
2.1.354 rollout on 21 December. Preserve reported versions; do not invent dates.
Matched daily Sol/high/xhigh, Sonnet 5.5/high and agy-Sonnet remain unscored.

## Current state

Local versions: Codex 0.180.0, Claude 2.1.358, agy 1.6.1. Read-only Codex model
and quota discovery pass: nine models/no next page, Sol/high/xhigh supported;
Astra 6.3 defaults low and now advertises persistent as well. Claude initialization
resolves `sonnet`/`opus` to exact 5.6 IDs with low through max effort, but auth
returns exit 1/loggedIn false. No native inference/login attempted. Pin the user's
`claude-sonnet-5-5` choice rather than inheriting migration. agy offers Sonnet 5.5
through high and Hydrogen/Neon/Helium through xhigh; no Sonnet 5.6. Model listing
and usage JSON return successfully. Missing effective effort/allowance is unknown.

Sol/high no-tools smoke: new `--effort high`, exit 0/turn.completed/MODEL_USE_OK,
7 output tokens/5.08s, no tool events/cwd changes. Ephemeral, no-subagent request,
read-only sandbox, legacy never-approval key, 50s caller deadline. This validates
invocation, not restricted resume or permission enforcement.

agy 1.6.1 Hydrogen/high and Sonnet 5.5/high: exit 0/SUCCESS/MODEL_USE_OK, no
stop reason or denied actions. Output tokens/wall seconds: 199/6.68, 12/4.85.
Fresh-process exact-ID Hydrogen resume recalled the prior response: 264/4.86
(counters may be cumulative; not added). Unknown UUID: exit 1/ERROR/reason error,
not-found/zero usage, 0.41s; still echoes ID. Empty temp cwd, --no-server, plan mode,
terminal sandbox, 35s print/50s caller bounds. Effective model/effort not echoed.
No app trial ran; Astra/Helium/Neon high smokes last passed on 21 December.

Only cli-codex, cli-claude, cli-antigravity and model-use were explicitly audited
and reinstalled by skillstrap, all eight configured paths. All four pin
`99d7730d313dc35f3fd22f388d1989c274ab0942`. All 88 files, normalized bodies,
support bytes, flat names, source tree/commit pins and 32 gh listing entries pass.
Codex tree: f441dbc76ca8afea33dd1d35c0c41fbe99b09d10;
Claude: 9138d16e56508ae440c1c9e673e926c61f35612f;
agy: 1298adcfa166d0c3d8369ad940c343e5e2faaeaf;
model-use: 1edd54ea88f16f632c626ca5b5a259ed82704ee7.

## Important discoveries

Codex 0.180.0 adds dedicated --effort (also in resume help), explicit reviewer,
web-search/memory controls and new eligible workspace-write approval defaults.
Legacy never-approval override still works in the no-tools smoke; enforcement
was not tested. Claude 2.1.354 changes most aliases and saved picks to 5.6 with
medium defaults; explicit IDs/settings remain important. Its schema/content-filter
and background worktree/resume fixes were reviewed, not exercised while signed out.

Primary agy changelog reaches 1.6.4, but local is 1.6.1 and public docs still
stop at CLI 1.5.30. Later release dates unavailable. Installed changes include
server-configured effort defaults, shared-server/no-server selection, hard
third-party quota classification, print cancellation cleanup and queued follow-up
model/config fixes. Those failure edges were not induced. Do not treat newer
changelog entries as installed behavior. Cursor/OpenCode had no relevant trigger.

## Problems / blockers

Native Claude requires user login. Its agy Sonnet 5.5 alternative works; 5.6
challengers have no available native inference/app trial. Do not retry the old
November timeout or diagnose it as quota. skill-creator quick_validate.py still
cannot import PyYAML; no dependency installed. GitHub format dry-run, relative
links and installer format/static audits pass. Existing license/tag advisories
and grouped CLI preview warnings persist; actual flat files/listings pass.

Claude install first passed audit and completed three destinations, then hit a
GitHub blob connection reset in destination four (its pin was already updated).
Inspected all partial pins/references and found no remaining install process.
One full audited retry passed in 13.53s; Codex 15.72s, agy 14.01s, model-use 14.36s.
All final copies verified. No partial install, failed push or dashboard blocker
remains. Original failure and retry logs were retained in the run's temporary
weekly-model-20261228 directory; do not rely on temporary logs for durable state.

## Validation and dashboard

All 42 dashboard tests pass with warnings as errors. All 16 public configurations,
96 numeric cells/harness labels, eight current snapshot rows and nine selection
reasons checked. Four recommendations and canonical skill/rotation unchanged.
Final /healthz and home pass; served HTML exactly equals canonical rendering,
assessment 2026-12-28. One 127.0.0.1 listener PID 1222; no restart/repair or service-log
inspection needed. No dashboard code or installer/runtime behavior changed.
GitHub format dry-run, relative links and diff checks pass. Test bytecode removed.

## Files currently being worked on

None after this separate handoff commit; trust live Git status for later work.

## Relevant recent commits

`dee9fc3`, `99d7730`; previous handoff `4fe5a1c`.

## Immediate next steps

Read memory/handoff/Git. Compare all four retained snapshot dates; recover chart
objects and check structured coverage rather than truncated console text. Discover
local versions without upgrading. Recheck native Claude auth once on a later run;
if restored, a bounded exact-ID smoke can precede a representative 5.6 app trial.
Keep the explicit 5.5 policy until sufficient evidence/user instruction supports a
change. Test only changed routes/new credible challengers; no quota forecasts or
silent fallback. Check dashboard health/canonical content every pass, including
no-change passes; no source/date/snapshot/install churn without material changes.

## Things not to do / re-investigate

Do not treat fallback-enabled 5.6 scores as pure-model, alias migration as user
choice, smoke success as competence, missing allowance as exhaustion, or release
review as enforcement validation. Do not switch accounts, buy credits, upgrade
binaries, reinstall unchanged skills, bypass an audit or change rotation state.
On install failure inspect partial files/processes before any bounded retry.
