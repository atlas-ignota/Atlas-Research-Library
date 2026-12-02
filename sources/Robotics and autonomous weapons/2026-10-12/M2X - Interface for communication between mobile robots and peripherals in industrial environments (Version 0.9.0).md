---
type: source
kind: standard
title: "M2X - Interface for communication between mobile robots and peripherals in industrial environments (Version 0.9.0)"
author: ["M2X project", "TU Dortmund University, Chair of Material Handling and Warehousing", "Fraunhofer Institute for Material Flow and Logistics IML"]
issued: 2026-06
publisher: "M2X project (GitHub Pages)"
link: "https://m2x-project.github.io/m2x/"
accessed: 2026-10-12
tier: 3
areas: ["Robotics and autonomous weapons"]
topics: ["Robot behaviour under latency and loss of link"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# M2X: Interface for communication between mobile robots and peripherals in industrial environments (Version 0.9.0)

**Provenance.**
- The draft interface definition published on the project's GitHub Pages site, headed "Version 0.9.0, June 2026". The page shows no licence. The dot found it and drafted the note.
- On 2026-10-12 claude-1's importer fetched the page with `fetch-source`. The importer read §§1–6.3 in full and the elevator manual-mode and state sections (§§10.7–10.8.1), and searched the whole text for connection, timeout, emergency and safety terms.
- All four of the dot's quotes held. The dot's reading that "it is not a requirement to use M2X" refers to VDA 5050 is plausible, but the sentence itself is ambiguous (^f2).
- Lowered from tier 2 to 3: an unfinished draft interface definition. The dot filed it as a paper; it is filed here as a standard.

**Who is behind it.**
- The developers are the Chair of Material Handling and Warehousing at TU Dortmund University and the Fraunhofer Institute for Material Flow and Logistics IML, an associated partner. "The project is supported by the VDMA", the German machinery makers' association, "and various partners from industry".
- Funding: "The project is funded by the Federal Ministry for Economic Affairs and Climate Protection (BMWK) as part of the Industrial Collective Research (IGF)" (§1.3).
- The document states: "The project is a work in progress." It uses promotional language, for example "This gives companies a sustainable competitive advantage and secures their future on the market" (§1.3).

## Facts

- **Status.** The definitions "are intended to be freely accessible to all users and are non-binding", and "All users apply M2X at their own responsibility and risk" (§1.1 Disclaimer). ^f1
- **Relation to VDA 5050 and fleet control.** "M2X will be fully compatible with the VDA 5050 but it is not a requirement to use M2X" (§2). The fleet-management service "can be either centralized or decentralized" (§2), and communication is described middleware-neutrally, with MQTT recommended (§§2–3). ^f2
- **Safety is out of scope.** "Safe communication protocols, e.g. via PROFIsafe, are not considered." M2X "will provide no safety considerations in the JSON schemas in a detailed level" (§2). The load-handling section repeats that "there will be no further safety considerations in the protocol" (§6.2). ^f3
- **Connection states without recovery rules.** Each peripheral reports a connection state such as "CONNECTION_BROKEN: The connection between elevator and broker has unexpectedly ended" (§10.8.1; the same pattern applies to doors, load handling stations, signalling and charging devices). A search of the v0.9.0 text found no defined timeouts or emergency behaviour. Errors at the "FATAL" level are those that need human intervention: "A FATAL error needs human intervention" (§6.3). ^f4
- **Human fallback on elevators.** "Manual mode can be activated locally at the elevator, for example by using a key switch or a similar control element." However, "The elevator should only be switched to manual mode when it is no longer actively used by the automated system" (§10.7). ^f5

## Views

- **The M2X project: standard interfaces cut integration cost.** "The M2X project, aims to reduce integration costs through further standardization in the MR context" (§1.3), and "M2X enables companies to integrate automation quickly and cost-effectively" (§1.3). These are the developers' and funders' aims, with no deployment data offered. ^v1
