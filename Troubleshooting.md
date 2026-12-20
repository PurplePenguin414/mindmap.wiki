
# Login always fails in Docker

The `$` characters in the hash were not doubled. See [[Setup]].

# Setup steps wiped my password

You ran a plain `cp .env.example .env` over a configured file. Use `cp -n`, and set the password again.

# PDF export is blank

Use a version with the dedicated print document. See [[PDF Export|PDF-Export]].

# The app icon does not show

Icons must be on the pre-login static allowlist, since most static files are behind login and a browser tab or home-screen request has no session.

# Cannot delete the first node

The center node cannot be deleted while branches are still attached.

# Container will not start on an old image

The app needs Node 22 or newer because of `better-sqlite3`.
