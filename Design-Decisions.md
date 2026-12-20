From the code comments, README and build notes.

## Freeform layout, no auto-arrange
The README says nothing auto-arranges, ever. You place nodes where you want them.

## Deleting a node reattaches its children
Children move up to the deleted node's parent, so nothing is lost or orphaned. The center node cannot be deleted while it has branches.

## Cross-links are separate from the tree
A connection can join any two nodes and has its own style and color.

## Undo restores the whole map state
The browser keeps the last 50 states and sends the chosen one back to the server in one call.

## Descriptions hidden until asked for
Double-click a node, or use Show all descriptions.

## A dedicated print document
See [[PDF Export|PDF-Export]].

## One password
There are no accounts.

## Two repositories
A generic repo for others, and a personal copy with the author's server settings and icons.
