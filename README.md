[![Megaphone](https://dghilardi.github.io/megaphone-website/brand/v1/readme.png)](https://dghilardi.github.io/megaphone-website/)

# Megaphone

[![Test Status](https://github.com/dghilardi/megaphone/workflows/Tests/badge.svg?event=push)](https://github.com/dghilardi/megaphone/actions)
[![Crate](https://img.shields.io/crates/v/megaphone-broker.svg)](https://crates.io/crates/megaphone-broker)
[![Docker](https://img.shields.io/docker/v/dghila/megaphone?sort=semver)](https://hub.docker.com/r/dghila/megaphone)
[![License: AGPL-3.0-only](https://img.shields.io/badge/license-AGPL--3.0--only-blue.svg)](https://github.com/dghilardi/megaphone/blob/main/LICENSE)

Megaphone is a self-hosted HTTP broker that streams backend events to clients over short-lived channels. Your backend creates a channel and writes events with HTTP `POST`. Clients read them as newline-delimited JSON (NDJSON) over HTTP long polling.

[Website](https://dghilardi.github.io/megaphone-website/) · [Quick Start](https://dghilardi.github.io/megaphone-website/docs/#quickstart) · [HTTP API](https://dghilardi.github.io/megaphone-website/docs/#api-endpoints) · [Crates.io](https://crates.io/crates/megaphone-broker) · [Docker Hub](https://hub.docker.com/r/dghila/megaphone) · [Issues](https://github.com/dghilardi/megaphone/issues)

## Quick start

For this example, install Docker, curl and jq. Start the broker in one terminal. See [installation](https://dghilardi.github.io/megaphone-website/docs/#installation) for the Cargo alternative.

```sh
docker run --rm -p 127.0.0.1:3000:3000 \
  -e MEGAPHONE_AGENT=main \
  -e MEGAPHONE_AGENT_WARMUP_SECS=0 \
  -e MEGAPHONE_ALLOW_CONSUMER_WRITE=false \
  dghila/megaphone:0.11.5
```

In a second terminal, create a channel, write a job `progress` event to its producer address, and read it from its consumer address:

```sh
CHANNEL=$(curl -fsS -X POST http://127.0.0.1:3000/create)
PRODUCER=$(printf '%s' "$CHANNEL" | jq -r .producerAddress)
CONSUMER=$(printf '%s' "$CHANNEL" | jq -r .consumerAddress)

curl -fsS -X POST "http://127.0.0.1:3000/write/$PRODUCER/progress" \
  -H 'Content-Type: application/json' \
  -d '{"percent":42}'

curl -fsSN "http://127.0.0.1:3000/read/$CONSUMER"
```

The poll closes after 20 seconds. You should immediately see a line containing `"sid":"progress"` and `"body":{"percent":42}`.

Follow the [Quick Start guide](https://dghilardi.github.io/megaphone-website/docs/#quickstart) for client SDK examples and the full [integration pattern](https://dghilardi.github.io/megaphone-website/docs/#integration).

## Limitations and design model

- **Single active reader per channel**: give each independent reader its own channel. A single channel can carry multiple logical streams (such as `progress` and `status`).
- **In-memory buffering, no replay**: Megaphone buffers recent events in memory until read and does not persist history. Keep durable job or application state on your backend. If a channel expires, fetch the current state from your backend and open a new channel.
- **Keep producer addresses on the backend**: only hand out `consumerAddress` to authorized clients, and keep `MEGAPHONE_ALLOW_CONSUMER_WRITE=false` in new deployments.
- **Reverse proxies**: disable response buffering on `/read/` so events flush immediately.

## Ecosystem

| Component | Package / Image | Purpose | License |
| --- | --- | --- | --- |
| [megaphone](https://github.com/dghilardi/megaphone) | [`megaphone-broker`](https://crates.io/crates/megaphone-broker) · [`dghila/megaphone`](https://hub.docker.com/r/dghila/megaphone) | Self-hosted HTTP broker (this repository) | AGPL-3.0-only |
| [megaphone-client](https://github.com/dghilardi/megaphone-client) | [`megaphone`](https://crates.io/crates/megaphone) | Async Rust client and shared protocol DTOs | MIT |
| [megaphone-js](https://github.com/dghilardi/megaphone-js) | [`megaphone-client`](https://www.npmjs.com/package/megaphone-client) | JavaScript and TypeScript client with RxJS | MIT |
| [megaphone-operator](https://github.com/dghilardi/megaphone-operator) | [`megaphone-operator`](https://crates.io/crates/megaphone-operator) · [`dghila/megaphone-operator`](https://hub.docker.com/r/dghila/megaphone-operator) | Experimental Kubernetes operator for broker clusters | MIT |
| [megaphone-demo](https://github.com/dghilardi/megaphone-demo) | — | Multi-user chat example with React, Deno, and Nginx | MIT |
| [megaphone-website](https://github.com/dghilardi/megaphone-website) | — | Website, HTTP API reference, and integration guides | — |

## Documentation

- [Channels](https://dghilardi.github.io/megaphone-website/docs/#channels): addresses, buffering, and expiry
- [HTTP API](https://dghilardi.github.io/megaphone-website/docs/#api-endpoints): endpoints and payload formats
- [Architecture](https://dghilardi.github.io/megaphone-website/docs/#architecture): routing, Kubernetes, and production deployment
- [Integration pattern](https://dghilardi.github.io/megaphone-website/docs/#integration): backend handshake and reconnection

## License

Licensed under [AGPL-3.0-only](https://github.com/dghilardi/megaphone/blob/main/LICENSE).
