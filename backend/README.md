# Data and planning service

Proposed tools: Python, FastAPI and SQLite. The following is a design contract.

| Record | Required fields |
|---|---|
| Stop | ID, display name, category, interests, visit minutes, entry cost in EGP, hours, access information, capacity per slot |
| Link | From, to, minutes, walking meters, access status and travel cost |
| Evidence | Source, checked date, permission, simulated flag and uncertainty |
| Request | Starting point, local start and deadline, budget, walking limit, interests and exclusions |
| Result | Ordered stops, return leg, cost breakdown, total walking, timing, evidence and rejection reasons |

Use integer minutes and meters. Handle money in integer piastres internally. Include local timezone and date. Missing costs, unavailable paths or uncertain required access must be reported. Keep synthetic values visibly labeled.

**Tests** — Reproduce [the two-route fixture](../docs/USER-JOURNEY.md), then try a closed stop, zero budget, exact deadline, unknown fee and a missing return link. Reject negative inputs. Reset all mutable state between simulation runs.

## Shared fixture for issue 5

Ahmed owns validation and route calculations. Developer 2 owns the editable inputs and response display. Use a fictional 15:00 start with a 16:30 deadline and a 1,200 m walking limit. Costs use piastres in the service and EGP in the UI.

| Budget in piastres | Deadline | Expected result |
|---:|---|---|
| 40000 | 16:30 | A (32000, 1000 m, 16:20) and B (18000, 800 m, 16:00) |
| 20000 | 16:30 | B only. A exceeds budget |
| 20000 | 15:45 | No match. B misses the return deadline |

Return a reason for rejected routes and distinguish an empty result from a service error.
