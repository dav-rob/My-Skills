# Current workhorses

Assessed: 2026-12-14. Current choices combine the user's experience, existing
subscriptions and previously verified CLI access. Published scores and the reasons for
keeping these settings are below; the choices are not a ranking by benchmark
score. Recheck discovery when an ID stops working or a recommendation is stale.

| Family / role | Preferred route and exact model | Effort | Route fallback |
| --- | --- | --- | --- |
| Sol worker | `codex`: `gpt-6.1-sol` | `high`; `xhigh` for a justified escalation | Other eligible worker, then manager |
| Sonnet worker | `claude`: `claude-sonnet-5-5` | `high` | `agy`: `claude-sonnet-5-5-high`, effort `high`; then other eligible worker, then manager |
| Hydrogen worker | `agy`: `gemini-4-hydrogen-high` | `high` | Other eligible worker, then manager |
| Weekly assessor | `codex`: `gpt-6.1-sol` | `xhigh` | Preserve the previous table and report a blocked maintenance run |

Locally exposed escalation candidates include `gpt-6.2-astra` via Codex and
`claude-opus-5-5` via Claude. The current Antigravity catalog does not list the
previously recorded `gemini-4-argon-high`; `gemini-pro-orchestrator-argon` is a
different configuration, not an exact-model substitute. Discovery alone does
not establish a stronger alternative or inference availability under the current
plan. Verify before selecting one. Escalation does not replace the user's
interactive manager or add ordinary rotation slots.

## Published scores

Checked 14 December 2026 against the [Artificial Analysis coding-agent board](https://artificialanalysis.ai/agents/coding-agents),
Coding Agent Index v2.1. Scores below are published agent runs, not local test
results. Higher scores are better; compare models within a column, not raw
percentages across columns with different tasks and scoring.
All six retained configurations, raw capability scores, efficiency means and
harness versions are unchanged from the 23 November public-data snapshot.
The current page's 77 configurations were recovered across chart props, including
highlighted references. New Astra 6.3/high and xhigh rows are retained in the
14 December snapshot; they use Codex 0.174.0, not our installed 0.168.0.
Neon/xhigh remains a public challenger; its 30 November smoke completed, but no
representative app trial or daily high measurement supports changing the choice.
The source supplies harness versions below, but no evaluation/run dates for
these rows; 14 December is the retrieval date, not an evaluation date.

### Coding abilities

| Published model / effort / agent | Implementation: FrontierCode-AA 2.0 | Repository understanding: SWE-Atlas-QnA-AA | Terminal work: Terminal-Bench 4.1 |
| --- | --- | --- | --- |
| Sol 6.1 / max / Codex 0.154.0 | 42.5% | 59.9% | 54.0% |
| Sonnet 5.5 / max / Claude Code 2.1.280 (default fallback) | 39.1% | 64.2% | 65.7% |
| Hydrogen / xhigh / Antigravity 1.5.8 | 36.6% | 60.2% | 60.1% |
| Sol 6.2 / high / Codex 0.166.0 (candidate) | 38.3% | 50.5% | 53.5% |
| Sol 6.2 / xhigh / Codex 0.166.0 (candidate) | 40.4% | 51.3% | 57.6% |
| Gemini 4 Neon / xhigh / Antigravity 1.5.8 (candidate) | 43.0% | 67.7% | 65.2% |
| Astra 6.3 / high / Codex 0.174.0 (candidate, not locally offered) | 43.8% | 49.7% | 67.2% |
| Astra 6.3 / xhigh / Codex 0.174.0 (candidate, not locally offered) | 42.8% | 52.4% | 65.7% |

Daily-setting coverage: the retrieved board has no matching rows for Sol 6.1/high
or xhigh, Sonnet 5.5/high, or Hydrogen/high. The max/xhigh rows above are context,
not scores attributed to our daily settings. No matching Sonnet-through-agy row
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
| Hydrogen / xhigh / Antigravity 1.5.8 | 199.1k | 32.1 min | $4.45 |
| Sol 6.2 / high / Codex 0.166.0 (candidate) | 20.0k | 10.6 min | $0.76 |
| Sol 6.2 / xhigh / Codex 0.166.0 (candidate) | 26.2k | 12.6 min | $0.90 |
| Gemini 4 Neon / xhigh / Antigravity 1.5.8 (candidate) | 125.6k | 30.5 min | $6.86 |
| Astra 6.3 / high / Codex 0.174.0 (candidate, not locally offered) | 11.8k | 10.5 min | $2.15 |
| Astra 6.3 / xhigh / Codex 0.174.0 (candidate, not locally offered) | 18.6k | 14.4 min | $3.35 |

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
| Hydrogen / high | The user reports strong practical results and wants regular use of the Gemini subscription. It receives alternating tasks, not just fallback work. | The xhigh reference supplies coding evidence and uses more output tokens than the Sol max run. Different benchmark difficulty prevents treating the columns as ability ratios. High remains a practical starting choice; its exact coding-agent score is unknown here. |
| Sol 6.2 / high or xhigh | A candidate to trial, not an unannounced replacement for the user's Sol 6.1 choice. | The published rows show a promising lower-token/lower-time option, with different scores by ability. Effort differences and lack of a matched local app trial prevent a blanket upgrade conclusion. |
| Gemini 4 Neon / xhigh | A public Gemini challenger with a successful bounded local smoke on 30 November; Hydrogen remains the user's selected worker. The route is accessible, but a representative app trial is still needed for a competence-based replacement. | The same-suite xhigh row beats Hydrogen/xhigh in all three capabilities, with fewer output tokens and slightly less agent time, but higher API cost. It is not evidence for Neon/high or a subscription-budget improvement; no matched local app trial supports replacing Hydrogen. |
| Astra 6.3 / high or xhigh | A new public challenger, absent from this account's local Codex catalog. No inference or app trial was attempted; the user's Sol 6.1 choice and weekly assessor stay unchanged. | High exceeds the selected-family reference runs on implementation and terminal work, but trails them on repository understanding. Its lower output/time means accompany higher API cost than Sol 6.1/max. Different efforts/harnesses and no Sol 6.1/high row prevent a matched upgrade conclusion. |

Decision for this assessment: keep the selected settings and round robin. A
credible improvement should be tried on a bounded representative app task with
acceptance checks, correction effort and reported usage. Record when experience,
allowance or integration makes our choice differ from the metrics; do not hide
that disagreement by relabelling a preference as a benchmark result.

## Local evidence

The 2026-12-14 pass found Codex 0.168.0, Claude Code 2.1.340 and agy 1.5.25.
Maintenance did not install/upgrade binaries, log in or change account settings.
Read-only discovery confirmed Sol 6.1/high/xhigh and Sonnet 5.5/high support.
Codex's quota read and agy model listing and `agy usage` JSON succeeded.
Antigravity still lists Hydrogen/Neon through xhigh and Sonnet 5.5 through high.
Native Claude authentication returned exit 1, `loggedIn: false`; inference was
skipped, and this route stays blocked until login is restored. Its previous
23 November timeout was incomplete, not evidence of quota exhaustion.
Sonnet through agy supplies the configured alternative route within the same slot.

On agy 1.5.25, Hydrogen/high and Sonnet/high returned `MODEL_USE_OK`, exit 0,
`SUCCESS`, usage and no early-stop reason or denied actions: respectively 152
output tokens/4.78 seconds and 12/4.44 seconds. A fresh-process Hydrogen resume
retained its ID and recalled the code word (201 reported output tokens/4.70s);
resume counters may be cumulative and are not added to the first turn.
An unknown UUID returned exit 1, `ERROR`, `finished_reason: "error"`, a not-found
diagnostic and zero reported usage in 0.32s. It still echoed the requested ID;
ID equality alone is insufficient. Checks used an empty temporary workspace,
plan mode, terminal sandboxing, 35s print timeouts and 50s caller deadlines.
Effective model/effort were not echoed. These establish connectivity and tested
resume cases, not app competence, effective effort or subscription allowance.
Neon/xhigh last passed a smoke on 30 November; no repeat or app trial was needed.

The primary `agy changelog` now reaches 1.5.30; the public web page still reaches
1.5.16. Installed 1.5.25 includes the 1.5.22 terminal-error and 1.5.24 background
recovery fixes, but neither edge was induced. Newer 1.5.28 can use a default model
when a resumed model disappears and fixes missing quota counts shown as zero;
these are release claims, not tested local behavior. Keep provider model fallback
separate from CLI failover and ordinary rotation.
[Codex 0.175.0, 9 December](https://github.com/openai/codex/releases/tag/rust-v0.175.0)
reports configuration-override deprecation and blocked-pipe interruption fixes;
[0.177.0, 11 December](https://github.com/openai/codex/releases/tag/rust-v0.177.0)
reports worker-resume metadata protections. Neither is installed.
[0.177.3, 11 December](https://github.com/openai/codex/releases/tag/rust-v0.177.3)
sets Astra 6.3 as the bundled default, but local account discovery does not offer
it. Do not infer entitlement or silently substitute the weekly assessor.
The [Claude changelog through 2.1.346](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md#21346)
was reviewed; its newer headless resume/error changes are distinguished from
installed 2.1.340 in the guide. Cursor/OpenCode had no relevant trigger.

The six retained public rows remain exactly equal to the 23 November snapshot.
New Astra high/xhigh figures are in `docs/model-scores/2026-12-14.json`; no
recommendation changed. No matched daily high or agy-Sonnet rows were recovered.
Allowance is point-in-time feedback, not a tasks-per-subscription forecast.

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
