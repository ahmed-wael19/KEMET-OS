# Pilot walkthrough · A change of plans

[Home](../README.md) · [Screen brief](../design/README.md)

All values below are fictional test fixtures. The return journey is included in every total.

> “I have 90 minutes and EGP 400. I like architecture and crafts. Keep the walk under 1.2 km and get me back by 16:30.”

Starting at 15:00, the assistant displays the constraints for confirmation. Two options survive the checks.

| Option | Travel + visit + wait | Walking | Estimated cost | Return |
|---|---|---:|---:|---|
| A · Architecture and a workshop | 25 + 45 + 10 min | 1.0 km | EGP 320 | 16:20 |
| B · Architecture and a courtyard | 20 + 35 + 5 min | 0.8 km | EGP 180 | 16:00 |

1. Choose A. The visitor sees ten minutes of spare time.
2. Before departure, mark the workshop closed. A disappears. Explain why B fits and wait for confirmation.
3. Reset the closure and reduce the budget to EGP 200. Only B remains.
4. Move the deadline to 15:45. Neither route fits. Ask whether to shorten the trip or change the deadline. Never silently relax a constraint.
5. Restore 16:30, select B and save it. Disconnect. Directions, notes and return time must reopen with a clearly dated offline label.
6. After the trip, offer a souvenir preview or let the visitor clear the session.

**Check with a tester** — Ask which option they would choose and what would make them trust the return time. Record the answer anonymously and note one design change.
