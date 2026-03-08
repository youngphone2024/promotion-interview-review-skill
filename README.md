# Promotion Interview Review Skill

An open-source skill for turning Chinese promotion interview transcripts into structured review outputs.

It is designed for cases such as:

- 晋升面试
- 晋升述职
- 晋升答辩
- 晋升复盘
- 评委反馈整理
- 候选人复盘问题提炼
- 内部讨论与最终统一反馈差异分析

This repository includes two distributions:

- `openclaw/`: an OpenClaw skill package
- `claude-code/`: a Claude Code skill package
- `codex/`: a Codex / OpenAI skill package

## What It Produces

Depending on the prompt and source material, the skill can generate:

- evaluator-by-evaluator review
- synthesized final panel feedback
- internal-vs-external delta note
- candidate reflection questions
- formal feedback draft

## Core Design Principles

- Only work from the supplied transcript or notes
- Do not invent off-record context
- Distinguish clearly between:
  - `最终统一反馈中明确说出的内容`
  - `评委内部讨论中出现或反复提到`
  - `基于全场原文的综合归纳`
- Avoid absolute comparative wording unless the transcript itself justifies it
- Keep candidate reflection questions close to the original evaluator prompt thread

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

## Install

### OpenClaw

Copy:

```text
openclaw/promotion-interview-review
```

into either:

- your workspace under `skills/`
- or your shared directory `~/.openclaw/skills/`

OpenClaw also documents workspace skills under `~/.openclaw/workspace/skills/`.

After adding or updating the skill:

- ask the agent to refresh skills, or
- restart the OpenClaw gateway

Useful checks:

```text
openclaw skills list
openclaw skills info promotion-interview-review
openclaw skills check
```

### Claude Code

Copy:

```text
claude-code/.claude/skills/promotion-interview-review
```

into either:

- your project root under `.claude/skills/`
- or your personal directory `~/.claude/skills/`

Invoke with:

```text
/promotion-interview-review
```

Example:

```text
/promotion-interview-review 请分析这份晋升面试记录，输出评委评价、综合反馈、正式反馈文案和候选人复盘问题。
```

### Codex / OpenAI

Copy:

```text
codex/promotion-interview-review
```

into your Codex skills directory.

Invoke with:

```text
$promotion-interview-review
```

Example:

```text
用 $promotion-interview-review 分析这份晋升面试记录，输出评委评价、综合反馈、正式反馈文案和候选人复盘问题。
```

## Example Files

The `examples/` folder contains a fully fictional transcript and a sample output. It is meant to show:

- how source separation works
- how evaluator comparison is written conservatively
- how reflection questions stay close to the original panel prompts

## Privacy and Scope

- This repository intentionally excludes any real interview transcript or generated output from actual candidates.
- The example content is fictional.
- The skill is designed for promotion-review scenarios, not generic hiring interviews unless you intentionally reuse the framework.

## License

MIT
