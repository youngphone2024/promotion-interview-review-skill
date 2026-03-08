[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](./LICENSE)
[![GitHub release](https://img.shields.io/github/v/release/youngphone2024/promotion-interview-review-skill)](https://github.com/youngphone2024/promotion-interview-review-skill/releases)

# Promotion Interview Review Skill

一个面向中文晋升场景的开源 skill，用来把晋升面试记录、晋升述职答辩纪要、评委讨论记录，转换成结构化输出。

适用关键词：
`晋升面试`、`晋升述职`、`晋升答辩`、`晋升复盘`、`评委反馈`、`正式反馈文案`、`候选人复盘问题`、`panel feedback`、`promotion interview`

兼容平台：

- `OpenClaw`
- `Claude Code`
- `Codex / OpenAI`

## 这个 skill 解决什么问题

很多晋升场景里，原始材料通常很散：

- 候选人述职内容
- 评委提问与追问
- 评委内部讨论
- 最终统一反馈

真正难的不是“写漂亮反馈”，而是减少信息偏差，尤其是避免把：

- `最终统一反馈中明确说出的内容`
- `评委内部讨论中反复提到的判断`
- `基于全场原文做出的综合归纳`

混成同一种口径。

这个项目的重点不是华丽措辞，而是：

- 只基于原文
- 降低核心信息偏差风险
- 明确区分内部判断与对外反馈
- 产出可直接复用的评委评价、综合反馈、复盘问题和正式反馈文案

## 主要输出

根据原文材料和你的指令，这个 skill 可以产出：

- `评委逐个评价`
- `评委综合反馈提炼`
- `内部讨论与最终统一反馈差异`
- `正式反馈文档版`
- `候选人建议重点复盘的问题`

## 核心特点

- `来源分层`
  明确区分 `最终统一反馈`、`内部讨论`、`综合归纳`
- `稳健表达`
  避免“最强”“最有价值”这类绝对化表述，优先使用更克制的比较方式
- `复盘题贴源`
  候选人复盘问题尽量贴近原始追问来源，不做过度延展
- `评委评价可落版`
  支持逐个评委的维度化评价与横向对比
- `多平台可用`
  已整理成 `OpenClaw`、`Claude Code`、`Codex` 三个版本

## 适用场景

- 晋升面试完整记录分析
- 晋升答辩后评委反馈整理
- 评委内部讨论与最终反馈差异归纳
- 候选人复盘问题提炼
- 组织内部沉淀晋升反馈模板

## 不适用场景

- 普通招聘面试，除非你明确要复用这套晋升评审框架
- 没有原始材料却希望“脑补”候选人背景和结论的场景

## Repository Structure

```text
promotion-interview-review-skill/
├── openclaw/
│   └── promotion-interview-review/
├── claude-code/
│   └── .claude/skills/promotion-interview-review/
├── codex/
│   └── promotion-interview-review/
├── examples/
│   ├── example-transcript.md
│   └── example-output.md
├── LICENSE
└── README.md
```

## Quick Start

### OpenClaw

复制：

```text
openclaw/promotion-interview-review
```

到：

- 工作区的 `skills/`
- 或 `~/.openclaw/skills/`
- 或 `~/.openclaw/workspace/skills/`

更新后可以：

- 让 agent refresh skills
- 或重启 OpenClaw gateway

常用检查命令：

```text
openclaw skills list
openclaw skills info promotion-interview-review
openclaw skills check
```

### Claude Code

复制：

```text
claude-code/.claude/skills/promotion-interview-review
```

到：

- 项目根目录 `.claude/skills/`
- 或个人目录 `~/.claude/skills/`

调用方式：

```text
/promotion-interview-review 请分析这份晋升面试记录，输出评委评价、综合反馈、正式反馈文案和候选人复盘问题。
```

### Codex / OpenAI

复制：

```text
codex/promotion-interview-review
```

到你的 Codex skills 目录。

调用方式：

```text
用 $promotion-interview-review 分析这份晋升面试记录，输出评委评价、综合反馈、正式反馈文案和候选人复盘问题。
```

## Example

`examples/` 目录里放了两份完全虚构的示例：

- [example-transcript.md](./examples/example-transcript.md)
- [example-output.md](./examples/example-output.md)

它们主要展示三件事：

- 如何区分最终反馈、内部讨论和综合归纳
- 如何更稳地写评委横向对比
- 如何让候选人复盘问题尽量贴近原始提问来源

## Why This May Be Useful

Compared with generic prompting, this repository emphasizes:

- source discipline over fluent but risky summarization
- evaluator review as a first-class output
- conservative comparative wording
- transcript-grounded reflection questions

If you work on promotion committees, people review, panel feedback workflows, or internal talent assessment, this can save repeated prompt tuning.

## Privacy

- 仓库不包含任何真实候选人的晋升材料
- 示例内容均为虚构
- 项目设计目标是“减少偏差”，不是“替代评审判断”

## License

MIT
