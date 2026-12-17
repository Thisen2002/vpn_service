# vpn_service

My own secure remote-access software for reaching my Raspberry Pi from anywhere.

## Why

I run experiments on a Raspberry Pi that I can't always reach physically. Instead of relying on third-party remote-access tools, I'm building my own, so I keep full control of my data and how the connection works.

## Goals

- SSH access to the Pi from any network
- File access to the Pi from any network
- Secure link between my devices and the Pi

## How it works (planned)

```
[ Laptop ] ──► [ VPS (relay) ] ◄── [ Raspberry Pi ]
```

The Pi is behind a home network, so it can't be reached directly. A VPS on the public internet acts as the relay: both my laptop and the Pi connect out to the VPS, and traffic passes through it.

## Tech

- **Language:** Rust
- **Relay server:** VPS (InterServer)

## Progress

- [x] Bought the VPS
- [x] Locked down SSH on the VPS (key + password both required)
- [x] Reached my laptop through the VPS with a reverse SSH tunnel (test run before the Pi)
- [x] Reached the Pi through the VPS (reverse tunnel, starts automatically on boot)
- [ ] Build the Rust remote-access software
- [x] SSH access through the relay (with plain SSH tunnels for now)
- [ ] File access through the relay

Step-by-step record of everything done so far: [SETUP_LOG.md](SETUP_LOG.md)

## Author

Thisen Lakdinu: [GitHub](https://github.com/Thisen2002) · [LinkedIn](https://linkedin.com/in/thisenlakdinu)
