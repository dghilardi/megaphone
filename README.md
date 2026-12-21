# Megaphone 📣
[![Test Status](https://github.com/dghilardi/megaphone/workflows/Tests/badge.svg?event=push)](https://github.com/dghilardi/megaphone/actions)
[![Crate](https://img.shields.io/crates/v/megaphone-broker.svg)](https://crates.io/crates/megaphone-broker)
[![API](https://docs.rs/megaphone-broker/badge.svg)](https://docs.rs/megaphone-broker)

Megaphone is a broker that streams server events to clients over HTTP long polling.
Your backend creates a channel and writes events to it. The client reads them from a single endpoint.

**[Documentation](https://dghilardi.github.io/megaphone-website/docs/)**

## Quick start

```sh
docker run --rm -p 127.0.0.1:3000:3000 \
  -e MEGAPHONE_AGENT=main \
  -e MEGAPHONE_AGENT_WARMUP_SECS=0 \
  dghila/megaphone:0.11.4
```

Then follow the [Quick Start](https://dghilardi.github.io/megaphone-website/docs/#quickstart) to create a channel, write an event and read it.

## Learn more

- [Channels](https://dghilardi.github.io/megaphone-website/docs/#channels): addresses, buffering and expiry
- [HTTP API](https://dghilardi.github.io/megaphone-website/docs/#api-endpoints)
- [Architecture](https://dghilardi.github.io/megaphone-website/docs/#architecture): routing, Kubernetes and production deployment
- [Integration pattern](https://dghilardi.github.io/megaphone-website/docs/#integration)

## Ecosystem

- [megaphone-client](https://github.com/dghilardi/megaphone-client): Rust client
- [megaphone-js](https://github.com/dghilardi/megaphone-js): JavaScript and TypeScript client
- [megaphone-operator](https://github.com/dghilardi/megaphone-operator): Kubernetes operator
- [megaphone-demo](https://github.com/dghilardi/megaphone-demo): chat demo
- [megaphone-website](https://github.com/dghilardi/megaphone-website): website and documentation
