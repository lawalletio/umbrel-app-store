# LaWallet Umbrel Community App Store

This repository packages community apps for Umbrel.

## LaWallet NWC Edge

The stable **LaWallet NWC** app lives in the official Umbrel App Store
(`lawallet-nwc`). This store ships **LaWallet NWC Edge** instead: the same app,
updated here minutes after each release instead of waiting for the official
store's review. It has its own app id, port and data, so it never conflicts with
the official app and both can run side by side.

- App id: `lawallet-nwc-edge`
- Umbrel port: `2289`
- App entrypoint: `/admin/`
- Published image: `masize/lawallet-nwc:2.11.0`
- Internal port: `2288`
- Health check: `GET /api/health`
- Runtime data: PostgreSQL persisted in `${APP_DATA_DIR}/data/postgres`
- Umbrel dependencies: none. Alby Hub is not required.

## LNCurl

- App id: `lawallet-lncurl`
- Published image: `ghcr.io/agustinkassis/lncurl:1.0.1`
- Internal port: `3000`
- Runtime data: SQLite persisted in `${APP_DATA_DIR}/data`
- Umbrel dependencies: Alby Hub (`albyhub`)

## Signet Node + SP

- App id: `lawallet-signet`
- Services: Bitcoin Core signet with the Umbrel Bitcoin Node dashboard, Fulcrum, and
  [Frigate](https://github.com/sparrowwallet/frigate) for BIP352 silent payments
- Images: `ghcr.io/getumbrel/umbrel-bitcoin`, `cculianu/fulcrum`, `masize/frigate`
  (built from `images/frigate/`)
- Ports: dashboard `2352`, Electrum + silent payments TCP `60001`. RPC, ZMQ and
  Fulcrum stay internal.
- Isolation: no `exports.sh`, no `implements: electrs`, `signet-` prefixed services
  addressed by container name on Umbrel's shared network, and bitcoind pinned with
  `-chain=signet`
- Umbrel dependencies: none
- Local smoke test: `./scripts/smoke-signet.sh` (checks wiring only; Electrum answers
  once the chain has synced)

## Frigate

- App id: `lawallet-frigate`
- [Frigate](https://github.com/sparrowwallet/frigate) (BIP352 silent payments Electrum server)
  on top of the existing Umbrel apps: Bitcoin Node for RPC + ZMQ, Electrs or Fulcrum as the
  backend for every other Electrum call
- Images: `masize/frigate` (`images/frigate/`), `masize/lawallet-frigate-web` (dashboard,
  `images/frigate-web/`, reads only Frigate's log)
- Ports: dashboard `2353`, Electrum + silent payments TCP `50005`
- Umbrel dependencies: `bitcoin`, `electrs` (Fulcrum implements it)
- Network follows the Bitcoin Node app (`APP_BITCOIN_NETWORK`)
- Local smoke test: `./scripts/smoke-signet.sh && ./scripts/smoke-frigate.sh` (the signet stack
  stands in for the Bitcoin Node and Electrs apps)

## Local Smoke Test

Run the app with local Postgres, Bitcoin Core regtest, and LND regtest:

```bash
./scripts/smoke-local.sh
```

The script leaves the stack running when successful.

## Package Smoke Test (runs before every release is published)

`scripts/smoke-umbrel-package.sh` boots the real `lawallet-nwc-edge/docker-compose.yml`
the way umbrelOS runs it: on a shared `umbrel_main_network`, with umbreld's
`lawallet-nwc-edge_<service>_1` container names, and next to a decoy `postgres` from
"another app" (as BTCPay Server has). Pass the previous compose to test the
upgrade path on existing data:

```bash
git show origin/master:lawallet-nwc-edge/docker-compose.yml > /tmp/previous.yml
./scripts/smoke-umbrel-package.sh /tmp/previous.yml
```

`update-lawallet-nwc.yml` runs it before merging a release (so a failing
release never reaches Umbrel nodes), and `smoke-lawallet-nwc.yml` runs it on
pull requests that touch the package. It cleans up after itself.

Default local endpoints:

- LaWallet admin: http://127.0.0.1:2289/admin
- LaWallet health: http://127.0.0.1:2289/api/health

Local state is written to `.umbrel-local/lawallet-nwc/` and ignored by git.

To stop the local stack:

```bash
docker compose --project-name lawallet-nwc-local --file test/docker-compose.regtest.yml down
```

To reset the local stack:

```bash
docker compose --project-name lawallet-nwc-local --file test/docker-compose.regtest.yml down
rm -rf .umbrel-local/lawallet-nwc
./scripts/smoke-local.sh
```

## Using The Community App Store

Add this repository URL as a community app store in the umbrelOS UI, then install
`LaWallet NWC Edge` or `LNCurl`. LaWallet NWC Edge has no app dependencies; LNCurl
asks Umbrel to install Alby Hub first.

### Moving from the old `lawallet-nwc` community app

Until 2.11.0 this store shipped the app as `lawallet-nwc`, the same id the
official Umbrel App Store now uses. Having both stores added made umbrelOS
refuse to install or update it ("This app ID conflicts with another app store").
An installation of the old community app keeps its data and is now updated by
the official store. Installing LaWallet NWC Edge creates a separate, empty
instance.

## Release Automation

LaWallet NWC releases can update this Umbrel package automatically through the
multi-repository GitHub Actions flow documented in
[docs/lawallet-nwc-release-automation.md](docs/lawallet-nwc-release-automation.md).

Each release dispatch also runs `update-official-umbrel-app.yml`, which opens the
version-bump PR for the official store's `lawallet-nwc` app on
`getumbrel/umbrel-apps` (from the fork in `OFFICIAL_UMBREL_APPS_FORK`, default
`agustinkassis/umbrel-apps`). It pins both images by digest, updates the release
notes and copies the `web`/`listener` environment from `lawallet-nwc-edge`, so a
new required variable reaches both stores. Umbrel merges it. It needs the
`OFFICIAL_UMBREL_APPS_TOKEN` secret: a token that can push to the fork and open
pull requests on `getumbrel/umbrel-apps`.
