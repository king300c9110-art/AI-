---
name: tago-course-ppt
description: Use when creating or improving Chinese Tago-style course PowerPoint decks from transcripts, outlines, teaching notes, or existing PPTX files, especially when the user wants native editable PPTX, coherent course outline restructuring, rich classroom content, practical step-by-step teaching logic, light premium styling, rounded cards, bullet/icon hierarchy, and render-based QA.
---

# Tago Course PPT Native Design

## Overview

Use this skill to turn Chinese course transcripts, outlines, teaching notes, or existing PPTX files into polished Tago-style native editable PowerPoint decks.

The priority is a classroom-ready deck: clear course thesis, serial teaching route, rich teachable content, calm premium visuals, editable text/shapes, and verified layout. This is not a marketing deck skill. It should help learners understand, follow, and act.

## Required Companion Skills

- Use `presentations` for PPTX creation/editing and render verification.
- Use `tago-writing-style` when rewriting or expanding spoken Chinese course copy, especially for conclusion-first explanation, old-vs-new contrast, examples, and classroom rhythm.
- Use `imagegen` only for bitmap backgrounds or visual assets. Do not use generated images as text slides.
- Use `ui-ux-pro-max`, `design`, or `design-system` only when the user asks for deeper visual direction.

## Reference Loading Map

- Always read `references/tago-course-ppt-playbook.md` before restructuring a course deck.
- Read `references/outline-structure-patterns.md` when the deck feels scattered, when page titles do not form a route, or when the user asks for clearer steps.
- Read `references/course-content-patterns.md` when expanding transcript content, writing slide copy, examples, prompts, templates, or exercises.
- Read `references/visual-system.md` before designing or revising slide visuals.
- Read `references/qa-checklist.md` before final delivery.

## Workflow

1. Read all transcript/source files before planning.
2. Apply `references/tago-course-ppt-playbook.md` to define the course thesis:
   - this lesson solves what one problem
   - the learner changes from what state to what state
   - the course route is what sequence of steps
   - each chapter contributes what job
3. Extract a teaching narrative, not a summary dump:
   - opening pain point and misconception
   - chapter/section structure
   - step-by-step method
   - key claims with boundaries
   - examples and before/after comparisons
   - copyable prompts/templates
   - exercises/checklists
   - closing capability upgrade
4. If the outline feels scattered, page titles feel unrelated, or the user asks for clearer steps, apply `references/outline-structure-patterns.md` before generating slides.
5. Build a slide plan with enough pages for classroom pacing. Do not compress a long transcript into a few sparse slides, and do not inflate page count by creating orphan supplement pages.
6. Write slide copy using `references/course-content-patterns.md`: conclusion first, one slide job per page, concrete examples, visible learner action.
7. Create a native PPTX with `@oai/artifact-tool` JavaScript through the `presentations` skill. Do not use screenshot-only HTML-to-PPT when the user needs editable text.
8. Apply the visual system in `references/visual-system.md`.
9. Render and verify using the QA checklist in `references/qa-checklist.md`.
10. Deliver the `.pptx` plus a montage or selected rendered previews.

## Existing PPT Diagnosis

When improving an existing deck, diagnose before redesigning:

- Is there a single course thesis, or just a list of topics?
- Does each slide answer why it follows the previous slide?
- Are chapter dividers doing real navigation work?
- Are page titles written as steps/actions, not decorative labels?
- Are dense pages structured with dots, rows, labels, or cards?
- Is the content too sparse for classroom teaching?
- Are text size, alignment, and background calm enough for a professional course?

If the answer is no, restructure the outline first. Do not start with visual polish.

## Non-Negotiables

- PPT text must remain directly editable in PowerPoint.
- Use native text boxes, rounded rectangles, ellipses, and other editable shapes for slide content.
- Do not flatten content slides into screenshots.
- Start from the course thesis and learner ability change before designing pages.
- Keep every slide inside the teaching route. Every slide should answer why it follows the previous slide.
- Do not make text tiny to fit more content. Split slides or rewrite.
- Do not leave dense paragraphs unstructured. Use round dots, numbered chips, labels, or row cards.
- Do not use orphan pages named only `补充`, `更多技巧`, `一些注意事项`, or `案例分析`. Move them into the relevant step.
- Keep backgrounds light, calm, and premium. Avoid decorative dots, lines, or busy patterns unless explicitly requested.
- Use rounded cards or circles for framed content; avoid harsh right-angle boxes.
- Verify rendered output before claiming completion.

## Output Naming

Prefer clear filenames under the workspace `outputs/` folder:

- `课程名-原生可编辑课程版.pptx`
- `课程名-完整课程版.pptx`
- `课程名-montage.png`

If iterating, create a new filename for major expansions so earlier versions are not overwritten.

## QA Gate

Before final response, run:

- `slides_test.py <pptx>` and confirm no overflow.
- `render_slides.py <pptx>` to inspect rendered pages.
- `create_montage.py` for full-deck visual scanning.
- Open or inspect representative dense slides, title/section slides, and final slide.

Final response should mention the PPTX path, montage path, slide count, and the verification result.
