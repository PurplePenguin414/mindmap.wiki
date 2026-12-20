# Backups and Data

Maps are stored in SQLite. With Docker the database lives in `./db` on the host. Back up that folder and `.env`. For a live copy use SQLite's online backup into a dated file rather than copying the file while the app is running.
