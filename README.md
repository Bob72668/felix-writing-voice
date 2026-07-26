<p align="center">
  <img src="./logo.png" width="240">
</p>

<p align="center">
  Write like yourself, not like AI.
  <br>
  写得像你，不只是写得像人。
</p>

# felix-writing-voice

**Felix 原声 · v0.1.0-beta.1**

Felix 原声是一个用于中文表达自然化、编辑诊断和按需文风校准的 Codex Skill。它优先保留事实、观点、确定程度、体裁和交付约束；有作者样本时才尝试贴近个人表达习惯。

## 能做什么

- 快速自然化：把文字改得更顺，减少模板感和过度修饰。
- 诊断并改写：在明确要求分析时，说明主要编辑问题后给出可用版本。
- 原声改写：基于 1—3 段本人作品建立临时文风档案，再改写目标文本。
- 仅诊断或只给最终版：根据用户指定的交付方式控制输出量。

## 边界

- 不判断作者来源，不输出“AI 生成概率”，也不以规避检测器为目的。
- 不虚构经历、数据、案例或情绪；高风险内容只做表达编辑，不强化未经验证的结论。
- 默认不保存作者样本或文风档案。

## 安装

克隆或下载本仓库后，在仓库根目录安装。

### Windows（PowerShell）

```powershell
$target = Join-Path $HOME ".agents\skills\felix-writing-voice"
New-Item -ItemType Directory -Force $target | Out-Null
Copy-Item -Recurse -Force .\skill\* $target
```

### macOS / Linux

```bash
mkdir -p "$HOME/.agents/skills/felix-writing-voice"
cp -R ./skill/. "$HOME/.agents/skills/felix-writing-voice/"
```

### 调用与检查

- 在 Codex CLI 或 IDE 中，使用 `$felix-writing-voice` 显式调用。
- 也可以使用与 Skill `description` 匹配的自然语言隐式触发。
- 安装后新开一个任务，检查 Skill 是否出现并可用。

以上本地复制方式面向支持本地 Skill 目录的 Codex CLI 或 IDE 环境；不承诺所有 ChatGPT 网页环境都可通过复制本地目录安装。

## 使用示例

- [快速自然化](examples/01-quick-naturalization.md)
- [诊断并改写](examples/02-diagnose-and-rewrite.md)
- [原声改写](examples/03-voice-rewrite.md)

## Demo 展示

### 1. 快速自然化

去除模板化表达，让句子更自然。

![快速自然化 Demo](docs/demo-naturalization.png)


### 2. 诊断并改写

先分析文本问题，再输出修改后的版本。

![诊断并改写 Demo](docs/demo-diagnose-and-rewrite.png)


### 3. 原声改写

学习作者表达习惯，按照个人风格重新表达。

![原声改写 Demo](docs/demo-voice-rewrite.png)

## 包结构

```text
skill/                         可安装的运行文件
  SKILL.md
  agents/openai.yaml
  references/voice-calibration.md
examples/                      不含隐私的合成示例
evaluation/                    精简内部评测摘要
```

## 内部评测说明

本版本附带的[内部评测摘要](evaluation/internal-evaluation-summary.md)来自内部半盲测试：评阅时隐藏输出来源，但不是外部、预注册或全面基准测试。它只用于指导迭代，不构成对任何其他 Skill（包括 `dbs-ai-check`）的全面优越性声明。`dbs-ai-check` 的规则和原始评测证据均不包含在本仓库。

## 许可证

本项目采用 [MIT License](LICENSE)。

## Feedback

遇到问题或有改进建议，欢迎提交 Issue。

[Feedback & Ideas](https://github.com/Bob72668/felix-writing-voice/issues)
