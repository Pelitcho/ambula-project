# Ambula Project

Personal research project exploring EEG signal processing and motor-intention
decoding on Jetson Nano, as a first step toward assistive technologies for
lower-limb paralysis.

> ⚠️ **Warning** — This project is experimental and non-medical. It does not
> replace medical advice. No test on any person may be carried out without
> the supervision of a healthcare professional.

## Status

**Phase 1 — Simulation on Jetson Nano**: in progress

| Step | Status |
|---|---|
| 0 — Framing and safety | ✅ done |
| 1 — Prepare the Jetson Nano | ✅ done |
| 2 — PiEEG-server in simulation mode | ✅ done |
| 3 — EEG basics | 🟨 in progress |
| 4 — Public dataset | ⬜ To do |
| 5 — Preprocessing | ⬜ To do |
| 6 — Feature extraction | ⬜ To do |
| 7 — First classification model | ⬜ To do |
| 8 — Advanced model | ⬜ To do |
| 9 — Deployment on Jetson Nano | ⬜ To do |
| 10 — Documentation and review | ⬜ To do |
| 11 — Preparation for Phase 2 | ⬜ To do |

Legend: ⬜ to do · 🟨 in progress · ✅ done

## Quick start

```bash
# Python 3.10 environment
python3.10 -m venv ~/ambula/.venv
source ~/ambula/.venv/bin/activate
pip install --upgrade pip

# EEG simulation
pip install pieeg-server
pieeg-server --mock

## Documentation

- [Work plan — Phase 1](./docs/Ambula_Project.md)
- [Logbook](./docs/LOGBOOK.md)