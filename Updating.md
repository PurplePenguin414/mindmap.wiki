# Updating

```
cd /opt/mindmap   # your folder
git pull
docker compose build && docker compose up -d
```

`.env` and `db/` are not tracked by git, so a pull never touches your password hash or your saved maps. If you changed JS or CSS, bump the `?v=N` cache-busting number on those files so browsers fetch the new versions.
