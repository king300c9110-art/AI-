# QA Checklist

## Required Commands

Use the `presentations` skill container tools:

```bash
python3 .../container_tools/slides_test.py "<deck.pptx>"
python3 .../container_tools/render_slides.py "<deck.pptx>"
python3 .../container_tools/create_montage.py --input_dir "<rendered-dir>" --output_file "<montage.png>"
```

Use the actual bundled Python path available in the workspace when needed.

## Visual Inspection

Inspect:

- title slide
- first content slide
- each section divider type
- a comparison slide
- a dense table slide
- a prompt template slide
- final slide

Check for:

- course thesis is clear in opening slides
- section sequence is visible from titles alone
- each inspected slide follows naturally from the previous slide
- text overflow
- tiny body text
- orphan words or bad line breaks
- misaligned dots and rows
- labels wrapping awkwardly
- cards too close to edges
- background too invisible or too busy
- excessive file size from repeated PNG backgrounds

## Fix Patterns

- If the deck feels scattered: rewrite the outline first using `outline-structure-patterns.md`.
- If a page looks like a supplement: move it into the relevant step or rename it as an action/check/example slide.
- If text is too small: split slide or shorten copy.
- If a label wraps awkwardly: shorten the label, keep detail in the body.
- If a row feels crowded: increase row height or reduce rows per slide.
- If a background disappears: use a slightly stronger light gradient.
- If a background distracts: remove dots, lines, rings, and patterns.
- If PPTX is too large: compress background PNG to JPEG.

## Completion Evidence

Only claim completion when current evidence proves:

- PPTX was written successfully.
- `slides_test.py` passed.
- slides were rendered.
- montage exists.
- representative dense pages were visually checked.
