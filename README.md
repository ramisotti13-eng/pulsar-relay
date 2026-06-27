# PULSAR Relay

A small UDP relay that lets two PULSAR co-op players connect when their home networks would otherwise block a direct connection.

This is the relay used by PULSAR, the co-op multiplayer mod for Starfield. The source is public so anyone can read it and confirm what it does, and does not do, with the traffic that passes through it.

## What it does

The relay sits between two players and passes their game traffic back and forth. When you and a friend both sit behind home routers, a direct connection often fails because neither side can accept an incoming port. The relay solves that. Both of you send to the relay, and the relay forwards each packet to the other side.

It first tries to help you connect directly. Once it learns both of your public addresses it tells each side about the other, so your two machines can attempt a direct link and drop the relay entirely. If that direct attempt fails, the relay keeps forwarding for you.

The relay only moves traffic. It never loads your save and it never changes your character. Your progress lives in the database, which is a separate service that the relay never talks to about your data.

## Do you need to run one?

Most people do not. The mod already picks a working public relay for you, and the tool chooses the least busy one automatically.

Run your own relay if you want one of these:

* A private relay just for you and your friends.
* A relay you contribute to the public list so other players can use it.

## Requirements

* A machine that other players can reach over the internet. That means a public IP, or a router where you can forward one UDP port to this machine.
* One open UDP port. The default is 7777.
* Either Docker, or the .NET 8 SDK if you want to build it yourself.

## Quick start with Docker

```sh
docker build -t pulsar-relay .
docker run -d --name pulsar-relay --restart unless-stopped -p 7777:7777/udp pulsar-relay
```

To use a different port, set it and publish the same port:

```sh
docker run -d --name pulsar-relay --restart unless-stopped \
  -e PULSAR_RELAY_PORT=8888 -p 8888:8888/udp pulsar-relay
```

## Quick start without Docker

You need the .NET 8 SDK.

```sh
dotnet publish -c Release -o out
PULSAR_RELAY_PORT=7777 ./out/PulsarRelay
```

On Windows, run `out\PulsarRelay.exe` instead.

When it starts you should see a line like `[relay] listening on udp/7777`.

## Configuration

Everything is set through environment variables. None are required for a basic private relay. The defaults are sensible.

| Variable | Default | What it does |
|----------|---------|--------------|
| `PULSAR_RELAY_PORT` | `7777` | UDP port the relay listens on. |
| `PULSAR_STATS_PORT` | `7778` | Local TCP port that serves a read only JSON status page. Keep it private. See Security. |
| `PULSAR_RELAY_MAXBPS` | `4000000` | Per session forwarding cap in bytes per second. `0` removes the cap. Real play stays well under this. |
| `PULSAR_RELAY_SOFT_CAP` | `200` | A comfortable number of concurrent sessions for this machine. Past it the relay reports itself as busy so the tool routes new players elsewhere. `0` disables this hint. |
| `PULSAR_RELAY_BW_BUDGET_MBPS` | `0` | Optional bandwidth budget in Mbit per second that also feeds the busy signal. `0` ignores bandwidth. |

### Optional: list your relay on the public PULSAR list

This is off by default. When you turn it on, your relay registers itself with the official PULSAR database so it shows up in everyone's relay list. It needs an API key that the PULSAR maintainer hands out. Without these variables the relay stays private and works exactly the same for your own group.

| Variable | What it does |
|----------|--------------|
| `PULSAR_RELAY_REGISTER` | Set to `1` to enable registration. Anything else keeps it off. |
| `PULSAR_RELAY_PUBLIC_HOST` | The address players reach you at, for example `relay.example.com:7777`. Required for registration. |
| `PULSAR_RELAY_APIKEY` | The key from the maintainer. Required for registration. |
| `PULSAR_RELAY_NAME` | A friendly name shown in the list. |
| `PULSAR_RELAY_REGION` | A region label, for example `eu` or `us-east`. |
| `PULSAR_STDB_URI` | Database address. Defaults to the local one. |
| `PULSAR_STDB_DB` | Database name. Defaults to `pulsar-lobby`. |

Registration runs on its own and can never take the relay down. If the database is unreachable or the key is wrong, the relay logs it and keeps forwarding traffic as normal.

## How players use your relay

If you registered it on the public list, it appears in the tool's Relays page on its own and players can pick it there.

If you keep it private, give your group the address and port. They set it as their relay in the PULSAR tool and connect as usual.

## Checking that it works

There is a built in self test that runs the full forwarding logic on loopback and confirms a packet crosses in both directions:

```sh
dotnet run -c Release -- --selftest
```

You can also probe a relay that is already running, including one on another machine, to confirm it is reachable and forwarding:

```sh
dotnet run -c Release -- --probe your.relay.address:7777
```

Both print `PASS` on success and exit with code `0`.

## Security

The relay is built to forward traffic and nothing more, and it is written so a single bad packet cannot knock it offline.

* It only forwards UDP datagrams between two paired peers. It does not read or store game data.
* Your character and your save live in a separate database service. The relay never touches them.
* The PULSAR mod encrypts the connection end to end between the two players. The encryption key never passes through the relay. This means the relay operator, and even a tampered relay, only ever sees encrypted bytes. This is the real protection for your data, and it is the reason this source is public: so you can check it yourself.
* Abuse is bounded. Each session has a forwarding rate cap, a single source address cannot fill the table with half finished sessions, there is a hard ceiling on total sessions, unpaired sessions expire quickly, and a live pair is pinned to its endpoints so a leaked session key cannot redirect or hijack it.

One thing to keep private: the status page on `PULSAR_STATS_PORT` (7778 by default) lists live session endpoints and is meant for your own local monitoring. Do not expose that port to the internet. Only the UDP game port needs to be reachable.

## Building from source

`dotnet build` and `docker build` both work out of the box. The repository is self contained.

## License

This project uses the PolyForm Strict License 1.0.0. In plain terms, you may read the source and run the relay for noncommercial purposes, and you may not change it or publish changed versions. The full terms are in [LICENSE.md](LICENSE.md).

Copyright 2026 ramisotti13-eng.

A license cannot physically stop someone from editing code on their own machine. That is what the end to end encryption is for: it protects your data no matter what relay you connect to. The license keeps the official relay one honest, verifiable codebase, and the public source lets anyone confirm it.
