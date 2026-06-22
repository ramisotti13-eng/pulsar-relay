# pulsar-relay - PULSAR NAT Relay (standalone)

The **NAT-fallback relay** for PULSAR co-op. P2P hole-punching is primary; the relay
only forwards game traffic for sessions whose direct connection fails (symmetric NAT),
and self-registers into the official DB so the tool's server browser can list it with
**live load** and **auto-pick the least-busy** relay.

The relay is **raw UDP** (ENet) - no TLS, no Caddy, no web layer. It connects *out* to
the DB over `wss://` for registration/heartbeat only.

```
src/        the relay (Program.cs + Relay.csproj) + module_bindings/ (STDB client stubs)
deploy/     docker-compose (relay only) + .env.example
```

## Run it on its OWN box (not the DB box)
The relay is the DDoS-exposed, bandwidth-heavy component; the DB holds everyone's
characters. Keep them on **separate** boxes. A small VPS (2 vCPU / a few GB / ~1 Gbit
up) is plenty - the relay is single-threaded and I/O-bound, not CPU/RAM hungry.

## Requirements
- A VPS (Debian/Ubuntu), Docker + the compose plugin.
- One **UDP** port reachable from the internet (default 7777) - open it in the
  firewall / security group.

## Deploy
```bash
git clone <this-repo> pulsar-relay && cd pulsar-relay/deploy
cp .env.example .env
# edit .env: PULSAR_RELAY_PUBLIC_HOST=<public-ip>:7777, PULSAR_STDB_URI, an API key, name/region
docker compose up -d
docker compose logs -f relay      # expect "listening on udp/7777" + "RegisterRelay sent"
```
Open the UDP port:
```bash
ufw allow 7777/udp        # or your cloud security group
```

## Verify it registered
The relay appears in the tool's **Servers** page within ~15 s (the heartbeat interval).
You can also query the DB directly:
```bash
curl -s -X POST https://46.232.248.248.sslip.io/v1/database/pulsar-lobby/sql \
  -H 'Content-Type: text/plain' --data 'SELECT * FROM relay'
```
The row carries live load (`sessions`, `soft_cap`, `load_pct`, `accepting`).

## ⚠ Verified badge (important)
By default the tool shows ONLY **verified** relays (community/unverified are hidden
unless the user opts in). A relay is verified only if its `PULSAR_RELAY_APIKEY` is
listed in **`OFFICIAL_RELAY_KEYS`** in the DB module (`pulsar-db` → `Lib.cs`) and the
DB has been republished. So for your own relay to be visible by default:
1. Pick a long random key, set it as `PULSAR_RELAY_APIKEY` here.
2. Add the SAME key to `OFFICIAL_RELAY_KEYS` in `pulsar-db`'s `Lib.cs`, republish.

Without that, the relay still works but shows as community/unverified.

## Updating the bindings (after a DB schema change)
`src/module_bindings/` is a copy of the main repo's
`PULSAR/lobby/companion/module_bindings`. After any schema change (new tables/fields/
reducer signatures), re-copy it and rebuild:
```bash
cp -r <main-repo>/lobby/companion/module_bindings/* src/module_bindings/
docker compose build --no-cache relay && docker compose up -d
```

## Scaling (later, not for Alpha)
The forward loop is single-threaded → it uses one core. To use more cores, run one
relay **process per core** (Docker `cpuset`), each with a unique `PULSAR_RELAY_PORT` +
`PULSAR_STATS_PORT` + its own `PULSAR_RELAY_PUBLIC_HOST` (→ separate master-list rows).
Do NOT multithread / SO_REUSEPORT (a session's two endpoints would land on different
workers). For Alpha one instance is plenty.

## Notes
- Pinned to the SpacetimeDB 2.5 client SDK to match the DB module. Don't bump blindly.
- `PULSAR_RELAY_REGISTER=0` runs a private/LAN relay that does not self-register.
