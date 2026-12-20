# Security

See `SECURITY.md` in the repository for how to report a problem.

- One bcrypt-hashed password and a session cookie; use HTTPS.
- Most static files are served only after login, with a short allowlist for icons.
- Keep `.env` and `db/` private.
