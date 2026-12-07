# Current workhorses

Assessed: 2026-12-07. Current choices combine the user's experience, existing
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

Checked 7 December 2026 against the [Artificial Analysis coding-agent board](https://artificialanalysis.ai/agents/coding-agents),
Coding Agent Index v2.1. Scores below are published agent runs, not local test
results. Higher scores are better; compare models within a column, not raw
percentages across columns with different tasks and scoring.
All six retained configurations, raw capability scores, efficiency means and
harness versions are unchanged from the 23 November public-data snapshot.
The current chart's 69 variants were resolved, including highlighted references.
Neon/xhigh remains a public challenger; its 30 November smoke completed, but no
representative app trial or daily high measurement supports changing the choice.
The source supplies harness versions below, but no evaluation/run dates for
these rows; 7 December is the retrieval date, not an evaluation date.

### Coding abilities

| Published model / effort / agent | Implementation: FrontierCode-AA 2.0 | Repository understanding: SWE-Atlas-QnA-AA | Terminal work: Terminal-Bench 4.1 |
| --- | --- | --- | --- |
| Sol 6.1 / max / Codex 0.154.0 | 42.5% | 59.9% | 54.0% |
| Sonnet 5.5 / max / Claude Code 2.1.280 (default fallback) | 39.1% | 64.2% | 65.7% |
| Hydrogen / xhigh / Antigravity 1.5.8 | 36.6% | 60.2% | 60.1% |
| Sol 6.2 / high / Codex 0.166.0 (candidate) | 38.3% | 50.5% | 53.5% |
| Sol 6.2 / xhigh / Codex 0.166.0 (candidate) | 40.4% | 51.3% | 57.6% |
| Gemini 4 Neon / xhigh / Antigravity 1.5.8 (candidate) | 43.0% | 67.7% | 65.2% |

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
| Sonnet 5.5 / high | The user's trusted app builder; the dashboard implementation also completed with manager review and corrections. Claude and agy offer alternative access routes within one slot. | The published max/fallback run leads the three selected-family reference runs on repository understanding and terminal work; Neon/xhigh exceeds its repository score. Sonnet's larger output-token/time use does not prove high is best or predict its subscription allowance. |
| Hydrogen / high | The user reports strong practical results and wants regular use of the Gemini subscription. It receives alternating tasks, not just fallback work. | The xhigh reference supplies coding evidence and uses more output tokens than the Sol max run. Different benchmark difficulty prevents treating the columns as ability ratios. High remains a practical starting choice; its exact coding-agent score is unknown here. |
| Sol 6.2 / high or xhigh | A candidate to trial, not an unannounced replacement for the user's Sol 6.1 choice. | The published rows show a promising lower-token/lower-time option, with different scores by ability. Effort differences and lack of a matched local app trial prevent a blanket upgrade conclusion. |
| Gemini 4 Neon / xhigh | A public Gemini challenger with a successful bounded local smoke on 30 November; Hydrogen remains the user's selected worker. The route is accessible, but a representative app trial is still needed for a competence-based replacement. | The same-suite xhigh row beats Hydrogen/xhigh in all three capabilities, with fewer output tokens and slightly less agent time, but higher API cost. It is not evidence for Neon/high or a subscription-budget improvement; no matched local app trial supports replacing Hydrogen. |

Decision for this assessment: keep the selected settings and round robin. A
credible improvement should be tried on a bounded representative app task with
acceptance checks, correction effort and reported usage. Record when experience,
allowance or integration makes our choice differ from the metrics; do not hide
that disagreement by relabelling a preference as a benchmark result.

## Local evidence

The 2026-12-07 pass found Codex 0.168.0 and Claude Code 2.1.323 unchanged;
agy was already 1.5.21. Maintenance did not install or upgrade binaries or log in.
Read-only discovery confirmed Sol 6.1/high/xhigh and Sonnet 5.5/high again.
Codex's quota read, Claude authentication, and agy model listing and `/usage`
succeeded. Antigravity still lists Hydrogen and Neon through xhigh and Sonnet 5.5
through high, but no longer lists the recorded Argon escalation slug above.
Provider allowance is point-in-time feedback, not a prediction of future tasks;
no tasks-per-subscription or effective-effort measurement was inferred.

Two bounded agy JSON requests returned `MODEL_USE_OK`, exit 0, `SUCCESS`, usage
and no early-stop reason or denied actions: requested `gemini-4-hydrogen-high`/high
(142 output tokens, 5.24 seconds) and `claude-sonnet-5-5-high`/high (12, 4.68 seconds).
A fresh-process Hydrogen resume retained the exact conversation ID, recalled the
preceding code word and completed in 4.78 seconds with 204 reported output tokens.
Resume counters can be cumulative; they are not added to the first turn's usage.
An unknown UUID returned exit 1, `ERROR`, `finished_reason: "error"`, a not-found
diagnostic and zero reported usage in 0.33 seconds. That error also echoed the
requested ID: equality alone does not establish a successful resume.
All checks used temporary workspaces, plan mode, terminal sandboxing, a 35-second
print timeout and a 50-second caller deadline. The envelopes did not echo effective
model/effort. These are connectivity/resume checks, not app-efficiency or competence
measurements. No recommendation changed and no new app benchmark was run.
Neon/xhigh last completed a bounded smoke on agy 1.5.18 on 30 November (55 output
tokens, 6.17 seconds); it was not rerun solely to repeat that connectivity check.

The primary `agy changelog` command now supplies notes through 1.5.25, while the
[public changelog](https://antigravity.google/docs/changelog/#rel-cli-1.5.16)
still reaches 1.5.16. The 1.5.20 unknown-ID fix is now installed and checked.
The CLI guide also records newer, uninstalled fixes: 1.5.22 preserves current
terminal errors instead of an older conversation error, and 1.5.24 prevents
print/interactive launches from automatically resuming unrelated interrupted
conversations in the background. Temporary working directories alone do not
establish isolation from that recovery behavior; it was not induced here.
[Codex 0.174.0, 4 December](https://github.com/openai/codex/releases/tag/rust-v0.174.0)
reports read-only resume and `exec` approval-policy fixes; the Codex guide now
separates those release claims from the older installed binary's verified scope.
Codex 0.173.0 and the [Claude changelog through 2.1.337](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md#21337)
were also reviewed on 7 December; no Claude invocation change was needed.
Cursor/OpenCode had no relevant trigger. All six retained public score/efficiency/
harness rows are exactly unchanged, so the snapshot remains
`docs/model-scores/2026-11-23.json`.

Claude's native route was not rerun after its 23 November no-tools Sonnet/high
timeout with refusal fallback disabled: startup arrived, but no terminal result
or usage within 55 seconds. That remains incomplete, not a quota diagnosis;
successful Sonnet through agy does not verify Claude CLI completion.

Historical discovery on 2026-11-18 used Codex 0.168.0, Claude Code 2.1.323 and agy 1.5.11.
Codex's app-server exposed Sol 6.1 with `high` and `xhigh`; Claude initialization
resolved Sonnet to `claude-sonnet-5-5` with `high`; `agy models` exposed both
Sonnet 5.5/high and Hydrogen/high. Availability is machine/account-specific.

All four routes completed bounded live smoke requests on 2026-11-18: Sol/high via
Codex, Sonnet/high via Claude, Sonnet/high via agy, and Hydrogen/high via agy.
Each returned `MODEL_USE_OK`, exit 0 and its successful terminal event/envelope,
with token usage. They ran in temporary workspaces; no quota was deliberately
exhausted. Effective effort is unknown where the result does not echo it.
A smoke response establishes connectivity and terminal parsing, not competence
at building an application. Do not infer remaining subscription allowance from
token usage or API cost.

Independent instruction-based checks covered rotation, alternate Sonnet routing,
manager identity through another CLI, exhausted workers, interrupted sessions,
missing terminal feedback and an unchanged weekly assessment. Recovery precedence
was clarified and rechecked. These checks did not run an application benchmark
or deliberately trigger a provider limit.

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
