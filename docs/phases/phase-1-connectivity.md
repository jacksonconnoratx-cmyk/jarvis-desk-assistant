# Phase 1 — Headless bring-up and LAN connectivity

**Goal:** The Pi boots headless, is reachable over SSH at a stable address,
and can reach Ollama on the workstation over the LAN.

**Hardware involved:** Pi 4, heatsinks, 32GB A2 microSD, 15W USB-C supply,
Ethernet cable. No soldering, no peripherals.

**Exit criteria:** A `curl` from the Pi to the workstation's Ollama endpoint
returns a generated response.

---

## Steps

- [ ] Apply heatsinks to the Pi 4 (CPU, RAM, USB controller)
- [ ] Flash Raspberry Pi OS Lite 64-bit with SSH and user preconfigured
- [ ] First boot, confirm SSH from the workstation
- [ ] Set hostname
- [ ] Reserve a static IP (DHCP reservation on the router)
- [ ] Set timezone to America/Chicago
- [ ] `apt update && apt full-upgrade`
- [ ] Install Python 3.11 venv tooling
- [ ] Configure Ollama on the workstation to listen on the LAN
- [ ] Confirm firewall allows inbound 11434 from the Pi
- [ ] `curl` test from Pi → Ollama, get a response
- [ ] Record baseline: idle temp, LAN round-trip time

## Environment recorded

| Thing | Value |
|---|---|
| Pi hostname | |
| Pi IP | |
| Workstation IP | |
| Ollama model pulled | |
| Idle temp | |

## Problems hit

_Log anything that didn't work the first time and how it was resolved.
This is the most useful section of the document six months from now._

## Result

_What works at the end of this phase._
