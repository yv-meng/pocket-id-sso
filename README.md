# Pocket-ID Auth Hub (pocket-id-sso)

TOS 7 Deb application (iframe / `.sock`): a TOS-authenticated gateway, access-audit portal and
webhook event bridge for Pocket-ID.

## Integration points

- **TOS authentication**: platform `Cookie` + `X-Csrf-Token` headers required (HTTP 401 otherwise).
- **Upstream health probe**: `GET /api/healthz` probes the configured upstream Pocket-ID
  `/healthz` endpoint (default `http://127.0.0.1:1411`).
- **Webhook bridge**: `POST /v2/proxy/pocket-id-sso/api/webhook` normalizes Pocket-ID event payloads
  (`type`/`action` or `event` strings; `library`/`series`/`chapter`/`readingList`/`user`/`data` blocks):
  - libraries: `library-created`/`library-updated` (low), `library-event` (medium), `library-deleted`/`library-error` (high)
  - scans: `scan-started`/`scan-completed` (low), `scan-event` (medium), `scan-failed` (high)
  - series: `series-created`/`series-updated` (low), `series-deleted`/`series-event` (medium), `series-error` (high)
  - chapters: `chapter-read`/`chapter-updated` (low), `chapter-deleted` (medium), `chapter-error` (high)
  - reading lists / collections / backups: `reading-list-*`, `collection-*`, `backup-*`
  - users / auth: `user-created`/`user-updated` (medium), `user-deleted`/`login-failed` (high), `login-success` (low)
- **Audit**: `GET /api/audit` records access and normalized webhook events (JSONL, 2 MB rotation).

## Build / test

```bash
python3 gateway-kit/generate.py --app=pocket-id-sso --name="Pocket-ID Auth Hub" \
  --adapter=pocket-id --upstream=http://127.0.0.1:1411 \
  --repo=https://github.com/yv-meng/pocket-id-sso --version=1.0.0
python3 test_deb_local.py pocket-id-sso <work_dir>
```

## Runtime permissions

| Permission / path | Purpose |
|---|---|
| Unix socket `/var/api/pocket-id-sso.sock` | TOS platform proxy |
| `/usr/local/pocket-id-sso/data`, `logs` | config + audit logs |
| system user/group `pocket-id-sso` (created by postinst) | isolated runtime |
| Shared Folder: None | no shared folders used |
