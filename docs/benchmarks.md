# Latency Benchmarks

The central question of this project: **can a Raspberry Pi 4 carry a full
speech pipeline at conversational latency?** This file answers it with
numbers.

## Method

Every measurement follows the same protocol so results are comparable across
phases and configurations:

- **Utterance:** a fixed reference sentence, ~10 seconds spoken.
- **Runs:** 10 per configuration. Report median and p95, not mean — outliers
  matter more than averages for perceived responsiveness.
- **Thermal state:** recorded alongside each run (`vcgencmd measure_temp`).
  The Pi 4 throttles at 80°C; a benchmark taken cold is not comparable to one
  taken after sustained load.
- **Clock:** `time.perf_counter()` around each stage boundary in the pipeline.
- **Environment:** note anything unusual (background noise, other load on the
  Pi, workstation state).

Raw run data goes in `scripts/bench/results/`; this file holds summaries.

## Target

For reference, human conversational turn-taking tolerates roughly **under
1 second** before a pause feels unnatural. That is not a realistic target for
this hardware. Working targets:

| Tier | End-to-end | Feel |
|---|---|---|
| Good | < 2.0 s | Responsive |
| Acceptable | 2.0 – 4.0 s | Noticeable pause, usable |
| Poor | > 4.0 s | Frustrating for short queries |

---

## Stage breakdown

_Populated during Phases 2–3._

| Stage | Config | Median | p95 | Temp | Notes |
|---|---|---|---|---|---|
| Wake word detection | | | | | |
| Audio capture → file | | | | | |
| STT (faster-whisper) | | | | | |
| LLM round trip (Ollama, LAN) | | | | | |
| LLM round trip (Claude API) | | | | | |
| TTS synthesis (Piper) | | | | | |
| Playback start | | | | | |
| **End-to-end** | | | | | |

## Whisper model comparison

The main STT tuning lever. Larger models are more accurate and slower;
the question is where the knee is on this hardware.

| Model | Quantization | Median STT | WER (reference sentence) | Verdict |
|---|---|---|---|---|
| tiny | int8 | | | |
| tiny.en | int8 | | | |
| base | int8 | | | |
| base.en | int8 | | | |
| small | int8 | | | |

## Thermal behavior

Sustained STT/TTS load is the worst case. Passive heatsinks only, open air
(no enclosure through Phase 6).

| Condition | Duration | Peak temp | Throttled? |
|---|---|---|---|
| Idle | — | | |
| Continuous STT | 5 min | | |
| Continuous STT | 15 min | | |

If sustained load exceeds ~75°C, add a 30mm 5V fan before the enclosure goes
on — an enclosed box will be worse than open air.

## Optimization log

Each entry: what was changed, measured before, measured after.

| Change | Metric | Before | After | Kept? |
|---|---|---|---|---|
| | | | | |
