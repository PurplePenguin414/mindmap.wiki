- **Create a map** from the maps list by typing a title. The title becomes the center node. Each map card shows when it was last updated and has a Delete button.
- **Branch** off any node with **+ Branch** in the toolbar that appears when you click a node, giving a title and an optional description. No limit on depth or number of branches.
- **Edit** a node by clicking it, then Edit.
- **Drag** a node anywhere. Nothing snaps and nothing is rearranged.
- **Levels** (distance from the center) are color-coded, and each node shows a level badge.
- **Descriptions** stay hidden until you double-click a node, or press **Show all descriptions** in the top bar.
- **Connect any two nodes**, independent of the tree: click the link button on a node (or **Connect** in the top bar), then the second node. Each connection has its own **line style** (solid, dashed or dotted) and **color**. Click a connection to edit or delete it.
- **Delete a node** and its children are **reattached to its parent**, never deleted and never orphaned.
- **Undo** (button or Ctrl+Z) steps back through your last **50** changes: adding, editing, deleting, moving and connections.
- **Autosave**: every change is saved to the server right away. There is no save button.
- **Export PDF** through the browser's print dialog. See [[PDF Export|PDF-Export]].
- **Dark mode** with the toggle in the top right, remembered per browser.
- One shared password.

## The center node

It can be edited freely, but it **cannot be deleted while it still has branches**. With nothing above it to reattach them to, deleting it would either destroy its branches or force an arbitrary child to become the center, so the app blocks it. Delete or move the branches first. The Delete button on the center is disabled with an explanation when it still has branches.

(The top of the repo's README still says deleting the center promotes its children to new centers. The code and the README's own later section say it is blocked, and the code is what runs.)

## Confirmations

The app uses its own inline confirmation boxes (`ui-helpers.js`) instead of browser pop-ups.
