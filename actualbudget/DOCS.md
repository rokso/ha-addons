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

1. Make a small private authority and a server certificate signed by it. Browsers such as
   Firefox refuse an authority certificate used directly as the server certificate, so two
   certificates are needed. On any machine with OpenSSL, with your Home Assistant IP and name:

   ```sh
   # authority (install this one on phones and laptops)
   openssl req -x509 -newkey ec -pkeyopt ec_paramgen_curve:prime256v1 -nodes -days 3650 \
     -keyout ca-key.pem -out ca.pem -subj "/CN=Actual Budget CA" \
     -addext "basicConstraints=critical,CA:TRUE" -addext "keyUsage=digitalSignature,keyCertSign"
   # server certificate
   openssl ecparam -name prime256v1 -genkey -noout -out server-key.pem
   openssl req -new -key server-key.pem -subj "/CN=actual" -out server.csr
   printf "basicConstraints=CA:FALSE\nkeyUsage=critical,digitalSignature\nextendedKeyUsage=serverAuth\nsubjectAltName=IP:192.168.1.64,DNS:homeassistant.local\n" > leaf.ext
   openssl x509 -req -in server.csr -CA ca.pem -CAkey ca-key.pem -CAcreateserial -days 3650 -sha256 -extfile leaf.ext -out server-cert.pem
   cat server-cert.pem ca.pem > server-fullchain.pem
   ```

2. Copy `server-key.pem` and `server-fullchain.pem` to `/share/actualbudget/certs/` and write
   `/share/actualbudget/config.json`:

   ```json
   {
     "https": {
       "key": "/share/actualbudget/certs/server-key.pem",
       "cert": "/share/actualbudget/certs/server-fullchain.pem"
     }
   }
   ```

3. Restart the add-on. Install `ca.pem` as a trusted authority on each device (Android: Settings,
   Security, Encryption and credentials, Install a certificate, CA certificate; Firefox on Android
   additionally needs "Use third party CA certificates" in its secret settings). Serving `ca.pem`
   from the Home Assistant `www` folder makes the download easy. Scripts using `@actual-app/api`
   trust it with `NODE_EXTRA_CA_CERTS=/path/to/ca.pem`.

## Updating

Edit `version` in `config.yaml` to a tag published at
https://github.com/actualbudget/actual/pkgs/container/actual-server (the `-alpine` tags) and
push; Home Assistant then offers the update.
