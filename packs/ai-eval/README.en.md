# ai-eval

> **Alpha — pack implemented; engine wiring lands in 0.6.1.** The pack already has a role, skills and a
> contract; the engine does not activate it yet.

> Versión en español: [README.md](README.md)

## Purpose

Certification of systems built on models: RAG and agentic applications. The question is not "does it
work?" but "can I prove, with evidence and thresholds, that it delivers what it promises?".

## Contents

| File | What it is |
|---|---|
| `pack.json` | Metadata: `requires: ["qa"]`, role, skills and contract. |
| `contract.md` | Fragment added to `contract/qa.md` when the pack is active. |
| `roles/eval-analyst.md` | Analysis role: decides whether evaluation is needed and designs the minimum battery. |
| `skills/ai-triage/SKILL.md` | Phase 1 questions and the triage verdict. |
| `skills/eval-design/SKILL.md` | Evaluation set, metrics per family, thresholds and judge calibration. |

## When it applies

`eval-analyst` applies the pack only when at least one phase 1 signal holds:

- output correctness cannot be verified with deterministic rules;
- the same input produces different outputs across runs;
- retrieval influences the answer;
- the system chooses tools or steps;
- an answer can be plausible and false.

If **none** holds, the work returns to the conventional cycle with one line of justification. The pack
does not apply and no metric is forced.

## Minimum criterion

**No metric without a decision it can change.** If a result does not alter a verdict, a priority or a
design, it does not enter. Start with one metric per acceptance criterion and add another only for a
concrete failure mode the previous one does not detect. The family is declared separately: retrieval,
generation or agents. Thresholds are proposed with their source and approved by the human before running.

## Principles

1. **Non-determinism.** One run proves nothing. You measure a distribution, repeat it and declare the
   variability. A single result is an anecdote in report format.
2. **An evaluation set is not a test case.** It is a dataset with a selection rule, a version and a date.
   It is cited by identifier and the value is never embedded in the case.
3. **Thresholds approved before running.** A threshold chosen after seeing the number is not a criterion,
   it is a rationalization.
4. **Retrieval and generation are measured separately.** Did it bring the right documents? Did it answer
   faithfully to what it brought? Mixing them hides which one fails.
5. **A model as judge requires calibration.** Without comparison against human labels and an
   inter-judge agreement metric, automated judging is an opinion in a uniform.
6. **Agentic systems are evaluated by their trajectory, not only the final answer.** Tools chosen,
   arguments, extra steps, task abandonment.
7. **Reproducibility.** Model version, prompt, temperature and dataset pinned and recorded. Without that
   there is no comparison between runs, only memories.

## Flow

```text
eval-analyst (triage) → [not applicable] → conventional cycle
                     → [applicable] → minimum battery → [threshold approval] → execution outside the role
```

`eval-analyst` does not execute tests, write code or write official documentation.

## Links

- Quality bundle: <https://github.com/cedaniel200/atlas-qa>
- Engine: <https://github.com/cedaniel200/atlasctl>
