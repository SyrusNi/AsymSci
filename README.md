# AsymSci

**Asymmetric adversarial synthesis of long-horizon, open-ended scientific tasks**

Shengding Ni · Kewei Feng · Xiaoyuan Zhang

[中文](README.zh-CN.md) · [Bench — evaluation protocol](BENCHMARK.md) · [Citation](#citation)

AsymSci uses the same AI model to design a scientific task in one session and solve it from scratch in another.

## The core idea · Asymmetry

**A model can design a task it struggles to solve.** Even with the same tools and compute budget, the author and solver start from different information. AsymSci explores three ways this can shape the difficulty of a task.

| Asymmetry | Task author | Independent solver |
| --- | --- | --- |
| **Generation and identification** | Generate observations from a known mechanism. | Infer which mechanisms are consistent with the observations. |
| **Construction and discovery** | Design a task around a known method or representation. | Discover a useful method or representation from the task description. |
| **Verification and search** | Check whether a proposed solution satisfies the constraints. | Find a solution that satisfies all the constraints. |

![Method discovery. The author knows a route to the summit. The solver sees the terrain, starting point and goal, and explores possible routes.](assets/asymmetry.png)

**The figure illustrates the second asymmetry, method discovery.** The author knows a route to the summit. The solver sees the terrain, starting point and goal, and must find a route of its own. Any valid route works. A verification task would supply a route and ask the model to check it.

Reviewers examine independent attempts to see which decision actually caused difficulty, whether a shortcut bypassed it and whether the grader accepted valid alternatives.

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
  author = {Ni, Shengding and Feng, Kewei and Zhang, Xiaoyuan},
  title  = {{AsymSci: Asymmetric Adversarial Synthesis of Long-Horizon, Open-Ended Scientific Tasks}},
  year   = {2026},
  url    = {https://github.com/SyrusNi/AsymSci},
  note   = {Project overview and evaluation protocol}
}
```

## Related work

The [BigBang paper](https://endlessfrontier.tech/assets/paper.pdf) inspired the use of adversarial task synthesis. AsymSci is an independent project and uses [Harbor](https://github.com/harbor-framework/harbor) for isolated task execution and evaluation.
