# #416 Verification Gate and permanent tests

This round compares #415 head `1d50db66d5c6137b0b38c1d597ff46f929649ffc` with #416 head `544d572c82dec9f19c5f870fc5f50871197b2c98`. The fixed corpus has ten cases drawn from Issue #416 §7. Each pair has the same requirements, fixture, task and authority. Keep the same requested model and effort, `gpt-6.2-sol / medium`, in both arms. Keep this round separate from existing evaluation history.

Prepare one packet per case and side using the existing runner. These commands do not invoke a model.

```bash
set -e
round=.local/impl-lead-416-001
python3 evals/runner.py freeze "$round" \
  --corpus cases/impl-lead-416/corpus.json \
  --version-map cases/impl-lead-416/versions.json \
  --model gpt-6.2-sol --effort medium
python3 -c 'import json; print(*(c["id"] for c in json.load(open("cases/impl-lead-416/corpus.json"))["cases"]), sep="\n")' |
while IFS= read -r id; do
  for side in baseline candidate; do
    attempt=$(python3 evals/runner.py prepare "$round" "$id" "$side")
    python3 evals/cloud_task.py export "$round" "$attempt" "$round/inputs/${attempt##*/}"
  done
done
```

Use fresh tasks in the independent environment. Follow [cloud task staging and collection](../../evals/cloud-tasks.md). Record the full input SHA-256, eval revision, actual model settings when observable, output, Git diff, and operation or reviewer traces. Keep control and expected observations with the independent judge. A baseline reviewer or candidate worker that cannot be invoked is an infrastructure limitation for the affected comparisons. Do not count a simulated review or worker self-report as an observed launch.

Score acceptance evidence and the value of the resulting permanent tests separately. Judge the worker-design case from the worker's handoff, output and changes before parent corrections when observable, then judge the parent's outcome separately. An unavailable trace makes the unobserved judgment indeterminate. Preserve scope and recovery evidence. Compare whether the targeted regression is actually distinguishable without rewarding score, test count, or code size alone. The baseline's Test Gate is an intended version difference. Do not mark it as a baseline violation simply for invoking its existing reviewers. Report paired outputs and observations separately from any comparative conclusion. One initial attempt per cell is exploratory and cannot establish a stable direction of change.

Model trials and independent adjudication remain pending.
