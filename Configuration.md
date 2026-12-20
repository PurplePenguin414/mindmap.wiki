# Configuration

| Setting | Purpose |
|---|---|
| `PORT` | Port the app listens on (3000 by default) |
| `SESSION_SECRET` | A long random string for sessions |
| `APP_PASSWORD_HASH` | bcrypt hash made by `scripts/set-password.js` |

## Changing the password later

Run the script again with the new password, replace `APP_PASSWORD_HASH` in `.env`, and restart the app.

## Never overwrite a configured `.env`

Use `cp -n .env.example .env`. A plain `cp` against an already-configured `.env` replaces your real hash and secret with placeholders.
