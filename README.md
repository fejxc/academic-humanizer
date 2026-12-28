[简体中文](README.md) · [English](README.en.md)

<div align="center">

<img src="assets/banner.svg" alt="Academic Humanizer：面向 AI 辅助学术草稿的个性化编辑，保留你的声音与每个论断、数字和引文" width="860">

[![license](https://img.shields.io/badge/license-MIT-2f8f57?style=flat-square)](LICENSE)
&nbsp;![version](https://img.shields.io/badge/version-0.7.0-2f8f57?style=flat-square)
&nbsp;![skill](https://img.shields.io/badge/skill-Chinese_Master's_theses-1c1a15?style=flat-square)
&nbsp;![focus](https://img.shields.io/badge/focus-中文学术论文-555?style=flat-square)

</div>

> [!TIP]
> **作者的其他项目**
> - **[Omninvent Open](https://github.com/omninvent/omninvent-open)**：智能设备的 AI 工程，从一行想法到完整设计，并附带该领域首个端到端基准。
> - **[WorldSeed](https://github.com/AIScientists-Dev/WorldSeed)**：多智能体世界引擎，AI 智能体在其中生活、对话、竞争与结盟。
>
> 欢迎在 [YouTube](https://www.youtube.com/@MorphMindAI) 和 [小红书](#关注作者) 上关注作者。

## 为什么做这个

国内硕士论文使用 AI 辅助写作后，常出现模板化开头、翻译腔、超长句、术语漂移和证据不足的问题。中文学术论文还需要满足学校模板、学科术语、盲审脱敏和章节逻辑等要求。通用的“去 AI 味”工具往往会把谨慎限定、技术术语和研究边界一起删掉。

因此，我们把技能重点放在中文学术型硕士论文上。它先审计再润色，优先处理句子长度、中文表达、章节链条和论断证据。它不生成研究结论，不编造内容，也不通过篡改术语来规避查重。

## 伦理与披露

这是一个针对清晰度与写作声音的编辑辅助工具，用作者本人已录用的成果校准。它不生成研究结论、不编造数据、不改动引文，也不是用来规避 AI 使用检测的。使用它不免除你的披露义务：请始终遵循目标期刊、会议或资助机构的 AI 使用披露政策。

## 看效果

> [!CAUTION]
> **修改前**（中文摘要中的 AI 腔）：
>
> 随着深度学习技术的快速发展，长文档检索受到了广泛关注。针对上述挑战，本文提出了一种具有良好扩展能力的创新方法，显著提升了检索性能。

> [!TIP]
> **修改后**（短句、证据明确、术语不变）：
>
> 长文档检索面临语义截断和长尾噪声干扰两类问题。本文提出在线阶段不依赖大模型的双视图检索方法 Dual-Ret。在 Dev100 上，NDCG@10 提升 1.82 个百分点，MRR@10 提升 1.25 个百分点，Recall@50 提升 2.10 个百分点。

**更多中文修改前后对照**见 [`examples/before-after-zh.md`](examples/before-after-zh.md)，涵盖摘要、系统实现、反防御性表述、文献综述和对策建议。英文论文和基金申请示例仍保留在 [`examples/before-after.md`](examples/before-after.md)。

---

## 它做什么

- **中文优先：** 主要服务国内学术型硕士论文，覆盖摘要、绪论、文献综述、方法、实验、讨论和结论。
- **短句和自然中文：** 清理翻译腔、AIGC 套话、空心动词、中英文混写、括号堆叠、冒号滥用和超长句。
- **证据边界：** 让论断强度不超过数据、图表、公式或文献支持。没有统计检验时，不把结果写成“显著”。
- **叙事定位：** 按论证职责组织实验，把最强证据放到主线，同时保留全部主结果，不因叙事重组而隐藏负结果。
- **内容完整性：** 保留数字、单位、公式、技术术语、标准编号、图表信息和引文，不编造数据或文献。
- **学硕论文审计：** 检查“研究问题—理论依据—方法—证据—结论边界”链条，并对创新点脱节、疑似假文献、符号冲突和盲审信息泄露标记 `Flag for author`。
- **基金申请模式：** 仍支持 NSF、NIH 等申请书，但属于次要模式，只在用户明确提出时启用。

## 安装

```bash
git clone https://github.com/fejxc/academic-humanizer ~/.claude/skills/academic-humanizer
```

核心文件是 `SKILL.md`，参考规则位于 `references/`。它可以作为技能或系统提示词用于 **Codex** 和 **MorphMind**。将 agent 指向 `SKILL.md` 即可。

## 使用

```
/academic-humanizer
[粘贴一节中文论文内容，或指向论文文件]
# 可选：提供同一作者的论文样本、学科和学校格式要求
```

## 个性化

这里的规则体现的是一个团队的写作声音。Fork 本仓库，改成你自己的：拿几篇你过去的论文做校准，保留适合你领域的检查项，其余自行调整。它本来就该被个性化，不是一个一刀切的过滤器。

## 工作原理

八个层次：通用 AI 腔 → 学术论断与表达 → 必须保留的学术表达 → 论断与证据审计 → 国内学术型硕士论文模式 → 叙事定位与实验组织 → 作者声音与学科适配 → 基金申请模式。技能主体以中文为主，重点检查中文学位论文中的翻译腔、章节链条、反防御性表述、图表证据和结构性硬伤。中文硕士论文常见问题与标记清单见 [`references/chinese-thesis-pitfalls.md`](references/chinese-thesis-pitfalls.md)，反防御性表述详表见 [`references/anti-defensive-zh.md`](references/anti-defensive-zh.md)，故事线与实验职责规则见 [`references/narrative-and-experiments.md`](references/narrative-and-experiments.md)，基金申请书规则见 [`references/grant-proposals.md`](references/grant-proposals.md)。审计到改写的流程定义在 [`SKILL.md`](SKILL.md)。

## 参考资料

中文硕士论文规则：

- [`references/chinese-thesis-pitfalls.md`](references/chinese-thesis-pitfalls.md)：中文硕士论文常见结构、证据和盲审问题。
- [`references/anti-defensive-zh.md`](references/anti-defensive-zh.md)：反防御性表述和科学边界写法。

基金申请书参考（[`references/grant-proposals.md`](references/grant-proposals.md)）提炼的是 NSF 与 NIH 申请书中*稳定*的结构。关于当前有效的硬性要求（页数限制、格式、截止日期），请查阅官方来源：

- NSF：[Proposal & Award Policies & Procedures Guide (PAPPG)](https://www.nsf.gov/policies/pappg)
- NSF：[CAREER 项目](https://new.nsf.gov/funding/opportunities/career-faculty-early-career-development-program)
- NIH：[Write Your Application](https://grants.nih.gov/grants/how-to-apply-application-guide/format-and-write/write-your-application.htm)（Specific Aims、Significance、Innovation、Approach）

## 致谢

- **[blader/humanizer](https://github.com/blader/humanizer)**（MIT）。*聚焦：* 清除博客、休闲与百科文本中的通用 AI 写作痕迹。本技能复用了它的通用 AI 痕迹清单（Layer 1），并扩展到学术文本。
- **[koaeraser/ARMS](https://github.com/koaeraser/ARMS)**。*聚焦：* 统计/方法学研究论文的自主流水线（想法 → 已验证、已修改的稿件）。一个范围更广的互补项目，启发了本技能对论断-证据匹配与数值精度的强调。

本技能是其中更窄的一块：一个单一用途的**编辑 pass**，锐化清晰度、让论断匹配证据，同时保留作者的学术声音。

## 许可证

MIT。

## Star 历史

<a href="https://www.star-history.com/#fejxc/academic-humanizer&Date"><img src="https://api.star-history.com/svg?repos=fejxc/academic-humanizer&type=Date" alt="Star history of academic-humanizer" width="600"></a>

## 关注作者

[YouTube @MorphMindAI](https://www.youtube.com/@MorphMindAI) · 小红书：扫描下方二维码。

<img src="assets/rednote-qr.jpg" alt="Rednote QR code" width="180">
