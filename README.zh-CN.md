# AsymSci

**基于不对称对抗的长程开放科研难题合成**

SyrusNi · 冯柯维 · 张霄远

[English](README.md) · [Bench 评测说明](BENCHMARK.zh-CN.md) · [引用](#引用)

在 AsymSci 中，同一个模型先设计科研任务，再换到独立会话中从头求解。

## 核心理念 · 不对称性

**检验一种解法是否可行，往往比独立找到解法更容易。** 出题者从一条已知可行的解法出发，构造任务并设计检验方法。求解者只能看到题面、给定证据和允许使用的工具，看不到参考解和隐藏检验。

![出题者知道一条登顶路线。传给求解者的只有任务，求解者需要自己找到一条可行的路线。](assets/asymmetry.png)

即使双方的工具和计算预算完全相同，这种不对称性依然可能存在。出题者已知物理机制，可以模拟仪器读数。求解者从读数反推时，却可能需要在多种合理解释之间作出判断。

审题者通过独立试做检验难点是否来自预期的科学判断，既要检查有没有绕过关键步骤的捷径，也要确认评分规则能接受其他合理解法。

## 功能介绍

| 功能 | 实现方式 |
| --- | --- |
| **开放科研** | 围绕可检验的科学主张设计任务。求解者自主选择方法，用证据支持、限定或反驳主张。 |
| **长程推理图** | 把前一步的结论连到依赖它的后续判断。沿着最长的依赖链，检查其中有多少步必须依次完成。 |
| **客观与主观验证** | 用程序、数值复算或模拟器检验预测，再按评分细则审查假设、推理和结论边界，允许等价解法。 |
| **对抗迭代** | 对照得分和解题轨迹定位失误，修订题面或评分规则，再独立试做。 |
| **控制条件** | 分别调整可见信息、工具权限和计算预算，区分推理失误与资源耗尽。 |
| **共享记忆卡** | 出题者通过记忆卡比对研究问题和关键推理依赖，识别背景不同、实质重复的设计。 |

## Bench

[评测说明](BENCHMARK.zh-CN.md)介绍了如何认定有效试做、评估提交内容，以及追查得分差异的原因。

目前仅公开项目介绍和评测方法。实现代码、题集和评测结果暂未发布。

## 引用

如需引用本项目主页，可使用[引用信息](CITATION.cff)或以下 BibTeX 条目。

```bibtex
@misc{asymsci2026,
  author = {{SyrusNi} and Feng, Kewei and Zhang, Xiaoyuan},
  title  = {{AsymSci: Asymmetric Adversarial Synthesis of Long-Horizon, Open-Ended Scientific Tasks}},
  year   = {2026},
  url    = {https://github.com/SyrusNi/AsymSci},
  note   = {Project overview and evaluation protocol}
}
```

## 相关工作

本项目受 [BigBang 论文](https://endlessfrontier.tech/assets/paper.pdf)中对抗式任务合成方法的启发，独立开展研究，使用 [Harbor](https://github.com/harbor-framework/harbor) 隔离运行和评测任务。
