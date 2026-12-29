# AsymSci

**Asymmetric adversarial synthesis of long-horizon, open-ended scientific tasks**

[中文](README.zh-CN.md) · [Bench — evaluation protocol](BENCHMARK.md) · [Citation](#citation)

AsymSci studies scientific judgments that a model can verify more easily than it can make. The same AI model works in two independent sessions. The **author** designs a task, a reference solution and a way to check the answer. The **solver** gets only the task brief, the evidence and the permitted tools.

## The core idea

Given a physical model, the author can simulate what an instrument would measure. Working backward from the measurements is harder. Several explanations may fit, and the solver must establish which of them the evidence can rule out.

![The author generates observations from a known model. The solver sees the observations and must distinguish between competing models.](assets/asymmetry.png)

The author builds a task around this asymmetry. A reviewer then examines independent attempts for two kinds of failure. A shortcut can make the intended reasoning unnecessary. A rigid grader can reject a sound alternative. Either finding triggers revision and a fresh trial.

## How it works

| Capability | What it does |
| --- | --- |
| **Open-ended claims** | Defines the evidence needed to support, qualify or refute a claim. The solver chooses the method. |
| **Reasoning graphs** | Tracks how an intermediate conclusion becomes a premise for a later decision. The longest chain of necessary decisions gives the reasoning depth. |
| **Independent checks** | Pairs executable checks on predictions with a rubric for assumptions, reasoning and limits. Equivalent solutions can earn credit. |
| **Adversarial review** | Compares scores with solution traces, revises the task or grader, then runs fresh attempts. |
| **Controlled trials** | Varies access to information, tools and compute to separate a reasoning error from an exhausted budget. |
| **Shared memory cards** | Compares proposed tasks by their central claim and reasoning dependencies to catch duplicates across different settings. |

## Bench

The [evaluation protocol](BENCHMARK.md) describes what counts as a valid attempt, how submissions are assessed and how reviewers investigate score differences.

This public preview contains documentation only. The implementation, task set and evaluation results are not published here.

## Citation

To cite this project page, use the [citation metadata](CITATION.cff) or the BibTeX entry below.

```bibtex
@misc{asymsci2026,
  author = {{SyrusNi}},
  title  = {{AsymSci: Asymmetric Adversarial Synthesis of Long-Horizon, Open-Ended Scientific Tasks}},
  year   = {2026},
  url    = {https://github.com/SyrusNi/AsymSci},
  note   = {Project overview and evaluation protocol}
}
```

## Related work

The [BigBang paper](https://endlessfrontier.tech/assets/paper.pdf) inspired the use of adversarial task synthesis. AsymSci is an independent project and uses [Harbor](https://github.com/harbor-framework/harbor) for isolated task execution and evaluation.
