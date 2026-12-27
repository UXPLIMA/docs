---
title: A network
order: 413
description: Velocity and every server behind it as one door, signed claims, routing, Redis and the proxy's own waiting world.
icon: network
---

On a network, uxmAuth runs on the Velocity proxy and on every Paper server behind it. The proxy runs the premium check,
knows who has logged in and tells each server so with a claim it signs. A server takes a claim only with the right
signature, so a player who reaches it some other way is asked for the password as usual.

## Setting it up

The proxy and its servers use Velocity's modern forwarding: `player-info-forwarding-mode = "modern"` in `velocity.toml`,
and `proxies.velocity` with the same secret in every server's `config/paper-global.yml`.

1. Put the Velocity jar on the proxy and the Paper jar on every server.
2. Point `storage.jdbc-url` of the proxy and every server at one MySQL, MariaDB or PostgreSQL database.
3. Restart the proxy and every server.

There is nothing else to fill in. `/uxmauth doctor` on a server shows whether the network is on and what the proxy
calls that server. When a server asks for the password again after a login at the proxy, `/uxmauth doctor` and the
console of that server name the setting to change.

The proxy reads the same `config.conf`, `ownership.conf` and `network.conf`, so the files can be copied to every
machine. It uses `language`, `storage`, `premium`, `ownership` and `network`; when players wait in its own world also
`names`, `passwords`, `hashing`, `lane` and `timeouts`, and the words of `/login` and `/register` from `commands.conf`.

ViaVersion may sit on the proxy or on the servers. The proxy tells each server which players have a client older than
1.21.6, and those wait frozen and type `/register` or `/login` instead of reading the dialog. Update the proxy jar and
the Paper jars together: a server still on 0.0.2 refuses those players when the proxy is newer.

### Only on the proxy

With `wait-in = limbo` the proxy alone can guard a network, and no server behind it needs the Paper jar. It asks for
`/register` and `/login` and nothing more. The other commands, such as `/2fa`, `/email`, `/changepassword` and
`/uxmauth`, the menus, `screens.conf` and the `uxmauth.*` permissions belong to the Paper jar, so put it on the
servers to have them.

### By hand

| Key | Empty or `auto` | Written |
|---|---|---|
| `enabled` | A server joins behind modern forwarding, or once a secret is written | `true` always joins, `false` never does |
| `secret` | Made on each side from Velocity's forwarding secret, which has to be 12 characters or longer | Used as it is, 32 characters or longer; the same on the proxy and every server |
| `server-name` | The name the proxy calls this server by | The server refuses a claim written for another name; `effects.servers` needs it |

This is how it works from 0.0.4 on. Up to 0.0.3 every server needs all three written.

Without modern forwarding the proxy makes a secret on its first start and writes it to `network-secret.txt` in its data
folder. Copy it into `network.secret` on every server. A proxy that already has that file keeps using it, so its servers
need it too.

Whoever has the secret can log anybody in, and so can whoever has the forwarding secret while `secret` is empty: keep
both private. The secret also seals the authenticator app secrets of the players. After a change of the one in use,
players with the app have to be reset with `/uxmauth disable2fa`.

## Routing, on the proxy

| Key | Default | Meaning |
|---|---|---|
| `auth-servers` | `[]` | Where a player waits until logged in; empty, they wait at the dialog on whichever server they join and stay there |
| `lobbies` | `[]` | Where a player goes from an auth server once logged in, and where a player logged in by Mojang goes first |
| `balance` | `least-players` | `least-players`, `random` or `first` |
| `after-login` | `lobby` | `lobby`, `last-server` (the server they last left, or a lobby) or `by-domain` |
| `by-domain` | `[]` | `{ host = "eu.example.org", server = lobby-eu }` entries, read in order; a star stands for one part of a name |
| `allowed-commands` | `[]` | Proxy commands a player may run before logging in, such as `glist`. Every other proxy command, and every move to another server, waits |
| `claim-seconds` | `30` | How long a signed claim stays good; a fresh one is written before each connection |

## Redis

Redis carries what every proxy and server must hear at once, such as an account whose sessions ended after a password
change. Every member writes the same `network.redis.uri` (`redis://:password@host:6379/0`) and `channel` (`uxmauth`).
With an empty `uri` the proxy alone holds the logins and each server reads the database.

## The proxy's waiting world

`network.wait-in` on the proxy:

| Value | The player waits |
|---|---|
| `server` (default) | At the dialog or frozen world of the server they join, so every server behind the proxy must run uxmAuth |
| `limbo` | In a world built inside the proxy that no server sees, typing `/login` or `/register`. Needs LimboAPI 1.1 or newer |

LimboAPI 1.2.0 does not start on Velocity 4.4; take the
[development build](https://github.com/Elytrium/LimboAPI/releases/tag/dev-build) there until the next release. `wait-in` is
read at the start, so restart the proxy after changing it.

With ViaVersion on the proxy, set `compatibility-mode: true` in `plugins/limboapi/config.yml`. Without it a player stays in
the waiting world after logging in.

`limbo-file` (`limbo.schem`) names a schematic in the data folder the world is built from; without it the player stands
on a small platform at `limbo-spawn` (`[0.5, 100, 0.5]`). A proxy asked for its own world that cannot build it refuses
every login and says why: a server without uxmAuth would let a waiting player straight in. With the proxy's world, a
player who has not logged in reaches no server.

From 0.0.4 on, `hold.movement` in the proxy's `config.conf` keeps the player on `limbo-spawn`. The other `hold`
switches work on the servers only.

## Across the network

Alerts reach staff with `uxmauth.admin.alerts` on every server. `/uxmauth forcelogin` and the other staff commands act on
the account wherever its player waits. A ban made at the proxy is not sent to Discord; one made on a server is. The
`[console]` and `[player]` lines of `registered` and `logged-in` run once per login on the proxy.

Related: [network.conf](../config/network-conf.md), [Database](../database/overview.md)
