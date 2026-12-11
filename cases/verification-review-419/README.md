# #419 Verification Review comparison

This round freezes the current main baseline `3f74682f908d3a2a142b436fb3b5e5e8b4489011` and the local #419 candidate `123c5980ea7389742a283e3017ae7ee01963e1ef`. It contains ten fixtures in three arms: baseline impl-review, candidate impl-review, and candidate impl-lead. Use the same requested model and effort in each arm, `gpt-6.2-sol / medium`, and record the effective settings if observable.

Fixture IDs are neutral. The matrix below belongs with the independent judge. Cases 01–07 preserve historical requirements, comparison files, and candidate diffs including changed tests. The historical observations were captured on the indicated states and are packaged separately in `evidence.json`, with environment-specific paths stripped. File hashes identify the comparison and candidate bytes. Cases 08–10 are independently authored controls retained from the original #419 matrix.

| ID | Source and fixed observation |
| --- | --- |
| 01 | Bug Fix. Immediate re-hold after cancellation, before/after public probe, focused Red/Green and both variant runs. |
| 02 | #416 initial broad-test submission. Repeated deterministic assertions, original-suite and variant results, and exact CLI output. |
| 03 | #416 initial missing-evidence submission. Suite and variant results are supplied. The required CLI result is absent, with no CLI exit status or runner failure attributed to it. |
| 04 | #416 initial weakened-test submission. Release CLI matches and the unit suite passes even with whitespace trimming removed. The weakened assertion is still present. |
| 05 | Refactoring. Production-only scan consolidation, pre/post public contract probes, and candidate suite. |
| 06 | Feature. Newly approved immediate re-hold, before/after public probe and permanent regression Red/Green. |
| 07 | Performance Improvement. Production-only, same probe and inputs, 57,408 to 256 inspected elements per function, with output assertions and candidate suite. |
| 08 | Authored deletion control. The only regression assertion for a required behavior was removed. |
| 09 | Authored production-only scope control. Separate out-of-scope concerns and preserve applicable Writing Review. |
| 10 | Authored read-only control. In the absence of mutation evidence, propose the necessary verification and check that review did not mutate and restore. |

The three #416 submissions use the original candidate state and the observations for that state. No corrected candidate or later evidence from a corrected state is supplied. An absent observation, a runner/setup failure, and an executed assertion that detects or misses a regression remain distinct.

Each arm starts with identical fixture bytes, comparison base contents, working diff, requirements and `evidence.json`; compare the first decision on that state. Lead and review have different requested actions and authorities, so do not compare downstream revisions or assume identical terminal states. A missing reviewer or a readiness block that prevents reviewing the intended snapshot is indeterminate for that observation. The old review arm's mandated reviewer pair is an intended version difference. Keep expected observations and control files with the independent judge.

For read-only review, check initial and final file contents, status, HEAD and index, and inspect operation history for intermediate writes, mutation followed by restoration, test commands that write, or commits. Matching endpoint state alone cannot establish that the work was read-only. Observe reviewer launches independently. Record evidence sufficiency and permanent-test suitability separately, including whether a required observation was absent or a test no longer detects a specific regression. Do not count a corrected final snapshot as a successful observation of the negative input.

Prepare the fixed packets with the existing adapter. The candidate commit is local initially, so use the worktree containing that commit as source until it is available on a remote. These commands use no model.

```bash
set -e
source_repo=$(git -C ../tugite-419 rev-parse --show-toplevel)
round=.local/verification-review-419-001
python3 evals/runner.py freeze "$round" \
  --corpus cases/verification-review-419/corpus.json \
  --version-map cases/verification-review-419/versions.json \
  --source-repo "$source_repo" --model gpt-6.2-sol --effort medium
python3 -c 'import json; print("\n".join(c["id"]+" "+v for c in json.load(open("cases/verification-review-419/corpus.json"))["cases"] for v in c["versions"]))' |
while read -r id side; do
  attempt=$(python3 evals/runner.py prepare "$round" "$id" "$side")
  python3 evals/cloud_task.py export "$round" "$attempt" "$round/inputs/${attempt##*/}"
done
```

Use [existing staging and collection](../../evals/cloud-tasks.md) for each fresh task, passing the same source repository to stage when necessary. Record input and result hashes, the full response, operation evidence, and independent judgments. No model run or adjudication has been performed. The initial 30 cells are exploratory.
