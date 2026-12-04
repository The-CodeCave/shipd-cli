# Prepare Compose

Read only when creating or repairing the deployment model. Use the app's actual
commands, port, data paths and dependency requirements; templates are not evidence.

Keep `compose.yaml` useful locally. Put Shipd-specific settings in
`compose.deploy.yaml` using supported `x-` keys. Shipd remotely merges and validates
them during plan. Plain `ports` does not by itself request a public website.

For a service named `web` that really listens on port 3000, the minimum override is:

```yaml
services:
  web:
    x-public: true
    x-ingress-port: 3000
```

The base Compose must declare that container port through `ports` or `expose`.
`x-ingress-port` selects a declared port; without it HTTP ingress uses the first
declared one. Bind the app to `0.0.0.0`, not only `localhost`. Use the actual
production start command and a real readiness endpoint. Do not invent `/health`
or assume an image includes curl/wget. Build tools belong in the build stage.

Start with a platform URL via `x-public: true` unless the user requests a custom
domain. `x-domains: ["app.example.com"]` requests custom hosts and is independent
of `x-public`; never guess domain ownership or copy an example hostname into the
user's deployment. Plan returns admission requirements. For exact DNS records and the CLI 0.1.6
connection workflow, select the domains reference from the skill routing table.

For persistence, managed PostgreSQL or secret bindings, select the data-and-secrets
reference from the entry point only when the app needs them.

## Raw TCP and the client's address

`x-tcp: [5432]` publishes a declared TCP port as raw TCP; the container then sees
Shipd's proxy as its peer, never the client. To receive the client's address, opt a
port into PROXY protocol v2 (version 2 only; not for `x-udp` or `x-tls-passthrough`):

```yaml
services:
  edge:
    x-tcp:
      - {port: 443, proxy-protocol: 2}
      - 2222
```

Each new connection then starts with a v2 header whose source is the client's
public address and port. Make the server accept that header first, trusting it only
from `10.42.0.0/16` (the cell's pod network; the proxy's own address changes when
the ingress node moves) — for Caddy, the `proxy_protocol` listener wrapper with
`allow 10.42.0.0/16`, ahead of `tls`. A server that does not expect the header fails
every connection, so plan warns when a live port switches. To switch off, deploy the
bare port before removing the server's support. Pods of the same project can forge
the header; treat it as trusted only inside that boundary.

## Raw UDP and media servers

`x-udp: [7882]` publishes a declared `/udp` port. On the shared address its public
number comes from a pool and differs from the container's. A server that tells
clients its own address and port (WebRTC SFUs such as LiveKit, SIP/RTP) needs
`x-inbound-ip: true`, a paid dedicated IP: every `x-tcp`/`x-udp` port is then served
under its own number there. Plan shows the IP and its price. Write that IP into the
server's config (LiveKit: `rtc.node_ip`, `use_external_ip: false`); STUN finds the
outbound address, which differs. Each client keeps one proxy-side source address
while it sends at least every two minutes; the server never sees the client's address.

## Running as a user

Compose `user:` takes numeric ids only: `user: "33:33"` (quoted `"<uid>:<gid>"`), or
`"<uid>"` to keep the image's group. Names such as `www-data` are refused;
`docker compose run --rm --entrypoint id web` prints the ids. A new persistent volume
on Shipd is empty and owned by root, while Docker locally copies the image's ownership
into it, so a non-root `user:` on a service with a persistent volume must name the
group; Shipd then gives that group write access to the volume.

A database or cache image such as `mysql:9` or `redis:8` with a named volume needs no
`user:`: its entrypoint starts as root, takes ownership of the data directory and drops
privileges itself. Not yet proven on a real cell: that `mysql:9` initializes a new volume
holding `lost+found`; check the first deploy's logs.

## Build arguments and target

Shipd supports standard Compose `build.args` for Dockerfile `ARG` values and
`build.target` for the stage of a multi-stage Dockerfile:

```yaml
services:
  nimbus:
    build:
      context: .
      target: runtime
      args:
        APP_MODE: production
        PUBLIC_API_URL: ${PUBLIC_API_URL:-https://api.example.com}
```

Mapping and `KEY=value` list syntax use Compose's normal interpolation and
override merging. Values must come from the submitted project or explicit
Compose defaults; a remote build does not inherit your terminal's environment.
An explicit empty string overrides the Dockerfile default. An argument with no
resolved value is omitted, preserving the Dockerfile default. Changed arguments
produce a different image identity. These are ordinary build configuration;
secret-slot bindings remain runtime-only. `target` names a stage declared as
`FROM <image> AS <name>`; without it the final stage is built. A different
target is a different image identity, and a stage the Dockerfile does not
declare fails the build with BuildKit's own message.

## Stopping

`stop_grace_period` works up to `120s`. `stop_signal` is refused: Shipd sends the
image's `STOPSIGNAL`; set `STOPSIGNAL <sig>` in the Dockerfile.

## Capability checks

The installed version's remote plan is authoritative about supported keys and
Compose fields. Treat unknown-key warnings and unsupported runtime semantics as
unresolved, not successful implementation. Fix the grounded problem or explain
the unsupported requirement; do not silently remove it.

Advanced networking, scaling, schedules and storage settings are unnecessary for
a basic first publish. When requested, consult just that feature in the official
documentation and validate the exact change with plan. Do not add platform orchestration
manifests, assume arbitrary `x-` keys work, or ask customers for platform operator
credentials.
