# atlas-qa

> **Alpha.** Bundle of the ATLAS suite for the quality cycle. The `atlasctl` engine lands in 0.6.0 and
> bundle wiring in 0.6.1. Nothing here is installable yet.

> Versión en español: [README.md](README.md)

This repository is **content**, not a product: roles, skills and a contract fragment that the engine
applies over a project. It is not cloned in order to be used.

## Structure

```text
bundle.json          bundle metadata: id, dependencies, roles and skills
contract/qa.md       fragment of the base contract (not an AGENTS.md of its own)
roles/               procedure for each role exclusive to this bundle
skills/              techniques, loaded by whichever role needs them
packs/               optional specializations (ai-eval)
```

`bundle.json` declares `requires: ["core"]`. Shared roles (`analyst`, `researcher`, `reviewer`,
`doc-writer`) come from the `core` bundle, and this bundle **specializes them with skills** instead of
redefining them. One copy of each role, no drift between products.

## What is a role, a skill, a pack or a profile

The classification is not cosmetic: each one fails in a different way.

| Kind | Test | Misused |
|---|---|---|
| **Role** | Own mandate, own stopping points, own write limits | Two roles with the same mandate drift apart |
| **Skill** | Same mandate, different checklist | Turns into roles that contradict each other |
| **Pack** | Different artifacts or acceptance model, same gates | A bundle that is really a technique |
| **Profile** | Stack, language, commands, paths | The content stops being agnostic |

Applied to this bundle:

| Piece | Kind | Why |
|---|---|---|
| `test-analyst` | role | Designs, stops for approval, never automates |
| `test-automation` | role | Writes code, runs, never designs |
| Design review | skill of `reviewer` | Same mandate as code review, different checklist |
| Automation review | skill of `reviewer` | Idem |
| `researcher` | role from `core` + `quality-research` | The role already exists; the technique is local |
| `doc-writer` | role from `core` + `docs-quality` | Idem |
| `performance-testing` | skill | A technique: no own flow, no own gates |
| `ai-eval` (RAG, agents) | pack | Different artifacts and acceptance model, same gates |

## Roles

| Role | Prompt | Responsibility | Writes to |
|---|---|---|---|
| `test-analyst` | `roles/test-analyst.md` | Strategy, plan, cases, data and traceability | `artifacts/analysis/` |
| `test-automation` | `roles/test-automation.md` | Automatability, architecture and test code | the project's test area |

## Packs

| Pack | Path | When |
|---|---|---|
| `ai-eval` | `packs/ai-eval/` | RAG or agentic systems; it requires triage before any metric. |

## Skill Registry

> Triggers can be expressed in any language; each skill declares examples in its `description`.

| Skill | Path | Trigger |
|---|---|---|
| `docs-quality` | `skills/docs-quality/` | Consolidate inputs into official documentation |
| `review-test-design` | `skills/review-test-design/` | Review a test design before approval |
| `review-test-automation` | `skills/review-test-automation/` | Review automation before validation |
| `quality-research` | `skills/quality-research/` | Verify an external fact that changes the design |
| `performance-testing` | `skills/performance-testing/` | Latency, concurrency or capacity requirement |

## Cycle

```text
Human → test-analyst → reviewer → [approval] → test-automation → reviewer → [validation] → doc-writer
              ↕ researcher (on demand)
```

- **Researcher:** citable external facts only; business knowledge is answered by the person, never by the
  agent. The reviewer blocks any unsourced claim, so it is neither overused nor forgotten.
- **Reviewer:** one role, two moments: it reviews the package before approval and the automation before
  validation.
- **Loops:** at most two rounds per loop. If a finding reopens, it is escalated to the human instead of
  repeating the round.
- **Parallelism:** readers only; the engine declares the limit according to machine resources.

Details in `contract/qa.md`.

## Pending for 0.6.1

- **`atlas-core`**: the `core` bundle with the base contract and the six shared roles. It lives inside
  `atlas-dev` today; it is split out once the engine is published, to avoid duplicating the migration.
- **`ai-eval` pack wiring**: the pack is implemented in `packs/ai-eval/` with a role, skills and a
  contract; the engine activates it in 0.6.1. Same flow, different techniques: evaluation set, rubrics,
  score baselines and statistical thresholds.
- **Templates**: plan, cases, matrix and report, linked from the skills.

## Links

- Engine: <https://github.com/cedaniel200/atlasctl>
- Development bundle: <https://github.com/cedaniel200/atlas-dev>
