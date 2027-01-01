# Handoff — weekly model and CLI maintenance, 1 January 2027

## Update after the migration

The owner clarified that Scheduled Jobs itself should compare and pick current
workhorses. Revision 4 has a model-neutral prompt and uses the existing assessor
fields. Follow the revised maintenance procedure in `e5e1159`. The first revised
run is due Monday 4 January at 09:00 UK. The 1 January work below is prior evidence
only. It does not decide the next selections and its launch settings are historical.
No comparison or extra scheduler run was started during this job correction.

## Current objective

The 1 January pass retained Sol 6.1/high (xhigh for escalation), Sonnet 5.5/high
and Hydrogen/high. Its assessor was Sol 6.1/xhigh. Work was direct;
no worker-rotation dispatch, local rotation-state changes, deliberate binary or
dependency upgrades, accounts/login changes, credits or paid fallback.
The maintenance worker itself changed no scheduling state and sent no email
directly. Its parent session then completed the owner's scheduler migration.

## Scheduler handover

Scheduled Jobs now owns the enabled combined weekly model and CLI-skill task.
The initial definition preserved Monday 09:00 Europe/London and the My-Skills
working directory. It added scheduler memory and reporting context and a
120-minute deadline.
The first real maintenance run completed with non-blocking research warnings,
exit 0, a valid report and usage. Its normal notification was submitted to SMTP;
that is not proof of inbox delivery.

Parent verification independently checked all 88 files across the four relevant
installed skills, published commit/tree pins, unchanged recommendations, exact
canonical dashboard HTML and one loopback listener. The three changed skills
remain pinned at `87fd609`; unchanged cli-codex remains at `99d7730`.
After verification the replacement was enabled and the original Codex automation
was paused through the app tool. Both states and next run 4 January 2027 at
09:00 UK were read back. All seven unrelated job definitions/revisions are
unchanged. No scheduler restart, code change or network exposure was needed.

The owner can edit the task in the existing Jobs dashboard. Preserve the paused
Codex automation and its history rather than enabling a second writer. Continued
maintenance memory is at
`/Users/davidroberts/projects/quick-scripts/scheduled-jobs/.runtime/model-cli-maintenance/memory.md`.
Private migration records and the verification run ID are in the scheduler's
ignored `.runtime/weekly-model-cli-migration-20270101/`. Runtime definitions,
tokens and prompts remain outside Git. README clarification: `9d65dc2`.

## What was done

Published normally to origin/main:

- `86c950f`: restored native Claude route evidence, variadic tool-list prompt
  separator, and installed agy 1.6.4 lifecycle/error/permission guidance.
- `87fd609`: refreshed local evidence and selection reasons; recommendations and
  published numeric tables unchanged. This handoff is a separate follow-up commit.

AA Coding Agent Index v2.1 still uses FrontierCode-AA 2.0, SWE-Atlas-QnA-AA and
Terminal-Bench 4.1. Public HTML SHA256:
`ce082cc80f8761389ec4f9f23b8988218949dc974fb47f8423939cb34af1d795`.
Recovered 109 chart objects/107 unique configurations with no conflicting duplicate
scores/means/versions. All 16 retained configurations match the four retained
snapshot bases at meaningful precision. Only <1e-12 relative mean float noise differed.
No new snapshot. Missing Sol 6.1/high/xhigh, Sonnet 5.5/high and agy-Sonnet rows
remain unknown. No evaluation dates were supplied; preserve fallback and harness
mismatches rather than relabelling them as exact-model daily scores.

## Current state

Codex 0.180.0, Claude 2.1.358, agy 1.6.4. Codex app-server model/quota reads pass:
nine models/no next page, Sol/high/xhigh supported, Astra 6.3 defaults low. Codex
binary/latest stable notes unchanged, so no repeat inference check. Claude
initialization offers exact Sonnet 5.5 plus 5.6 aliases with low through max.
Authentication now returns exit 0/loggedIn true without a login action in this pass.
Native Sonnet 5.5/high and 5.6/high smokes: exit 0, successful terminal result,
MODEL_USE_OK, exact startup/assistant/modelUsage IDs and 12 output tokens each in
3.27s/2.35s. Safe mode, no tools/persistence, fallback disabled, 50s caller bounds.
Effective effort was not echoed. This clears the old native-login block.

agy catalog/JSON usage reads pass. Hydrogen, Neon and Helium through xhigh;
Sonnet 5.5 through high, no Sonnet 5.6. Hydrogen/high and Sonnet/high smokes:
exit 0/SUCCESS/MODEL_USE_OK, no early stop or denials, 177/9.33 and 12/5.88 output
tokens/wall seconds. Fresh-process exact-ID Hydrogen resume recalls the marker:
246 reported output/6.53s (possibly cumulative; not added). Empty temporary cwds,
--no-server, plan mode, terminal sandbox, 35s print/50s caller bounds. No effective
model/effort echo. Unknown-ID rejection last passed on 1.6.1 on 28 December.
Astra/Helium/Neon high last smoked 21 December; no repeat absent route changes.

## Important discoveries

Primary agy changelog now reaches 1.6.7; installed is 1.6.4. Public docs still end
at CLI 1.5.30; newer release dates unavailable. Only <=1.6.4 changes applied:
print/error/near-instant completion hangs, slash-command timeouts, explicit-model
retention, ask/allow/admin permission precedence, error retryability, headless
visibility and shared-server compatibility. These edges were reviewed, not induced;
exact-ID resume was exercised. Do not apply newer changelog entries as installed
behavior. Cursor/OpenCode had no relevant trigger and remain unchanged.

The initial native app invocation was rejected before tools were granted because
the positional prompt followed --allowedTools. Adding -- separated it correctly.
A Sonnet 5.6/high synthetic API repair then completed in 70.82s, exit 0/success.
An independent rerun passed nine tests, including concurrent revision comparison.
No manager code correction. However, the task required a positive revision while
its test expected zero to return 409; the model disclosed following the test.
Direct store inspection confirms that disagreement. No clean correctness ranking.
All assistant events name Sonnet, but modelUsage also lists Opus 5.6: Sonnet
5,651 output/$0.1284749; Opus 2,775/$0.108464, reported list-price cost basis.
Purpose of extra usage unknown; no subscription-charge or pure-model claim.
One Bash write denied, recovered through file tools without broader permissions.
No persistence, safe mode, acceptEdits/restricted tools, refusal fallback disabled,
180s caller deadline. No direct Opus or matched Sonnet 5.5 app comparison ran.

## Validation and installation

All three changed skills pass skill-creator quick_validate through the existing
Scheduled Jobs virtualenv (already has PyYAML). Default Python's missing PyYAML
was recovered without installing dependencies. Seven relative references,
gh skill publish . --dry-run and diff checks pass. Existing license/tag advisories
remain. All 42 dashboard tests pass with warnings as errors. The 16 public rows,
96 displayed numeric cells/harnesses, nine reasons and four choices remain intact.

After publishing 87fd609, explicit skillstrap install commands independently
passed format/static audits and installed cli-claude, cli-antigravity and model-use
into all eight configured paths. No retries or partial failures. All 24 copies,
72 files, normalized bodies/frontmatter, exact support bytes, flat paths,
metadata/central-lock tree and commit pins, and 24 gh listing entries pass.
All three pin `87fd6094963105b8cd9c1648e245214ce8d71ee3`:

- Claude tree: `7bd93da98b46154fea1b8c3cba7d28de9d1bf1c6`.
- agy tree: `77335ad49281d93ed2c2497f77d5989c12847236`.
- model-use tree: `7cc8ce4099490884564fda4554109a62579355f0`.

Grouped CLI preview warnings remain cosmetic; actual flat files/listings verified.
cli-codex and all other installed skills were unchanged and not reinstalled.

Final /healthz and home pass; exact HTML equals canonical rendering, assessment
2027-01-01, unchanged model/effort choices and repeating rotation. Single
127.0.0.1 listener PID 1222; no repair/restart, logs or unrelated processes touched.
Dashboard code and installer/runtime behavior unchanged. Temporary evidence lives
under /tmp/weekly-model-20270101.lrIpeS; durable state is source and Git, not /tmp.

## Problems / blockers

No required action or maintenance blocker. Native Claude login is restored.
Trial fixture conflict, mixed modelUsage, missing matched public rows, effective
effort and newer agy release dates limit conclusions, not route availability.
The verification helper initially assumed per-destination lock files and a SHA in
gh list's pinned field; corrected to the central .agents lock and boolean pinned
plus version SHA, then all verification passed. This was not an install failure.

## Files currently being worked on

None after this separate handoff commit; trust live Git status for later work.

## Relevant recent commits

`86c950f`, `87fd609`, maintenance handoff `15a2f04`, scheduler README `9d65dc2`;
previous handoff `90c4065`.

## Immediate next steps

Read scheduler memory, handoff and Git. Compare all four retained snapshots and
structured public chart coverage; tolerate referenced/null metadata and do not
infer absence from truncated output. Discover local versions without upgrading.
Test changed routes/credible challengers only. If another app comparison is
justified, align fixture contracts with acceptance tests first and inspect all
modelUsage; this trial is not a clean 5.6-vs-5.5 comparison. Preserve user choices
and round robin absent comparable evidence. Always final dashboard checks, even
for no-change passes; no file/date/snapshot/install churn without material changes.

## Things not to do / re-investigate

Do not reinstate the resolved native login block, retry the old November timeout,
or infer quota exhaustion from missing allowance. Do not claim refusal fallback
caused auxiliary Opus usage without evidence. Never conflate default-model
fallback, CLI failover and main alternation; no accounts, credits, binary upgrades,
unchanged-skill reinstalls, scheduler edits or audit bypasses. On real installation
failure inspect partial writes/processes before any bounded retry.
