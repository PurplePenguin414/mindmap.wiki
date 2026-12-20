
Export uses the browser's print dialog. Ctrl or Cmd+P uses the same path.

# What was wrong

Export used to produce blank pages. The old print CSS forced the huge, absolutely positioned canvas (thousands of pixels wide) into normal flow with `position: relative !important`, which breaks the layout when printing.

# The fix

Print from a **separate, print-only document in a hidden iframe**:

- sized to the map's bounding box (capped at 18,000 px)
- forced light theme
- `@page { size }` set to match
- `print-color-adjust: exact`
- toolbar and selection state stripped out

It was verified by rasterizing the resulting PDF in dark and light themes and for a very large map.

# Lesson

Do not try to print a giant absolutely positioned canvas by tweaking print CSS. Build a dedicated print document instead.
