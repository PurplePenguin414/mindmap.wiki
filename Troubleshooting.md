
## Login always fails in Docker
The `$` characters in the hash were not doubled. See [[Setup]].

## The app exits at start
`APP_PASSWORD_HASH` is not set. The log says to run `scripts/set-password.js` and put the result in `.env`.

## Setup steps wiped my password
A plain `cp .env.example .env` over a configured file. Use `cp -n` and set the password again.

## PDF export is blank or cut off
See [[PDF Export|PDF-Export]].

## The app icon does not show (personal copy)
The personal copy serves its icon and manifest files before login, because browsers and iOS request them with no session. The generic repo has no icon files.

## I cannot delete the first node
The center node cannot be deleted while branches are attached. See [[Features]].

## The container will not start on an older Node image
`better-sqlite3` needs Node 22 or newer.

## You are logged out after a restart
Sessions are held in memory.
