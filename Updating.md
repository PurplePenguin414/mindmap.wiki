```
cd /path/to/mindmap
git pull
docker compose build && docker compose up -d
```

`.env`, `db/*.db` and its WAL files are in `.gitignore`, so a pull does not touch your password hash or your saved maps. If you change a `.js` or `.css` file, bump the `?v=N` number on its references so browsers fetch the new version.
