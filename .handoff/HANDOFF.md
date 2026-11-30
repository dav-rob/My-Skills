# Handoff — weekly model and CLI maintenance, 30 November 2026

## Current objective

This weekly pass is complete. Preserve the user's round robin, daily settings
and standalone Sol 6.1/xhigh maintenance workflow.

## What was done

Published to origin/main:

- `0bf4256`: Antigravity 1.5.18 discovery/smoke scope, broader release-reported
  Auto file access, resume aliases/ID checks and corrected retry-result handling.
- `f05c3cb`: restored local agy access, current assessment and exact benchmark
  harness versions in both published tables. Selection reasons retain Hydrogen.

No policy, runtime, hosting, binary, account or credit settings were changed.
Codex 0.168.0 and Claude 2.1.323 are unchanged; agy was already 1.5.18 at discovery.
Read-only model discovery confirmed Sol 6.1/high/xhigh and Sonnet 5.5/high.
Codex quota read succeeded; Claude authentication was present. agy models and
/usage now succeed, so the old sign-in blocker is resolved without a login here.

Three temporary-workspace agy JSON smokes completed with MODEL_USE_OK, exit 0,
SUCCESS, usage and no early-stop reason or denied actions: Hydrogen/high (51
output tokens, 4.46s), Sonnet/high (12, 4.76s), Neon/xhigh (55, 6.17s). Requested
full slugs are in models.md. Used plan mode, terminal sandboxing, 35s print and
50s external deadlines. No effective model/effort was echoed, no app trial ran,
and no quota or refusal/retry/Auto/resume edge case was induced.

All six retained AA configurations compare exactly equal to the 23 November
snapshot, including raw scores, efficiency means and CLI versions. Current suite
is still v2.1. Resolved all 66 public chart variants, including RSC highlighted
references. New Sol 6.2 low/medium/max rows do not settle the daily-setting choice;
kept the focused existing high/xhigh candidate rows. No numeric snapshot churn.

## Current state

All implementation changes are published and installed. Only cli-antigravity and
model-use changed. Their explicit skillstrap installs passed format/static audits
and all eight configured destinations. Pins are respectively:
`0bf4256338019dc54464b3ef990b31b3035bd1f6` and
`f05c3cb769e2d2593c8affc942283c573239655c`.
All 56 files, normalized skill bodies, supporting bytes, flat names, commit/tree
pins and all 16 gh listings were independently verified. gh's grouped CLI preview
still prints “could not read directory”; actual flat paths and contents passed.

The existing localhost dashboard remains healthy on 127.0.0.1:48173. Health/home,
assessment 2026-11-30, all four recommendation rows, repeating rotation and all
evidence/selection tables match canonical sources. All 36 numeric cells and
harness versions match the snapshot. One existing loopback listener; no service
restart or hosting code change. All 42 dashboard tests passed with warnings as
errors. Relative references, gh skill publish . --dry-run and diff checks passed.

This separate handoff is the final delivery commit. The Scheduled Tasks addition
`715c712` and other unrelated work were preserved. Rotation state was untouched.

## Important discoveries

agy 1.5.16 broadens Auto file access; it is not a workspace-only file boundary.
The local changelog includes 1.5.20 even though the installed binary is 1.5.18:
its headless unknown-ID resume fix must not be treated as installed. Verify a
returned conversation ID before accepting a resume. The public web changelog
currently reaches 1.5.16; distinguish that source from agy changelog.

For AA RSC references, React element arrays expose props at index 3. Resolve
highlighted-row paths before claiming a setting is absent. No matched daily high,
Sol 6.1/xhigh, Neon/high or agy-Sonnet benchmark row was recovered. Source retrieval
dates are known; evaluation/run dates for the selected rows are not supplied.

## Problems / blockers

No failed dashboard or installation check remains. The skill-creator Python
validator cannot import PyYAML; no dependency was installed. gh validation and
skillstrap audits passed with the existing advisory warnings.

Native Claude inference was not retested after last week's 55s timeout; successful
Sonnet via agy does not validate that route. A future competence-based model change
needs a representative app task; smokes do not establish competence, effective
effort or subscription efficiency. No required user action remains for this pass.

## Files currently being worked on

None. Use Git status as authoritative if later work appears.

## Relevant recent commits

`0bf4256`, `f05c3cb`; prior evidence snapshot is `8b0a32e` and prior CLI fallback
contracts are `57f4669`. Existing round-robin/dashboard decisions remain in Git
and DECISIONS.md.

## Immediate next steps

On the next run, read automation memory, handoff and Git first. Compare public
figures with docs/model-scores/2026-11-23.json; last week's six rows were unchanged
on 30 November. Rediscover installed routes without upgrading binaries. Recheck
the dashboard after every pass. Test only material route changes or credible
challengers; a native Claude check may be appropriate if its route changes.

## Things not to do / re-investigate

Do not require an agy login based on the superseded 23 November failure. Do not
replace Hydrogen from a higher-effort public score or a smoke response. Keep
round robin, CLI failure fallback and provider model fallback distinct. Do not
silently switch models, exhaust quota, buy credits, enable paid fallback, upgrade
binaries, reinstall unchanged skills or bypass an installer audit.
