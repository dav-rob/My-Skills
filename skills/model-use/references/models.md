# Current workhorses

Assessed: 2026-12-21. Current choices combine the user's experience, existing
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
`claude-opus-5-5` via Claude, and `gemini-helium-high`/`gemini-helium-xhigh` via agy.
Astra 6.3/high and Helium/high passed bounded route smokes this week; discovery
and smoke success do not establish a stronger app builder. Neither the previous
`gemini-4-argon-high` nor `gemini-pro-orchestrator-argon` is in the current agy
catalog. Orchestrators are different configurations, not exact-model substitutes.
Escalation does not replace the interactive manager or add ordinary rotation slots.

## Published scores

Checked 21 December 2026 against the [Artificial Analysis coding-agent board](https://artificialanalysis.ai/agents/coding-agents),
Coding Agent Index v2.1. Scores below are published agent runs, not local test
results. Higher scores are better; compare models within a column, not raw
percentages across columns with different tasks and scoring.
The page now supplies 94 distinct configurations across its public chart props.
The eight retained configurations have unchanged capability scores, displayed
output/time/API-cost means and harness versions. New Hydrogen/high, Neon/high and Helium
high/xhigh rows are retained in the 21 December snapshot. Hydrogen/high supplies
model/effort evidence for a daily choice; both Hydrogen/high and Neon/high use
agy 1.5.8 rather than our 1.5.30;
Helium uses reported agy 1.6.0. Astra still uses Codex 0.174.0 rather than our 0.179.0.
The new snapshot also retains revised Astra cache telemetry; its displayed
output/time/cost figures did not change. No evaluation/run dates were supplied;
21 December is the retrieval date, not an evaluation date.

### Coding abilities

| Published model / effort / agent | Implementation: FrontierCode-AA 2.0 | Repository understanding: SWE-Atlas-QnA-AA | Terminal work: Terminal-Bench 4.1 |
| --- | --- | --- | --- |
| Sol 6.1 / max / Codex 0.154.0 | 42.5% | 59.9% | 54.0% |
| Sonnet 5.5 / max / Claude Code 2.1.280 (default fallback) | 39.1% | 64.2% | 65.7% |
| Hydrogen / high / Antigravity 1.5.8 | 37.6% | 54.6% | 59.1% |
| Hydrogen / xhigh / Antigravity 1.5.8 | 36.6% | 60.2% | 60.1% |
| Sol 6.2 / high / Codex 0.166.0 (candidate) | 38.3% | 50.5% | 53.5% |
| Sol 6.2 / xhigh / Codex 0.166.0 (candidate) | 40.4% | 51.3% | 57.6% |
| Gemini 4 Neon / high / Antigravity 1.5.8 (candidate) | 41.4% | 59.4% | 64.6% |
| Gemini 4 Neon / xhigh / Antigravity 1.5.8 (candidate) | 43.0% | 67.7% | 65.2% |
| Astra 6.3 / high / Codex 0.174.0 (candidate) | 43.8% | 49.7% | 67.2% |
| Astra 6.3 / xhigh / Codex 0.174.0 (candidate) | 42.8% | 52.4% | 65.7% |
| Gemini Helium / high / Antigravity 1.6.0 (candidate) | 35.1% | 46.0% | 59.6% |
| Gemini Helium / xhigh / Antigravity 1.6.0 (candidate) | 39.7% | 51.1% | 59.6% |

Daily-setting coverage: the retrieved board has no matching rows for Sol 6.1/high
or xhigh or Sonnet 5.5/high. Hydrogen/high now has a matching
model/effort row, with an older harness. Max/xhigh rows are context, not scores
attributed to high. No matching Sonnet-through-agy row
was retrieved either. Missing means unknown, not zero. Sonnet's published
"default fallback" configuration can finish some attempts with another model;
it is not a pure Sonnet-only result.
Exact-model Claude assignments now disable automatic refusal fallback through
`cli-claude`; this is another difference from the published fallback-enabled run,
not a change to the main round robin or CLI availability fallback.

### Efficiency and budget

| Same published configuration | Output tokens / task | Agent time / task | API cost / task (USD) |
| --- | --- | --- | --- |
| Sol 6.1 / max / Codex 0.154.0 | 56.6k | 21.9 min | $1.51 |
| Sonnet 5.5 / max / Claude Code 2.1.280 (default fallback) | 553.8k | 86.8 min | $11.40 |
| Hydrogen / high / Antigravity 1.5.8 | 92.8k | 19.8 min | $2.24 |
| Hydrogen / xhigh / Antigravity 1.5.8 | 199.1k | 32.1 min | $4.45 |
| Sol 6.2 / high / Codex 0.166.0 (candidate) | 20.0k | 10.6 min | $0.76 |
| Sol 6.2 / xhigh / Codex 0.166.0 (candidate) | 26.2k | 12.6 min | $0.90 |
| Gemini 4 Neon / high / Antigravity 1.5.8 (candidate) | 79.9k | 23.4 min | $4.10 |
| Gemini 4 Neon / xhigh / Antigravity 1.5.8 (candidate) | 125.6k | 30.5 min | $6.86 |
| Astra 6.3 / high / Codex 0.174.0 (candidate) | 11.8k | 10.5 min | $2.15 |
| Astra 6.3 / xhigh / Codex 0.174.0 (candidate) | 18.6k | 14.4 min | $3.35 |
| Gemini Helium / high / Antigravity 1.6.0 (candidate) | 58.0k | 13.8 min | $1.27 |
| Gemini Helium / xhigh / Antigravity 1.6.0 (candidate) | 81.6k | 15.7 min | $1.72 |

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
| Sonnet 5.5 / high | The user's trusted app builder; the dashboard implementation also completed with manager review and corrections. Its two routes share one slot; native Claude is currently signed out, while agy passed a bounded smoke. | The published max/fallback run leads the three selected-family reference runs on repository understanding and terminal work; Neon/xhigh exceeds its repository score. Sonnet's larger output-token/time use does not prove high is best or predict its subscription allowance. |
| Hydrogen / high | The user reports strong practical results and wants regular use of the Gemini subscription. It receives alternating tasks, not just fallback work. | The newly retrieved high row scores 37.6/54.6/59.1% and uses less output/time/API cost than Hydrogen/xhigh, with mixed capability changes. This supports retaining high as a practical starting point; the older 1.5.8 harness is not a local competence or allowance measurement. |
| Sol 6.2 / high or xhigh | A candidate to trial, not an unannounced replacement for the user's Sol 6.1 choice. | The published rows show a promising lower-token/lower-time option, with different scores by ability. Effort differences and lack of a matched local app trial prevent a blanket upgrade conclusion. |
| Gemini 4 Neon / high or xhigh | A public challenger; high passed a bounded smoke on 21 December and xhigh on 30 November. Hydrogen remains the user's selected worker; no representative app trial supports a replacement. | The newly retrieved high row exceeds Hydrogen/high on all three capabilities with fewer output tokens, but more runtime and higher API cost. Xhigh exceeds Hydrogen/xhigh on all three capabilities too. Both use older agy 1.5.8, and neither establishes subscription savings or local app competence. |
| Astra 6.3 / high or xhigh | Now offered locally; a bounded high smoke passed on 21 December. No representative app trial ran, so the user's Sol 6.1 choice and weekly assessor stay unchanged. | High exceeds the selected-family reference runs on implementation and terminal work, but trails them on repository understanding. Its lower output/time means accompany higher API cost than Sol 6.1/max. Different efforts/harnesses and no Sol 6.1/high row prevent a matched upgrade conclusion. |
| Gemini Helium / high or xhigh | A newly offered efficiency candidate; high passed a local smoke. Hydrogen remains the user's choice, and no representative app trial supports a replacement. | High uses less output/time/API cost than Hydrogen/high, but trails its implementation and repository scores while slightly leading terminal work. Xhigh improves implementation but still trails Hydrogen/high on repository understanding, with a different effort and reported 1.6.0 harness. Neither row establishes subscription savings or a blanket capability upgrade. |

Decision for this assessment: keep the selected settings and round robin. A
credible improvement should be tried on a bounded representative app task with
acceptance checks, correction effort and reported usage. Record when experience,
allowance or integration makes our choice differ from the metrics; do not hide
that disagreement by relabelling a preference as a benchmark result.

## Local evidence

The 2026-12-21 pass found Codex 0.179.0, Claude Code 2.1.353 and agy 1.5.30.
Maintenance did not install/upgrade binaries, log in or change account settings.
Codex app-server discovery returned nine models in one page, including the newly
offered `gpt-6.3-astra`; Sol 6.1/high/xhigh remain supported. Astra defaults to low,
so explicit high/xhigh selection matters. Its quota read succeeded.
Claude initialization resolved Sonnet 5.5 with high support, but authentication
again returned exit 1, `loggedIn: false`. No inference/login was attempted; user
login is needed to restore the native route. The old November timeout is not a
quota diagnosis. Sonnet through agy remains the configured alternative in one slot.

Sol 6.1/high and Astra 6.3/high Codex JSONL smokes returned `MODEL_USE_OK`, exit 0,
`turn.completed`, usage and no terminal errors: seven output tokens each, 7.42s
and 8.19s wall time. They requested no subagents, read-only sandboxing and legacy
`approval_policy="never"`, used ephemeral sessions and 50s caller deadlines.
No tool activity occurred; temporary workspaces remained empty. Non-terminal
skill-icon/state-database warnings did not invalidate completion. Effective model/
effort were not echoed by the result events; no app competence was measured.

agy model discovery and `agy usage` JSON passed. Hydrogen/Neon/Helium expose
low through xhigh; Sonnet 5.5 exposes low/medium/high. Hydrogen/high, Sonnet/high
and Helium/high smokes returned `MODEL_USE_OK`, exit 0, `SUCCESS`, usage and no
early-stop reason or denied actions. Output tokens/wall seconds: 114/9.49,
12/9.75 and 93/5.15. Fresh-process Hydrogen resume retained its ID and recalled
the previous response (176 reported output tokens/6.19s); counters may be
cumulative and are not added. An unknown UUID returned exit 1, `ERROR`, reason
`error`, not-found and zero usage in 0.71s, while still echoing the ID. These used
empty temporary workspaces, plan mode, terminal sandboxing, 35s print timeouts
and 50s caller deadlines. Effective model/effort were not echoed. Neon/high also
passed the same bounded smoke on 21 December (106 output tokens/7.33s); xhigh last
passed on 30 November. No representative app trial or recommendation
replacement ran; connectivity does not establish app competence or allowance.

[Codex 0.178.0, 15 December](https://github.com/openai/codex/releases/tag/rust-v0.178.0)
adds JSON tool/hook/subagent events and warning labels;
[0.179.0, 17 December](https://github.com/openai/codex/releases/tag/rust-v0.179.0)
reports read-only symlink and unsandboxed-retry approval fixes. Current help and
smokes accept the documented legacy effort/approval keys; restricted resume and
permission enforcement were not tested. The [Claude changelog through 2.1.353](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md#21353)
and help add earlier-turn JSON results and describe system-prompt snapshots on
resume; newer history/result fixes are installed but untested while signed out.

The [Antigravity changelog](https://antigravity.google/docs/changelog/#rel-cli-1.5.30)
and primary `agy changelog` now both reach 1.5.30 (12 December). Installed fixes
include non-retryable quota handling, missing/count-based allowance displays,
hook decisions and external schema-reference restrictions. The removed-model
resume fallback from 1.5.28 was not induced; explicitly discover/request the model
and keep unknown effective metadata unknown. Provider model substitution remains
separate from main round robin and CLI failover. Cursor/OpenCode had no relevant
trigger and were left unchanged.

[Google's Helium announcement, 18 December](https://antigravity.google/blog/gemini-helium-in-google-antigravity/)
confirms the rollout and reports internal efficiency/parallel-agent results.
Those use different tasks/harnesses and are not substituted for the AA coding
scores or for a local app trial. The 21 December public snapshot adds Hydrogen/
high, Neon/high, Helium/high/xhigh and revised Astra cache telemetry to the earlier retained
rows. Unmatched Sol 6.1/high/xhigh, Sonnet/high and agy-Sonnet scores
remain unknown. Allowance is point-in-time feedback, not a tasks-per-subscription
forecast; no effective-effort or subscription-budget measurement was invented.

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
