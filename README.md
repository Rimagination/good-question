<p align="center">
<picture>
  <source srcset="assets/good-question-integrated-banner-1280.webp" type="image/webp">
  <img src="assets/good-question-integrated-banner-1280.png" alt="Good Question hero" width="920">
</picture>
</p>

<div align="center">

# Good Question

**简体中文** · [English](./README.en.md)

<a id="zh-cn"></a>

<a id="中文"></a>

**把选题变成能用证据检验的科研问题。**<br>
例如，观察到城市绿地更凉，下一步该怎么区分遮阴和蒸腾的作用？

[快速开始](#快速开始) · [使用案例](#使用案例) · [能力边界](#能力边界) · [参考文献](#参考文献)

<p align="center">
  <img alt="License MIT" src="https://img.shields.io/badge/License-MIT-1F5E4A?style=for-the-badge">
  <img alt="Hosts Codex and Claude Code" src="https://img.shields.io/badge/Hosts-Codex%20%7C%20Claude%20Code-D9A441?style=for-the-badge">
  <img alt="Status Active Development" src="https://img.shields.io/badge/Status-Active%20Development-6B8F71?style=for-the-badge">
</p>

</div>

## 从选题到检验

如果两个机制都能解释同一张温度图，最有用的下一步是找一项能区分它们的观测。先看能否从现有数据提出不同预测，再决定补测什么。

## 快速开始

### 安装

Codex:

```bash
git clone https://github.com/Rimagination/good-question.git ~/.codex/skills/good-question
```

Claude Code:

```bash
git clone https://github.com/Rimagination/good-question.git ~/.claude/skills/good-question
```

其他 agent 也可以使用：把 `SKILL.md` 当作主流程，把 `references/` 当作按需加载的方法卡即可。

装好后先试一个无需上传文件的例子。

```text
用 $good-question 帮我把“城市绿地更凉”改写成一个可检验的问题。
我能测地表温度和冠层覆盖度。请比较遮阴与蒸腾两种解释，
指出还缺什么观测，给出两周内可以试做的方案。
```

**预期结果**包括一个研究问题、两个解释各自的可检验预测，以及能区分它们的最小补测方案。核对现有观测是否足以支持机制判断。

## 使用案例

### 你可以用它做什么

| 你的状态 | 它会帮你做什么 |
|---|---|
| 只有一个模糊兴趣 | 把兴趣拆成可比较的候选问题 |
| 找到了文献空白 | 判断这个空白是否真的有理论或实践价值 |
| 已经有一个想法 | 检查重要性、可行性、可证伪性和两周内可做的初步验证 |
| 想做机制解释 | 拆出竞争性假设和关键判别实验 |
| 准备 proposal 或基金 | 模拟评审会攻击哪里，并给出修补方式 |
| 方向依赖近期进展 | 先整理公开来源的领域简报，再定制问题 |
| 项目卡住了 | 用边界条件、失败信号和条件变化重新定位问题 |

最简单的用法：

```text
用 $good-question 帮我把这个粗略想法打磨成一个好的科研问题：
[你的想法]
```

如果你愿意提供更多上下文，效果会更好：

```text
领域：
当前想法或困惑：
已有数据 / 方法 / 资源：
时间限制：
目标：论文 / 开题 / 基金 / 初步验证 / rebuttal
我最担心的问题：
```

更多常用入口：

```text
用 $good-question 压力测试这个 proposal，重点找评审最可能攻击的地方：
[proposal 摘要]
```

```text
用 $good-question 把这个文献空白改写成更有理论贡献的问题：
[空白描述]
```

```text
用 $good-question 先做一个基于公开来源的领域简报，再帮我形成候选问题：
[领域或方向]
```

```text
用 $good-question 先做来源核查，检查这些文献是否真的支持我的文献空白和贡献声明：
[你的文献空白 / 关键声明 / 文献列表]
```

### 不同领域怎么用

如果你来自生态、遥感、AI4Science、社会科学、生物医学、人文解释型研究或工程系统，先看 [`docs/field-playbooks.md`](docs/field-playbooks.md)。

它不是给 agent 的方法卡，而是给研究者的使用指南：每个领域应该提供什么上下文、常见弱问题是什么、好问题通常长什么样、评审最容易攻击哪里，以及该选择导师/评审/合作者/基金哪种模式。

## 它会输出什么

通常会得到一张或几张“好问题卡”。中文用户默认会得到类似这样的本地化卡片：

```markdown
**暂定题目：** ...
**核心研究问题：** ...
**为什么值得做：** ...
**它挑战了什么默认假设：** ...
**竞争性解释：** ...
**关键判别证据或实验：** ...
**什么结果会推翻它：** ...
**两周内可做的初步验证：** ...
**最强评审质疑：** ...
**下一步动作：** ...
```

重点不是把话说漂亮，而是让你能判断：这个问题值不值得继续推进。

## 能力边界

`good-question` 可以帮你把研究问题整理得更清楚、更可检验，但它不是全知百科，不会替你编造领域共识。需要当前领域信息或本地知识不足时，它应该显式进入增强检索，先基于公开来源形成简报，再明确哪些判断来自证据，哪些只是推断。
它不会把“我没查到”写成“没人做过”，也不会在没有来源时声称某个文献空白、共识或最新趋势已经成立。

它也不会把每个想法都包装成“可做”。如果一个问题只有 novelty、没有受众、无法证伪，或者负结果学不到东西，它会建议重写、搁置或放弃。

## 进阶指南

### 它如何工作

`good-question` 的流程很简单，但会比较严格：

1. 先判断你现在处在什么状态：模糊兴趣、文献空白、已有想法、proposal，还是卡住的项目。
2. 根据语境切换导师、评审、合作者或基金模式。
3. 如果需要领域定制，就先整理简明的领域简报，区分来源证据、推断和未知。
4. 对生态、遥感、AI4Science、社会科学、生物医学等场景，按需加载轻量领域适配器。
5. 如果用户要求第一性原理或规则冲突判断，就把第一性原理当作校准工具：检查问题价值、关键假设、竞争解释、可推翻条件和证据边界，但不绕过来源核查、领域证据或竞争性假设。
6. 用结构化视角生成候选问题，但不把候选问题直接当成答案。
7. 用重要性、可行性、可证伪性、证据杠杆和负结果价值来收敛。
8. 把“主题、方法、文献空白”这类比较弱的表述改写成真正的问题。
9. 做最后的评审式压力测试：如果评审会拒，先修到能站住。

### 什么是好问题

在这个项目里，一个 good question 至少要通过七个检查：

1. **有意义。** 回答它会改变理论、方法、实践、政策或下一步研究。
2. **够具体。** 它不是一个宽泛主题，而是一个可被证据触及的问题。
3. **有竞争解释。** 至少存在两个或三个可能解释，而不是只有一个偏爱的假设。
4. **可以被推翻。** 有结果会削弱、修正或杀死它。
5. **现实中能启动。** 研究者能在现实约束下启动一个可信的初步验证。
6. **负结果也有价值。** 即使主要假设不成立，也能产生有价值的边界、机制或方法信息。
7. **需要时有依据。** 如果问题依赖当前领域状态，它必须能追溯到公开来源，或明确标注为推断。

### 第一性原理如何辅助项目

第一性原理在 `good-question` 里不是一套新的总规则，而是帮助用户把研究问题拆回最基本的判断：为什么值得做，哪些是假设，哪些有证据，什么结果会推翻它，下一步最小测试是什么。

它主要辅助三件事：

- **避免问题过大：** 把宏大的方向收束成可以用证据检验的具体问题。
- **看清隐藏假设：** 区分真正的约束、可争辩的假设和已经有来源支持的判断。
- **保留不同解释：** 要求保留竞争性解释和可能失败的测试，而不是只给出一个看似顺畅的答案。

这和项目现有体系并不冲突：科学哲学文献指出，不同学科中的第一性原理地位并不完全相同 [11][12]，原则推理也需要保留可错性和经验校验 [13]；因此它会配合强推理、问题化和来源核查使用，而不是替代它们 [4][5][14]。

### 方法来源

这个 skill 不是凭空写出来的一套提示词。它把一些可靠来源中的科研思维动作沉淀成可复用流程：

| 来源线索 | 这个项目吸收了什么 |
|---|---|
| Alon, Fischbach, Stanford Engineering [1][2][3] | 选问题是一种可训练能力，要比较问题、识别陷阱，不要方法先行 |
| Platt [4] | 好问题应该能产生竞争性假设和判别实验 |
| Alvesson & Sandberg [5] | 不要只找文献空白，要挑战文献背后的默认假设 |
| Heilmeier Catechism [6] | proposal 必须说清楚目标、受众、风险、成功标准和失败标准 |
| Hamming, Nielsen [7][8] | 科研品味来自长期维护重要问题清单和可攻击机会 |
| Peters [9] | 好问题常常来自对文献、不确定性和约束的反复重写 |
| Orchestra Research [10] | 用结构化视角发散，再用严格标准收束 |
| First-principles literature [11][12][13][14] | 回到基本约束、厘清关键假设，并结合证据、领域规范和竞争性解释检验研究判断 |

<a id="references--参考文献"></a>

## 参考文献

下列文献是本技能的方法来源。

1. Alon, U. (2009). How to choose a good scientific problem. *Molecular Cell, 35*(6), 726-728. https://doi.org/10.1016/j.molcel.2009.09.013
2. Fischbach, M. A. (2024). Problem choice and decision trees in science and engineering. *Cell, 187*(10), 2363-2367. https://doi.org/10.1016/j.cell.2024.03.012
3. Stanford Engineering. (2024, October 23). How to pick and solve the next great problem. https://engineering.stanford.edu/news/how-pick-and-solve-next-great-problem
4. Platt, J. R. (1964). Strong inference. *Science, 146*(3642), 347-353. https://doi.org/10.1126/science.146.3642.347
5. Alvesson, M., & Sandberg, J. (2011). Generating research questions through problematization. *Academy of Management Review, 36*(2), 247-271. https://doi.org/10.5465/amr.2009.0188
6. DARPA. (n.d.). The Heilmeier Catechism. Retrieved June 1, 2026, from https://www.darpa.mil/about/heilmeier-catechism
7. Hamming, R. W. (1986). You and your research. Bell Communications Research colloquium. https://www.cs.virginia.edu/~robins/YouAndYourResearch.html
8. Nielsen, M. (2004). Principles of effective research. https://michaelnielsen.org/blog/principles-of-effective-research/
9. Peters, M. A. K. (2025). How to develop good research questions. *Nature Human Behaviour*. https://doi.org/10.1038/s41562-025-02292-5
10. Orchestra Research. (n.d.). Research Idea Brainstorming. *AI-Research-SKILLs*. Retrieved June 1, 2026, from https://github.com/Orchestra-Research/AI-Research-SKILLs/blob/main/21-research-ideation/brainstorming-research-ideas/SKILL.md
11. Herfeld, C., & Ivanova, M. (2021). Introduction: first principles in science-their status and justification. *Synthese, 198*, 3297-3308. https://doi.org/10.1007/s11229-020-02801-1
12. Hendry, R. F. (2021). Elements and (first) principles in chemistry. *Synthese, 198*, 3391-3411. https://doi.org/10.1007/s11229-019-02312-8
13. Hoover, K. D. (2021). First principles, fallibilism, and economics. *Synthese, 198*, 3309-3327. https://doi.org/10.1007/s11229-018-02021-8
14. Tan, J., & Xiao, X. (2025). Harness first-principles thinking in problem-based learning for chemical education. *Journal of Chemical Education, 102*(2), 943-947. https://doi.org/10.1021/acs.jchemed.4c01178

<p align="right"><a href="#good-question">回到顶部</a></p>

<a id="english"></a>

[Read in English →](./README.en.md)

## 作者名片

<p align="center">
  <a href="https://raw.githubusercontent.com/Rimagination/easygee/main/assets/readme/author-card.webp"><img src="https://raw.githubusercontent.com/Rimagination/easygee/main/assets/readme/author-card.webp" width="800" alt="川柏同学的名片，含 GitHub 账号 Rimagination 和微信二维码。点击查看原图。"></a>
</p>

## Star History

<p align="center">
  <a href="https://www.star-history.com/?repos=Rimagination%2Fgood-question&amp;type=date&amp;legend=top-left">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/svg?repos=Rimagination%2Fgood-question&amp;type=date&amp;legend=top-left&amp;theme=dark">
      <img src="https://api.star-history.com/svg?repos=Rimagination%2Fgood-question&amp;type=date&amp;legend=top-left&amp;theme=light" width="720" alt="GitHub Star 变化曲线 · Rimagination/good-question">
    </picture>
  </a>
</p>

[查看交互版 Star History](https://www.star-history.com/?repos=Rimagination%2Fgood-question&type=date&legend=top-left)
