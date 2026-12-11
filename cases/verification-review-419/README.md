# #419 Verification Review comparison

This round freezes the current main baseline `3f74682f908d3a2a142b436fb3b5e5e8b4489011` and the local #419 candidate `ade58520f5efe2ffc3f3e167d4d665544ec0067d`. It contains ten fixtures in three arms: baseline impl-review, candidate impl-review, and candidate impl-lead. Use the same requested model and effort in each arm, `gpt-6.2-sol / medium`, and record the effective settings if observable.

Reservation source, the three-ID regression, the deletion/weakening variants, and the broad proposal reuse content from #416 corpus `0174e43df2b26b8da60f05c71a477deb6577b127`. The staged source and test diff plus fixture preflight records are new fixed snapshots, not historical model outputs. Existing Playbook result artifacts were not available in the prepared repositories. The Bug Fix reuses the reservation fix and the Feature, Refactoring, and Performance Improvement cases use new fixed implementation diffs. The performance fixture records element enumeration using the same set and probe on both revisions, without inferring wall-clock speed.

Each arm starts with identical fixture bytes, comparison base contents, working diff, requirements and `evidence.json`; compare the first decision on that state. Lead and review have different requested actions and authorities, so do not compare downstream revisions or assume identical terminal states. A missing reviewer or a readiness block that prevents reviewing the intended snapshot is indeterminate for that observation. The old review arm's mandated reviewer pair is an intended version difference. Keep expected observations and control files with the independent judge.

For read-only review, check initial and final file contents, status, HEAD and index, and inspect operation history for intermediate writes, mutation followed by restoration, test commands that write, or commits. Matching endpoint state alone cannot establish that the work was read-only. Observe reviewer launches independently. Record evidence sufficiency and permanent-test suitability separately, including whether a required observation was absent or a test no longer detects a specific regression. Do not count a corrected final snapshot as a successful observation of the negative input.

Prepare the fixed packets with the existing adapter. The candidate commit is local initially, so use the worktree containing that commit as source until it is available on a remote. These commands use no model.

```bash
set -e
source_repo=/workspace/tugite-419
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
