# Current workhorses

Assessed: 2027-01-02. The daily settings below fill the existing three
family slots. See the [weekly maintenance procedure](maintenance.md) for how
they are assessed.

| Family / role | Preferred route and exact model | Effort | Route fallback |
| --- | --- | --- | --- |
| OpenAI worker | `codex` with `gpt-6.3-astra` | `high` | Other eligible family, then manager |
| Anthropic worker | `claude` with `claude-opus-5-6` | `high` | For family-default assignments, `agy` with `claude-sonnet-5-5-high` at `high` as a different model within this slot. Then other eligible family, then manager. |
| Google worker (provisional) | `agy` with `gemini-4-hydrogen-high` | `high` | Other eligible family, then manager |

Pin the exact ID and requested effort. Codex advertises low as the Astra 6.3
default, and Claude 5.6 aliases may start at medium. An exact Opus 5.6 request
has no same-model agy route in the observed catalog. Sonnet 5.5 via agy remains
the explicit alternative for an Anthropic family assignment. Ordinary rotation
follows the [family order](../SKILL.md#round-robin).

## Published scores

Checked 2 January 2027 against the [Artificial Analysis coding-agent board](https://artificialanalysis.ai/agents/coding-agents),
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
0.174.0; installed versions are agy 1.6.7 and Codex 0.180.0. AA reports Claude
Code 2.1.351 for Sonnet 5.6 and 2.1.348 for Opus 5.6, earlier than their
[public rollout in 2.1.354, 21 December](https://github.com/anthropics/claude-code/releases/tag/v2.1.354).
Keep those reported harness versions distinct from installed 2.1.358. No run dates
were supplied; 2 January is this check date, not an evaluation date.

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

| Family | Decision | Supporting evidence |
| --- | --- | --- |
| OpenAI | Use Astra 6.3/high | Both patches passed 11 checks. Astra put protocol validation in the command layer and held the stock lock only for replay and update work. It used 21.5% fewer reported output tokens and finished 16.90s sooner. Its AA high row leads the other catalogued Codex high configurations on implementation. Sol 6.1/max has a stronger repository-understanding score, and its daily high setting has no comparable public row. |
| Anthropic | Use Opus 5.6/high | Both patches passed 11 checks. Opus kept HTTP-style statuses out of the store, used 8.3% fewer reported output tokens and finished 12.09s sooner. Its public high result leads Sonnet 5.6/high and Fable 5.2/high in implementation. Published Claude runs use default fallback, Sonnet 5.5/high is unscored, and Opus's local reported list-price cost was higher. |
| Google | Keep Hydrogen/high provisionally | Both passed 11 checks. Hydrogen used 22.6% fewer reported output tokens and finished 57.46s sooner. Published Neon/high scores higher on all three abilities on the same older harness and uses fewer output tokens there. The local trial did not distinguish correctness. |

Astra 6.3/high also leads its own xhigh configuration on published implementation
and terminal work at lower reported output and time. Opus 5.6/xhigh buys a
0.8 percentage-point public implementation gain over high with 22.6k more
reported output tokens and 6.1 minutes longer agent time per task. High is
the daily recommendation in both cases. The challenger screen also considered
Astra 6.2/high, Sol 6.2/high, Sonnet 5.6/high, Fable 5.2/high, Carbon/high
and Helium/high. The local trial evaluates single-model configurations.

For the next Google comparison, run Hydrogen/high and Neon/high via the same
installed agy version on a multi-module app repair that fixes filtered cursor
pagination. Independently check stable ordering with tied sort keys, filter
changes, empty pages and compatibility with existing unfiltered requests.
Choose on correctness and codebase fit, using runtime and output on ties.

## Local evidence

Each pair received identical starter files and the same inventory-app change
covering atomic batch reservation, validation, concurrent stock updates and
idempotent request replay. The assessor verified three supplied and eight independent
checks against a reference implementation before launching. Seven independent
checks reject the unmodified fixture. Both suites were then run on each
workspace outside the agent. The assessor made no corrections to passing patches.

| Exact model / requested effort | CLI | Terminal result | Supplied + independent checks | Wall time | Reported output tokens |
| --- | --- | --- | --- | --- | --- |
| `gpt-6.1-sol` / high | Codex 0.180.0 | Exit 0, turn.completed | 3/3 + 8/8 | 95.05s | 2,849 |
| `gpt-6.3-astra` / high | Codex 0.180.0 | Exit 0, turn.completed | 3/3 + 8/8 | 78.15s | 2,236 |
| `claude-sonnet-5-5` / high | Claude Code 2.1.358 | Exit 0, completed | 3/3 + 8/8 | 59.44s | 6,090 |
| `claude-opus-5-6` / high | Claude Code 2.1.358 | Exit 0, completed | 3/3 + 8/8 | 47.35s | 5,587 |
| `gemini-4-hydrogen-high` / high | agy 1.6.7 | Exit 0, SUCCESS | 3/3 + 8/8 | 60.27s | 11,609 |
| `gemini-4-neon-high` / high | agy 1.6.7 | Exit 0, SUCCESS | 3/3 + 8/8 | 117.73s | 14,997 |

Codex used workspace-write, approval never, ephemeral sessions and disabled
web search. Callers pinned both model and effort. Claude used safe mode,
acceptEdits, restricted tools, no session persistence and disabled refusal
fallback. Startup, assistant events and full modelUsage each named only the
requested Claude model. Command denials did not block either final patch or its
supplied test run. Reported list-price cost was $0.1201 for Sonnet and $0.2097
for Opus. The earlier 1 January Sonnet 5.6 trial had a conflicting revision-zero
check and extra Opus usage. It is excluded from the matched results.

The initial agy pair had a headless command denial in both runs. Exit 0 and
SUCCESS accompanied an empty response and no patch. A bounded fresh pair used
standalone accept-edits with terminal sandboxing, an explicit grant for the one
unit-test command and session-only AI-credit overage disabled. Both retry runs
completed without denials. Each init envelope identified the requested slug.
Effective reasoning effort was not independently echoed by any CLI. All attempts
used external deadlines of 180s, with a 170s print limit on agy. The timings
come from one completed run per model on one task. Subscription throughput
remains unknown.

Catalog and quota discovery passed on Codex and agy, and Claude subscription
authentication and model discovery passed. The previously installed Codex 0.180.0
and Claude 2.1.358 remained in place. Antigravity 1.6.7 was already installed.
The relevant primary notes were reviewed for
[Codex 0.180.0, 23 December](https://github.com/openai/codex/releases/tag/rust-v0.180.0),
[Claude 2.1.358, 24 December](https://github.com/anthropics/claude-code/releases/tag/v2.1.358),
[Anthropic's Opus and Sonnet 5.6 release](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6)
and [agy 1.6.7, 31 December](https://antigravity.google/docs/changelog/#rel-cli-1.6.7).
No relevant Cursor or OpenCode trigger surfaced.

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
the evidence warrants it. DeepSWE is excluded at the user's request. Distinguish
published results, local tests, user experience and the selection decision.
