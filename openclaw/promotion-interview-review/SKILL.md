---
name: promotion-interview-review
description: Analyze Chinese promotion interview transcripts, promotion debrief notes, or panel discussion records and turn them into structured outputs. Use when requests mention 晋升面试, 晋升述职, 晋升答辩, 晋升复盘, 评委反馈, 候选人复盘问题, 正式反馈文案, or differences between panel internal discussion and final external feedback. Support evaluator-by-evaluator assessment, synthesized final panel feedback, candidate-facing reflection questions, formal feedback text, and internal-vs-external delta notes. Do not use for generic hiring interviews unless the user explicitly wants this promotion-review framework.
---

# Promotion Interview Review

## Overview

Turn raw promotion interview material into organization-ready analysis. Work only from the text the user supplies. When evidence is missing, state `原文未体现` or `无法从原文确认` instead of guessing.

This skill is packaged for OpenClaw. Put it under `~/.openclaw/workspace/skills/promotion-interview-review/`. After adding or updating it, refresh skills or restart the OpenClaw gateway so the change is indexed.

## Workflow

1. Identify which sections exist: manager endorsement, candidate presentation, evaluator Q&A, evaluator internal discussion, final unified feedback.
2. Extract basic facts if present: candidate, manager, evaluators, moderator, target level, and business context.
3. Separate internal judgments from external feedback before drawing conclusions.
4. Tag each key conclusion by source before writing: `最终统一反馈中明确说出`, `评委内部讨论中出现`, or `基于全场原文的综合归纳`.
5. Judge the material against the promotion rubric. Open `references/analysis-rubric.md` when you need the detailed heuristics, scoring anchors, or writing rules.
6. Produce only the output modules the user asked for. If the user asks to analyze a full promotion interview but does not narrow scope, default to `Evaluator Review + Final Feedback Synthesis + Formal Feedback Draft`, then add `Candidate Reflection Questions` when the material supports them.

## Default Output Bundles

### Full-Session Analysis

For requests like `分析这场晋升面试`, `看一下这份晋升记录`, or `输出一版完整分析`, include:

- `Evaluator Review`
- `Final Feedback Synthesis`
- `Internal vs External Delta Note` when both internal discussion and final feedback exist
- `Formal Feedback Draft`

Add `Candidate Reflection Questions` when the panel questions are rich enough to generate useful growth prompts.

### Candidate-Facing Only

For requests that clearly target the candidate-facing result, include:

- `Final Feedback Synthesis`
- `Formal Feedback Draft`
- `Candidate Reflection Questions` when helpful

Do not add `Evaluator Review` unless the user explicitly asks for it.

## Output Modules

### Evaluator Review

Use `references/evaluator-review-template.md`.
Open `references/evaluator-assessment-rubric.md` when scoring or comparing evaluators.

- Score each evaluator on professional depth, engagement/respect, and question value with 1-5 integers.
- Base the score only on the evaluator's actual questions, follow-ups, discussion points, and feedback.
- Add a short overall characterization such as `层级校准型` or `真实性校验型`.
- In a full-session analysis, place this module before candidate-facing feedback so evaluator assessment is not omitted.
- In cross-evaluator comparison, avoid absolute claims like `最强` unless the source text is explicit. Prefer wording such as `从本场原文看，相对更体现出...`.

### Final Feedback Synthesis

Use `references/final-feedback-template.md`.

- Prioritize the final unified wording intended for the candidate.
- If the internal discussion is sharper, keep that difference in a separate note instead of blending it into the main feedback.
- Clearly separate `最终统一反馈中明确说出的内容`, `内部讨论中反复提到`, and `基于全场原文的综合归纳`.

### Candidate Reflection Questions

Use `references/candidate-questions-template.md`.

- Rewrite evaluator concerns into candidate-facing reflection questions instead of repeating the raw interview questions.
- Keep each question close to the original prompt thread instead of over-expanding it into a broader essay question.
- Add a short source note when helpful, for example which evaluator raised the point or what type of追问 it came from.
- Explain why each question is worth revisiting.
- Prioritize the 5-10 questions with the highest growth value.

### Formal Feedback Draft

Use `references/formal-feedback-template.md`.

- Write in formal, restrained, document-ready language.
- Start with strengths, then frame gaps as capability requirements or next-step expectations.
- Avoid exposing sharp internal wording in the main body.

### Internal vs External Delta Note

Produce this only when the user asks about alignment between internal discussion and final feedback, or when the mismatch is too important to ignore.

## Working Rules

- Keep every claim traceable to the supplied text.
- Do not ask for missing metadata unless the task is blocked without it.
- Prefer direct, structured, reusable wording over conversational summary.
- Separate `事实`, `判断`, and `建议` when the source material is noisy.
- When several modules are requested together, keep the same judgment line across all outputs.
- Distinguish `评委评价` from `候选人反馈`: a generic request to analyze the whole session is not candidate-only by default.
- Do not present an internal-discussion judgment as if it were part of the final unified feedback.
- When a conclusion relies more on internal discussion than final feedback, mark it explicitly, for example `内部讨论中反复提到`.
- Prefer calibrated comparisons over absolute rankings unless the transcript itself makes the ranking explicit.

## References

- Open `references/analysis-rubric.md` for detailed promotion heuristics, evaluator scoring anchors, and candidate-facing writing rules.
- Open `references/evaluator-assessment-rubric.md` for evaluator scoring rules, role labels, and cross-panel comparison guidance.
- Open only the matching template file under `references/` for the output format you are generating.
