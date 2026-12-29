# AsymSci Bench

[Project overview](README.md) · [中文](BENCHMARK.zh-CN.md) · [Citation](README.md#citation)

**Evaluation protocol · In development**

AsymSci evaluates whether a solver can make a sequence of scientific decisions and defend the resulting claim. The benchmark tasks, scoring programs and leaderboard are not public.

## What an attempt measures

One attempt starts in a fresh session on a fixed task version. The solver receives the task brief, permitted evidence and tools. The reference solution, private checks, authoring history and other solvers’ attempts stay hidden.

| Dimension | Evidence reviewers look for |
| --- | --- |
| **Scientific claim** | The conclusion follows from the evidence, and the solver states the assumptions and limits that matter. |
| **A single decision** | Changing a key judgment changes a checkable prediction or the strength of the conclusion. |
| **Long-horizon reasoning** | Later decisions genuinely use earlier findings. The depth of this dependency chain matters more than the number of messages or tool calls. |

## How submissions are assessed

1. **Check the task first.** Run the reference solution and an empty submission. Investigate any credit for missing work or any failure of the reference check.
2. **Examine the result and the argument separately.** Depending on the task, executable tests, numerical checks, formal verification or simulation can check outputs. A rubric covers the reasoning, including competing explanations and the limits of the conclusion. Reviewers check that a single mistake does not incur duplicate penalties.
3. **Review the solution traces.** Compare independent attempts on the same version. Trace score differences to specific decisions and inspect unexpected successes for shortcuts. A valid alternative method can expose a flaw in the grading rule.
4. **Recheck revisions.** If only the scoring rule changes, rescore the same submissions when possible. When the task or solver conditions change, collect fresh attempts and keep the versions separate.

## Interpreting outcomes

A valid attempt provides enough work to score under the stated rules. Reviewers record timeouts, missing deliverables and execution failures separately. A timed-out attempt can still contain a complete, scorable submission.

Differences in scores alone do not establish scientific difficulty. Reviewers check whether the gap survives a fair comparison of tools, compute budgets and scoring rules, and whether a particular reasoning error explains it.
