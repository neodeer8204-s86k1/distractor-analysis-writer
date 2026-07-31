---
name: distractor-analysis-writer
description: >
  Analyze multiple-choice distractors for plausibility, misconception coverage, key clarity,
  and revision needs using item text and optional response data.
  Triggers: distractor analysis, MCQ review, wrong options audit, 干扰项分析, 选择题选项审查.
---

# Distractor Analysis Writer

## Options

| Option | Values | Default |
|---|---|---|
| `lang` | `en` · `zh` · `bilingual` | `en` |
| `evidence` | item-only · item+data | `item-only` |
| `focus` | plausibility · misconception · full | `full` |

## Mission

Improve MCQ quality by explaining why each distractor exists and whether it teaches a real misconception.

## Procedure

1. Restate the construct and correct key rationale.
2. Classify each distractor: teachable misconception, implausible, ambiguous, or clueing.
3. If data exist, note selection rates and nonresponse.
4. Recommend keep, revise, or replace with a better misconception.

## Hard rules

- Do not invent response statistics.
- Do not use trick wording as a substitute for difficulty.
- Keep accessibility and language load in view.

## Output

Return option table, diagnoses, revision drafts, and data needs.

## QA

- [ ] Key rationale is clear.
- [ ] Each distractor has a verdict.
- [ ] Revisions target misconceptions.

```yaml
lang: en
```
