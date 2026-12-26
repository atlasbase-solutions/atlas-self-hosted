# Upgrade notes

This file is the upgrade contract of the Atlas Self-Hosted distribution. Every release adds a section "Upgrading to X.Y.Z" at the top: the source versions it supports and the steps of every release in between, in the order they must be applied. The sections after them describe changes that take more than one step and are referred to from those lists.

A new installation needs none of this: follow "One-line installation" or "Quick start with Docker Compose" in `README.md`.

Since 1.0.0 every database schema change arrives as a new numbered migration, and each migration runner records the checksum of every file it applied. An installation of 1.0.0 or later is therefore upgraded in place, without recreating its databases. If the installed version is older than the oldest supported source version of the release you are installing, stop and contact Atlas support before changing binaries or images.

## Upgrading to 1.5.5

Supported source versions: 1.0.0 and later.

Release-specific steps, in order:

1. **migration** (1.5.5): 1. The portal applies tenant migration `0032` on startup. It adds empty columns and one table; existing deals are calculated as before.
2. **migration** (1.5.5): 1. The portal applies tenant migration `0031` on startup. It writes the scale mode into the revenue-model accruals of open periods; their amounts are recalculated within the next worker cycle.
   2. Accruals of closed periods and accruals already on a payout document are not rewritten. If you use the "each layer at its own rate" mode, find the affected ones in the tenant schema and correct the difference with an adjustment line in the next payout document:

      ```sql
      SELECT c.conversion_id, c.offer_id, c.publisher_id, c.payout, c.payout_currency
      FROM conversions c
      JOIN offer_commission_programs p
        ON p.program_id = (c.rate_snapshot #>> '{program,program_id}')::integer
      WHERE c.kind = 'ngr_aggregate'
        AND p.scale_mode = 'marginal'
        AND c.rate_snapshot #>> '{breakdown,rate_source}' = 'commission_program_tier'
        AND c.rate_snapshot #>> '{breakdown,scale_mode}' IS NULL;
      ```
3. **migration** (1.5.5): 1. The portal applies tenant migration `0033` on startup. It adds the cycle setting with the previous behaviour as the default and an index over revenue-model accruals.
4. **migration** (1.5.5): 1. The portal applies tenant migration `0035` on startup. It adds the new settings with the previous behaviour as the default and an index over approved conversions, which can take a while on a large installation.
5. **migration** (1.5.5): 1. The portal applies tenant migration `0034` on startup. It adds the new settings with the previous behaviour as the default and fills in the origin of existing players from stored conversions, which can take a while on a large installation.

## Upgrading to 1.5.3

Supported source versions: 1.0.0 and later.

Release-specific steps, in order:

1. **migration** (1.5.3): - The portal applies a database migration on startup, and the gateway migration job adds one column to every tenant schema. Update the portal and the gateway together: an older gateway ignores the split and sends clicks as before.

## Upgrading to 1.5.2

Supported source versions: 1.0.0 and later.

No release-specific steps: follow the standard upgrade procedure.

## Upgrading to 1.5.1

Supported source versions: 1.0.0 and later.

No release-specific steps: follow the standard upgrade procedure.

## Upgrading to 1.4.0

Supported source versions: 1.0.0 and later.

Release-specific steps, in order:

1. **migration** (1.4.0): The portal applies its new tenant migration on start; access is on for every role until the network owner turns it off. The portal host must route `/mcp`, `/mcp/*`, `/.well-known/oauth-protected-resource*` and `/.well-known/oauth-authorization-server` to the portal: the edge shipped with this release does so, but a reverse proxy or ingress of your own needs these paths added, without response buffering on `/mcp`. To connect, the portal fetches the assistant's public client description over HTTPS; on an installation without outbound internet access set `PORTAL_MCP_CLIENT_METADATA_DOCUMENTS=false`, and assistants register dynamically instead. A cloud-hosted assistant reaches the portal from the internet, so a portal behind a VPN or with a certificate from a private authority can be used only with an assistant running inside your network. New optional settings: `PORTAL_MCP_RATE_LIMIT_RPM`, `PORTAL_MCP_RATE_LIMIT_RPM_HEAVY`, `PORTAL_MCP_RATE_LIMIT_RPM_TENANT`, `PORTAL_MCP_HEAVY_CONCURRENCY`, `PORTAL_MCP_ALLOWED_ORIGINS`.

## Upgrading to 1.3.3

Supported source versions: 1.0.0 and later.

No release-specific steps: follow the standard upgrade procedure.

## Upgrading to 1.3.2

Supported source versions: 1.0.0 and later.

No release-specific steps: follow the standard upgrade procedure.

## Upgrading to 1.3.1

Supported source versions: 1.0.0 and later.

Release-specific steps, in order:

1. **manual** (1.3.1): 1. Licenses in the previous format are no longer accepted. Before upgrading, ask Atlas support for a reissued license in the new format; the license ID, term and domains stay the same.
   2. Upgrade, then install the reissued license the same way you installed the current one: in Settings → License, or by replacing `ATLAS_LICENSE_TOKEN` / the offline license file and restarting the portal and the gateway.
   3. If the installation runs on the old license after the upgrade, it is treated as having no license: the portal switches to restricted mode and the gateway stops accepting traffic until the new license is installed.
2. **migration** (1.3.1): 1. Apply the portal migrations `0028_two_factor.sql` (network schema) and `0006_login_challenges.sql` (shared schema); the portal applies its chains at startup. They create empty tables and change no existing rows; nobody is asked for a second factor until they turn it on or the owner makes it mandatory.
   2. The authenticator secret is encrypted with `PORTAL_SECRET_KEY`. Without it the portal does not offer two-factor authentication and the owner cannot make it mandatory. When rotating the key, run the secret rotation command as before: it now also re-encrypts the authenticator secrets.
   3. One-time codes depend on the server clock. Keep the portal host synchronised with NTP; a clock that drifts by more than about a minute rejects valid codes.
   4. If the network owner loses both the password and the authenticator, run `atlas-reset-owner-password` with the new `-reset-2fa` flag to remove the owner's second factor together with the password reset.

## Upgrading to 1.3.0

Supported source versions: 1.0.0 and later.

Release-specific steps, in order:

1. **manual** (1.3.0): 1. Only if you keep a modified copy of `docker-compose.yml`: add the `edge-certs` volume and the one-shot `edge-certs-volume-init` service exactly as in the distribution file; mount the volume read-write at `/var/lib/atlas/edge-certs` in the `portal` service and read-only (`:ro`) at the same path in the `edge` service, and mount `./config/tls` read-only at `/etc/atlas/tls` in the `edge` service.
   2. Add `PORTAL_EDGE_CERTS_DIR=/var/lib/atlas/edge-certs` to `env/portal.env`. Without it the upload is turned off and every host keeps the edge's own certificate.
2. **migration** (1.3.0): 1. The portal applies control-plane migration `0004` on startup. It adds an empty table of the networks' own certificates; existing rows are not rewritten.
   2. Own certificates need `PORTAL_SECRET_KEY` and the shared edge certificate volume (`PORTAL_EDGE_CERTS_DIR`). Until both are configured the section explains that the feature is unavailable, and every domain keeps its automatic certificate.
3. **migration** (1.3.0): 1. The portal applies control-plane migration `0005` on startup. It adds an empty table of certificate signing requests; existing rows are not rewritten.
   2. `atlas-rotate-secrets` now also re-encrypts the keys of open requests; run it as before after changing `PORTAL_SECRET_KEY`.

## Upgrading to 1.2.3

Supported source versions: 1.0.0 and later.

No release-specific steps: follow the standard upgrade procedure.

## Upgrading to 1.2.2

Supported source versions: 1.0.0 and later.

Release-specific steps, in order:

1. **migration** (1.2.2): Run the gateway migration step as part of the usual upgrade, before the new gateway starts: it adds two columns to the ClickHouse click table and two columns to the offers table of every tenant schema. The portal applies its own migration on start. No configuration changes are needed, and deep links stay off for every existing offer until someone turns them on.

## Upgrading to 1.2.1

Supported source versions: 1.0.0 and later.

No release-specific steps: follow the standard upgrade procedure.

## Upgrading to 1.2.0

Supported source versions: 1.0.0 and later.

Release-specific steps, in order:

1. **migration** (1.2.0): 1. The portal applies tenant migration `0026` on startup. It adds the network's review mode (default `off`), an advertiser's "No review" flag (default off) and a table of review requests. Existing rows are not rewritten.
   2. API clients acting for an advertiser should expect `202 Accepted` with a `review` object from offer activation and from changes that go to review, and `409` with `offer_under_review` while a launch request is open.

## Upgrading to 1.1.8

Supported source versions: 1.0.0 and later.

Release-specific steps, in order:

1. **manual** (1.1.8): Only if you keep a modified copy of `docker-compose.yml`: add the `edge-status` volume, mounted at `/var/lib/atlas/edge-status` in the `edge` service and at the same path read-only (`:ro`) in the `portal` service, exactly as in the distribution file. Without it everything keeps working, but certificate problems are not explained in the portal. The volume needs no backup.

## Upgrading to 1.1.7

Supported source versions: 1.0.0 and later.

No release-specific steps: follow the standard upgrade procedure.

## Upgrading to 1.1.6

Supported source versions: 1.0.0 and later.

No release-specific steps: follow the standard upgrade procedure.

## Upgrading to 1.1.5

Supported source versions: 1.0.0 and later.

Release-specific steps, in order:

1. **migration** (1.1.5): The portal applies its new tenant migration on start; no manual steps. Webhook signing secrets are sealed with `PORTAL_SECRET_KEY`, so set it before adding an endpoint, and include them in `rotate-secrets` runs as usual. Outgoing webhook requests go only to public addresses over HTTPS; an internal receiver over plain HTTP needs its subnet listed in `OUTBOUND_ALLOWED_TARGET_CIDRS`.

## Upgrading to 1.1.4

Supported source versions: 1.0.0 and later.

Release-specific steps, in order:

1. **migration** (1.1.3): 1. The portal applies tenant migration `0023` on startup. It adds a settings table with the check turned off and an empty verdict table. Existing data is not touched.
   2. Optional, self-hosted: before turning the check on, allow outbound HTTPS from the portal to `webrisk.googleapis.com:443`.
   3. The Web Risk key is encrypted with `PORTAL_SECRET_KEY` and re-encrypted by `rotate-secrets` together with the SMTP password.
2. **migration** (1.1.3): 1. The portal applies tenant migration `0024` on startup. It adds the alert settings with every channel off, empty recipient, subscription, state and history tables, and the delivery queue. Existing data is not touched.
3. **migration** (1.1.3): 1. The portal applies tenant migration `0022` on startup. It adds nullable criterion columns to offer goals and to rate matrix rows, a column for the qualification result on conversions, and relaxes the goal constraint so the deposit sum is optional when another criterion is set. Existing rows are not rewritten.

## Upgrading to 1.1.1

Supported source versions: 1.0.0 and later.

Release-specific steps, in order:

1. **manual** (1.1.1): Nothing to do, unless an upgrade to 1.1.0 already stopped with `context deadline exceeded` on `0003_money_scale_8.sql`. In that case, before starting this version:

   1. In `clickhouse-client`, wait until `SELECT count() FROM system.mutations WHERE database = 'atlas_gateway' AND NOT is_done` returns `0`, and until `system.processes` shows no `ALTER TABLE` query.
   2. Drop the lock the interrupted run left behind: `DROP TABLE atlas_gateway.schema_migration_lock`.
   3. Start the new version as usual. The migrator applies `0003_money_scale_8.sql` again; the tables already converted are not rewritten a second time.

## Upgrading to 1.1.0

Supported source versions: 1.0.0 and later.

Release-specific steps, in order:

1. **migration** (1.1.0): 1. Apply the tracking database migrations before starting the new version: they add the table the tracking service reads profiles from.
   2. The portal applies its migrations at startup and moves every custom click ID parameter name into a profile assigned to its offers.
   3. Profiles reach the tracking service through the configuration topic. Activity rows go from the portal to the tracking service's internal listener (`PORTAL_GATEWAY_INTERNAL_URL`, by default `http://gateway:9108`) and are signed with `ATLAS_CONFIG_SECRET_KEY`, which must be set and equal on both services for the import to work.
2. **migration** (1.1.0): 1. The portal applies one new migration at startup: statement, statement line and payment tables, a statement reference on listing fee charges and the new payout setting. Existing data is not changed, and the new setting is off.
3. **migration** (1.1.0): The portal applies its new migrations at startup; nothing else is required.
4. **migration** (1.1.0): 1. The portal applies the new migration at startup: it adds the reason code for accruals waiting for an exchange rate.
   2. Networks without a network currency see no change.
5. **migration** (1.1.0): 1. The portal applies the new migration at startup: it adds the conversion functions and the waiting reason for period slices.
   2. Networks without a network currency see no change.
6. **migration** (1.1.0): 1. The portal applies two new migrations at startup: per-currency shelf life, the source of each rate and the automatic-rates switch. Existing rates are marked as entered by hand.
   2. Automatic ECB rates are off by default. Turning them on makes the portal connect to `https://www.ecb.europa.eu` at most once an hour; allow this outbound address if your firewall restricts traffic.
7. **migration** (1.1.0): 1. The portal applies the new migration at startup: it lifts the database rule that forced one currency per rate row; the portal itself still requires one currency while the network has no network currency.
   2. Networks without a network currency see no change.
8. **migration** (1.1.0): 1. Apply the tracking database migrations before starting the new version: the ClickHouse step changes the type of the click cost and conversion amount columns and rewrites those tables, so on a large installation it takes time proportional to their size.
   2. The portal widens every money column of each network at startup. This rewrites the conversion and accrual tables under a lock: plan a maintenance window on installations with millions of conversions.
   3. No configuration changes are needed.
9. **migration** (1.1.0): 1. The portal applies the new migration at startup: it adds the network currency and freshness settings to the payout settings and creates the exchange-rate table. Existing networks keep conversion switched off.
   2. No configuration change is required.
10. **migration** (1.1.0): 1. The portal applies the new migration at startup: it adds the baseline fields to goals and rate matrix rows, the player state table and three new reason codes.
   2. Offers without a baseline behave exactly as before.
   3. The accumulating mode needs the advertiser to send every deposit to the offer, not only the first one.

## Upgrading to 1.0.12

Supported source versions: 1.0.0 and later.

No release-specific steps: follow the standard upgrade procedure.

## Upgrading to 1.0.11

Supported source versions: 1.0.0 and later.

Release-specific steps, in order:

1. **manual** (1.0.11): 1. `atlas-update-check` from 1.0.10 and earlier cannot read the new answer from Atlas and reports that a signature does not verify. Download this release by hand instead: fetch `https://github.com/atlasbase-solutions/atlas-self-hosted/archive/refs/tags/v<version>.tar.gz`, unpack it into a new directory and run `./artifacts/linux-amd64/atlas-update-check -verify .` there before following the rest of this file.
   2. From this release on, `atlas-update-check -download <new directory>` does that for you.

## Upgrading to 1.0.10

Supported source versions: 1.0.0 and later.

Release-specific steps, in order:

1. **manual** (1.0.10): 1. Verify a freshly unpacked copy of the new distribution with its own tool: `./artifacts/linux-amd64/atlas-update-check -verify .`, and compare the printed key fingerprint with the one published by Atlas.
   2. If you keep your own files inside the distribution directory — for example a `docker-compose.override.yml` — the check lists them as not in the signed index. Move them out of the distribution directory, or verify the new distribution before copying them in.
   3. The new tool refuses distributions 1.0.9 and older: they were signed before this change, and only their binaries can be verified.

## Upgrading to 1.0.9

Supported source versions: 1.0.0 and later.

Release-specific steps, in order:

1. **manual** (1.0.2): 1. Before upgrading, check that `ATLAS_LICENSE_PORTAL_DOMAIN` and `ATLAS_LICENSE_TRACKING_DOMAINS` match the domains of your license.
   2. If a domain has changed, ask for the license to be reissued for the new domains before upgrading.
2. **migration** (1.0.2): 1. Apply the ClickHouse migrations before starting the new tracking gateway: the `clicks` and `lp_clicks` tables gain a column. The migration adds it with a default and is safe on a populated database.
   2. Move any end-to-end conversion test to a licensed tracking domain.
3. **env** (1.0.3): 1. Remove `PORTAL_ANTIFRAUD_FEED_URL` from `env/portal.env` (or from the Kubernetes config map) if you set it.
   2. If the installation has the reputation-data subscription, allow outbound HTTPS from Portal to `antifraud.getatlasbase.com`.
4. **migration** (1.0.4): 1. Apply the database migrations as part of the usual upgrade; Portal applies its own schema changes on start, no manual step is needed.
   2. Payout and revenue per landing variant are counted from conversions recorded after the upgrade; earlier conversions appear on the tab as a separate line with an unknown variant.
5. **migration** (1.0.6): 1. Apply the portal migration `0003_antifraud_ip_observations.sql` (the portal applies its chains at startup). It creates an empty table and changes no existing rows.
   2. Update the portal and the tracking gateway together. The signal counts only conversions attributed to clicks received after the update; earlier conversions have no value for it.
   3. The portal and the gateway must share the same `ATLAS_CONFIG_SECRET_KEY`, as they already do. After rotating it, keep the old value in `ATLAS_CONFIG_SECRET_KEY_PREVIOUS` so that deleting links by an address also finds observations made before the rotation.
6. **manual** (1.0.6): 1. Point Prometheus at the tracking service's metrics address (`METRICS_ADDR`, `:9108` by default) instead of its public port. In Kubernetes the gateway service now exposes a `metrics` port.
   2. If an external TLS proxy or load balancer runs in front of Atlas, set `ATLAS_EDGE_TRUSTED_PROXY_CIDR` in `env/edge.env` to its subnet and add the same subnet to `PORTAL_EXTERNAL_PROXY_CIDRS` and `EXTERNAL_PROXY_CIDRS`. Leave `PORTAL_TRUSTED_PROXY_CIDRS` and `TRUSTED_PROXY_CIDRS` at the installation's own subnet — the external proxy is now a separate variable, not a replacement.
   3. A trusted proxy network wider than /16 (IPv4) or /64 (IPv6) is refused at startup. The Kubernetes example no longer trusts the whole `10.0.0.0/8`: replace it with your ingress controller's own subnet.
   4. Run `./scripts/check-config.sh`: it now verifies both the proxy subnets and the edge proxy setting.
7. **manual** (1.0.6): 1. If `PORTAL_SECRET_KEY` or `ATLAS_CONFIG_SECRET_KEY` is not 32 random bytes in hex or base64, generate a new one with `openssl rand -hex 32`, move the old value to `PORTAL_SECRET_KEY_PREVIOUS` / `ATLAS_CONFIG_SECRET_KEY_PREVIOUS`, and run the re-encryption command described under operator recovery tools. Keep `ATLAS_CONFIG_SECRET_KEY` identical in the portal and the tracking gateway.
   2. A key that already has this format keeps working and needs no change: values sealed with it stay readable, and the re-encryption command re-seals them at your convenience.
   3. Remove `PORTAL_SESSION_SECRET` from your env files; it is ignored now.
   4. `PORTAL_OWNER_PASSWORD` is used only on a database with no Network Owner. On a fresh installation choose at least 10 characters; the owner replaces the password at the first sign-in.
   5. `./scripts/check-config.sh` now verifies the key format too — run it before starting.
8. **env** (1.0.6): 1. If a conversion receiver, a traffic-source postback receiver or the SMTP relay of your installation lives in an internal network (including a carrier-grade NAT or Tailscale network), add that network to `OUTBOUND_ALLOWED_TARGET_CIDRS` — otherwise those deliveries and mails stop after the update.
   2. Set the same value for the portal and the tracking gateway. The portal now reads the variable too and refuses to start when an entry is not a valid CIDR.
   3. Never use `0.0.0.0/0`: it turns the filter off and hands a user-entered address access to your internal services.
9. **migration** (1.0.6): - The gateway reads a new optional variable `POSTBACK_IP_RATE_LIMIT_RPS`: the number of `/postback` requests per second allowed from one client address before the request is parsed. The default is 300, and `0` turns the limit off. Raise it if one advertiser server sends more postbacks than that across all its offers. The existing per-offer `POSTBACK_RATE_LIMIT_RPS` is unchanged.
   - The portal applies a database migration on startup. Existing offers keep their postback mode.
10. **manual** (1.0.7): 1. Update `atlas-update-check` together with the rest of the distribution: the previous version cannot read the update channel's new answer.
   2. Before installing a distribution, run `./artifacts/linux-amd64/atlas-update-check -verify .` and compare the printed key fingerprint with the one published by Atlas.
11. **env** (1.0.8): 1. Take the new `docker-compose.yml`, or add to your copy the `atlas-license` volume, its mounts (read-write in `portal`, read-only in `gateway`, both at `/var/lib/atlas/license`) and the one-shot `license-volume-init` service that both depend on.
   2. Add `ATLAS_LICENSE_TOKEN_FILE=/var/lib/atlas/license/license.token` to `env/portal.env` and `env/gateway.env`, and `PORTAL_GATEWAY_INTERNAL_URL=http://gateway:9108` to `env/portal.env` (point it at the gateway's `METRICS_ADDR` port if you changed it).
   3. Start the release as usual. With `ATLAS_LICENSE_TOKEN` set nothing else is needed; to manage the license from the portal instead, follow "License volume and the license installed from the portal" in `UPGRADE.md`.
   4. Add the `atlas-license` volume to your backups.
12. **migration** (1.0.8): 1. Nothing to do by hand: the portal applies its new database migration (the `installation_acme_consent` table) automatically at startup.
13. **migration** (1.0.8): 1. Nothing to do by hand: the portal applies its new database migration (the `installation_setup_code` table) automatically at startup.
   2. Existing installations keep `PORTAL_OWNER_EMAIL`/`PORTAL_OWNER_PASSWORD` as they are; an installation that already has users never enters setup mode, even if you later remove these variables.
   3. Setting only one of the two variables now stops the portal at startup with an error naming the missing one — set both or neither.
14. **migration** (1.0.8): 1. Nothing to do by hand: the portal applies its new database migration automatically at startup.
15. **manual** (1.0.8): 1. Installations behind their own TLS proxy or load balancer (every installation made from an earlier distribution): in `env/compose.env` add `ATLAS_EDGE_MODE=proxy`, `ATLAS_HTTPS_BIND=127.0.0.1` and an empty `ATLAS_HTTPS_PORT=`, and keep your `ATLAS_HTTP_PORT` (the earlier default was `8080`). Without `ATLAS_EDGE_MODE=proxy` the edge starts in `direct` mode and redirects your proxy's plain-HTTP requests to HTTPS.
   2. Keep `ATLAS_PORTAL_HOST`, `ATLAS_TRACKING_HOST` and `ATLAS_EDGE_TRUSTED_PROXY_CIDR` in `env/edge.env`; delete `NGINX_ENVSUBST_FILTER`, which is no longer used.
   3. Add `ATLAS_INSTALLATION_FILE=/var/lib/atlas/installation/installation.json` to `env/portal.env` and `env/gateway.env`.
   4. Take the new `docker-compose.yml`. If you keep a modified copy, add the `ATLAS_EDGE_MODE` environment entries of `edge` and `portal`, the HTTPS port, the `edge-data` and `atlas-installation` volumes with their mounts and the `installation-volume-init` service exactly as in the distribution file.
   5. If you edited `config/nginx/default.conf.template`, that file is no longer read: reproduce your additions on your own proxy in front of Atlas.
   6. Start the release (`make up`), run `make verify`, and add the `edge-data` volume to your backups.

## Before every upgrade

1. Read the "Upgrading to" sections of every release between the installed version and the new one, and `CHANGELOG.md` for the same range.
2. Record the running version: `GET /version` on the portal and tracking domains.
3. Make sure every health check is green and that Kafka consumer lag, the configuration quarantine and the outbound dead-letter queue are understood.
4. Take a backup you have verified can be restored (see `docs/backup-restore.md`).
5. Verify the new distribution before building anything: `make verify-release` checks every binary against `SHA256SUMS` and the release index against the Atlas release key; compare the fingerprint it prints with the one in `README.md` and on the Atlas website.

Then, for Docker Compose:

1. Keep your working files (`env/*.env`, any license file you mount) and replace everything else with the new distribution. If you keep a modified `docker-compose.yml`, carry every change listed in the upgrade steps into your copy.
2. Apply the release-specific steps in the order listed.
3. Run `make up`. The Gateway migrator runs once before Portal and Gateway start, and the portal applies its own migrations at startup.
4. Run `make verify` and confirm that `/version` reports the new version on both hosts.
5. Check sign-in, an offer, a test click and conversion, the reports and the payout ledger.

For Kubernetes, build and push the three images with the new tag, update `k8s/kustomization.yaml`, run the `gateway-migrate` Job to completion, and only then roll Portal, Gateway and the edge together (`k8s/README.md`).

Portal, Gateway, the migrator, the SPA and the edge are one release unit. Do not run two versions side by side for longer than a rolling update takes.

## License volume and the license installed from the portal

Applies to installations upgrading from a release before 1.0.8. The upgrade steps above list the same changes; this section explains the choice they leave you.

What is new:

- a named volume `atlas-license`, mounted read-write into Portal and read-only into Gateway at `/var/lib/atlas/license`, and a one-shot service `license-volume-init` that gives the directory to uid 10001 on every start;
- `ATLAS_LICENSE_TOKEN_FILE=/var/lib/atlas/license/license.token` in both `env/portal.env` and `env/gateway.env` — the file the portal writes when a license is activated on the screen before sign-in or replaced in Settings → License;
- `PORTAL_GATEWAY_INTERNAL_URL=http://gateway:9108` in `env/portal.env` — where the portal reads the Gateway's license state (the Gateway's internal metrics listener, `METRICS_ADDR`).

Steps:

1. Take the new `docker-compose.yml` from the distribution. If you keep a modified copy, add the `atlas-license` volume, both mounts and the `license-volume-init` service (with `depends_on` from `portal` and `gateway`) exactly as in the distribution file.
2. Add `ATLAS_LICENSE_TOKEN_FILE` to `env/portal.env` and `env/gateway.env` with the same path, and `PORTAL_GATEWAY_INTERNAL_URL` to `env/portal.env`. Copy them, with their comments, from the `.env.example` files. If you changed the Gateway's `METRICS_ADDR`, point `PORTAL_GATEWAY_INTERNAL_URL` at that port.
3. Start the release as usual (`make up`). Docker Compose creates the volume and runs `license-volume-init` before Portal and Gateway.

**If your license is set in `ATLAS_LICENSE_TOKEN`, nothing else changes.** The variable takes precedence over the file; Settings → License shows the license as set in the server configuration and offers no replacement or removal there.

**To manage the license from the portal instead:**

1. Keep the license string at hand (the value of `ATLAS_LICENSE_TOKEN`).
2. Clear `ATLAS_LICENSE_TOKEN` in both `env/portal.env` and `env/gateway.env` and recreate the two services: `docker compose --env-file env/compose.env up -d portal gateway`.
3. Sign in to the portal as the Network Owner: it opens in restricted mode with a banner. Click **Install license**, paste the license in Settings → License and wait until traffic intake confirms it. From now on, replace, restore or remove the license there.

Between steps 2 and 3 Atlas does not serve traffic, so do this in a maintenance window. To go back, set `ATLAS_LICENSE_TOKEN` again and recreate the services; the file in the volume is then ignored.

Include the `atlas-license` volume in your backups. Losing it only means activating the installation again with the same license string.

## Edge on Caddy: certificates on the server itself, or behind your proxy

Applies to installations upgrading from a release before 1.0.8, whose edge was nginx.

What is new:

- the edge image is Caddy. `config/nginx/` is gone; its routes are unchanged (the tracking host still publishes intake, `/health/*` and `/version` only; the portal host the API, `/health/*`, `/version` and the SPA);
- `ATLAS_EDGE_MODE` in `env/compose.env`: `direct` (the default) listens on ports 80 and 443 and obtains TLS certificates itself; `proxy` serves plain HTTP behind your TLS proxy or load balancer, as the nginx edge did;
- new ports in `env/compose.env`: `ATLAS_HTTP_PORT` now defaults to `80`, and `ATLAS_HTTPS_BIND`/`ATLAS_HTTPS_PORT` publish HTTPS;
- two volumes: `edge-data` (certificates and ACME state) and `atlas-installation` (`installation.json`, written by the portal, read by the edge and Gateway), with a one-shot `installation-volume-init` service;
- `ATLAS_INSTALLATION_FILE` in `env/portal.env` and `env/gateway.env`;
- `NGINX_ENVSUBST_FILTER` in `env/edge.env` is no longer used.

**If Atlas sits behind your own TLS proxy or load balancer (every installation made from an earlier distribution):**

1. In `env/compose.env` add `ATLAS_EDGE_MODE=proxy`, `ATLAS_HTTPS_BIND=127.0.0.1` and an empty `ATLAS_HTTPS_PORT=`; keep your `ATLAS_HTTP_PORT` (the earlier default was `8080`). Without `ATLAS_EDGE_MODE=proxy` the edge would start in `direct` mode, redirect your proxy's plain-HTTP requests to HTTPS and try to publish port 443.
2. Keep `ATLAS_PORTAL_HOST`, `ATLAS_TRACKING_HOST` and `ATLAS_EDGE_TRUSTED_PROXY_CIDR` in `env/edge.env` as they are; delete `NGINX_ENVSUBST_FILTER`.
3. Add `ATLAS_INSTALLATION_FILE` to `env/portal.env` and `env/gateway.env`, copied with its comment from the `.env.example` files.
4. Take the new `docker-compose.yml`. If you keep a modified copy, add the `ATLAS_EDGE_MODE` environment entries of `edge` and `portal`, the new ports, both volumes and their mounts, and the `installation-volume-init` service exactly as in the distribution file.
5. Start the release as usual (`make up`) and run `make verify`.

**If you edited `config/nginx/default.conf.template`:** the file is no longer read. Extra routes, headers or hosts you added there have to be reproduced on your own proxy in front of Atlas; the edge's route list is fixed on purpose, so that the tracking host never publishes more than intake. Tell Atlas support what you needed the change for if your proxy cannot do it.

**To let the edge obtain certificates itself instead (`direct`):** point the portal and tracking DNS records at this server, make ports 80 and 443 reachable from the internet, remove your proxy from the path, and set `ATLAS_EDGE_MODE=direct`, `ATLAS_HTTP_PORT=80`, `ATLAS_HTTPS_BIND=0.0.0.0` and `ATLAS_HTTPS_PORT=443`. Certificates appear within about a minute; `docker compose logs edge` shows each one obtained, or the reason it was not (DNS pointing elsewhere, a closed port 80, a CAA record that does not allow Let's Encrypt).

Add `edge-data` to your backups. The `atlas-installation` volume needs no backup.

## What every release states

Every release's section states:

- the supported source versions;
- whether a database migration is required, and its order relative to the Portal and Gateway rollout;
- incompatible environment changes;
- required Kafka topic or retention changes;
- manual steps, backup and rollback requirements;
- post-upgrade verification beyond the standard checks above.

If a release does not document an in-place path from the installed version, stop and contact Atlas support before changing binaries or images.
