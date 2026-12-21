# Current

Weekly model/CLI maintenance completed on 2026-12-21 directly, without delegation
or rotation-state changes. Keep Sol 6.1/high (xhigh for justified escalation),
Sonnet 5.5/high, Hydrogen/high and the Sol 6.1/xhigh weekly assessor.

Published maintenance commits: `602e666` (changed CLI routes and headless result
contracts), `1cfa7f9` (Hydrogen/high and Helium public evidence), `89ef1b3` (Neon/high
coverage correction). Canonical Published scores/Selection reasons and the
six-row `docs/model-scores/2026-12-21.json` delta are current. AA v2.1 is unchanged:
FrontierCode-AA 2.0, SWE-Atlas-QnA-AA and Terminal-Bench 4.1. Recovered 94 public
configuration objects; eight retained capability/harness rows are unchanged.
Hydrogen/high now has model/effort evidence, with older agy 1.5.8. Neon/high is
also present; Helium high/xhigh uses reported agy 1.6.0. Daily Sol/high/xhigh,
Sonnet/high and agy-Sonnet matched scores remain unknown. No run dates supplied.

Installed CLIs found: Codex 0.179.0, Claude 2.1.353, agy 1.5.30. No deliberate
binary upgrade, account change, credit purchase or paid fallback. Read-only
discovery passed. Native Claude remains signed out (exit 1/loggedIn false);
user login is required for that preferred route. Sonnet through agy works.
Sol/high, newly offered Astra 6.3/high, Hydrogen/high, Sonnet/high, Helium/high and
Neon/high passed bounded no-tools smokes. Exact-ID Hydrogen resume and unknown-ID
rejection passed. No app trial ran; effective model/effort were not echoed.

Only the four changed installed skills were audited/reinstalled through skillstrap
into all eight configured paths. Codex/Claude pins are `1cfa7f9`; Antigravity/model-use
pins are `89ef1b3`. All 88 files, flat names, normalized bodies, supporting bytes,
commit/tree pins and 32 gh listing entries pass. The first Antigravity attempt
timed out at 180s after partially writing the first destination; no owned processes
remained. A full audited bounded retry completed; no partial-install blocker remains.
Grouped CLI preview warnings persist, but actual flat copies/listings pass.

Dashboard health/home pass at http://127.0.0.1:48173/. Assessment 2026-12-21,
all four recommendations and unchanged repeating rotation match canonical sources.
All 12 published configurations, 72 numeric cells, harness versions and seven
selection-reason rows match; served HTML equals the canonical render. One existing
loopback listener (PID 1940), no repair/restart. All 42 dashboard tests passed with
warnings as errors. GitHub format dry-run, relative links and diff checks pass.
The skill-creator validator still lacks PyYAML; no dependency installed. Existing
license/tag-protection advisories remain. No installer/runtime behavior changed.

Pass complete; see HANDOFF.md for evidence and next-run limits. No unrelated
skills, dashboard code or local rotation state was changed.
