# Course Outline Structure Patterns

Use this reference when a Chinese course PPT feels scattered, too knowledge-point driven, or when the user asks to reorganize an outline before making slides.

## Core Principle

Build a teaching sequence before designing pages.

Good classroom decks are not a list of related ideas. They are a route:

1. What problem does this lesson solve?
2. What process should the learner follow?
3. What step are we on now?
4. What action, standard, or example does this slide add?
5. Why does the next slide naturally follow?

If a slide cannot answer "why does this follow the previous slide?", merge it, move it, or rewrite its title.

In Tago-style decks, the structure should feel like a teacher walking the learner through a route, not like an encyclopedia of related knowledge points.

## Serial Course Structure

Use this structure for method lessons, tool-use lessons, project lessons, and workflow lessons:

1. Opening / course problem
   - Cover: lesson name and practical outcome.
   - Problem framing: what misconception or difficulty this lesson solves.
   - Course map: the major chapters or workflow.
2. Chapter intro
   - Name the chapter's job in the lesson.
   - Show the chapter's internal steps.
3. Step group
   - Concept: what this step means and why it matters.
   - Action: what the learner should do.
   - Standard: how to judge whether this step is done well.
   - Example/template: a concrete scenario, prompt, checklist, or before/after.
   - Mini-summary: only when needed to transition to the next step.
4. Closing
   - Synthesize the whole route.
   - Give a reusable template, exercise, or next-action list.
   - Name the learner's capability upgrade.

## Recommended Slide Grouping

For each major step, prefer 2-5 slides rather than many isolated pages:

- `什么是 X`: define the step and its risk.
- `X 一：先做 A`: first learner action.
- `X 二：再做 B`: second learner action or tool mode.
- `X 检查`: criteria, layers, or acceptance standard.
- `X 小结`: optional bridge into the next step.

For project or tool courses, a strong pattern is:

- `总流程`: the universal method.
- `类型一怎么检查`: type-specific standard.
- `类型二怎么检查`: type-specific standard.
- `类型三怎么检查`: type-specific standard.
- `小结`: what all types have in common.

If a lesson has two major chapters, make the relationship explicit:

- Chapter 1: how to do the thing.
- Chapter 2: how to choose or judge what to do.
- Final section: turn the choice into a first executable task.

## Title Naming Rules

Use titles that expose the route. Avoid decorative or standalone titles.

Prefer:

- `第一步：做好需求表达`
- `需求对齐一：先写清需求描述`
- `需求对齐二：让 Codex 来追问`
- `第二步：用好 Plan 模式，检查方案`
- `测试第一层：先做冒烟测试`

Avoid:

- `补充：保守回答策略`
- `一些注意事项`
- `更多技巧`
- `案例分析`
- `知识点整理`
- `其他问题`

If a page feels like "supplementary content", put it back into the relevant step:

- Conservative-answer rules belong in demand alignment or QA-tool checking.
- MVP boundary rules belong in MVP scope.
- Bug examples belong in bug localization.
- Practice templates belong at the point where learners need to act.

## Density Without Chaos

Content-rich does not mean every slide carries every idea.

- Keep one slide job per page.
- Use 3-5 rows/cards for dense standards.
- If a step needs more detail, add another page within the same step group.
- Use repeated formats so the learner recognizes the pattern: concept, action, check, example.
- Do not shrink text below readable classroom size just to keep slide count low.

Content detail should be placed under the current step. If a page introduces a detail from another step, move it to that step or turn it into a transition.

## Reference Example: 42-Slide Method Lesson

A compact but rich method lesson can use this shape:

- P1-P3: cover, course problem, full-course map.
- P4: chapter intro and full workflow.
- P5-P7: step 1, with concept, action, and tool interaction.
- P8-P12: step 2, with universal check method, type-specific checks, and summary.
- P13-P17: step 3, with concept, prompt/template, and type-specific MVP loops.
- P18-P22: step 4, with test layers and acceptance.
- P23-P26: step 5, with bug principle, layers, examples, and thread/worktree choice.
- P27-P29: step 6, with project sedimentation and expression.
- P30-P42: second chapter, such as project selection, standards, frameworks, and task templates.

Use the page count as a pacing reference, not a fixed template.
