# Build 2 — "Jarvis" Desk Assistant (Raspberry Pi 4)
**Hardware Implementation Doc · v1 · 2026-07-15**

Role: voice desk assistant per the Fable build plan
(`desk_assistant_parts_and_build_plan.docx`): OpenWakeWord + faster-whisper
(STT) + Piper (TTS) run **on the Pi**; only text goes over the LAN to Ollama
on the laptop (RTX 4070) or to the Claude API. Single-purpose box — the Pi 5
is the tinkering machine.

---

## 1. Parts (final)

| # | Part | Price | Link |
|---|------|-------|------|
| 1 | Raspberry Pi 4 Model B, 4GB — board only | $100.00 | https://www.canakit.com/raspberry-pi-4-4gb.html |
| 2 | **ReSpeaker XVF3800 USB Mic Array** (USB version, **without** XIAO ESP32S3) | ~$40–60 (verify at checkout) | https://www.amazon.com/ReSpeaker-Microphone-Cancellation-Far-Field-Assistants/dp/B0FKGFXQQ5 |
| 3 | Adafruit MAX98357A I2S 3W amp breakout | $5.95 | https://www.adafruit.com/product/3006 |
| 4 | Speaker 3" 4Ω 3W (Adafruit #1314 — OOS direct, buy via DigiKey) | $1.95 | https://www.digikey.com/en/products?mpart=1314&v=1528 |
| 5 | Adafruit 1.28" round TFT LCD, GC9A01A, SPI (#6178) | $17.50 | https://www.adafruit.com/product/6178 |
| 6 | Adafruit NeoPixel Ring, 16 LED (#1463) | $9.95 | https://www.adafruit.com/product/1463 |
| 7 | 16mm panel-mount push button w/ LED ring | ~$6 | https://www.amazon.com/s?k=16mm+panel+mount+push+button+led |
| 8 | Pi 4 heatsink kit | ~$6 | https://www.amazon.com/s?k=raspberry+pi+4+heatsink+kit |
| 9 | 32GB microSD, A2 (permanent boot drive) | $15–25 | https://makerbright.com/products/official-raspberry-pi-32gb-microsd-card-a2-v30 |
| 10 | Official Raspberry Pi 15W USB-C PSU | $8.80 | https://www.pishop.us/product/raspberry-pi-15w-power-supply-us-black/ |
| 11 | GPIO jumper wires (female-female + female-male assortment) | ~$8 | https://www.amazon.com/s?k=raspberry+pi+gpio+jumper+wires+female |
| 12 | Project enclosure (needs GPIO/wiring room — or 3D print later) | ~$12 | https://www.amazon.com/s?k=electronics+project+box+enclosure |
| 13 | Amazon Basics Cat6 Ethernet, 5 ft | ~$8 | https://www.amazon.com/Amazon-Basics-Ethernet-Gold-Plated-Connectors/dp/B00N2VILDM |

**Total ≈ $230–255** (mic array price is the main unknown).

### Change vs the Fable doc
The doc's **ReSpeaker 4-Mic Array HAT is discontinued abandonware** — its
kernel-module drivers break on routine `apt upgrade` (Seeed lists it under
Discontinued; 2025 field reports confirm). Swapped for the **XVF3800 USB
array**: current product (Nov 2025 docs), USB Audio Class plug-and-play, no
custom drivers, same far-field beamforming/DoA/noise suppression. Buy the
plain USB variant, *not* the "with XIAO ESP32S3" variant (that one ships
I2S/ESPHome-oriented firmware).

### Tools required (not in the parts list — check what you own)
- **Soldering iron + solder.** Needed for: MAX98357 header pins, NeoPixel
  ring wire leads, button terminals, and the LCD's included 1×16 header.
  A basic $20–25 kit is fine if you don't own one.
- microSD reader (you have one; confirm it takes microSD or use an adapter).
- Small drill/step bit if using an off-the-shelf enclosure (holes for
  speaker, button, LCD, cables).

---

## 2. GPIO pin map (BCM numbering) — read before wiring

This is the part the Fable doc didn't cover, and there's a real conflict to
avoid: **I2S audio and the NeoPixel library's default pin both want GPIO18.**
The map below resolves it.

| Peripheral | Signal | GPIO (BCM) | Header pin |
|---|---|---|---|
| MAX98357A amp | VIN | 5V | 2 |
| | GND | GND | 6 |
| | BCLK | GPIO18 (PCM_CLK) | 12 |
| | LRC | GPIO19 (PCM_FS) | 35 |
| | DIN | GPIO21 (PCM_DOUT) | 40 |
| Round LCD (SPI0) | VIN | 3V3 | 1 |
| | GND | GND | 9 |
| | SCK | GPIO11 (SPI0 SCLK) | 23 |
| | MOSI | GPIO10 (SPI0 MOSI) | 19 |
| | CS | GPIO8 (SPI0 CE0) | 24 |
| | DC | GPIO25 | 22 |
| | RST | GPIO24 | 18 |
| NeoPixel ring | 5V | 5V | 4 |
| | GND | GND | 14 |
| | DIN | **GPIO12 (PWM0)** — *not* GPIO18 | 32 |
| Push button | switch | GPIO17 (internal pull-up) → GND | 11 / 20 |
| | button LED | GPIO27 (+ ~330Ω resistor) → GND | 13 / 25 |
| XVF3800 mic array | — | USB port | — |
| Speaker | — | amp's screw terminals (no GPIO) | — |

Notes:
- **Why GPIO12 for the NeoPixels:** rpi_ws281x defaults to GPIO18 (PWM0),
  which I2S occupies. GPIO12 is the alternate PWM0 pin and is supported —
  pass it explicitly (`board.D12` / `--gpio 12`). PWM NeoPixel driving
  requires onboard analog audio disabled (`dtparam=audio=off`), which you're
  doing anyway because audio out is I2S. NeoPixel code runs as root (sudo).
- Data line is 3.3V driving a 5V part; at these wire lengths it almost
  always works. If the ring glitches, add a 74AHCT125 level shifter (~$2)
  — optional, not ordered.
- `/boot/firmware/config.txt`: `dtparam=audio=off`,
  `dtoverlay=max98357a` (or `hifiberry-dac`), `dtparam=spi=on`.

## 3. Power budget (15W / 3A PSU)

| Load | Worst case |
|---|---|
| Pi 4 under whisper/piper load | ~1.2–1.4A |
| XVF3800 (USB) | ~0.3A |
| MAX98357 + speaker at 3W peaks | ~0.6A (brief) |
| NeoPixel ×16 full-white full-bright | ~0.96A ⚠️ |
| LCD | ~0.05A |

Full-everything worst case exceeds 3A — **cap NeoPixel brightness in
software (~30–40%, `brightness=0.3`)**, which drops the ring to ~0.3A and
the total comfortably inside budget. An ambient indicator never needs full
white anyway. No second PSU required with the cap in place.

## 4. Audio architecture note (AEC / barge-in)

The XVF3800's echo cancellation works best when *playback is routed through
the array itself* (its 3.5mm jack), so it has a reference signal. This build
plays TTS through the **I2S amp instead** (the Fable design), so hardware
AEC has no reference → **barge-in (talking over the assistant mid-reply)
will be unreliable.**

- v1 mitigation (software, free): pause wake-word/mic capture while Piper is
  speaking. Standard pattern, fine for a desk assistant.
- Later option if barge-in matters: route TTS out the XVF3800's 3.5mm jack
  into a small analog amp (e.g. PAM8302, ~$2.25) + the same speaker, and
  drop the MAX98357. Don't redesign now — Phase 3 will tell you if you care.

## 5. Assembly order (mirrors the Fable phases — hardware only)

1. **Bare Pi bring-up (Phase 1):** stick on heatsinks, flash the microSD
   (Pi OS **Lite 64-bit**, SSH enabled in Imager), Ethernet, boot headless.
   No peripherals yet. Verify `curl` to the laptop's Ollama.
2. **Mic (Phase 2):** plug in XVF3800 via USB, `arecord -l` shows it as a
   standard capture device. Point mic inlet toward you. No drivers.
3. **Amp + speaker (Phase 3):** solder header onto MAX98357, wire per pin
   map, screw speaker into terminals, add config.txt overlays, `aplay` test.
4. **Button + NeoPixel (Phase 4):** solder leads, wire per map, test with
   gpiozero (button) and rpi_ws281x/CircuitPython on GPIO12 (ring).
5. **LCD (Phase 7):** solder the included header (or use an EYESPI cable +
   breakout), wire SPI0 per map. Left last deliberately, matching the plan.
6. **Enclosure (Phase 7):** drill for speaker grille, button, LCD window,
   USB (mic) and power/Ethernet pass-throughs. The mic array should sit
   outside or flush with the top of the box, inlet unobstructed.

## 6. Thermals

Sustained faster-whisper + Piper is a real CPU load; the Fable doc's
heatsink call is correct but **passive heatsinks alone may still throttle
(80°C+) during long transcriptions in a closed box.** Watch
`vcgencmd measure_temp` during Phase 2–3 testing. If you see sustained
>75°C, add a 30mm 5V fan (~$6, runs off GPIO 5V) or ventilate the enclosure
generously. Budget for the fan mentally; don't buy until measured.

## 7. Compute-risk fallback (from the Fable doc, restated)

OpenWakeWord + faster-whisper + Piper concurrently on the Pi 4's 4-core
A72 may lag. Phases 2–3 surface this before the display/LED work. Fallbacks
in order: smaller whisper model (`tiny`/`base` int8) → offload STT to the
laptop (Pi keeps wake-word only) → the lean USB-relay design as the floor.
No hardware purchased here becomes wasted under any fallback.
