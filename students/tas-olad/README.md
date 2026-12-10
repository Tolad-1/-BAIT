# Minnesota Farm Labor Delivery Readiness

**BAIT pillar:** Deliver  
**Owner:** Tas Olad, Operations Lead

## Decision question
For each upcoming operating week, are enough workers confirmed for the planned farm, receiving, batching, and outbound delivery tasks—and where is the crew shortfall that could put a delivery at risk?

## Why this is distinct
This project focuses on workforce readiness and execution in Minnesota agriculture. It does not forecast corn supply, assess inventory, or make weather-based dispatch decisions. It helps operations identify labor gaps early so managers can arrange coverage and protect planned delivery commitments.

## Metric
**Labor coverage (%) = confirmed workers ÷ planned workers × 100.** The dashboard also shows the absolute crew gap. Coverage below 100% indicates a staffing gap; it is a planning alert, not proof that a delivery will be late.

## Data and limitations
`labor-plan.csv` is a small **illustrative example**, not measured Minnesota workforce data. Replace its rows with the team's approved weekly staffing plan before using it for decisions. The project does not assume public data can reveal a specific farm's available workers. Confirm actual worker availability, skills, shifts, safety requirements, and delivery deadlines with the responsible manager.

## Files
- `index.html` — interactive staffing-readiness dashboard (reads `labor-plan.csv`).
- `labor-plan.csv` — clearly labeled sample inputs to replace with approved plans.
- `capability.html` — description of the Deliver capability and operating workflow.
- `deliver.md` — pillar definition, process, and guardrails.
- `reflection-draft.md` — project reflection draft.

## Run locally
Keep `index.html` and `labor-plan.csv` together. From this folder, run `python -m http.server 8000`, then open `http://localhost:8000`. A local server is needed because browsers restrict CSV fetching from a `file://` URL.
