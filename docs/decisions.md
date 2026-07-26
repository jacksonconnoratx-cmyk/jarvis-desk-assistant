# Architecture Decision Records

Each entry: what was decided, why, what was rejected, and what it costs.
Newest at the bottom. Entries are not edited after the fact — if a decision
is reversed, a new entry supersedes it.

---

## ADR-001 — Speech processing runs on-device; only text crosses the network
**Date:** 2026-07 · **Status:** Accepted

**Context.** A voice assistant needs speech-to-text and text-to-speech
somewhere. The obvious cheap option is to stream raw audio from the Pi to a
more powerful machine and do everything there.

**Decision.** Run OpenWakeWord, faster-whisper (STT), and Piper (TTS) locally
on the Pi 4. Send only transcribed text to the LLM backend.

**Why.**
- Audio never leaves the device — the privacy property is structural, not a
  policy promise.
- Text payloads are orders of magnitude smaller than audio streams; no jitter
  buffering, codec negotiation, or partial-stream handling.
- Network interruption degrades gracefully (STT/TTS still work) rather than
  killing the whole pipeline.

**Rejected.** Streaming audio to the workstation. Simpler on the Pi, but
pushes all the interesting engineering off-device and makes the project a
network plumbing exercise.

**Cost.** The Pi 4's CPU must carry the entire speech pipeline. This is the
project's primary technical risk and is characterized in `benchmarks.md`.
Fallback path if it proves too slow: smaller Whisper model → offload STT to
the workstation → full audio-relay design as the floor.

---

## ADR-002 — ReSpeaker XVF3800 USB array over the ReSpeaker 4-Mic HAT
**Date:** 2026-07 · **Status:** Accepted

**Context.** The original plan specified the Seeed ReSpeaker 4-Mic Array HAT,
which mounts on the GPIO header.

**Decision.** Use the ReSpeaker XVF3800 **USB** Mic Array instead.

**Why.** The 4-Mic HAT is discontinued and its kernel drivers are
unmaintained — a routine `apt upgrade` breaks audio support, and recovery
requires pulling driver code from third-party forks with no guarantee of
future compatibility. The XVF3800 enumerates as a USB Audio Class device: no
kernel modules, no custom drivers, no maintenance surface.

**Rejected.** The HAT (abandonware); a generic USB desk mic (no far-field
capability or beamforming).

**Cost.** Occupies a USB port rather than sitting flush on the GPIO header;
slightly larger physical footprint. Also see ADR-005 — the USB array's echo
cancellation expects playback routed through its own output, which this
design does not do.

---

## ADR-003 — NeoPixel data line on GPIO12, not the default GPIO18
**Date:** 2026-07 · **Status:** Accepted

**Context.** The `rpi_ws281x` library defaults to GPIO18 for PWM-driven
NeoPixel output. The MAX98357A I2S amplifier requires GPIO18 for its bit
clock (PCM_CLK).

**Decision.** Drive the NeoPixel ring from **GPIO12**, the alternate PWM0 pin,
passed explicitly in code (`board.D12` / `--gpio 12`).

**Why.** Direct resource conflict — both peripherals want the same pin, and
audio output is non-negotiable. GPIO12 maps to the same PWM0 channel, so the
library's PWM driving method still works.

**Cost.** Requires `dtparam=audio=off` in `config.txt` (already required, as
audio output is I2S rather than the onboard analog jack). NeoPixel PWM driving
requires root privileges.

---

## ADR-004 — NeoPixel brightness capped at ~30% in software
**Date:** 2026-07 · **Status:** Accepted

**Context.** Power budget against the official 15W (5V/3A) supply:

| Load | Worst case |
|---|---|
| Pi 4 under STT/TTS load | ~1.2–1.4 A |
| XVF3800 (USB) | ~0.3 A |
| MAX98357A + speaker at peak | ~0.6 A (brief) |
| NeoPixel ×16, full white, full brightness | ~0.96 A |
| TFT display | ~0.05 A |

Simultaneous worst case exceeds the 3A budget.

**Decision.** Cap ring brightness at ~0.3 in software.

**Why.** Drops ring draw to ~0.3A, bringing total worst case comfortably
inside budget. An ambient status indicator has no functional need for full
white at full brightness.

**Rejected.** A second power supply or a powered USB hub — added cost and
cabling for no benefit at this scale.

**Cost.** None practically. Brightness is a software constant; if the design
later needs more light, the constraint is documented and can be revisited
alongside a PSU change.

---

## ADR-005 — TTS routed through the I2S amplifier, accepting loss of hardware AEC
**Date:** 2026-07 · **Status:** Accepted

**Context.** The XVF3800's acoustic echo cancellation works by comparing
captured audio against a reference of what's being played — which requires
playback to be routed through the array's own output. This design plays TTS
through a separate MAX98357A I2S amplifier, so the array has no reference
signal.

**Decision.** Keep the I2S amp path. Mitigate in software by pausing
wake-word detection and mic capture while Piper is speaking.

**Why.** The I2S path gives better audio quality and independent control over
the output stage. Barge-in (interrupting the assistant mid-reply) is a
convenience feature, not a core requirement, and the pause-while-speaking
pattern is standard.

**Cost.** No reliable barge-in. If it later proves important, the alternative
is routing TTS out the XVF3800's 3.5mm jack into a small analog amp
(e.g. PAM8302) and dropping the MAX98357A.

---

## ADR-006 — Ollama runs on the workstation, not the Pi
**Date:** 2026-07 · **Status:** Accepted

**Decision.** LLM inference stays on the workstation (RTX 4070, 8GB VRAM),
reached over LAN. The Pi sets `OLLAMA_HOST` to the workstation's LAN IP; the
workstation serves with `OLLAMA_HOST=0.0.0.0`.

**Why.** A Pi 4 cannot run a useful-sized LLM at conversational latency. The
GPU already exists and is idle most of the time.

**Cost.** The assistant requires the workstation to be powered on for local
queries. Claude API routing covers the gap when it isn't.

---

## ADR-007 — Pi 4 is single-purpose
**Date:** 2026-07 · **Status:** Accepted

**Decision.** The Pi 4 runs the assistant and nothing else. Experimentation,
Docker, and side projects go on a separate Pi 5.

**Why.** The assistant has a real-time responsiveness requirement and a
physical presence — a runaway side project competing for CPU or crashing the
board takes down something expected to work on demand.

**Cost.** No consolidation savings. Accepted deliberately.

---

## ADR-008 — Enclosure deferred to Phase 7
**Date:** 2026-07 · **Status:** Accepted

**Decision.** Do not buy or design an enclosure until the electronics are
assembled and working.

**Why.** Final dimensions depend on actual component layout, wire routing,
and slack — none of which are known before the build is functional. Buying
early means guessing at measurements.

**Cost.** The device sits open on the desk through Phases 1–6.

---

## ADR-009 — Dual wake-word routing with a hard API spend cap
**Date:** 2026-07 · **Status:** Proposed (implement in Phase 5)

**Decision.** Two wake phrases select the backend: one routes to local Ollama,
one routes to the Claude API. A hard monthly spending cap is configured in the
Anthropic console before any API integration is written.

**Why.** Local inference is free but limited; the API is capable but metered.
Explicit user-selected routing is more predictable than heuristic
classification, and the cap makes runaway cost structurally impossible rather
than a thing to remember.

**Open question.** Whether to add heuristic fallback routing later (e.g.
escalate to the API when the local model's response fails a confidence check).
Deferred until there's usage data.

---

## ADR-010 — Raspberry Pi OS Lite 64-bit, no desktop environment
**Date:** 2026-07 · **Status:** Accepted

**Context.** ADR-001 puts the entire speech pipeline on the Pi 4's CPU.
Whisper transcription is the heaviest workload on the device, and Phase 2
onward depends on measuring its latency precisely.

**Decision.** Raspberry Pi OS **Lite**, 64-bit. Headless, console only.

**Why.**
- A desktop environment runs a display server, window manager, and assorted
  background services continuously. RAM is not the constraint on a 4GB board —
  CPU contention is. Background processes waking during transcription
  introduce variance into exactly the measurements this project exists to
  produce.
- The round TFT display (Phase 7) is driven over SPI from Python as a device,
  not used as a monitor. It does not require a display server. The one thing
  that might have argued for a GUI does not.
- 64-bit is required for current builds of the ML tooling in use.

**Rejected.** Pi OS with Desktop — a graphical fallback for debugging, at the
cost of persistent background load and measurement noise.

**Cost.** No GUI safety net. Debugging happens over SSH or on a text console
via HDMI. Acceptable: a separate Pi 5 exists for anything wanting a graphical
Linux environment.

---

## ADR-011 — Benchmark on Ethernet, deploy on Wi-Fi, measure the delta
**Date:** 2026-07 · **Status:** Accepted

**Context.** The Pi reaches the LLM backend over the network. Wi-Fi is more
convenient for a desk device; Ethernet is more consistent. The project's
central deliverable is latency characterization.

**Decision.** Run benchmark passes over wired Ethernet. Operate day-to-day
over Wi-Fi. Measure and record the difference as a first-class result rather
than treating it as noise.

**Why.** Wi-Fi's cost is not primarily average latency — it is *variance*.
Jitter and retransmits produce outliers that are indistinguishable from
pipeline hiccups, which makes p95 numbers unattributable. Wired measurement
isolates the speech pipeline; the Wi-Fi delta is then a known, measured
quantity rather than a confound.

**Rejected.** Wi-Fi throughout (cheaper, but contaminates every measurement).
Ethernet throughout (constrains physical placement of a device meant to sit on
a desk).

**Cost.** Benchmark runs require moving the Pi to a wired connection, or
running a cable to it. Accepted — benchmarking is periodic, not continuous.

---

## ADR-012 — DHCP reservation plus Tailscale membership
**Date:** 2026-07 · **Status:** Accepted

**Context.** The Pi must reach the Ollama workstation, and (from Phase 6) the
dashboard server on a separate Pi 5. The workstation is a laptop and does not
stay on the home network.

**Decision.** Reserve a fixed local address for the Pi via router DHCP
reservation, **and** enroll the Pi in the existing tailnet alongside the
laptop, phone, and dashboard Pi 5.

**Why.**
- **DHCP reservation over a Pi-side static IP:** configuration lives in one
  place regardless of which interface is active (ADR-011 means both Ethernet
  and Wi-Fi are in use), and there is no risk of asserting an address inside
  the router's dynamic pool.
- **Tailscale:** the Ollama backend is a laptop that leaves the house. On
  plain LAN the assistant stops working when it does. Tailscale also makes
  Phase 6 straightforward — two tailnet devices resolve each other by name
  without depending on local addressing.
- **Both, not either:** Tailscale requires internet connectivity to
  authenticate at boot. The DHCP reservation is the fallback path when it does
  not come up.

**Rejected.** Static IP on the Pi (per-interface configuration, pool conflict
risk). Tailscale alone (no local fallback). LAN alone (breaks when the laptop
leaves).

**Cost.** Tailscale adds WireGuard encapsulation overhead to the LLM round
trip. Expected to be small — Tailscale establishes direct peer-to-peer
connections where possible — but non-zero. Per ADR-011's discipline, the
LAN path is used for baseline benchmarks and the Tailscale path is measured
as a comparison rather than assumed equivalent.
