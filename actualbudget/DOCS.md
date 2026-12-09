# Actual Budget

Runs the official `ghcr.io/actualbudget/actual-server` image unchanged. The add-on only adds:

- `ACTUAL_DATA_DIR=/share/actualbudget`: budget files, server config and bank-sync secrets live
  in the shared folder, so they are visible from the Terminal & SSH add-on and included in
  Home Assistant backups that include the `share` folder.
- Upload / sync limits raised from 20 MB to 200 MB (`ACTUAL_UPLOAD_FILE_SYNC_SIZE_LIMIT_MB`,
  `ACTUAL_UPLOAD_SYNC_ENCRYPTED_FILE_SYNC_SIZE_LIMIT_MB`, `ACTUAL_UPLOAD_FILE_SIZE_LIMIT_MB`),
  needed once a budget holds many years of history.

## Moving an existing server here

1. Stop the old server. Never run two servers against the same budget.
2. Copy the old data folder (the one mounted at `/data` in Docker, containing `server-files/`
   and `user-files/`) to `/share/actualbudget/` on the Home Assistant host.
3. Start the add-on and open the web UI on port 5006. Point clients and scripts at
   `http://<home-assistant-host>:5006`.

The web app is served over plain HTTP on the local network; the browser shows a
"not secure" notice and end-to-end encryption features stay unavailable. Sync and the API work.

## Updating

Edit `version` in `config.yaml` to a tag published at
https://github.com/actualbudget/actual/pkgs/container/actual-server (the `-alpine` tags) and
push; Home Assistant then offers the update.
