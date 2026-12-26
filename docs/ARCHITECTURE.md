# Technical design · proposed

[Agent roles](../ai-agents/AI-AGENTS.md) · [Data contract](../backend/README.md) · [Interface](../frontend/README.md)

```mermaid
flowchart TD
    A[Traveler] --> B[React PWA]
    B <--> C[Local trip cache]
    B --> D[Assistant request parser]
    D --> E[Constraint planner]
    F[Destination catalog] --> E
    E --> G[Ranked options and reasons]
    G --> B
    F --> H[Egypt Flow simulation]
    H --> I[Aggregate comparison]
```

## Decision flow

React and TypeScript display editable constraints. A FastAPI service validates units and reads curated stops from SQLite. A language model may parse a request, but the planner recomputes totals and eligibility. Keep a manual form for unreliable connectivity or uncertain parsing. MapLibre can render licensed map data. Saved text directions remain usable without map tiles.

1. Generate short candidate sequences from the pilot catalog. Include the return leg, dwell time, scheduled entry and waiting.
2. Reject routes over the budget, walking limit or deadline, closed stops and missing required accessibility information. Explain the first failed check. Never infer accessibility from a missing field.
3. Rank remaining options by interest fit, journey time and estimated wait. Offer alternatives with visible reasons. An acceptance records a choice, not an official booking.

## Egypt Flow experiment

Run two independent simulations with the same fixed seed, 1,000 synthetic visitors, identical arrivals, stop capacities, travel times and preferences. Reset queues before each run. Use 15-minute slots and a fixed visitor order. For the baseline, rank feasible options by interest. For the comparison, break ties and penalize expected overflow using the same feasibility checks. Feed unserved arrivals into the next slot. Record the assumed acceptance rate and repeat at a lower rate.

| Measure | Calculation |
|---|---|
| Overflow | Sum of arrivals above capacity per site and slot before queue carry-over |
| Wait | Median minutes from arrival to admission among admitted visitors. Report unserved visitors separately |
| Fit | Mean fraction of requested interests matched for served visitors with preferences |
| Local discovery | Fraction of selected routes with a relevant local stop |
| Feasibility | Count constraint violations and unserved requests separately |

Save the seed, inputs, scoring weights, assumptions and both results. A lower wait paired with more excluded visitors is a trade-off worth reporting. Never present simulated demand as measured footfall or actual sales.

## Boundaries

Start locally with no paid dependencies. Use student credits only after checking limits and receiving approval. No private GPS history, API keys, raw interview recordings or personal images in Git. Aggregate only synthetic data in the pilot dashboard.
