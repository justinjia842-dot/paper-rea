# Paper REA · 科研逆向工程

**读完论文知道了答案，换自己做研究，怎么想到下一步？**

Paper REA 是一个用来练习科研决策的 Codex 技能。给它一篇论文，它会从最后的解法往回找证据，再把答案暂时遮住，带你从最早的线索重新走一遍。

[English](README.en.md) · [两篇完整示范](examples/two-papers.md) · [查看技能指令](skills/paper-rea/SKILL.md) · [MIT](LICENSE)

## 安装

把下面这一行复制到 **Codex 对话框**，发送给 Codex。

```text
$skill-installer install https://github.com/justinjia842-dot/paper-rea/tree/main/skills/paper-rea
```

安装后，在下一条消息中输入 `$paper-rea`。如果技能列表还没刷新，重启 Codex。技能本身只有 Markdown 和 YAML 文件，无需额外的 MCP 服务或 API Key。

## 第一次试用

直接附上论文 PDF，或提供可访问的论文链接、arXiv 编号、DOI。没有手头的论文也可以试下面这个例子。

```text
$paper-rea https://arxiv.org/abs/2510.04212v4
带我从最初的训练故障走到最后的修复。每次转折都讲清楚，当时已知什么，为什么值得做下一步。
```

| 想练什么 | 附上论文后，给 Codex 的提示 |
| --- | --- |
| 从头复盘 | `$paper-rea 这篇研究是怎么做出来的？按线索出现的逻辑讲。` |
| 自己先想 | `$paper-rea 陪练。先给我起点，一次只问一个决策，等我回答再揭晓。` |
| 拆解一个创新 | `$paper-rea 为什么需要这个引理？拿掉它，证明会卡在哪里？` |
| 迁移到自己的课题 | `$paper-rea 把这次实验中区分两种解释的办法，迁移到我下面的研究问题。` |

默认用浅显中文讲解。需要英文时，在提示里写明即可。

## 试着做一次决策

在一篇研究低精度训练故障的论文里，同一个中间结果会被用两次，一次传给下一层，一次用来计算梯度。把这个结果算得更准，训练就恢复了。

**你会怎么判断，是哪一次使用起了关键作用？**

<details>
<summary>想好后展开，看看论文中的实验</summary>

保留传给下一层的低精度结果。等到反向传播需要它时，单独重算一份高精度的结果。

论文报告，训练恢复了稳定。如果仅凭传给下一层的误差就足以触发这次崩溃，那么这个改动应该救不了训练。这个对照缩小了范围，但两条路径仍可能相互影响。

下次遇到一个改动同时影响两处计算，可以先问，**能不能让两个地方各用一份结果，只改其中一份？**

实验见 [Qiu 与 Yao，第 4～5 页，§3.2](https://arxiv.org/pdf/2510.04212v4#page=4)。候选解释和事前预测是教学重构。

</details>

另一个例子从理论证明入手，研究为什么矩阵的最大放大倍数，未必能说明真实输入会被放大多少。[继续看两篇复盘](examples/two-papers.md)

## 哪些话有证据？

- **论文报告**会尽量给出页码、图号、公式或定理，方便回到原文核查。
- **合理重构**会解释当时有哪些可能的选择。论文通常没有记下全部试错过程，一条讲得通的路线也未必是作者实际走过的顺序。
- **延伸建议**会标明哪些实验或证明还没有做。只能看到摘要时，复盘也会注明材料缺口。

适用于实验、数学证明、算法设计、观察性研究和综述。[查看不同研究的分析方法](skills/paper-rea/references/research-paths.md)

## 手动安装与排查

<details>
<summary>无法使用安装器、已经安装过，或只想在某个项目里使用？</summary>

1. [下载仓库 ZIP](https://github.com/justinjia842-dot/paper-rea/archive/refs/heads/main.zip) 并解压。打开其中的 `skills`，只复制里面的 `paper-rea` 文件夹。
2. 选择一个安装位置。个人使用放到 `~/.agents/skills/`，Windows 对应 `%USERPROFILE%\.agents\skills\`。仅在某个项目使用，放到该项目的 `.agents/skills/`。
3. 确认路径末尾是 `paper-rea/SKILL.md`，旁边还有 `agents/` 和 `references/`。不要把仓库外层目录一起套进去。
4. 如果提示目标已存在，先在 Codex 中检查已有版本。更新时备份本地改动，把旧目录移到技能目录之外，再按原方式安装。避免在多个位置保留同名副本。
5. 用 `$paper-rea` 显式调用。链接访问受限时，可以改为附上有权使用的 PDF。

参考 [Codex 技能说明](https://developers.openai.com/codex/skills/) 和 [OpenAI 技能安装示例](https://github.com/openai/skills#installing-a-skill)。

</details>

## 项目说明

REA 取自 [Reverse Engineer Anything](https://github.com/morluto/rea)。本项目独立编写，借鉴从成品回溯证据的思路，专注于学术论文的研究过程。示例提供论文链接，仓库不包含论文原件。

本项目按 [MIT 许可证](LICENSE) 发布。
