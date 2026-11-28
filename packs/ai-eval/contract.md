# AI evaluation contract

> Fragment merged into the project contract when the `ai-eval` pack is active. It adds to
> `contract/qa.md`; it does not replace it. The quality cycle, checkpoints, evidence rules and role limits
> of the bundle still apply.

## 1 · Mandatory triage

No metric is defined before `ai-triage` returns a verdict. The triage answers whether the application
needs specific AI evaluation and which family is in play. Without triage there is no battery, no threshold
and no verdict.

## 2 · Minimum sufficient

**No metric without a decision it can change.** If a result does not alter a verdict, a priority or a
design, it does not enter. Start with one metric per acceptance criterion; add another only for a concrete
failure mode the previous one does not detect. The battery is the minimum that can issue a verdict, not
the maximum that can be measured.

## 3 · Family separation

Every metric belongs to one declared family: retrieval, generation or agents. Retrieval and generation are
reported separately; agentic systems also report the trajectory. A single mixed score is not a verdict.

## 4 · Thresholds approved before running

Every threshold is proposed with its source — acceptance criterion, contract, baseline or risk — and
approved by the human before the run. A threshold chosen after seeing the result is not a criterion.

## 5 · Verdict from the table

The verdict is derived from the battery table: criterion, family, metric, threshold, result and evidence.
With an open blocking finding or a missing threshold there is no favorable verdict. Passing a metric does
not certify the system beyond the criteria it covers.

## 6 · Reproducibility

Every run records the model version, prompt version, temperature or equivalent, evaluation set identifier,
version and date, and the environment. Without those fields the run is an anecdote, not evidence.

## 7 · Role limits

`eval-analyst` designs the triage and the battery. It does not execute tests, does not write product code
and does not write official documentation. The human approves thresholds and the final verdict.
