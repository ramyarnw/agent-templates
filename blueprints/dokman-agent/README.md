# Dokman Agent

Connects [Dokman](https://dokman.dev) to a Dokploy instance that is only
reachable on a private network: Tailscale, Cloudflare Zero Trust, WireGuard, a
home LAN, and so on.

The agent runs next to Dokploy and only makes **outbound** connections. It
listens for requests addressed to it in Dokman's Firebase Realtime Database,
replays them against the local Dokploy API and writes the responses back. It
never opens a port, never stores Dokploy credentials, and only relays
Dokploy's `/api/*` paths.

## How this deployment works

The template runs a single `dokman-agent` container:

- The image is pinned to a signed release by its multi-platform index digest
  (`DOKMAN_AGENT_IMAGE_DIGEST`), and the same digest is passed to the agent.
  Compose refuses to start without it.
- It reaches Dokploy through the host gateway by default
  (`http://host.docker.internal:3000`).
- It keeps its identity in `/data` on the `dokman-agent-data` volume.
- It publishes no port and needs no domain.

## Prerequisites

- A Dokploy instance the container can reach at `DOKPLOY_URL` (by default the
  Dokploy on the same server, port 3000).
- A Dokman account and the Dokman app.
- The approved `sha256:…` index digest from a signed Dokman release for
  `DOKMAN_AGENT_IMAGE_DIGEST`. A Docker Hub tag alone is not approval; do not
  substitute `latest`.

## Deploy

1. Deploy the template in Dokploy. There is no domain to configure.
2. Set `DOKMAN_AGENT_IMAGE_DIGEST` to the approved index digest. It is
   required — the deployment fails without it.
3. If Dokploy is not reachable at `http://host.docker.internal:3000` from the
   container, set `DOKPLOY_URL` to the Tailscale or LAN address, or the public
   URL.
4. Deploy the stack and wait for the agent to register on first boot.

## Pair the agent

1. Open the service logs in Dokploy. On first start the agent registers itself
   and prints a QR code, an Agent ID and a pairing code.
2. In the Dokman app choose **Private network**, then scan the QR code — or
   enter the Agent ID and pairing code manually.
3. Sign in with your Dokploy email and password. Pairing needs both the
   pairing code and valid Dokploy credentials.

To show the QR code and pairing details again later, run inside the container:

```sh
node src/index.js pair
```

For example from Dokploy's terminal, or
`docker exec <container> node src/index.js pair` on the server.

## Environment variables

| Variable | Default | Purpose |
| --- | --- | --- |
| `DOKMAN_AGENT_IMAGE_DIGEST` | Required | Approved `sha256:…` index digest; must match the pinned image. |
| `DOKPLOY_URL` | `http://host.docker.internal:3000` | Where the agent reaches Dokploy. |
| `DOKMAN_API_URL` | `https://app.dokman.dev/api` | Dokman API the agent registers with. |
| `DOKMAN_AGENT_STATE` | `/data/agent.json` | Agent identity file inside the container. |

## Secrets & data

The agent identity is stored in `/data/agent.json` on the `dokman-agent-data`
volume (written with mode `600`). Keep it on the volume: deleting the file or
the volume creates a new agent that must be paired again. The agent stores no
Dokploy credentials — Dokman sends the Dokploy API key with each relayed
request.

## Notes

- The terminal is not available for agent servers yet (it needs a streaming
  connection).
- Responses are capped at 8 MB, and each request adds a little latency
  compared with a public server.
- The digest the agent reports is a release declaration, not runtime
  attestation of the running container.
