# Negative knowledge

What was tried: Marker-only detection of the bootstrap PATH block.
Why: Avoid duplicate `.zshrc` edits.
What happened: A marker with no export prevented repair; an existing export with
no marker was duplicated.
Conclusion: Check for the exact PATH export line instead.

What was tried: Audit functions sharing ordinary shell variables.
Why: Simple POSIX shell implementation.
What happened: Bulk static scanning reset the validator's failure status to PASS.
Conclusion: Isolate function variables with subshells and test combined failures.

What was tried: Uninstall path checks using home prefix and any `/skills/` segment.
Why: Permit user-scope installations from gh.
What happened: Traversal and parent symlinks could escape the intended location;
removing earlier rows before validating later rows caused partial deletion.
Conclusion: Allowlist parents, resolve them physically, and preflight all rows.

What was tried: Quietly skipping files over 1 MiB during the audit.
Why: Keep scans inexpensive.
What happened: Oversized suspicious files could receive PASS without being scanned.
Conclusion: Reject oversized files explicitly.

What was tried: Treating `gh --agent antigravity` installation as sufficient for
Antigravity 2.0.
Why: The target name appeared to cover Antigravity generally.
What happened: Skills existed under `.gemini/antigravity/skills` but were absent
from the app. Installing with `antigravity2.0` into `.gemini/config/skills` made
exact-address appear as Global in Settings → Customizations.
Conclusion: Use the surface-specific target and verify app discovery. The old
slash-command picker initially remained stale even after installation; the
Customizations screen showed the newly loaded skill.

What was tried: Treating local gh install selection as remote path selection.
Why: Verify the grouped CLI skills before publishing.
What happened: --from-local with skills/cli/cli-codex/SKILL.md was not found;
selecting cli-codex succeeded. Remote pinned exact-path selection also succeeded,
but its listing identity was scoped rather than flat.
Conclusion: Preserve exact remote path selection for audited installs and handle
scope metadata in uninstall; don't switch to local copying to hide the namespace.

What was tried: Short OpenCode smoke deadlines and interpreting startup-only output.
Why: Bound CLI validation cost and duration.
What happened: Default/free and local requests emitted only start events within
short deadlines. Explicit discovered free models later completed, and local
Qwen3.6 needed a longer deadline. Qwen3.8 still missed 90 seconds.
Conclusion: Refresh discovery, pin a selected model, and distinguish timeout from
authentication/quota errors. Start events never establish success.


What was tried: Reading only object-valued Artificial Analysis benchmarkRows.
Why: Extract selected public chart data without a private API or browser scripts.
What happened: Highlighted rows were RSC references to another section in the same
response; object-only extraction omitted Neon/xhigh and other public variants.
Conclusion: Resolve references such as `$31:props:children:props:rows:N` before
claiming a configuration is absent. Keep raw fractions and provenance in the
selected dated snapshot; do not invent scores for still-missing daily settings.

What was tried: Inferring missing daily-effort benchmark rows from a long console
summary of recovered chart objects.
Why: Keep the public-data review bounded.
What happened: Output truncation hid Neon/high; a final structured model/effort
filter found it. The reference and snapshot were corrected in `89ef1b3`.
Conclusion: Check coverage against the saved structured rows, tolerating null
model/effort metadata. Truncated display output cannot establish absence.


What was tried: Evaluating one Sonnet 5.6/high API repair as possible upgrade evidence.
Why: Native authentication had returned and the public implementation scores were
credible challengers to the selected Sonnet 5.5.
What happened: Nine tests passed, but the fixture contradicted its positive-revision
contract for revision zero. The model disclosed following the test. Assistant
events named Sonnet while modelUsage also included Opus, despite disabled refusal
fallback; the extra model's purpose is unknown.
Conclusion: Align contracts/tests before future comparisons and preserve complete
modelUsage. Do not call this a clean correctness comparison or pure Sonnet run,
or infer the extra model was a refusal fallback. Use the later verified pair
for the Anthropic workhorse decision.

What was tried: Standalone agy 1.6.7 app edits in accept-edits mode without an
explicit test-command grant.
Why: Compare Hydrogen and Neon at high effort with unchanged user permissions.
What happened: Both runs returned exit 0 and SUCCESS with an empty answer,
denied command and no patch. Both fresh copies passed the acceptance checks
after allowing one exact test command through session-only settings and using
native file tools for the rest.
Conclusion: Check the outcome independently. Preserve approval policy and use
the narrow test grant for the next pair.
