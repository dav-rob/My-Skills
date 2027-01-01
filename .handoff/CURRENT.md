# Current

Scheduled Jobs owns the combined Monday 09:00 Europe/London job. Revision 4
uses model-neutral instructions. Assessor model and effort come from the job
fields. The original Codex automation stays paused as history. The next run due
4 January 2027 at 09:00 UK is the first run of the revised decision procedure.
The scheduler memory lives in its private `.runtime/model-cli-maintenance/memory.md`.

The owner wants the job to select and publish the best supported workhorse for
each family. Commit `e5e1159` requires matched comparisons where evidence cannot
settle the choice, and actual publication when a replacement is supported.
Record a reason or a concrete next test for each slot. Workhorse IDs in the table
are the baseline for that assessment. No model trial or extra run was launched
while fixing the job. The localhost dashboard renders the baseline and directs
the owner to Scheduled Jobs for the assessor configuration.

The 1 January maintenance results below predate that procedure change.

Published normally to origin/main:

- `86c950f`: restored native Claude availability, positional-prompt/tool-list
  guidance and installed agy 1.6.4 headless/error/permission compatibility.
- `87fd609`: current local evidence and selection reasons, without changing
  model choices or public numeric tables.

AA v2.1 still uses FrontierCode-AA 2.0, SWE-Atlas-QnA-AA and Terminal-Bench 4.1.
Recovered 107 configurations from 109 chart objects, without conflicting
duplicates. All 16 retained capability/efficiency/harness rows are unchanged at
meaningful precision; only sub-1e-12 relative floating-point noise changed. No new snapshot
was warranted. Compare the November 23, December 14, December 21 and December 28
snapshots. Missing matched daily settings, fallback-enabled Claude results and
older harnesses remain explicit limits; no evaluation dates were invented.

Local versions: Codex 0.180.0, Claude 2.1.358, agy 1.6.4. No deliberate binary or
dependency upgrade, account/login change, paid fallback or quota exhaustion.
Codex model/quota discovery passes: nine models, no next page, Sol/high/xhigh
supported. Claude authentication is restored (exit 0/loggedIn true); exact-ID
Sonnet 5.5/high and 5.6/high no-tools smokes pass. agy Hydrogen/high and Sonnet
5.5/high smokes and fresh-process exact-ID Hydrogen resume pass. Effective effort
remains unverified; agy also does not echo effective model. Cursor/OpenCode had
no relevant trigger and were not checked or changed.

One isolated Sonnet 5.6/high API-repair trial completed; nine tests independently
pass. It is inconclusive for replacement: the fixture conflicts on revision zero,
and modelUsage includes Opus 5.6 despite Sonnet-only assistant events and disabled
refusal fallback. No direct Opus or matched 5.5 app comparison ran. Check all
reported models in the next matched trial.

Only cli-claude, cli-antigravity and model-use were explicitly audited/reinstalled,
all eight configured paths. All three pin `87fd6094963105b8cd9c1648e245214ce8d71ee3`.
All 24 copies/72 files, normalized bodies/frontmatter, supporting bytes, source
paths, tree/commit pins, central lock and 24 gh listing entries pass. cli-codex
was unchanged and was not reinstalled. Grouped CLI preview warnings persist;
actual flat files and listings pass. No partial installation remains.

All three skill-creator validations pass using the existing scheduler virtualenv's
PyYAML; default Python lacks it, and nothing was installed. GitHub format dry-run,
seven relative references, diff checks and all 42 dashboard tests pass. Existing
license/tag advisories remain. Dashboard /healthz and home pass; HTML equals the
canonical render, assessed 2027-01-01, with four unchanged choices, 16 score rows,
nine selection reasons and unchanged repeating rotation. One 127.0.0.1 listener
PID 1222; no repair, restart, log inspection or dashboard-code change.

No required user action or maintenance blocker remains. Keep future app trials
bounded; align fixture contracts/tests first and do not infer auxiliary-model
purpose, effective effort or subscription allowance from incomplete metadata.
