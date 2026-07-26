# Project context for AI-assisted development

## What this is

A voice desk assistant running on a Raspberry Pi 4. Speech-to-text and
text-to-speech run on-device; only text crosses the network to an LLM backend
(Ollama on a LAN workstation, or the Claude API).

Read `README.md` for architecture, `docs/decisions.md` before proposing any
change that touches hardware or pipeline structure, and `docs/hardware.md`
before anything involving GPIO.

## Hard constraints — do not violate without a new ADR

- **GPIO18, 19, 21 are reserved for I2S audio.** NeoPixel data is on GPIO12.
  See ADR-003.
- **Total current budget is 3A** (official 15W supply). NeoPixel brightness is
  capped at 0.3 for this reason. See ADR-004.
- **Audio must not leave the device.** STT and TTS run locally. Sending raw
  audio to any remote service contradicts the project's core property.
  See ADR-001.
- **The Pi 4 is single-purpose.** Do not suggest co-locating other services on
  it. See ADR-007.

## Conventions

- Python 3.11+, `venv` at the repo root, dependencies pinned in
  `requirements.txt`.
- Config lives in `config/`, secrets in `.env` (gitignored, with
  `.env.example` committed).
- Every phase gets a writeup in `docs/phases/`.
- Every performance change gets a before/after row in `docs/benchmarks.md`.
  Claims about speed without measurements are not accepted.
- Decisions that close off alternatives get an ADR in `docs/decisions.md`.

## Current state

Phase 1 of 7. See the phase table in `README.md`.

## Environment

| Thing | Value |
|---|---|
| Device | Raspberry Pi 4 Model B, 4GB |
| OS | Raspberry Pi OS Lite, 64-bit |
| Hostname | _(set in Phase 1)_ |
| Static IP | _(set in Phase 1)_ |
| Workstation (Ollama) | RTX 4070 Laptop, 8GB VRAM, 64GB RAM |
| Ollama endpoint | _(set in Phase 1)_ |
| Timezone | America/Chicago |
