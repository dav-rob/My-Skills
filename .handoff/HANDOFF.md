# Handoff — weekly model and CLI maintenance, 14 December 2026

## Current objective

This pass is complete. Preserve daily settings, round robin and the direct
Sol 6.1/xhigh weekly assessor. No delegation or local rotation-state change occurred.

## What was done

Published to origin/main:

- `897b620`: CLI compatibility, resume/model-fallback and allowance guidance;
  native Claude signed-out status.
- `6710753`: Astra 6.3/high and xhigh public evidence and dated local checks;
  recommendations remain unchanged.

AA v2.1 retains FrontierCode-AA 2.0, SWE-Atlas-QnA-AA and Terminal-Bench 4.1.
All 77 unique configuration objects were recovered across public RSC chart props,
including highlighted rows. The prior six raw capability/index/mean/harness rows
exactly match `docs/model-scores/2026-11-23.json`. The new 14 December snapshot is a
two-row delta referring to that base. Astra high: 43.8/49.7/67.2% implementation/
repository/terminal, 11.8k output tokens, 10.5min, $2.15 API/task; xhigh:
42.8/52.4/65.7%, 18.6k, 14.4min, $3.35. Both used Codex 0.174.0. No row run dates
were supplied. Daily high/Sol 6.1 xhigh/Neon high/agy-Sonnet gaps remain unknown.
Source HTML SHA256:
`b648af5a2cab5b57207e6672cbff66a6a50bbec13c1f4fe30fa52cf138acadf4`.

## Current state

No binary, account, credit, runtime, installer or dashboard-code change was made.
Versions discovered: Codex 0.168.0, Claude 2.1.340, agy 1.5.25. Codex model/list
(one page, eight models) and quota read passed; Claude initialization exposed
Sonnet/high, but auth returned exit 1/loggedIn false. No native Claude inference or
login was attempted. Its configured Sonnet-through-agy alternative works.
Astra 6.3 is not in local Codex discovery; no inference or app trial was attempted.

agy JSON checks used an empty temporary workspace, plan mode, terminal sandboxing,
35s print timeouts and 50s caller deadlines. Hydrogen/high: MODEL_USE_OK, exit 0,
SUCCESS, 152 output tokens, 4.78s. Fresh-process exact-ID resume recalled the code
word: SUCCESS, 201 reported output tokens, 4.70s. Counters may be cumulative;
do not sum them. Sonnet/high: MODEL_USE_OK, SUCCESS, 12 tokens, 4.44s. All had
usage and no early-stop reason/denials. Unknown UUID: exit 1, ERROR, reason error,
not-found, zero usage, 0.32s; it still echoed the ID. Effective model/effort were
not echoed. These are connectivity/resume checks, not app competence measurements.

Only cli-codex, cli-claude, cli-antigravity and model-use were explicitly audited
and reinstalled through skillstrap into eight configured paths. Four format and
static audits passed. All 88 files, normalized bodies/supporting bytes, flat names,
commit/tree pins and 32 gh listing entries match
`67107539cb0f6f937f2a830894da8a01cf872fcd`. Grouped CLI preview warnings still say
could not read directory; actual flat installations and their gh listings pass.
Unchanged skills were not reinstalled.

Dashboard health/home and exact canonical live render pass at
http://127.0.0.1:48173/. Assessment 2026-12-14, four recommendation rows, repeating
rotation, Published scores/Selection reasons, all 48 numeric cells and eight
harness configurations match references/snapshots. Existing single loopback
listener PID 2085; no service repair or restart. All 42 dashboard tests pass with
warnings as errors. Relative links, gh skill publish . --dry-run and diff checks pass.

## Important discoveries

agy changelog now reaches 1.5.30; public web page still reaches 1.5.16. Installed
1.5.25 includes 1.5.22 terminal-error and 1.5.24 background-auto-resume fixes,
but neither edge was induced. 1.5.25 user/workspace PreToolUse execution errors
fail open; deliberate hook denials must exit 0 with decision deny. Organization
hooks retain fail-closed behavior. Newer 1.5.28 defaults a resumed conversation to
an available model if its prior model disappears; exact-model work must rediscover
and explicitly request the model, preserving unverified effective metadata. It
also fixes missing quota counts displayed as zero. These newer behaviors are not
installed/tested; do not conflate provider fallback with round robin or CLI failover.

Codex release review through 0.177.4: 0.175.0 deprecates/restricts config overrides
and fixes blocked-pipe interruption; 0.177.0 fixes worker-resume metadata protections;
0.177.3 makes Astra 6.3 the bundled default. None is installed. Current help still
supports the documented 0.168.0 command shape. Claude review through 2.1.346:
installed 2.1.340 warns about failed transcript persistence; newer 2.1.341 fixes
headless resume history and adds account-mismatch checks, and 2.1.346 changes
headless skill prompt-construction failures to exit 1. Release claims remain
separate from local verification. Cursor/OpenCode had no relevant trigger.

## Problems / blockers

Native Claude is signed out. User login is needed to restore that preferred route;
maintenance and the agy Sonnet alternative are complete. Do not retry inference
or start an unattended login until auth changes. The earlier 23 November timeout
was incomplete, not a quota diagnosis. Astra 6.3 local access is unknown/unoffered.

skill-creator quick_validate.py cannot import PyYAML. No dependency was installed;
GitHub format and installer audits passed. Existing license/tag-protection
advisories remain. No push, dashboard or installation failure occurred.

## Files currently being worked on

None. This separate handoff commit records completion; trust Git status for later work.

## Relevant recent commits

`897b620`, `6710753`; previous pass `9572de1`, `7b21db0`, `b3944ff`.
Subsequent user commit `433c3dd` strengthens prompt checkpoint pushes and was preserved.

## Immediate next steps

Read memory/handoff/Git first. Compare selected figures with the 23 November base
plus 14 December delta. Discover local versions without upgrading; test changed
routes or credible available challengers only. Recheck Claude auth once on a later
run, not an inference retry loop. Recheck dashboard health and canonical content
on every pass. If agy updates, reassess the new quota/default-model behavior.

## Things not to do / re-investigate

Do not revive the old agy sign-in blocker, silently substitute Astra/Argon/Neon,
upgrade binaries, change accounts, enable paid fallback, exhaust quota, reinstall
unchanged skills or bypass an audit. Temporary cwd does not by itself prove saved
session recovery isolation. Smoke success does not establish app competence or
effective effort. Do not mistake retrieval/grading timestamps for evaluation dates.
