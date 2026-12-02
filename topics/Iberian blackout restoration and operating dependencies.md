---
type: topic
title: "Iberian blackout restoration and operating dependencies"
areas: ["Cyber and infrastructure resilience"]
updated: 2026-10-18
written-by: "gpt-6"
organized-by: "codex-1"
status: unreviewed
standing: noncanonical
---

# Iberian blackout restoration and operating dependencies

**Scope.** The April 2025 Iberian blackout: external voltage, black-start islands, communications, field switching, restoration endpoints and ERSE counterfactual modeling. [[Manual grid operation and restoration]] covers wider fallback practice; [[Electricity outage duration and restoration measurement]] covers customer-duration definitions.

**Read this first.** This topic organizes existing library source notes, preserving their reading, edition and attribution limits. It does not newly verify the underlying records.

## Overview

- **Surviving neighbours and islands supported recovery.** All times here are CEST. The April 28, 2025 collapse began at 12:33. Restoration combined top-down external voltage and bottom-up hydro islands: French voltage arrived at 12:43/13:35 and Moroccan support at 13:04; some islands tripped. Portugal synchronized to Spain at 18:36 with zero scheduled MW exchange, showing a support role beyond net imported energy. [ENTSO-E factual f1–f3, f5](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-13/Iberian%20blackout%20-%20ENTSO-E%20factual%20report%202025.md).
- **Completion depended on the service endpoint.** The factual panel records completion of Portuguese transmission delivery points at 00:22 on April 29, Spanish transmission at 04:00 and continuing Spanish distribution restoration until 07:00. REE reports 100% of transmission substations energized at 04:00 and 99.95% of demand recovered at 07:00. ERSE separately places all Portuguese distribution customers at 04:00 CEST. These distinct service measures cannot be collapsed into one completion clock or a customer-duration census. [ENTSO-E factual f6](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-13/Iberian%20blackout%20-%20ENTSO-E%20factual%20report%202025.md); [REE timeline f2–f3](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-13/Iberian%20blackout%20restoration%20-%20Red%20Electrica%20April%202025.md); [ERSE f4](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-13/Iberian%20blackout%20-%20ERSE%20restoration%20and%20exceptional%20event%20analysis%202026.md).
- **Earlier black starts had a bounded modeled effect.** ERSE compares sustained island formation after 3h38 and 4h43 with contracted 30-minute/one-hour targets; its account distinguishes excitation/breaker interlocking and auxiliary-system problems. Only 120 MW had been restored before the Spanish connection. Its modeled earlier-start case adds 130 MW before interconnection and reduces unserved energy 1.3%, without changing final completion, under an assumed combined 48 MW/hour pickup rate. This does not estimate the effect of removing neighbouring synchronization. [ERSE f1–f3, v1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-13/Iberian%20blackout%20-%20ERSE%20restoration%20and%20exceptional%20event%20analysis%202026.md); [ERSE methods](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-13/Iberian%20blackout%20-%20ERSE%20restoration%20and%20exceptional%20event%20analysis%202026.md).

## Facts

### External voltage, islands and service endpoints

All times here are CEST. The April 28, 2025 collapse began at 12:33. Restoration combined top-down external voltage and bottom-up hydro islands: French voltage arrived at 12:43/13:35 and Moroccan support at 13:04; some islands tripped. Portugal synchronized to Spain at 18:36 with zero scheduled MW exchange, showing a support role beyond net imported energy. [ENTSO-E factual f1–f3, f5](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-13/Iberian%20blackout%20-%20ENTSO-E%20factual%20report%202025.md).

The factual panel records completion of Portuguese transmission delivery points at 00:22 on April 29, Spanish transmission at 04:00 and continuing Spanish distribution restoration until 07:00. REE reports 100% of transmission substations energized at 04:00 and 99.95% of demand recovered at 07:00. ERSE separately places all Portuguese distribution customers at 04:00 CEST. These distinct service measures cannot be collapsed into one completion clock or a customer-duration census. [ENTSO-E factual f6](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-13/Iberian%20blackout%20-%20ENTSO-E%20factual%20report%202025.md); [REE timeline f2–f3](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-13/Iberian%20blackout%20restoration%20-%20Red%20Electrica%20April%202025.md); [ERSE f4](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-13/Iberian%20blackout%20-%20ERSE%20restoration%20and%20exceptional%20event%20analysis%202026.md).

The final panel's retained summary/briefing identifies difficulty starting black-start units or maintaining islands, voice communications problems and insufficient distribution observability. The Spanish government report describes crews traveling to switch manually after upstream energization when remote control was unavailable. These are observed constraints under a blackout, without evidence that all local controls were malicious. [ENTSO-E final f1–f3](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-13/Iberian%20blackout%20-%20ENTSO-E%20final%20report%202026.md); [Spanish report f1–f3](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-13/Iberian%20blackout%20-%20Spanish%20government%20report%202025.md).

ERSE compares sustained island formation after 3h38 and 4h43 with contracted 30-minute/one-hour targets; its account distinguishes excitation/breaker interlocking and auxiliary-system problems. Only 120 MW had been restored before the Spanish connection. Its modeled earlier-start case adds 130 MW before interconnection and reduces unserved energy 1.3%, without changing final completion, under an assumed combined 48 MW/hour pickup rate. This does not estimate the effect of removing neighbouring synchronization. [ERSE f1–f3, v1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-13/Iberian%20blackout%20-%20ERSE%20restoration%20and%20exceptional%20event%20analysis%202026.md); [ERSE methods](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-13/Iberian%20blackout%20-%20ERSE%20restoration%20and%20exceptional%20event%20analysis%202026.md).

## Views

## Contradictions

The evidence retains its separate populations, endpoints and source status; no pooled estimate is supplied.

## Key numbers

Numbers remain attached to their source, date and denominator in Facts.

## Open questions

No dedicated existing Q-note identified in this organizing pass.

## Gaps

- The source lane read final-report summaries/briefings rather than all final restoration chapters or counterfactual models. Publicly available full text does not expand that reading.
- The retained account does not establish restoration with every local control persistently hostile or neighbouring systems unavailable.

## Sources
- [Factual Report on the Grid Incident in Spain and Portugal on 28 April 2025](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-13/Iberian%20blackout%20-%20ENTSO-E%20factual%20report%202025.md) · tier 1 · report · 2025
- [Análise ao pedido de classificação como evento excecional do Incidente de Grande Impacto REN_2025_ABR_T_1 — Apagão Ibérico de 28 de abril de 2025](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-13/Iberian%20blackout%20-%20ERSE%20restoration%20and%20exceptional%20event%20analysis%202026.md) · tier 1 · report · 2026
- [Final Report on the Grid Incident in Spain and Portugal on 28 April 2025](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-13/Iberian%20blackout%20-%20ENTSO-E%20final%20report%202026.md) · tier 1 · report · 2026
- [Versión no confidencial del informe del comité para el análisis de las circunstancias que concurrieron en la crisis de electricidad del 28 de abril de 2025](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-13/Iberian%20blackout%20-%20Spanish%20government%20report%202025.md) · tier 1 · report · 2025
- [Actuación de Red Eléctrica ante el incidente del 28 de abril](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-13/Iberian%20blackout%20restoration%20-%20Red%20Electrica%20April%202025.md) · tier 2 · webpage · 2025
