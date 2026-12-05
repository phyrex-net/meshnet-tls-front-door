# Meshnet TLS Front Door

An OpenClaw skill for putting HTTPS in front of a loopback-only service and reaching it over
**NordVPN Meshnet** — the case almost every guide skips in favour of Tailscale.

The skill covers the whole path: a local CA, server certs whose SANs include both `<host>.nord` and the
`100.x` address, a TLS proxy that forwards to `127.0.0.1`, cert distribution for phones, and a
verification that proves the handshake rather than the port.

It also opens with a **first-run decision** about the bind address — mesh-only versus `0.0.0.0` with the
boundary elsewhere — because on a private, non-shared subnet those are two defensible answers, not a
right one and a wrong one.

## Install

```bash
clawhub install @UID-2/meshnet-tls-front-door
```

Or copy `SKILL.md` into your skills directory.

## What it does not do

It does not proxy HTTP semantics, terminate for multiple upstreams, or manage certificate renewal for
you. It is one hop, one cert, one service — which is usually all a home lab or a small fleet needs.

## Licence

MIT.
