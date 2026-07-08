# Visual System

## Style Direction

Use a calm, high-end classroom style:

- light warm-white or pale blue paper-like background
- deep blue accent
- dark ink titles
- muted gray body text
- rounded cards and circular markers
- generous whitespace
- large readable Chinese typography

Avoid:

- busy dots, line networks, decorative rings, bokeh, or noisy patterns
- one-note purple/blue gradients
- tiny dense body copy
- nested cards
- harsh right-angle content boxes
- backgrounds that disappear completely after export
- decorative visual complexity that competes with teaching logic

## Typography

Recommended 16:9 canvas around `1280 x 720`:

- slide title: 38-48 px
- section title: 52-60 px
- card title: 24-34 px
- body text: 20-26 px
- labels: 20-25 px
- headers/page numbers: 12-14 px

Use `PingFang SC` unless the project has another Chinese font requirement.

## Layout Patterns

Use these patterns repeatedly, with variation:

- title + subtitle + 2-column comparison
- title + table rows with left labels and right explanations
- section divider on deep blue background
- 3-card explanation
- 4-card checklist
- copyable prompt block
- large dot list with one line per idea
- final synthesis slide

Use repeated layouts to reveal the course structure. For example, all `方案检查` pages can share the same table-row format, and all `MVP 最小闭环` pages can share the same three-part card format.

## Dense Text Handling

When a slide has many lines:

- add one round dot before each line
- keep each line as its own editable text box or paragraph
- align dots to the optical center of the first text line
- increase row height instead of shrinking text
- split the slide if body text drops below 20 px
- make labels and body text optically aligned across rows
- avoid large empty areas beside tiny text; scale the content block up or rebalance columns

## Backgrounds

If generating a background, prompt for:

> premium minimalist light background, warm white canvas, subtle pale blue and soft gray gradient depth, gentle paper texture, professional education style, no dots, no lines, no circles, no icons, no text, no objects, 16:9 landscape.

Compress large PNG backgrounds to JPEG if the PPTX becomes too large.
