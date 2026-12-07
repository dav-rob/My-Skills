# Handoff — weekly model and CLI maintenance, 7 December 2026

## Current objective

This pass is complete. Preserve the round robin, daily models/efforts and direct
Sol 6.1/xhigh weekly assessment. No rotation-state change or delegation occurred.

## What was done

Published to origin/main:

- `9572de1`: current Antigravity resume/error limits, verified 1.5.21 resume cases,
  and release-reported Codex 0.174.0 permission/resume fixes.
- `7b21db0`: assessment and local evidence, unchanged public scores, and removal
  of unavailable `gemini-4-argon-high` from current escalation candidates.

All 69 AA chart variants, including RSC references, were resolved. The six retained
raw score/index/mean/harness rows exactly match docs/model-scores/2026-11-23.json.
No new numeric snapshot was needed. The suite remains v2.1: FrontierCode-AA 2.0,
SWE-Atlas-QnA-AA, Terminal-Bench 4.1. No matched daily high, Sol 6.1/xhigh,
Neon/high or agy-Sonnet row was found. Retrieval is not an evaluation/run date.
7 December source HTML SHA256:
`b22f852781fa90940e7ecd1d76a2bb5935fe75acf15457b7280c4ea95bc9f2f8`.

No binary, account, credit, runtime, installer or hosting change was made.
Codex/Claude versions remain 0.168.0/2.1.323; agy was already 1.5.21. Read-only
Codex pagination/quota, Claude initialization/auth and agy models/usage passed.
The current agy catalog lacks the previously recorded Argon high slug;
`gemini-pro-orchestrator-argon` is a different configuration, not a substitute.

Bounded agy checks in temporary workspaces used plan mode, terminal sandboxing,
35s print timeouts and 50s caller deadlines. Hydrogen/high smoke: 142 output
tokens, 5.24s; Sonnet/high: 12, 4.68s. Both returned MODEL_USE_OK, exit 0, SUCCESS,
usage and no early-stop reason/denied actions. Fresh-process Hydrogen resume
retained its exact ID and recalled the code word (204 reported output tokens,
4.78s). Counters may be cumulative; do not sum them. Unknown-ID rejection took
0.33s with exit 1, ERROR, finished_reason error and zero reported usage. It also
echoed the requested ID, so equality alone cannot establish resume success.
Effective model/effort were not echoed; no app trial or quota exhaustion ran.

## Current state

Only cli-codex, cli-antigravity and model-use were audited and explicitly
reinstalled through skillstrap into all eight configured paths, pinned to
`7b21db039962d85be41f9aa39ae2f812c6276df5`. All 72 files, normalized bodies,
supporting bytes, flat names, commit/tree pins and 24 gh listings match.
All three Agent Skills format/static safety audits passed. gh grouped CLI
previews still print “could not read directory”; actual flat paths were verified.

Dashboard health/home passed at http://127.0.0.1:48173/. Served HTML exactly equals
the canonical live render. Assessment 2026-12-07, four recommendation rows,
rotation, Published scores/Selection reasons and 36 numeric cells/harness versions
match the reference/snapshot. Existing single 127.0.0.1 listener PID 2085; no
repair or restart. All 42 dashboard tests pass with warnings as errors. Relative
references, gh skill publish . --dry-run and git diff --check passed.

This handoff is kept in a separate follow-up commit. Unchanged skills and other
repository work were left alone.

## Important discoveries

The primary agy changelog command now reaches 1.5.25, while the public web page
still reaches 1.5.16. Installed 1.5.21 includes the tested 1.5.20 unknown-ID fix.
Uninstalled 1.5.22 fixes result.error being overwritten by an older conversation
error. Uninstalled 1.5.24 fixes print/interactive launches automatically resuming
unrelated interrupted conversations in the background. Do not claim a temporary
cwd alone isolates saved-session recovery; that edge was not induced here.

Codex 0.174.0 (4 December) reports read-only repeated-resume and exec configured/
inherited approval-policy fixes. These were not tested on installed 0.168.0.
Reviewed 0.173.0/0.174.0 releases, Claude changelog through 2.1.337 and current
help; no Claude edit or Cursor/OpenCode check was warranted.

## Problems / blockers

No failed dashboard/install check or required user action remains. skill-creator's
quick_validate.py cannot import PyYAML; no dependency installed. gh validation
and audited installs passed with existing license/tag-protection advisories.
A GitHub releases API request returned 504; official per-release web pages were
used instead. No push failure occurred.

Native Claude inference remains unverified after the 23 November 55s timeout.
agy Sonnet success does not verify that route. Exact effort, future allowance and
app competence cannot be inferred from these smokes. Neon was not rerun solely
to repeat its successful 30 November smoke; no recommendation change was proposed.

## Files currently being worked on

None. Trust Git status if subsequent work appears.

## Relevant recent commits

`9572de1`, `7b21db0`; previous pass `0bf4256`, `f05c3cb`, `6e85ca1`.
Retained score snapshot: `8b0a32e` / docs/model-scores/2026-11-23.json.

## Immediate next steps

Read automation memory, handoff and recent Git first. Compare retained public rows
with the 23 November snapshot; 7 December figures are unchanged. Rediscover local
versions without upgrading. Test only changed routes or credible challengers.
Recheck dashboard health and source consistency after every pass. If agy has
updated, re-evaluate the newer terminal-error and background-recovery fixes;
do not attribute changelog entries to an older binary.

## Things not to do / re-investigate

Do not revive the superseded 23 November agy sign-in blocker. Do not silently
replace Hydrogen, Argon or the weekly assessor. Keep round robin, CLI availability
fallback and provider model fallback distinct. Do not upgrade binaries, change
accounts, enable paid fallback, exhaust quota, reinstall unchanged skills or
bypass a failed installer audit. Do not create a new snapshot for unchanged rows.
