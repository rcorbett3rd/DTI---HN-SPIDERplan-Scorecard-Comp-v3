# DTI - HN SPIDERplan Scorecard

Streamlit prototype for single-plan and two-plan HN SPIDERplan comparison using DICOM RT Plan, RT Structure Set, and RT Dose exports.

## Current features

- Plan A / Plan B simultaneous upload.
- Side-by-side scores, grades, and treatability labels.
- Better plan highlighted green with a check mark.
- Overlapping SPIDERplan radar scorecards for overall, target-volume, and OAR comparison.
- Per-target Rx assignment for PTV/CTV/GTV volumes.
- Lower-dose target coverage evaluated against each target's own assigned Rx.
- Lower-dose target V105% evaluated only on matching `_eval` structures.
- Highest-dose PTV does not require an `_eval` structure for V105%/hotspot review.
- Global max hotspot reviewed against BODY/External and checked for location in the highest-dose PTV.
- OAR rules include HN template-style constraints, including constrictors Mean <=55 Gy and mandible D0.03cc <=71 Gy.
- Unconfigured contours are greyed out and excluded from score by default.
- Score inclusion editor allows contours/metrics to be checked on or off before final scoring.
- Final metrics table color coding: green = passed/achieved, yellow = marginal, red = failed, grey = not scored.
- Printable HTML report available from the sidebar for browser Print -> Save as PDF.

## Run locally

```bash
pip install -r requirements.txt
streamlit run app.py
```

## Upload requirements

For each plan, upload:

- RT Plan (`RP`)
- RT Structure Set (`RS`)
- RT Dose (`RD`)

## Important disclaimer

This application is an R. A. Corbett III creation and property under Varian, Siemens Healthineers. This tool is for research, development, and plan-review support only and does not replace physician approval, physicist QA, chart rounds, institutional policy, or clinical TPS review.
