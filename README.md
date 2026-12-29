# AsymSci

**Asymmetric adversarial synthesis of long-horizon, open-ended scientific tasks**

Shengding Ni · Kewei Feng · Xiaoyuan Zhang

[中文](README.zh-CN.md) · [Bench](BENCHMARK.md) · [Citation](#citation)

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

## How it works

![Plan the reasoning graph, build a task around one known route, solve it independently, and review the paths. If review reveals a problem, revise the task and try again.](assets/workflow.png)

1. **Map the reasoning.** The planner works backward from a scientific claim to the evidence needed to test it. A reasoning graph shows how each finding supports the next. The planner compares this graph with shared memory cards to spot repeated designs.
2. **Build the task.** The author writes a reference solution, builds tests for key predictions and sets criteria for judging the argument. The brief leaves the choice of method open.
3. **Solve independently.** In a fresh session, the same model gets the brief, evidence and permitted tools. It must reach and defend a conclusion without seeing the reference solution or private checks.
4. **Review and revise.** Reviewers compare the solver’s path with the reasoning graph. They accept valid shortcuts, flag hints that give away key results and identify grading rules that reject sound alternatives. The author revises the task or grader and runs a fresh trial.

## Bench

[AsymSci Bench](BENCHMARK.md) is in development. The code and tasks are not yet public.

## Citation

To cite this project page, use the [citation metadata](CITATION.cff) or the BibTeX entry below.

```bibtex
@misc{asymsci2027,
  author = {Ni, Shengding and Feng, Kewei and Zhang, Xiaoyuan},
  title  = {{AsymSci: Asymmetric Adversarial Synthesis of Long-Horizon, Open-Ended Scientific Tasks}},
  year   = {2027},
  url    = {https://github.com/SyrusNi/AsymSci}
}
```
