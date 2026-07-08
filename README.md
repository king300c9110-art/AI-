# AI Skills

这个仓库用于整理和分享可复用的 Codex / AI 工作流技能。

当前包含：

- `tago-course-ppt`：把中文课程逐字稿、课程大纲、教学笔记或已有 PPT 重构成「塔哥风格」原生可编辑课堂 PPT。

## tago-course-ppt

`tago-course-ppt` 是一个面向中文课程交付的 PPT 制作 skill。它的目标不是做一套泛用漂亮模板，而是帮助课程内容形成清晰的教学路线：先定义课程要解决的核心问题，再拆出章节路径、页面角色、课堂案例、可复制模板、练习和检查清单，最后生成可在 PowerPoint 中直接编辑的原生 PPTX。

它适合这些场景：

- 课程逐字稿太散，需要重新整理成有主线的课堂 PPT。
- 只有大纲或教学笔记，需要扩写成可讲、可练、可交付的课件。
- 已有 PPT 页面像资料堆叠，需要改成步骤清晰、标题结论先行的课程路线。
- 需要浅色、高级、克制的中文课堂视觉风格，并确保导出后没有溢出、错位、文字过小等问题。

核心特点：

- 课程主线优先：从「这节课解决什么问题」开始，而不是直接排版。
- 教学路线清晰：章节、步骤、示范、模板、练习都服务于学习者的能力变化。
- 塔哥风格表达：结论先行、旧做法和新做法对比、动作化标题、可复制提示词或模板。
- 原生可编辑：优先使用 PowerPoint 原生文本框、形状、圆角卡片和标记，不把正文页压成截图。
- 视觉系统稳定：浅色背景、深蓝强调、圆角卡片、清晰层级，避免噪音式装饰。
- 交付前 QA：通过渲染检查文字溢出、布局错位、页面密度和可读性。

## 文件结构

```text
skills/
  tago-course-ppt/
    SKILL.md
    agents/
      openai.yaml
    references/
      tago-course-ppt-playbook.md
      outline-structure-patterns.md
      course-content-patterns.md
      visual-system.md
      qa-checklist.md
```

## 安装方式

把 `skills/tago-course-ppt` 复制到你的 Codex skills 目录：

```bash
mkdir -p ~/.codex/skills
cp -R skills/tago-course-ppt ~/.codex/skills/
```

安装后，在 Codex 中可以这样调用：

```text
Use $tago-course-ppt to turn this Chinese course transcript or outline into a Tago-style step-by-step native editable PPTX with rich classroom content, calm premium visuals, and render QA.
```

也可以用中文描述：

```text
用 $tago-course-ppt 把这份课程逐字稿整理成塔哥风格的原生可编辑 PPT，要求有清晰课程主线、丰富课堂内容、步骤化页面和渲染质检。
```

## 设计原则

这个 skill 默认遵守三个原则：

1. 先改课程逻辑，再做视觉美化。
2. 先保证课堂可讲、学员可懂，再追求页面好看。
3. 先使用可编辑的 PPT 原生元素，再考虑图片或背景素材。

## License

如果你准备公开复用，建议后续补充明确的开源许可证。
