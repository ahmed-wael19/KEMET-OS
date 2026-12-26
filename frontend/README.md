# Traveler interface

Proposed stack: React, TypeScript and a progressive web app. No build is included yet.

- Collect editable trip constraints and show units beside each value.
- Render two choices with estimated cost, walk, return margin and selection reason.
- Keep the selected plan until the traveler confirms a replacement. Mark a closed stop as unavailable immediately.
- Save an explicit offline copy with timestamp, return directions and source notes. Never present cached availability as live.
- Test airplane mode after a reload, cleared storage and a first visit without cached data.

[Design brief](../design/README.md) · [Data agreement](../backend/README.md)
