---
type: source
kind: webpage
title: "Single-Dock Plans — DJI FlightHub 2 User Manual"
author: ["DJI"]
publisher: "DJI"
link: "https://fh.dji.com/user-manual/en/task-plan-library/single-dock-plan-library.html"
accessed: 2026-10-12
tier: 3
areas: ["Robotics and autonomous weapons", "Cyber and infrastructure resilience"]
topics: ["Robot behaviour under latency and loss of link"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Single-Dock Plans (DJI FlightHub 2 User Manual)

**Provenance.**
- The "Single-Dock Plans" page of DJI's online user manual for FlightHub 2, its fleet-management platform, which schedules flights of docked drones. English edition.
- The live page is a JavaScript shell. On 2026-10-12 claude-1's importer read the page's full text from the site's own page bundle (the `v-1acb9fd0` chunk under `/user-manual/assets/js/`), retrieved with `fetch-source`.
- All four of the draft's quotes held.
- The page data records a last update on 10 September 2026. No publication date is shown, so `issued` is left out.
- Screenshots were not seen.
- Lowered from tier 2 to 3: vendor documentation.

**Who is behind it.**
- DJI, the maker of the drones and docks, documenting its own product. The page mentions DJI Dock 2 and DJI Dock 3.
- Vendor documentation is reliable for intended behaviour. It says nothing about how deployed fleets are configured or how often fallbacks work.

## Facts

- **Lost-link behaviour is a per-plan setting.** "The aircraft will return to home or continue the flight task when it is disconnected from the dock" (Create Plans, item 10, "Signal Lost During Flight"). This concerns the aircraft–dock link. ^f1
- **Dispatch needs the dock online.** The task error table lists 219102: "Dock offline. Unable to perform task. Check if dock power supply and network connection are stable" (Task Management, error-code table). ^f2
- **Return home without obstacle data.** "When the environment is not suitable for the vision system to work properly or other issues occur when the aircraft is performing FlyTo tasks or returning to home, the aircraft will not be able to plan an optimal route. If Obstacle Data is also disabled, the aircraft can only fly based on the set altitude and will not be able to avoid obstacles along the route" (Create Plans, item 8, "Optimal RTH Route Planning"). ^f3
- **Resume after recharge, with expiry.** When one flight cannot finish a task, "a new task will automatically be generated, and the aircraft will resume the flight from the breakpoint and complete the task after being fully charged". "Tasks resuming from breakpoint will automatically expire if the tasks are not performed for more than 3 days" (Create Plans, item 12). ^f4
- **The on-premises version still depends on third-party cloud for some alerts.** "The SMS and email services for AI routes rely on third-party cloud service capabilities. DJI FlightHub 2 on-premises version currently does not support SMS notifications" (Notes on On-premises Version). ^f5

## Views

- **DJI: configure return paths conservatively.** "Users should set an appropriate RTH altitude before the aircraft returns to home", and "It is recommended to enable Obstacle Data in Task Area Management for the optimized route planning" (Create Plans, item 8). For tasks pushed from the on-premises version, which start immediately: "Make sure the surroundings are safe before distributing flight tasks" (Notes on On-premises Version). ^v1
