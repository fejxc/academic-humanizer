[简体中文](README.md) · [English](README.en.md)

<div align="center">

<img src="assets/banner.svg" alt="Academic Humanizer：面向 AI 辅助学术草稿的个性化编辑，保留你的声音与每个论断、数字和引文" width="860">

[![license](https://img.shields.io/badge/license-MIT-2f8f57?style=flat-square)](LICENSE)
&nbsp;![version](https://img.shields.io/badge/version-0.6.0-2f8f57?style=flat-square)
&nbsp;![skill](https://img.shields.io/badge/skill-papers_theses_and_grant_proposals-1c1a15?style=flat-square)
&nbsp;![built by](https://img.shields.io/badge/built_by-NSF,_CAREER,_NIH_R01-555?style=flat-square)

</div>

> [!TIP]
> **作者的其他项目**
> - **[Omninvent Open](https://github.com/omninvent/omninvent-open)**：智能设备的 AI 工程，从一行想法到完整设计，并附带该领域首个端到端基准。
> - **[WorldSeed](https://github.com/AIScientists-Dev/WorldSeed)**：多智能体世界引擎，AI 智能体在其中生活、对话、竞争与结盟。
>
> 欢迎在 [YouTube](https://www.youtube.com/@MorphMindAI) 和 [小红书](#关注作者) 上关注作者。

## 为什么做这个

我们团队不少人要写论文和基金申请书，后来开始用 AI 辅助起草。问题是 AI 生成的稿子又泛又长：满是"In recent years..."式的开头、夸大的措辞和超长的句子，还会偏离作者本人的声音，丢掉学术写作赖以生存的精确性。

市面上有叫"humanizer"的工具，但都是给博客和营销文案做的。拿去改论文或 NSF 申请书，它会连同精确性一起抹平——学术写作所依赖的谨慎措辞第一个被牺牲。

于是我们自己攒了一个。校准方法是让 AI 把自己的草稿与我们团队已录用的论文、已获批的申请书逐篇对比，再人工过一遍差异。它并不复杂，也不是为了应付评审、骗过检测器或制造虚假的新颖性。我们想要的只是：AI 辅助的稿子读起来清晰、像作者自己写的，数字、引文和论断原样保留。

## 伦理与披露

这是一个针对清晰度与写作声音的编辑辅助工具，用作者本人已录用的成果校准。它不生成研究结论、不编造数据、不改动引文，也不是用来规避 AI 使用检测的。使用它不免除你的披露义务：请始终遵循目标期刊、会议或资助机构的 AI 使用披露政策。

## 看效果

> [!CAUTION]
> **修改前**（典型的 AI 腔草稿）：
>
> In recent years, continual learning has attracted increasing attention and achieved remarkable
> success. However, existing methods still face crucial challenges. In this proposal, we propose a novel
> framework that leverages cutting-edge techniques to delve into these intricate problems, paving the way
> for a transformative paradigm that will revolutionize the field.

> [!TIP]
> **修改后**（清晰、像作者本人、论断与证据挂钩）：
>
> Continual learning matters, but today's methods stay empirical and their principles are unclear. That
> limits reliability and progress. This proposal builds a principled framework on three fronts:
> adaptation, soft supervision, and cross-domain knowledge. We demonstrate it on autonomous driving and
> network management.

**更多修改前后对照**见 [`examples/before-after.md`](examples/before-after.md)：一个通用示例、一份 NIH Specific Aims 页，以及一份获批的 NSF CAREER 项目摘要。中文学位论文示例（摘要、系统实现、反防御性表述、文献综述与对策建议）见 [`examples/before-after-zh.md`](examples/before-after-zh.md)。

---

## 它做什么

- **提升清晰度、回归作者声音：** 修剪通用 AI 措辞（"paves the way"、"extensive experiments"、"to the best of our knowledge"、"In recent years..."、delve/underscore/tapestry、三段式堆叠、超长句、破折号），让稿子更接近作者本人的风格。
- **论断与证据绑定：** 动词强度不超过数据（`prove` → `show empirically`），模糊的程度词变成有出处的区间。
- **不动真正的学术内容：** 有证据支撑的谨慎表述、恰当的被动语态、we、定义、符号和所有引文原样保留，不改任何数字和参考文献。
- **中文学术与国内学术型硕士论文专用模式：** 去除翻译腔、模板化开头（"随着……的快速发展"）及防御性免责套话（"水平有限"、"限于篇幅"、"一定程度上"、"算力受限"等，详见 [`references/anti-defensive-zh.md`](references/anti-defensive-zh.md)）；按“研究问题—理论依据—方法—证据—结论边界”检查学硕论文链条，保留学校模板和专业术语，不把论文改成项目报告或机械降重文本。对照 [`references/chinese-thesis-pitfalls.md`](references/chinese-thesis-pitfalls.md) 处理文献综述拼盘、实证缺机理、专/学硕定位偏差与 AIGC 机械降重术语污染，并对无法靠润色补齐的硬伤（创新点两张皮、疑似假文献、盲审未脱敏等）以 `Flag for author` 标出而非编造；清理装饰性破折号、括号和引号，执行显著性门控，模型名、数据集名与数值一字不改。
- **基金申请书专用模式（NSF、NIH）：** 保留论文层面会被修剪的愿景表述，把主要精力放在前几页。完整指南见 [`references/grant-proposals.md`](references/grant-proposals.md)，仅在用户明确处理基金申请书时加载。

## 安装

```bash
git clone https://github.com/fejxc/academic-humanizer ~/.claude/skills/academic-humanizer
```

它就是一个 `SKILL.md` 加示例文件，也能作为技能或系统提示词用于 **Codex** 和 **MorphMind**。把你的 agent 指向 `SKILL.md` 即可。

## 使用

```
/academic-humanizer
[粘贴一节内容，或指向 main.tex]
# 可选："match my voice from prior_paper.pdf; target venue: ICLR"
```

## 个性化

这里的规则体现的是一个团队的写作声音。Fork 本仓库，改成你自己的：拿几篇你过去的论文做校准，保留适合你领域的检查项，其余自行调整。它本来就该被个性化，不是一个一刀切的过滤器。

## 工作原理

七个层次：通用 AI 腔 → 学术论断与表达 → 必须保留的学术表达 → 论断与证据审计 → 国内学术型硕士论文模式 → 作者声音与学科适配 → 基金申请模式。技能主体以中文为主，重点检查中文学位论文中的翻译腔、章节链条、反防御性表述、图表证据和结构性硬伤。中文硕士论文常见问题与标记清单见 [`references/chinese-thesis-pitfalls.md`](references/chinese-thesis-pitfalls.md)，反防御性表述详表见 [`references/anti-defensive-zh.md`](references/anti-defensive-zh.md)，基金申请书规则见 [`references/grant-proposals.md`](references/grant-proposals.md)。审计到改写的流程定义在 [`SKILL.md`](SKILL.md)。

## 参考资料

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
