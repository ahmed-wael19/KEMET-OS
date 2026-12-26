# Travel assistant · 12 proposed responsibilities

[Architecture](../docs/ARCHITECTURE.md) · [Scenario](../docs/USER-JOURNEY.md)

Use a single coordinator and small testable tools. Twelve responsibilities can share a process. Most require no model call.

| Role | Input → output | Guardrail |
|---|---|---|
| The assistant | Request → confirmed trip constraints | Ask about ambiguous limits |
| THOTH | Site ID → sourced cultural notes | Show source or mark unknown |
| RA | Feasible stops → ranked itineraries | Include return travel |
| ANUBIS | Region → verified contact cards | Show last verification date |
| HATHOR | Interests → food and local activities | Respect explicit exclusions |
| PTAH | Approved motif → SVG preview | Require artisan review |
| MAAT | Cost items → estimated EGP total | Never treat unknown fees as zero |
| KHONSU | Hours and timing → feasible slots | Check closing time and return deadline |
| SOBEK | Stop pairs → travel time and distance | Flag inaccessible or unknown links |
| ISIS | Confirmed phrases → local translations | Preserve amounts and dates |
| SESHAT | Scenario logs → aggregate metrics | Exclude personal identifiers |
| AMUN | Synthetic arrivals → queue simulations | Record seed and constraints |

**Closure example** — The assistant confirms the closed stop. KHONSU excludes unavailable slots. SOBEK and MAAT recompute travel and cost. RA ranks feasible alternatives. The assistant explains what changed and asks the traveler to choose. SESHAT and AMUN operate on separate synthetic trial data.
