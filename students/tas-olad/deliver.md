# Deliver capability: Minnesota farm labor readiness

**Owner:** Tas Olad · Operations Lead  
**BAIT pillar:** Deliver

## Capability
Help Minnesota agricultural operations and the feed network coordinate qualified labor for receiving, processing, loading, and delivery handoffs. The capability makes planned-versus-confirmed crew gaps visible by workstream and period so an operations lead can act before a gap threatens a commitment.

## User and decision
The operations lead or site supervisor reviews an approved staffing plan and decides whether to confirm coverage, arrange qualified backup, or revise the operating plan and communicate any delivery impact.

## Workflow
1. Record each period, operating area, workstream, planned crew, and confirmed crew in `labor-plan.csv`.
2. Review aggregate labor coverage and the individual workstream gaps in `index.html`.
3. Validate the numbers, qualifications, shift timing, safety requirements, and deadline with the responsible supervisor.
4. Assign or source qualified coverage, or escalate a delivery-plan change; update the plan as confirmations change.
5. Keep the data owner and last-updated date with any operational copy.

## Success metric
Labor coverage = confirmed workers divided by planned workers, multiplied by 100. Also report the count gap. These are leading planning indicators—not evidence by themselves that a delivery will succeed or fail.

## Guardrails
- The repository's CSV is illustrative and must be replaced with authorized, current data.
- Do not infer named workers' availability or qualifications from aggregate or public data.
- The prototype does not model labor hours, skill mix, absences, productivity, legal requirements, or weather.
- A supervisor remains responsible for confirming staffing and delivery decisions.
