# AsymSci

**Asymmetric adversarial synthesis of long-horizon, open-ended scientific tasks**

SyrusNi · Kewei Feng · Xiaoyuan Zhang

[中文](README.zh-CN.md) · [Bench — evaluation protocol](BENCHMARK.md) · [Citation](#citation)

AsymSci uses the same AI model to design a scientific task in one session and solve it from scratch in another.

## The core idea · Asymmetry

**Checking a solution can be easier than finding one.** The author starts with a solution, builds a task around it and decides how to test the key claims. The solver receives the task brief, evidence and permitted tools. The reference solution and private checks stay hidden.

![The author knows one route to the summit. Only the task passes to the solver, who must find a route independently.](assets/asymmetry.png)

This gap can persist even with identical tools and compute budgets. An author who knows the underlying mechanism can simulate measurements. A solver working backward from those measurements may have to distinguish several plausible mechanisms.

Independent trials test whether the difficulty comes from the intended scientific judgment. Reviewers look for shortcuts and check that the grader accepts other valid routes to the goal.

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
  author = {{SyrusNi} and Feng, Kewei and Zhang, Xiaoyuan},
  title  = {{AsymSci: Asymmetric Adversarial Synthesis of Long-Horizon, Open-Ended Scientific Tasks}},
  year   = {2026},
  url    = {https://github.com/SyrusNi/AsymSci},
  note   = {Project overview and evaluation protocol}
}
```

## Related work

The [BigBang paper](https://endlessfrontier.tech/assets/paper.pdf) inspired the use of adversarial task synthesis. AsymSci is an independent project and uses [Harbor](https://github.com/harbor-framework/harbor) for isolated task execution and evaluation.
