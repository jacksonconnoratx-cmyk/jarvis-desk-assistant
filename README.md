# Jarvis — Voice Desk Assistant on Raspberry Pi 4

A self-hosted, privacy-preserving voice assistant. Speech-to-text and
text-to-speech run **on-device** on a Raspberry Pi 4; only text crosses the
network to an LLM backend. No cloud speech services, no always-on audio
leaving the device.

**Status:** Phase 1 of 7 — see [Build Phases](#build-phases).

---

## Why this design

Most DIY voice assistants stream raw audio to a server and let the server do
everything. This one deliberately doesn't:

- **Audio never leaves the device.** Wake-word detection, transcription, and
  speech synthesis all run locally on the Pi's CPU. Only the transcribed text
  is sent to an LLM.
- **Smaller network payloads, fewer failure modes.** Text over HTTP instead of
  a continuous audio stream — no jitter buffers, no codec negotiation, no
  streaming edge cases to debug.
- **The LLM backend is swappable.** Local queries route to Ollama running on a
  workstation over LAN; complex queries route to the Claude API. Same
  interface, different backend.

The tradeoff: the Pi 4's quad-core Cortex-A72 has to carry the whole speech
pipeline. Whether it can — and what it costs in latency — is the central
engineering question of this project, and is measured in
[`docs/benchmarks.md`](docs/benchmarks.md).

## Architecture

```
                    ┌──────────────────────────────────┐
                    │  Raspberry Pi 4 (4GB)            │
   voice ──────────>│                                  │
   (XVF3800 USB     │  OpenWakeWord ──> faster-whisper │
    mic array)      │        │               │         │
                    │        │               v         │
                    │        │        FastAPI router   │
                    │        │          │        │     │
                    │        │          │        │     │
                    │      Piper <──────┘        │     │
                    │        │                   │     │
                    └────────┼───────────────────┼─────┘
                             │                   │
                    I2S ─────v                   │ LAN / HTTPS
              (MAX98357A amp)                    │
                      │              ┌───────────┴────────────┐
                   speaker           │                        │
                                     v                        v
                          Ollama (workstation,        Claude API
                            RTX 4070, LAN)          (routed queries)
```

## Hardware

Full pin map, power budget, and wiring notes:
[`docs/hardware.md`](docs/hardware.md)

| Component | Part | Role |
|---|---|---|
| Compute | Raspberry Pi 4 Model B, 4GB | Everything on-device |
| Mic | ReSpeaker XVF3800 USB Mic Array | Far-field capture, beamforming, noise suppression |
| Audio out | Adafruit MAX98357A I2S amp + 3W 4Ω enclosed speaker | TTS playback |
| Status (ambient) | Adafruit NeoPixel Ring, 16 LED | State indication at a glance |
| Status (detail) | Adafruit 1.28" round TFT, GC9A01A | Text / detailed state |
| Input | 16mm illuminated momentary pushbutton | Manual trigger, mute |

## Software stack

| Layer | Tool | Runs on |
|---|---|---|
| Wake word | OpenWakeWord | Pi |
| STT | faster-whisper | Pi |
| TTS | Piper | Pi |
| Orchestration | FastAPI | Pi |
| LLM (local) | Ollama | Workstation, over LAN |
| LLM (routed) | Claude API | Cloud |

## Build phases

| Phase | Milestone | Status |
|---|---|---|
| 0 | Repo, documentation, decision log | ✅ |
| 1 | Headless Pi bring-up, LAN connectivity to Ollama | ⬜ |
| 2 | Voice → text, STT latency characterized | ⬜ |
| 3 | Full voice loop (manual trigger), end-to-end latency characterized | ⬜ |
| 4 | Wake word, button, LED state machine | ⬜ |
| 5 | FastAPI orchestration, dual-backend routing | ⬜ |
| 6 | Personal context injection (calendar, tasks) | ⬜ |
| 7 | Display, enclosure, daily use | ⬜ |

Per-phase writeups live in [`docs/phases/`](docs/phases/).

## Results

_Populated as phases complete. See [`docs/benchmarks.md`](docs/benchmarks.md)
for the full latency breakdown._

| Metric | Baseline | Current |
|---|---|---|
| Wake word → capture start | — | — |
| STT (10s utterance) | — | — |
| LLM round trip (local) | — | — |
| TTS synthesis | — | — |
| **End-to-end** | — | — |

## Roadmap (V2)

The V1 build establishes baselines. V2 replaces commodity components with
custom hardware, targeted at the bottlenecks V1 measures:

- Custom microphone array PCB
- FPGA-based beamforming in RTL
- TinyML wake-word core
- Custom display driver

## Repository layout

```
├── README.md
├── CLAUDE.md              # context for AI-assisted development
├── docs/
│   ├── decisions.md       # architecture decision records
│   ├── hardware.md        # pin map, power budget, wiring
│   ├── benchmarks.md      # latency measurements
│   └── phases/            # per-phase build logs
├── src/                   # application code
├── config/                # device config, systemd units
└── scripts/               # setup and benchmark utilities
```
