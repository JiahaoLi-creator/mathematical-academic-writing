# Mathematical Academic Writing

A [Codex skill](https://developers.openai.com/codex/skills/) for drafting and reviewing proofs, lecture notes, and statistical reports.
It checks assumptions, follows your notation, and flags conclusions that go beyond the evidence.

这款 Codex 技能可用于撰写和审阅数学证明、课程讲义与统计报告。它沿用原稿的符号，检查推导所需的假设，并指出哪些结论缺乏证据支持。

## Install · 安装

```bash
mkdir -p ~/.agents/skills
git clone https://github.com/JiahaoLi-creator/mathematical-academic-writing.git \
  ~/.agents/skills/mathematical-academic-writing
```

<details>
<summary>Update an existing installation · 更新已有安装</summary>

If you cloned the repository elsewhere, use that directory below.

如果之前安装在其他目录，请将下方路径换成原安装目录。

```bash
git -C ~/.agents/skills/mathematical-academic-writing pull --ff-only
```

</details>

## Use · 使用

Paste either example into Codex. For your own work, attach the source and specify what to check or preserve.

将任一示例粘贴到 Codex 即可试用。处理自己的稿件时，附上原文或参考资料，说明要检查或保留哪些内容。

**Check a claim · 检验数学命题**

```text
$mathematical-academic-writing
Does E[XY] = E[X]E[Y] hold for all bounded random variables X and Y?
If it fails, give a counterexample and a condition that makes it true.
```

**Report an association · 改写统计结论**

```text
$mathematical-academic-writing
假设一项横断面研究用每日睡眠时长（小时）预测考试成绩。
睡眠时长的回归系数为 2.3 分，95% 置信区间为 [0.8, 3.8]。
请改写“每天多睡一小时能提高考试成绩”，保留估计值和置信区间，避免因果表述。
```

[More examples · 更多示例](examples/quick-start.md)

## Latest update · 最新更新

**[v0.4.5](https://github.com/JiahaoLi-creator/mathematical-academic-writing/releases/tag/v0.4.5) · 2026-11-14**

The release checker now flags Markdown reference links that point to missing local files.
The mathematical and statistical writing rules are unchanged.

发布工具现在会检查 Markdown 引用式链接指向的本地文件是否存在。数学与统计写作规则保持不变。

[Full changelog · 完整更新记录](CHANGELOG.md)

---

[JiahaoLi](https://github.com/JiahaoLi-creator) · [MIT License](LICENSE) · [Third-party notices](THIRD_PARTY_NOTICES.md)
