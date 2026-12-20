See `SECURITY.md` in the repository for how to report a problem.

- One bcrypt-hashed password and a session cookie (HTTP-only, SameSite lax, 30 days). Sessions are in memory. Use HTTPS.
- In the generic repo, **everything except the login page and its scripts and styles is served only after login**, including the API.
- Keep `.env` and `db/` private. Maps may contain anything you type into them.
- There is no built-in rate limiting.
