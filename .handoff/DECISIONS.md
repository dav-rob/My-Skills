# Decisions

Decision: Manage combined weekly model/CLI maintenance in Scheduled Jobs.
Reason: The owner wants to inspect and adjust it in the existing Jobs dashboard.
Alternatives considered: Keeping the Codex automation or running both schedules.
Consequences: Monday 09:00 Europe/London. The live job settings alone select the
assessor model and effort. The verified migration paused Codex and preserved
its history, private scheduler memory and independent localhost results page.
Routine maintenance leaves schedule and assessor settings to the owner.

Decision: Select current workhorses based on evidence within the rotation.
Reason: The original models persisted through repeated reports that lacked
matched comparisons. An old choice does not decide current capability.
Alternatives considered: Copying the leaderboard's top composite score or holding
whenever the published settings differ from local ones.
Consequences: The job compares credible candidates, tests real gaps under a
bound, publishes supported changes, and reports the next test for each unresolved
choice. Rotation order remains independent of which model fills a slot.

Decision: Make mac-login a direct dedicated-Keychain workflow for unattended
website/browser-based tool sign-in when a password manager needs a human unlock.
Reason: The user wants reusable instructions that avoid unsuccessful autofill and
vault exploration. Password-manager protections remain intact.
Consequences: Generic examples only; credential retrieval and browser operation
are verified separately. Native-only tools need their own integration, and
screen-lock/reboot reliability must not be inferred from a retrieval check.

Decision: Define the project around any GitHub source, every compatible tool,
and the safest, most secure distribution possible.
Reason: The user clarified that personal skills and the current supported tools
describe today's implementation rather than the vision.
Alternatives considered: Limiting the goal to dav-rob/My-Skills and seven targets.
Consequences: Future coverage and safeguards should serve this broader goal;
do not describe current static checks as the final security solution.

Decision: Bootstrap only installs the command and its PATH line.
Reason: Skill installation must always be explicit.
Alternatives considered: Implicit installation of all personal skills.
Consequences: `install` requires a name or `--all`, including rejecting empty names.

Decision: Install from the exact audited commit, and exact path for a named skill.
Reason: Default HEAD can change and gh otherwise prefers the latest release tag.
Alternatives considered: Unpinned fetch after audit; copying temporary local files.
Consequences: Remote source metadata is retained; rerun explicit install for updates.

Decision: Use subshell functions for audit helpers.
Reason: POSIX shell function variables otherwise overwrite caller status/state.
Alternatives considered: Non-POSIX `local`; manual global-variable prefixes.
Consequences: Bulk format failures survive successful static scans.

Decision: Preflight all uninstall paths and check physical parent directories.
Reason: String-prefix checks allow traversal and symlink escapes.
Alternatives considered: Removing any reported path containing `/skills/`.
Consequences: Only active configured directories can be removed; leaf symlinks
can be unlinked. Each existing parent component is checked for symlinks.

Decision: Include `antigravity2.0` alongside the older Antigravity and CLI targets.
Reason: gh maps Antigravity 2.0 to `.gemini/config/skills`, while the older target
uses `.gemini/antigravity/skills`. Installation success alone does not prove app discovery.
Alternatives considered: Packaging skills as a plugin; dropping the older target.
Consequences: Default directories include `.gemini/config/skills` alongside both
older Antigravity locations; configurable paths now control placement.

Decision: Retire the legacy linker after verifying native app discovery.
Reason: Antigravity 2.18.1 lists the installed exact-address skill as Global in
Settings → Customizations. The user agreed to retire the duplicate install route.
Alternatives considered: Keeping checkout symlinks and a plugin bundle.
Consequences: `skills/link-skills.sh` is removed; existing user links/plugins are
not deleted. Future skills use explicit audited skillstrap installs.


Decision: Use one persistent active directory list for install, list and uninstall.
Reason: Scheduled jobs and other tools need directories outside gh's built-in
agent scan; the user requested commands to list, add and remove paths.
Alternatives considered: Keeping a separate custom-path append list alongside
hardcoded agent installs, which would make default-path removal ineffective.
Consequences: gh `--dir` preserves remote pinned metadata; defaults map the seven
existing tools plus scheduled jobs. The first add/remove saves the complete list,
including default removals. Empty configuration disables installation. Removing
paths never deletes skills; re-add a path to manage skills left there.

Decision: Treat path configuration as private data and preflight installation too.
Reason: User-selected destinations expand the write/removal boundary. Shell
configuration execution, traversal, overlapping roots and parent/target links
could cause unintended writes or deletion.
Alternatives considered: Accepting arbitrary filesystem paths or following links.
Consequences: Only paths beneath HOME; no traversal/control characters or overlaps.
Atomic mode-0600 config writes; all roots checked before writes/deletion, then
rechecked per destination. Existing skill trees with links cannot be overwritten.
Path removal can still disable a registered root that subsequently became a link.

Decision: Keep CLI skills grouped under skills/cli in source and named cli-*.
Reason: The user requested source organization and flat installation names.
Alternatives considered: Nested installed directories; copying catalog skills unchanged.
Consequences: Instructions are independently authored from reviewed candidates,
official docs and local checks. Per-tool discovery replaces static model catalogs;
YOLO flags respect the user's authorization. Quota counts and error contracts
remain tool-specific; successful inference is only claimed where observed.

Decision: Accept one safe source scope in gh uninstall identities.
Reason: Pinned remote installation of skills/cli/cli-codex keeps its flat folder
and frontmatter name, but gh list derives cli/cli-codex from github-path metadata.
Alternatives considered: Stripping source metadata; accepting arbitrary name paths.
Consequences: Flat-name uninstall works with a lowercase slug scope, retaining
exact leaf/parent preflight. Source metadata and pins are preserved; native list
may still show scope/name. Traversal and multi-component identities aren't stripped.

Decision: Keep model coordination as one instruction-only round-robin skill.
Reason: The user wants predictable alternation across the OpenAI, Anthropic and
Google subscriptions, with whichever interactive model is present as manager.
Alternatives considered: Per-task score optimization, fixed strongest-model use,
or treating the Google worker as a failover.
Consequences: Exclude the manager's family from normal workers. Routes for the
same family share one slot. The existing local rotation keys remain stable when
a recommendation changes. A configured alternative model is available for a
family-default assignment. An explicit exact-model request needs that same model.
Bounded fallback ends with the manager working directly. The dated reference
contains the current IDs and efforts. Local session and rotation state stays
outside Git.

Decision: Use current Artificial Analysis coding evaluations as the discovery hub.
Reason: Individual benchmark relevance changes quickly; the user excludes DeepSWE.
Alternatives considered: Permanently fixing a benchmark list or inventing a
weighted leaderboard from overlapping measurements.
Consequences: Stable capability categories, primary-source evidence and modest
changed-route tests; preserve recommendations when evidence is inconclusive.
Weekly maintenance is scoped to the model table and existing CLI skills.

Decision: Serve the model summary from canonical skill files on localhost.
Reason: The user wants a very lightweight website kept current by weekly work.
Alternatives considered: Separate generated content or hosted framework app.
Consequences: Python standard library, no request-time model calls or build,
loopback port 48173, and a per-user macOS service independent of the weekly AI
review. Only explicit page/health routes; no repository/state directory serving.
Weekly review checks health and source consistency even when choices do not change.

Decision: Show quantitative evidence separately from selection policy.
Reason: The user wants to compare personal experience and budget choices with
metrics, and found two-step arrows ambiguous about round robin.
Alternatives considered: A hidden recommendation rationale, a single highest-score
ranking, or assigning a published max score to our daily high setting.
Consequences: Explicit repeating task sequences; visible published scores,
efficiency and reasons inside Current recommendations; dated primary-source
snapshots; unknown matched settings remain unknown. Existing choices are not
silently replaced by the newest model or best headline score.
