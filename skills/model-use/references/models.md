# Current workhorses

Assessed: 2027-01-01. Current choices combine the user's experience, existing
subscriptions and previously verified CLI access. Published scores and the reasons for
keeping these settings are below; the choices are not a ranking by benchmark
score. Recheck discovery when an ID stops working or a recommendation is stale.

| Family / role | Preferred route and exact model | Effort | Route fallback |
| --- | --- | --- | --- |
| Sol worker | `codex`: `gpt-6.1-sol` | `high`; `xhigh` for a justified escalation | Other eligible worker, then manager |
| Sonnet worker | `claude`: `claude-sonnet-5-5` | `high` | `agy`: `claude-sonnet-5-5-high`, effort `high`; then other eligible worker, then manager |
| Hydrogen worker | `agy`: `gemini-4-hydrogen-high` | `high` | Other eligible worker, then manager |
| Weekly assessor | `codex`: `gpt-6.1-sol` | `xhigh` | Preserve the previous table and report a blocked maintenance run |

Locally offered candidates include `gpt-6.3-astra` and `gpt-6.2-astra` via Codex,
and `gemini-helium-high`/`gemini-helium-xhigh` via agy. Claude resolves `sonnet`
and `opus` to `claude-sonnet-5-6` and `claude-opus-5-6`. Native authentication and
exact-ID Sonnet 5.5/high and 5.6/high smokes now pass. Keep the explicit 5.5
assignment above; agy still offers Sonnet 5.5, not 5.6. The small 5.6 repair trial
below has mixed-model telemetry and does not establish a replacement. Astra
6.3/high and Helium/high last passed bounded smokes on 21 December. Discovery and smoke success
do not establish a stronger app builder. Neither the previous `gemini-4-argon-high`
nor `gemini-pro-orchestrator-argon` is in the current agy catalog. Orchestrators
are different configurations, not exact-model substitutes. Escalation does not
replace the interactive manager or add ordinary rotation slots.

## Published scores

Checked 1 January 2027 against the [Artificial Analysis coding-agent board](https://artificialanalysis.ai/agents/coding-agents),
Coding Agent Index v2.1. Scores below are published agent runs, not local test
results. Higher scores are better; compare models within a column, not raw
percentages across columns with different tasks and scoring.
All 107 distinct configurations were recovered from 109 public chart objects.
The 16 retained configurations have unchanged capability scores, reported
efficiency means and harness versions at meaningful precision since 28 December.
The existing dated snapshots remain the public-data record; no new numeric
snapshot was needed. The 28 December delta records the last material revisions
to Hydrogen/Neon and four selected Sonnet/Opus 5.6 rows.

Hydrogen/Neon use agy 1.5.8, Helium uses reported 1.6.0, and Astra uses Codex
0.174.0; installed versions are agy 1.6.4 and Codex 0.180.0. AA reports Claude
Code 2.1.351 for Sonnet 5.6 and 2.1.348 for Opus 5.6, earlier than their
[public rollout in 2.1.354, 21 December](https://github.com/anthropics/claude-code/releases/tag/v2.1.354).
Keep those reported harness versions distinct from installed 2.1.358. No run dates
were supplied; 1 January is this check date, not an evaluation date.

### Coding abilities

| Published model / effort / agent | Implementation: FrontierCode-AA 2.0 | Repository understanding: SWE-Atlas-QnA-AA | Terminal work: Terminal-Bench 4.1 |
| --- | --- | --- | --- |
| Sol 6.1 / max / Codex 0.154.0 | 42.5% | 59.9% | 54.0% |
| Sonnet 5.5 / max / Claude Code 2.1.280 (default fallback) | 39.1% | 64.2% | 65.7% |
| Hydrogen / high / Antigravity 1.5.8 | 37.6% | 54.6% | 59.1% |
| Hydrogen / xhigh / Antigravity 1.5.8 | 36.6% | 60.2% | 60.1% |
| Sol 6.2 / high / Codex 0.166.0 (candidate) | 38.3% | 50.5% | 53.5% |
| Sol 6.2 / xhigh / Codex 0.166.0 (candidate) | 40.4% | 51.3% | 57.6% |
| Gemini 4 Neon / high / Antigravity 1.5.8 (candidate) | 41.4% | 59.7% | 64.6% |
| Gemini 4 Neon / xhigh / Antigravity 1.5.8 (candidate) | 43.0% | 67.7% | 65.7% |
| Astra 6.3 / high / Codex 0.174.0 (candidate) | 43.8% | 49.7% | 67.2% |
| Astra 6.3 / xhigh / Codex 0.174.0 (candidate) | 42.8% | 52.4% | 65.7% |
| Gemini Helium / high / Antigravity 1.6.0 (candidate) | 35.1% | 46.0% | 59.6% |
| Gemini Helium / xhigh / Antigravity 1.6.0 (candidate) | 39.7% | 51.1% | 59.6% |
| Sonnet 5.6 / high / Claude Code 2.1.351 (default fallback, candidate) | 51.1% | 51.6% | 58.1% |
| Sonnet 5.6 / max / Claude Code 2.1.351 (default fallback, candidate) | 49.9% | 54.3% | 67.7% |
| Opus 5.6 / high / Claude Code 2.1.348 (default fallback, candidate) | 53.7% | 57.8% | 64.6% |
| Opus 5.6 / xhigh / Claude Code 2.1.348 (default fallback, candidate) | 54.5% | 58.1% | 66.7% |

Daily-setting coverage: the retrieved board has no matching rows for Sol 6.1/high
or xhigh or Sonnet 5.5/high. Hydrogen/high has a matching
model/effort row, with an older harness. For the unmatched daily settings,
max/xhigh rows are context, not scores attributed to high. No matching
Sonnet-through-agy row was retrieved either. Missing means unknown, not zero.
All published Claude "default fallback" configurations can finish some attempts
with another model; these are not pure-model results. The new 5.6 rows do not fill
the missing Sonnet 5.5/high or agy-Sonnet coverage.
Exact-model Claude assignments now disable automatic refusal fallback through
`cli-claude`; this is another difference from the published fallback-enabled run,
not a change to the main round robin or CLI availability fallback.

### Efficiency and budget

| Same published configuration | Output tokens / task | Agent time / task | API cost / task (USD) |
| --- | --- | --- | --- |
| Sol 6.1 / max / Codex 0.154.0 | 56.6k | 21.9 min | $1.51 |
| Sonnet 5.5 / max / Claude Code 2.1.280 (default fallback) | 553.8k | 86.8 min | $11.40 |
| Hydrogen / high / Antigravity 1.5.8 | 93.0k | 19.0 min | $2.25 |
| Hydrogen / xhigh / Antigravity 1.5.8 | 198.0k | 32.0 min | $4.42 |
| Sol 6.2 / high / Codex 0.166.0 (candidate) | 20.0k | 10.6 min | $0.76 |
| Sol 6.2 / xhigh / Codex 0.166.0 (candidate) | 26.2k | 12.6 min | $0.90 |
| Gemini 4 Neon / high / Antigravity 1.5.8 (candidate) | 79.9k | 23.3 min | $4.10 |
| Gemini 4 Neon / xhigh / Antigravity 1.5.8 (candidate) | 125.5k | 30.5 min | $9.96 |
| Astra 6.3 / high / Codex 0.174.0 (candidate) | 11.8k | 10.5 min | $2.15 |
| Astra 6.3 / xhigh / Codex 0.174.0 (candidate) | 18.6k | 14.4 min | $3.35 |
| Gemini Helium / high / Antigravity 1.6.0 (candidate) | 58.0k | 13.8 min | $1.27 |
| Gemini Helium / xhigh / Antigravity 1.6.0 (candidate) | 81.6k | 15.7 min | $1.72 |
| Sonnet 5.6 / high / Claude Code 2.1.351 (default fallback, candidate) | 39.9k | 17.6 min | $1.00 |
| Sonnet 5.6 / max / Claude Code 2.1.351 (default fallback, candidate) | 145.5k | 42.1 min | $3.93 |
| Opus 5.6 / high / Claude Code 2.1.348 (default fallback, candidate) | 37.2k | 18.2 min | $2.06 |
| Opus 5.6 / xhigh / Claude Code 2.1.348 (default fallback, candidate) | 59.8k | 24.3 min | $3.11 |

These are averages across the same three-benchmark suite; k means 1,000 tokens.
Agent time is wall time, not time to first token. API cost is an efficiency
signal, not what our subscriptions charge, and token totals do not establish
remaining allowance. Different efforts and CLI versions limit direct comparisons.

Source: [AA board](https://artificialanalysis.ai/agents/coding-agents) and
[methodology](https://artificialanalysis.ai/methodology/coding-agents-benchmarking).
The recorded figures are a dated comparison, not a live quota display or an
automatic ranking of the recommended settings.

## Selection reasons

The current rotation is an intentional budget/experience policy, not an automatic
"highest score wins" decision. All three existing subscriptions get useful work.
We have not assigned made-up weights or estimated tasks per subscription.

| Choice | Why it stays in the rotation | What the metrics do and do not support |
| --- | --- | --- |
| Sol 6.1 / high, xhigh for harder work | The user's established workhorse, a working Codex route, and a way to reserve the interactive manager for coordination. | Its published max run is strongest on implementation among the three family reference runs and uses fewer output tokens; that does not establish the same advantage at high. |
| Sonnet 5.5 / high | The user's trusted app builder; the dashboard implementation also completed with manager review and corrections. Its two routes share one slot; native Claude and agy both passed current bounded smokes. | The published max/fallback run leads the three selected-family reference runs on repository understanding and terminal work; Neon/xhigh exceeds its repository score. Sonnet's larger output-token/time use does not prove high is best or predict its subscription allowance. |
| Hydrogen / high | The user reports strong practical results and wants regular use of the Gemini subscription. It receives alternating tasks, not just fallback work. | The current high row scores 37.6/54.6/59.1% and uses less output/time/API cost than Hydrogen/xhigh, with mixed capability changes. This supports retaining high as a practical starting point; the older 1.5.8 harness is not a local competence or allowance measurement. |
| Sol 6.2 / high or xhigh | A candidate to trial, not an unannounced replacement for the user's Sol 6.1 choice. | The published rows show a promising lower-token/lower-time option, with different scores by ability. Effort differences and lack of a matched local app trial prevent a blanket upgrade conclusion. |
| Gemini 4 Neon / high or xhigh | A public challenger; high passed a bounded smoke on 21 December and xhigh on 30 November. Hydrogen remains the user's selected worker; no representative app trial supports a replacement. | The high row exceeds Hydrogen/high on all three capabilities with fewer output tokens, but more runtime and higher API cost. Xhigh exceeds Hydrogen/xhigh on all three capabilities too. Both use older agy 1.5.8, and neither establishes subscription savings or local app competence. |
| Astra 6.3 / high or xhigh | Offered locally; a bounded high smoke passed on 21 December. No representative app trial ran, so the user's Sol 6.1 choice and weekly assessor stay unchanged. | High exceeds the selected-family reference runs on implementation and terminal work, but trails them on repository understanding. Its lower output/time means accompany higher API cost than Sol 6.1/max. Different efforts/harnesses and no Sol 6.1/high row prevent a matched upgrade conclusion. |
| Gemini Helium / high or xhigh | An efficiency candidate; high passed a local smoke on 21 December. Hydrogen remains the user's choice, and no representative app trial supports a replacement. | High uses less output/time/API cost than Hydrogen/high, but trails its implementation and repository scores while slightly leading terminal work. Xhigh improves implementation but still trails Hydrogen/high on repository understanding, with a different effort and reported 1.6.0 harness. Neither row establishes subscription savings or a blanket capability upgrade. |
| Sonnet 5.6 / high or max | A new native-Claude candidate; the alias migration is not user approval to replace Sonnet 5.5. Native high passed a smoke and one small API repair trial. The latter includes Opus usage and a fixture conflict; agy still does not offer 5.6. This is insufficient to replace the trusted 5.5 choice. | High reports 51.1/51.6/58.1%; max reports 49.9/54.3/67.7%. These fallback-enabled runs improve implementation versus the selected Sonnet/max reference, with mixed repository/terminal results and lower output/time/API cost. Missing Sonnet 5.5/high, fallback and older reported harnesses prevent a matched upgrade conclusion. |
| Opus 5.6 / high or xhigh | A stronger implementation challenger in the public data, not a fourth rotation slot. Native discovery offers it, but no direct Opus app trial or matched comparison supports replacing the user's worker or assessor. Opus usage in the Sonnet trial is unexplained auxiliary/mixed telemetry, not an isolated Opus evaluation. | High reports 53.7/57.8/64.6%; xhigh reports 54.5/58.1/66.7%, with 37.2k/59.8k output tokens and $2.06/$3.11 API cost. These fallback-enabled configurations lead the displayed implementation results, but do not establish pure-model performance, subscription savings or matched daily-setting superiority. |

Decision for this assessment: keep the selected settings and round robin. A
credible improvement should be tried on a bounded representative app task with
acceptance checks, correction effort and reported usage. Record when experience,
allowance or integration makes our choice differ from the metrics; do not hide
that disagreement by relabelling a preference as a benchmark result.

## Local evidence

The 2027-01-01 pass found Codex 0.180.0, Claude Code 2.1.358 and agy 1.6.4.
Maintenance did not install/upgrade binaries, log in or change accounts/global settings.
Codex app-server returned nine models with no next page; Sol 6.1/high/xhigh remain
supported and quota lookup passed. Astra 6.3 still defaults to low. No changed
Codex route required another inference check; its 28 December Sol/high smoke
passed on the same binary. The [0.180.0 notes, 23 December](https://github.com/openai/codex/releases/tag/rust-v0.180.0)
remain the latest stable release reviewed. No Cursor/OpenCode trigger was found.

Claude authentication now returns exit 0 and `loggedIn: true`, without a login
action in this pass. Discovery includes the exact Sonnet 5.5 ID and Sonnet/Opus
5.6 aliases, with low through max effort. Native Sonnet 5.5/high and 5.6/high
no-tools smokes returned `MODEL_USE_OK`, exit 0, `is_error: false`, terminal reason
`completed` and 12 output tokens each in 3.27s/2.35s. Startup, assistant metadata
and `modelUsage` matched the exact IDs, with refusal fallback disabled. Empty
temporary cwds, safe mode, no persistence and 50s caller deadlines were used.
Effective effort was not echoed. The [5.6 rollout, 21 December](https://github.com/anthropics/claude-code/releases/tag/v2.1.354)
and [changelog through 2.1.358](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md#21358)
were reviewed; aliases and medium defaults do not change the explicit 5.5/high policy.

One bounded Sonnet 5.6/high trial repaired a small synthetic stdlib HTTP task API:
validation, atomic updates, revision conflicts and strict routes. It finished in
70.82s with exit 0 and successful terminal result. An independent rerun passed
all nine tests, including the concurrent revision check. No manager code correction
was made. However, the supplied test expected revision zero to return 409 while
the task required a positive revision; the model disclosed that it followed the
test. A direct store check confirms this unresolved fixture/spec disagreement.
This is not a clean correctness comparison or a broad app-building evaluation.
All assistant events named Sonnet 5.6, but `modelUsage` also included Opus 5.6:
Sonnet 5,651 output tokens/$0.1284749 and Opus 2,775/$0.108464 at reported list-price
cost basis. The reason for the extra model is unverified; do not call the whole
run pure Sonnet or infer subscription charges. One Bash write was denied and the
worker recovered through file tools; no required action remained denied. An initial
invocation was rejected before tools were granted because the prompt followed
`--allowedTools` without `--`; the separated form succeeded. The trial used safe
mode, no persistence, acceptEdits, restricted tools, refusal fallback disabled and
an external 180s deadline. No model replacement follows from this mixed evidence.

agy model listing and JSON usage reads pass. The 1.6.4 catalog offers Hydrogen,
Neon and Helium through xhigh and Sonnet 5.5 through high; Sonnet 5.6 is absent.
Hydrogen/high and Sonnet 5.5/high returned `MODEL_USE_OK`, exit 0, `SUCCESS`, usage
and no early-stop reason or denied actions: 177/9.33 and 12/5.88 output tokens/wall
seconds. Fresh-process exact-ID Hydrogen resume recalled the prior marker
(246 reported output tokens/6.53s; counters may be cumulative). These checks used
empty temporary cwds, `--no-server`, plan mode, terminal sandboxing, 35s print and
50s caller deadlines. Effective model/effort were not echoed. Unknown-ID rejection
last passed on 1.6.1 on 28 December. Astra, Helium and Neon/high smokes last passed
on 21 December; none is a local competence or allowance measurement.

Primary `agy changelog`, checked 1 January, reaches 1.6.7 while the
[public changelog](https://antigravity.google/docs/changelog/#rel-cli-1.5.30)
still stops at CLI 1.5.30. Later release dates were not supplied. Only notes through
installed 1.6.4 apply locally: print completion/error and slash-timeout fixes,
explicit-model retention, permission precedence, error retryability, headless
session visibility and shared-server compatibility. Failure/permission/visibility
edges were release-reviewed, not induced; exact-ID resume was exercised.

The published capability and efficiency tables are unchanged. Missing matched
Sol 6.1/high/xhigh, Sonnet 5.5/high and agy-Sonnet scores remain unknown. Default
model fallback, CLI failover and ordinary round robin remain separate. Allowance
is point-in-time feedback, not a tasks-per-subscription forecast; no effective-effort
or subscription-budget measurement was invented.

## Assessment sources

Start with [Artificial Analysis coding agents](https://artificialanalysis.ai/agents/coding-agents)
and its [current methodology](https://artificialanalysis.ai/methodology/coding-agents-benchmarking).
The observed index was v2.1: FrontierCode-AA 2.0, Terminal-Bench 4.1 and
SWE-Atlas-QnA-AA. Use implementation/bug-fix evidence first, repository
understanding second, and relevant terminal-workflow results where useful.
Compare completion time and token consumption as efficiency signals.

[FrontierCode 2.0](https://cognition.com/blog/frontier-code-2.0) evaluates mergeability, including
correctness, tests and codebase fit. Its results depend on the model, effort and
agent harness. Use comparable configurations, dates and benchmark versions;
do not combine overlapping scores into a second invented leaderboard. API cost
is not a subscription allowance. The published score snapshot above was recovered from the public coding-agent
page's chart data, rather than its text-only view; unknown configurations remain
unscored.

Keep the metric categories stable while replacing individual benchmarks when
the evidence warrants it. DeepSWE is excluded at the user's request. Retain the
current choices when evidence is missing or inconclusive, and distinguish a
published result, local test, user experience and a recommendation.
