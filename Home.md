# Mind Map

A self-hosted, password-protected mind-mapping app. Type a title to create a map, which becomes the center node. Branch nodes to any depth, drag them freely (nothing auto-arranges), and connect any two nodes with a line style of your choice.

## Pages

- [[Features]]
- [[Setup]]
- [[Configuration]]
- [[PDF Export|PDF-Export]]
- [[Updating]]
- [[Backups and Data|Backups-and-Data]]
- [[Troubleshooting]]
- [[Design Decisions|Design-Decisions]]
- [[Security]]

## Stack

Node.js (22 or newer), better-sqlite3, bcrypt-style password hashing (the `$2b$12$` format), Express, vanilla HTML/CSS/JS, Docker Compose.
