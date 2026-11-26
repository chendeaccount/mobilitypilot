# MobilityPilot

**Multi-Agent Collaborative Dispatch for Urban Mobility** — a single-file, browser-based
simulation and decision-visualisation dashboard for the AMI'27 paper track.

100 driver agents are dispatched in the 18 zones of central Zhengzhou. Every order passes
through a five-agent relay — A0 Weather/Date → A1 Perception → A2 Routing → A3 Dispatch →
A4 Driver — and each dispatch is scored, matched and written back to strategy memory.

## Demo

- **Demo video (3 min 36 s, 1080p):** [demo/MobilityPilot_demo.mp4](demo/MobilityPilot_demo.mp4)
- **English build:** [MobilityPilot_EN.html](MobilityPilot_EN.html)
- **Chinese build:** [MobilityPilot.html](MobilityPilot.html)

Both builds are single self-contained HTML files — no build step, no server required.

## What the dashboard shows

| Module | Content |
| --- | --- |
| Situation Overview | Live KPIs, demand vs. supply curves, zone supply–demand gap ranking, dispatch event stream |
| City Dispatch Map | 100 vehicles on an AMap basemap, 18 zone demand circles, live dispatch traces, vehicle tracking |
| Decision Graph | The A0–A4 collaboration chain, node inspector, round replay |
| Perception & Planning | A1 zone situation fusion, A2 candidate zone ranking (ETA · cost · clustering penalty) |
| Driver Agents | 100 drivers in six behaviour cohorts, persona / memory / reasoning of each agent |
| Comparative Experiments | Multi-agent collaboration vs. nearest / hotspot / greedy / OPT baselines |
| Demo (AMI'27) | Five-strategy comparison over 30 seeds, single-strategy map playback, controls C1–C5 |
| Historical Calibration | Zhengzhou official data sets the scale, NYC TLC open records set the hourly shape |

Reported result: **92.4 % order completion at 18.6 km mean deadhead**, against 83.2 % / 26.4 km
for random dispatch.

## Running locally

Open either HTML file in a browser. The page needs network access for the AMap basemap and
for the traffic / routing / weather APIs; without them it degrades to a built-in tile
fallback and simulated data, so the dashboard stays usable offline.

The map key is read from `window.AMAP_CFG`. No LLM API key is committed to this repository:
leave `LLM_CFG.API_KEY` empty to run on the local rule engine, or paste a key in
**LLM API** (top-right) to enable the Qwen-backed agents. In production, restrict the AMap
key by domain in the AMap console and never ship the security key in client code.

## Layout

```
MobilityPilot.html        Chinese build (single file)
MobilityPilot_EN.html     English build (single file)
demo/                     demo video
```
