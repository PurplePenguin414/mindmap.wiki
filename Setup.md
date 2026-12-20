## On your own computer

Needs Node 22 or newer.

```
npm install
cp -n .env.example .env
node scripts/set-password.js "your password here"
```

The script prints a line like `APP_PASSWORD_HASH=...`. Put the real values in `.env` (`PORT`, `SESSION_SECRET`, `APP_PASSWORD_HASH`), then:

```
npm start
```

Open `http://localhost:3000` and log in. `npm test` runs the data-logic tests.

## With Docker

1. Copy the folder to your server.
2. `cp -n .env.example .env`
3. Make the hash without installing Node on the host:
   ```
   docker compose run --rm mindmap node scripts/set-password.js "your password"
   ```
   Copy the `APP_PASSWORD_HASH` line it prints.
4. Edit `.env`: a long random `SESSION_SECRET`, and the hash.
5. In `docker-compose.yml`, the host side of `127.0.0.1:3000:3000` is the port you reach; change it if 3000 is taken.
6. Start it:
   ```
   docker compose build && docker compose up -d
   ```
   On a server that only has the old hyphenated Docker Compose v1, use `docker-compose` with the same arguments.
7. Put a reverse proxy with TLS (nginx, Apache, Caddy and Let's Encrypt, or a tunnel such as Cloudflare Tunnel) in front of it.

The container is named `mindmap`, the image is `node:22-slim`, and the database folder `./db` is mounted as a volume so it survives rebuilds.

## Dollar signs in the hash

Docker Compose treats `$` in values from `.env` as the start of a variable. A bcrypt hash such as `$2b$12$...` can be silently mangled so that login always fails even though the file looks perfect. Write each `$` as `$$` in `.env`. This was learned during deployment and is not covered in the repo's README.

## Two repositories

The author keeps a generic repo (the one to clone) and a separate personal copy with server-specific settings. The personal copy also has the app icons and a different PDF export; see [[PDF Export|PDF-Export]].
