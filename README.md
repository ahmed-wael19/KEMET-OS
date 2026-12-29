![Smart tourism in Egypt — a journey through Historic Cairo](docs/egypt.svg)

# Personalized travel across Egypt

**Benha University Hackathon 2027** · Tourist Experience Personalization  
**Stage** — Proposal and technical design. The team will choose the project and assistant names together. The repository URL is provisional.

[Read the six-page proposal](proposal/Proposal.pdf) · [ملخص بالعربي](#الفكرة-بالعربي) · [Explore the pilot](docs/USER-JOURNEY.md)

## Can I still make my pickup?

A visitor in Historic Cairo has **90 minutes**, **EGP 400** and a walking limit of **1.2 km**. They love architecture and crafts. Their chosen workshop closes just before departure.

The proposed assistant checks the return trip before suggesting a change. It explains what the visitor would give up, shows the new cost and asks them to confirm.

| Illustrative route from 15:00 | Walk | Cost | Back by | After closure |
|---|---:|---:|---:|---|
| Architecture and a workshop | 1.0 km | EGP 320 | 16:20 | Workshop unavailable |
| Architecture and a courtyard | 0.8 km | EGP 180 | 16:00 | 30 minutes before pickup |

These are fictional test cases. If pickup moves to **15:45**, neither route works. The assistant asks which constraint the visitor wants to change. A saved itinerary would remain readable offline.

## How the planner would decide

```mermaid
flowchart TD
    A["Visitor request or manual form"] --> B["Confirm time, interests, access and budget"]
    B --> C["Check stops and return journey"]
    D["Local catalog and opening hours"] --> C
    C --> E{"Any feasible route?"}
    E -->|Yes| F["Compare options and explain trade-offs"]
    E -->|No| G["Ask the visitor what can change"]
    F --> H["Confirm and save offline"]
```

A language model could interpret the request. The planner would independently check costs, walking distance, opening hours, required accessibility information and the return deadline. [Technical architecture and evaluation plan](docs/ARCHITECTURE.md)

## From one traveler to a destination

- **Heritage DNA** would connect a documented cultural detail to its story and a local maker. [Proposed features](docs/FEATURES.md)
- **Egypt Flow** would compare two routing strategies for the same 1,000 simulated visitors. We would measure waiting time, unmet requests and interest fit together to see who benefits. [Experiment design](docs/ARCHITECTURE.md#egypt-flow-experiment)
- **National scope** starts with a walkable Historic Cairo pilot. Each new region would need its own verified stops, travel times and local partners. [Product brief](docs/PROJECT-OVERVIEW.md) · [Business model](docs/BUSINESS-MODEL.md)

## الفكرة بالعربي

لو ورشة قفلت قبل ما السائح يتحرك، المساعد هيقترح بديل يناسب اهتماماته وميزانيته ويحسب وقت الرجوع. ولو مفيش مسار مناسب، هيسأله إيه اللي يقدر يغيّره. هنبدأ بالقاهرة التاريخية عشان نختبر الفكرة، والهدف إننا نخدم الزوار في مصر كلها.

المشروع حاليًا في مرحلة التخطيط، وهنختار اسم المشروع واسم المساعد مع بعض كفريق.

## Project status

This repository contains the proposal, test scenarios and implementation plan. There is no runnable prototype or measured performance yet.

[Roadmap](docs/ROADMAP.md) · [Proposed team roles](docs/TEAM.md) · [Pitch outline](presentation/README.md) · [دليل الفريق](ARABIC-GUIDE.md)
