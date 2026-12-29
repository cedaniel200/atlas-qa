---
name: eval-design
description: Use after ai-triage says the pack applies — designs the minimum evaluation battery, the dataset record, metrics per family, thresholds and judge calibration. Trigger: "design the AI evaluation", "propose the eval metrics", "how do we measure RAG/agents?".
---

# Evaluation design

## Overview

Turns an applicable triage into the **minimum battery** that can issue a verdict. It produces a proposal:
evaluation set, metrics by family, thresholds and judge calibration. It does not execute, approve or
certify.

## When to Use

- After `ai-triage` returns `applicable`.
- When a family, metric or threshold must be proposed or revised.

Do not use to decide whether evaluation is needed. That is `ai-triage`.

## 1 · Evaluation set

An evaluation set is a **dataset**, not a test case.

- Record an identifier, a selection rule, a version and a date.
- Cite it by identifier; never embed its values in a case.
- Declare how many examples and why; the number is a proposal, not a fixed rule.
- Keep the set stable for a comparison. A new version invalidates the baseline.

## 2 · Metrics by family

Declare the family first. One metric per acceptance criterion as the starting point; add another only for
a concrete failure mode the previous one does not detect.

| Family | Candidate metrics | Report separately |
|---|---|---|
| Retrieval | recall@k, precision@k, MRR, nDCG | Did it bring the right documents? |
| Generation | faithfulness/groundedness, answer relevance, correctness against reference, hallucination rate | Did it answer faithfully to what it brought? |
| Agents | task success, tool selection, argument correctness, trajectory efficiency, abandonment/termination | Did it choose and execute the right steps? |

These are candidate metrics, not a mandate. A metric enters only if it can change a verdict, a priority or
a design. Never combine the three families into one score.

## 3 · Thresholds

- Propose the threshold **before** running, with its source: acceptance criterion, contract, baseline or
  risk.
- The human approves it. A threshold chosen after seeing the result is a rationalization.
- Record threshold, source, approver and date in the battery table.
- If no source exists, mark the threshold `TBD`; do not invent a number.

## 4 · Judge calibration

A model used as judge is an instrument; calibrate it before trusting it.

1. Select a sample labelled by humans for the same criterion.
2. Compare judge and human labels with an agreement metric (for example percent agreement or Cohen's
   kappa; the choice is part of the proposal).
3. Record disagreements and the adjudication rule.
4. Re-calibrate when the judge model, prompt or rubric changes.
5. If calibration is not possible, the judge is `not usable`; use human review or a deterministic metric.

## 5 · Reproducibility

Record for every comparison:

- model version and provider;
- prompt version and parameters (temperature or equivalent);
- evaluation set identifier, version and date;
- environment and any retrieval index version.

Repeat runs and declare the variability. A single run is an anecdote, not evidence.

## 6 · Output

- **Battery table:** `criterion | family | metric | decision it changes | threshold | source | state`.
- **Dataset record:** identifier, selection rule, version, date, size and rationale.
- **Judge record:** calibration state, agreement metric, sample and adjudication.
- **Reproducibility record:** model, prompt, parameters, environment and repetitions.
- **Open questions:** what still blocks a threshold or a metric.

## Rules

1. One run is not evidence: repeat and declare the variability.
2. No metric without a family and a decision it can change.
3. Retrieval, generation and agents are reported separately; no mixed score.
4. A threshold is proposed with a source and approved before the run.
5. The evaluation set is cited by identifier, version and date.
6. A judge is not used without calibration against human labels.
7. Agentic evaluation includes the trajectory, not only the final answer.
8. Reproducibility fields are mandatory for every comparison.
9. This skill does not execute models, benchmarks or judges, and does not invent numbers.
