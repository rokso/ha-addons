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
3. Set up HTTPS (below), start the add-on and open the web UI on port 5006. Point clients and
   scripts at `https://<home-assistant-host>:5006`.

## HTTPS (required)

The Actual web app needs `SharedArrayBuffer`, which browsers only enable on HTTPS or on
`localhost`. Plain HTTP from another device shows an error page instead of the app. The server
reads `config.json` from its data directory, so no add-on option is needed:

1. Create a certificate, for example a 10-year self-signed one on any machine with OpenSSL,
   with the Home Assistant IP and hostname in the subject alternative names:

   ```sh
   openssl req -x509 -newkey ec -pkeyopt ec_paramgen_curve:prime256v1 -nodes -days 3650 \
     -keyout key.pem -out cert.pem -subj "/CN=Actual Budget" \
     -addext "subjectAltName=IP:192.168.1.64,DNS:homeassistant.local"
   ```

2. Copy both files to `/share/actualbudget/certs/` and write `/share/actualbudget/config.json`:

   ```json
   {
     "https": {
       "key": "/share/actualbudget/certs/key.pem",
       "cert": "/share/actualbudget/certs/cert.pem"
     }
   }
   ```

3. Restart the add-on. Browsers warn once per device about the self-signed certificate;
   proceed past it. Scripts using `@actual-app/api` trust it with
   `NODE_EXTRA_CA_CERTS=/path/to/cert.pem`.

## Updating

Edit `version` in `config.yaml` to a tag published at
https://github.com/actualbudget/actual/pkgs/container/actual-server (the `-alpine` tags) and
push; Home Assistant then offers the update.
