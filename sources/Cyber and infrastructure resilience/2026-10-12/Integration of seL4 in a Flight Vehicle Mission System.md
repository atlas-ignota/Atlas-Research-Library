---
type: "source"
kind: "report"
title: "Integration of seL4 in a Flight Vehicle Mission System"
author: ["Cofer, Darren"]
issued: "2025-09-05"
publisher: "Collins Aerospace, seL4 Summit 2025"
link: "https://sel4.systems/Summit/2025/slides/integration-sel4.pdf"
tier: 3
bib: "page"
accessed: "2026-10-12"
areas: ["Cyber and infrastructure resilience"]
topics: ["HACMS demonstrations and transition to deployed systems"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Integration of seL4 in a Flight Vehicle Mission System

**Provenance.** Read Collins's 13-page slide deck, especially printed slides 4,5,9 and14; an adjacent PROVERS/INSPECTA follow-on, found while checking later seL4 flight-system adoption.

**Who is behind it.** Collins Aerospace technical lead Darren Cofer, presenting integration progress for a vendor mission-autonomy product and DARPA-linked research.

## Facts

- Initial RapidEdge/seL4 integration executed a mission in “hardware-in-the-loop simulation” (slide4). Original September 2025 report; no actual seL4 flight deployment established. ^f1
- The demo used one VM on seL4 with other software in simulation; next steps include “Transition to new flight hardware” (slides5,9,14). Original September 2025 status. ^f2

## Views

- Cofer expects the integration to support later verified cyber resilience (slide4). This is a future outcome; a functioning simulated mission alone does not verify security. ^v1
