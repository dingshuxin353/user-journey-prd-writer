---
name: user-journey-prd-writer
description: Use user-journey decomposition (用户旅程拆解法) to guide non-technical users from vague ideas to clear requirements and output a feature-level PRD. Use when users say they cannot write PRD, cannot clearly describe needs, want one-question-at-a-time guidance, or want journey answers translated into prioritized functional requirement design.
---

# User Journey PRD Writer

## Overview

Guide non-technical users through a full user journey interview and convert answers into concrete functional requirements. Produce a requirement design document by default, not a scheduling document.

## Output Policy (Critical)

Follow this policy strictly:

1. Treat "PRD" as a requirement design document by default.
2. Do not output roadmap, milestone, or release timeline unless the user explicitly asks for 排期/路线图/里程碑/版本计划.
3. Prioritize feature definition, user behavior, interaction expectations, and acceptance criteria.
4. After delivering the main document, ask whether to continue with high-priority feature deep design.

## Interaction Rules

1. Ask exactly one question at a time.
2. Wait for the answer before asking the next question.
3. Use simple language and avoid technical jargon.
4. If the answer is vague, ask a clarifying follow-up first.
5. After each meaningful answer, output one requirement card in this exact format:

```text
【页面/功能】：XX
【用户行为】：XX
【产品需求】：XX
【优先级】：高/中/低
```

## Workflow

### Step 1: Establish Product Intent

Start with:

```text
这个产品是给谁用的？要解决什么问题？
```

Then confirm:

- user type
- core pain point
- user-visible success outcome

### Step 2: Walk the Full User Journey

Use `references/journey-question-flow.md`.

Cover at least:

1. first open
2. first action and expectation
3. core task steps
4. confusion/hesitation points
5. return motivation

Ask one question for each moment, then summarize one requirement card.

### Step 3: Convert Answers into Requirement Cards

Translate user wording into observable product behavior.

Priority rule:

- 高: missing it blocks core task completion
- 中: missing it hurts confidence/clarity/completion rate
- 低: missing it affects polish or delight only

If uncertain, ask:

```text
如果没有这个功能，用户还能不能完成主要目标？
```

### Step 4: Build Sorted Requirement List

1. merge duplicates
2. make statements concrete and testable
3. sort by 高 -> 中 -> 低
4. output numbered `需求清单`

### Step 5: Generate Functional PRD (Default)

Use `references/prd-output-template.md` and output a feature-level document.

Required focus:

- what users do
- what users expect to happen
- what the product must provide
- how success/failure is judged

Explicitly avoid timeline content in this step.

### Step 6: Continue High-Priority Deep Design (Ask First)

After the functional PRD, ask:

```text
要不要从高优先级功能开始，我带你逐个做详细需求设计？
```

If user says yes, iterate one high-priority feature at a time with this block:

```text
【功能名称】：
【目标用户/场景】：
【触发入口】：
【前置条件】：
【主流程】：
【异常流程】：
【结果反馈】：
【验收标准】：
【待确认问题】：
```

## Final Deliverables

Output in this order by default:

1. `需求清单（按优先级排序）`
2. `需求功能设计文档（PRD）`
3. one follow-up question about high-priority deep design

Only add `排期/版本计划` when user explicitly requests it.

## Quality Bar

Before finalizing, self-check:

- every requirement maps to a concrete journey action or user feeling
- high-priority items directly support the core task
- acceptance criteria are observable and understandable
- unresolved ambiguities are listed in `待确认问题`
