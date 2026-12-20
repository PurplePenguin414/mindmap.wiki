The **Export PDF** button uses the browser's own print dialog; choose "Save as PDF" there. Ctrl or Cmd+P uses the print styles too.

## Generic repo

The repo you clone shifts the map so its bounding box starts at the top left, shrinks the canvas to that box (with 120 px of padding), and prints the live page. The print styles hide the toolbar and hints.

## What went wrong earlier, and the fix

During the build, export produced **blank pages**. The live canvas is a huge (8000 by 8000) scrolling surface with the map near the middle, and the old print CSS forced it into normal flow with `position: relative !important`, so pages came out as empty corners of the canvas.

The fix, in the **personal copy** of the app, prints from a **separate print-only document in a hidden iframe**:

- sized to exactly the map's bounding box, capped at 18,000 px because Chrome and Edge limit PDF page size to around 200 inches
- always the light palette, because dark-theme text would otherwise print white on white
- the live page is never touched

The fix was checked by rasterizing the resulting PDF in dark and light themes and for a very large map. The generic repo has not been updated with it. If export looks blank or cut off in the generic version, that is the known cause.

## Lesson

Do not try to print a giant absolutely positioned canvas by adjusting print CSS. Build a dedicated print document sized to the content.
