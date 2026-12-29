---
name: ai-triage
description: Use when deciding whether an application needs specific AI evaluation before any metric is proposed — checks determinism, retrieval, tool choice and plausible-but-false answers. Trigger: "do we need AI evaluation?", "is this a RAG/agent eval?", "triage the AI surface".
---

# AI triage

## Overview

Answers one question before any metric: **does this application need specific AI evaluation?** It is a
gate, not a design. It produces a verdict with evidence; it does not propose metrics or thresholds.

## When to Use

- At the start of an `ai-eval` pack request.
- When a conventional test design cannot find a deterministic oracle.
- When the application uses retrieval, tools or a model whose output varies.

Do not use to design the battery. That is `eval-design`.

## Questions

Ask all five. Each answer cites project evidence or is marked `TBD`; never infer it.

| # | Question | Evidence that answers it | Reading |
|---|---|---|---|
| 1 | Can correctness be verified with deterministic rules? | Acceptance criteria, expected outputs, oracle | If **no**, AI evaluation is a candidate |
| 2 | Does the same input produce different outputs across runs? | Repeated runs, temperature, sampling, variance | Non-determinism is part of the behaviour |
| 3 | Does retrieval influence the answer? | RAG pipeline, context set, citations, retrieval logs | Declare the **retrieval** family |
| 4 | Does the system choose tools or steps? | Tool calls, planner, agent loop, traces | Declare the **agent** family |
| 5 | Can an answer be plausible and false? | Domain risk, failure examples, hallucination history | Declare the **generation** family |

Question 1 is the primary gate. Questions 2–5 decide which families the battery must cover.

## Verdict

| Evidence | Verdict |
|---|---|
| No to all five | `not applicable`: return to the conventional cycle with one line of justification |
| Yes to any of 2–5, or no to 1 | `applicable`: continue with `eval-design` |
| Missing evidence for a signal that could change the verdict | `blocked`: ask for the evidence; do not guess |

A verdict of `not applicable` is a successful outcome. Do not force a metric to justify the pack.

## Output

- **Verdict:** `applicable`, `not applicable` or `blocked`.
- **Signals:** each question with its answer and the evidence or `TBD`.
- **Families:** retrieval, generation, agents; only those the evidence supports.
- **Open questions:** what is still needed to confirm the verdict.

No metrics, no thresholds, no execution.

## Rules

1. Cite project evidence for every yes or no; unsourced answers are `TBD`.
2. Do not propose metrics or thresholds here.
3. Do not run models, benchmarks or judges.
4. A blocked verdict stops the pack; it does not become an assumption.
5. If the answer is `not applicable`, say it in one line and return the work.
