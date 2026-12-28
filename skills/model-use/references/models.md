# Current workhorses

Assessed: 2026-12-28. Current choices combine the user's experience, existing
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
and `gemini-helium-high`/`gemini-helium-xhigh` via agy. Claude now resolves `sonnet`
and `opus` to `claude-sonnet-5-6` and `claude-opus-5-6`, but native authentication
remains blocked. Keep the explicit
5.5 assignment above; agy still offers Sonnet 5.5, not 5.6. Astra 6.3/high and
Helium/high last passed bounded smokes on 21 December. Discovery and smoke success
do not establish a stronger app builder. Neither the previous `gemini-4-argon-high`
nor `gemini-pro-orchestrator-argon` is in the current agy catalog. Orchestrators
are different configurations, not exact-model substitutes. Escalation does not
replace the interactive manager or add ordinary rotation slots.

## Published scores

Checked 28 December 2026 against the [Artificial Analysis coding-agent board](https://artificialanalysis.ai/agents/coding-agents),
Coding Agent Index v2.1. Scores below are published agent runs, not local test
results. Higher scores are better; compare models within a column, not raw
percentages across columns with different tasks and scoring.
All 107 distinct configurations were recovered from public chart props. The
28 December snapshot records four revised Hydrogen/Neon rows and four selected
Sonnet/Opus 5.6 rows. Neon/high repository understanding is now 59.7%; Neon/xhigh
terminal work is 65.7%, with API cost now $9.96/task. Hydrogen capability scores
are unchanged, but its reported output/time/cost means changed. The page does not
explain each revision. The other eight retained rows and all retained harness
versions are unchanged.

Hydrogen/Neon use agy 1.5.8, Helium uses reported 1.6.0, and Astra uses Codex
0.174.0; installed versions are agy 1.6.1 and Codex 0.180.0. AA reports Claude
Code 2.1.351 for Sonnet 5.6 and 2.1.348 for Opus 5.6, earlier than their
[public rollout in 2.1.354, 21 December](https://github.com/anthropics/claude-code/releases/tag/v2.1.354).
Keep those reported harness versions distinct from installed 2.1.358. No run dates
were supplied; 28 December is the retrieval date, not an evaluation date.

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
| Sonnet 5.5 / high | The user's trusted app builder; the dashboard implementation also completed with manager review and corrections. Its two routes share one slot; native Claude is currently signed out, while agy passed a bounded smoke. | The published max/fallback run leads the three selected-family reference runs on repository understanding and terminal work; Neon/xhigh exceeds its repository score. Sonnet's larger output-token/time use does not prove high is best or predict its subscription allowance. |
| Hydrogen / high | The user reports strong practical results and wants regular use of the Gemini subscription. It receives alternating tasks, not just fallback work. | The current high row scores 37.6/54.6/59.1% and uses less output/time/API cost than Hydrogen/xhigh, with mixed capability changes. This supports retaining high as a practical starting point; the older 1.5.8 harness is not a local competence or allowance measurement. |
| Sol 6.2 / high or xhigh | A candidate to trial, not an unannounced replacement for the user's Sol 6.1 choice. | The published rows show a promising lower-token/lower-time option, with different scores by ability. Effort differences and lack of a matched local app trial prevent a blanket upgrade conclusion. |
| Gemini 4 Neon / high or xhigh | A public challenger; high passed a bounded smoke on 21 December and xhigh on 30 November. Hydrogen remains the user's selected worker; no representative app trial supports a replacement. | The high row exceeds Hydrogen/high on all three capabilities with fewer output tokens, but more runtime and higher API cost. Xhigh exceeds Hydrogen/xhigh on all three capabilities too. Both use older agy 1.5.8, and neither establishes subscription savings or local app competence. |
| Astra 6.3 / high or xhigh | Offered locally; a bounded high smoke passed on 21 December. No representative app trial ran, so the user's Sol 6.1 choice and weekly assessor stay unchanged. | High exceeds the selected-family reference runs on implementation and terminal work, but trails them on repository understanding. Its lower output/time means accompany higher API cost than Sol 6.1/max. Different efforts/harnesses and no Sol 6.1/high row prevent a matched upgrade conclusion. |
| Gemini Helium / high or xhigh | An efficiency candidate; high passed a local smoke on 21 December. Hydrogen remains the user's choice, and no representative app trial supports a replacement. | High uses less output/time/API cost than Hydrogen/high, but trails its implementation and repository scores while slightly leading terminal work. Xhigh improves implementation but still trails Hydrogen/high on repository understanding, with a different effort and reported 1.6.0 harness. Neither row establishes subscription savings or a blanket capability upgrade. |
| Sonnet 5.6 / high or max | A new native-Claude candidate; the alias migration is not user approval to replace Sonnet 5.5. Native login is blocked and agy does not offer 5.6, so no local trial ran. | High reports 51.1/51.6/58.1%; max reports 49.9/54.3/67.7%. These fallback-enabled runs improve implementation versus the selected Sonnet/max reference, with mixed repository/terminal results and lower output/time/API cost. Missing Sonnet 5.5/high, fallback and older reported harnesses prevent a matched upgrade conclusion. |
| Opus 5.6 / high or xhigh | A stronger implementation challenger in the public data, not a fourth rotation slot. Native login is blocked and no local app trial supports replacing the user's worker or assessor. | High reports 53.7/57.8/64.6%; xhigh reports 54.5/58.1/66.7%, with 37.2k/59.8k output tokens and $2.06/$3.11 API cost. These fallback-enabled configurations lead the displayed implementation results, but do not establish pure-model performance, subscription savings or matched daily-setting superiority. |

Decision for this assessment: keep the selected settings and round robin. A
credible improvement should be tried on a bounded representative app task with
acceptance checks, correction effort and reported usage. Record when experience,
allowance or integration makes our choice differ from the metrics; do not hide
that disagreement by relabelling a preference as a benchmark result.

## Local evidence

The 2026-12-28 pass found Codex 0.180.0, Claude Code 2.1.358 and agy 1.6.1.
Maintenance did not install/upgrade binaries, log in or change account settings.
Codex app-server returned nine models with no next page; Sol 6.1/high/xhigh remain
supported and quota lookup passed. Astra 6.3 still defaults to low. Claude
initialization resolves Sonnet/Opus aliases to 5.6 with low through max effort,
but authentication returned exit 1, `loggedIn: false`. No native inference/login
was attempted. The explicit 5.5 assignment remains; agy offers Sonnet 5.5 through
high, and Hydrogen/Neon/Helium through xhigh. It does not offer Sonnet 5.6.

A Sol 6.1/high JSONL smoke using the new `--effort high` returned `MODEL_USE_OK`,
exit 0, `turn.completed` and seven output tokens in 5.08s, with no tool events or
cwd changes. It used an ephemeral session, no-subagent request, read-only sandbox,
legacy never-approval key and 50s caller deadline. agy Hydrogen/high and Sonnet
5.5/high returned `MODEL_USE_OK`, exit 0, `SUCCESS`, usage and no early-stop reason
or denied actions: 199/6.68 and 12/4.85 output tokens/wall seconds. Exact-ID Hydrogen
resume recalled its prior answer (264 reported output tokens/4.86s; counters may
be cumulative). Unknown UUID returned exit 1, `ERROR`, reason `error`, not-found
and zero usage in 0.41s, while echoing the ID. agy checks used `--no-server`, empty
temporary workspaces, plan mode, terminal sandboxing, 35s print/50s caller
deadlines; workspaces remained empty. Effective model/effort were not echoed.
These are route checks, not app competence or allowance measurements. Astra,
Helium and Neon/high last passed smokes on 21 December; no representative app
trial or recommendation replacement ran. The new native 5.6 candidates are blocked
by authentication, not diagnosed as quota exhaustion.

[Codex 0.180.0, 23 December](https://github.com/openai/codex/releases/tag/rust-v0.180.0)
adds dedicated effort/approval controls and changes eligible workspace-write
approval defaults. The smoke checks invocation, not permission enforcement.
[Claude 2.1.354, 21 December](https://github.com/anthropics/claude-code/releases/tag/v2.1.354)
changes most aliases to 5.6 with medium defaults; explicit IDs/efforts preserve our
choices. Its schema/content-filter and worktree/resume fixes were not exercised
while signed out. The [changelog through 2.1.358](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md#21358)
was reviewed. Primary `agy changelog`, checked 28 December, reaches 1.6.4 while
the [public changelog](https://antigravity.google/docs/changelog/#rel-cli-1.5.30)
still stops at CLI 1.5.30. Only changes through installed 1.6.1 apply locally:
server-configured effort defaults, standalone/shared-server controls, explicit
hard-quota classification, print cancellation and queued-follow-up fixes.
Later CLI release dates were not supplied; failure edges were not induced.
Cursor/OpenCode had no relevant trigger and were left unchanged.

The 28 December snapshot adds four selected 5.6 configurations and revised
Hydrogen/Neon data to the earlier retained rows. No evaluation/run dates were
supplied. Unmatched Sol 6.1/high/xhigh, Sonnet 5.5/high and agy-Sonnet scores remain
unknown. Default model fallback, CLI failover and ordinary round robin are separate.
Allowance is point-in-time feedback, not a tasks-per-subscription forecast; no
effective-effort or subscription-budget measurement was invented.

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
