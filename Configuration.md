| Setting | Purpose |
|---|---|
| `PORT` | Port the app listens on, default 3000 |
| `SESSION_SECRET` | A long random string for sessions. If unset, the app falls back to a built-in placeholder. |
| `APP_PASSWORD_HASH` | bcrypt hash made by `scripts/set-password.js`. **If it is missing, the app prints a message and exits.** |

## Changing the password later

```
node scripts/set-password.js "new password"
```

Paste the new `APP_PASSWORD_HASH` into `.env` and restart. In Docker, use the `docker compose run --rm mindmap node scripts/set-password.js ...` form from [[Setup]].

## Never overwrite a configured `.env`

Use `cp -n .env.example .env`. A plain `cp` over a configured `.env` replaces your real hash and secret with the placeholders.

Requests up to 10 MB are accepted (maps are saved and restored as JSON).