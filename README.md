# ProstaSense

Ancestry-calibrated, point-of-care prostate cancer screening for African populations — starting with a software risk-triage tool, working toward a physical device.

**Status: early research stage.** No legal entity, no funding secured, no clinical validation yet. See [`docs/working_plan.docx`](docs/working_plan.docx) for the full plan, evidence base, risks, and open questions.

## Why this exists

Standard prostate cancer risk tools (e.g. the PCPT Risk Calculator) are documented to be poorly calibrated for men of African descent — the population with the highest prostate cancer burden globally. Separately, community screening outreach in Nigeria loses people to follow-up because of slow lab turnaround on blood draws. This project is an attempt to close both gaps.

## Structure

```
track-a-software/     AI risk-triage tool — buildable now
  web-prototype/       Working HTML/JS prototype (illustrative weights, not clinically calibrated)
  model-training/      Python model training work (once real data access exists)

track-b-hardware/      Point-of-care biosensor device — pre-feasibility research
                        Depends on unresolved technical questions with external labs

docs/                  Working plan, evidence notes, correspondence summaries
```

## Track A — software risk tool

`track-a-software/web-prototype/risk_readout.html` is a self-contained, dependency-free prototype. Open it directly in a browser. It takes age, PSA, DRE, family history, and prior biopsy history as inputs and produces a transparent risk score with a breakdown of what drove it.

**Important:** the scoring weights in this prototype are illustrative, not clinically calibrated. They mirror the *variables* used by the real PCPT Risk Calculator, not its actual coefficients. Real weights require training on real, ethics-approved clinical outcome data — see `track-a-software/model-training/` once that exists.

## Track B — hardware

Not yet started. Feasibility depends on responses from biosensor researchers currently being contacted about whether existing point-of-care sensing platforms (electrochemical, interfacial potential transduction) can realistically detect PSA at clinically useful sensitivity. This folder is a placeholder until that's resolved.

## Not a medical device

Nothing in this repository is validated for clinical use. Do not use any output from this code to make a real screening or treatment decision.
