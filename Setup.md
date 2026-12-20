
# Local

1. `npm install`
2. `cp -n .env.example .env`
3. `node scripts/set-password.js "your password"`, then paste the printed `APP_PASSWORD_HASH` into `.env`
4. `npm start` and open `http://localhost:3000`

`npm test` runs the data-logic tests.

# Docker

Pick a free host port in `docker-compose.yml`. The database lives in `./db` on the host, mounted as a volume, so it survives rebuilds. Put a TLS reverse proxy or tunnel in front of it.

# Docker Compose and `$`

Compose treats `$` in `.env` as a variable. A bcrypt hash such as `$2b$12$...` is silently corrupted unless every `$` is written `$$`. The file can look perfect and still be mangled when Compose hands it to the container. For example: `sed -i 's/\$/$$/g' .env`.
