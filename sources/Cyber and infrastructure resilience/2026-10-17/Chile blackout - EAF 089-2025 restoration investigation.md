---
type: source
kind: report
title: "Estudio para análisis de falla EAF 089/2025: Desconexión forzada de la línea 2x500 kV Nueva Maitencillo - Nueva Pan de Azúcar"
author: ["Coordinador Eléctrico Nacional"]
issued: 2025-03-18
publisher: "Coordinador Eléctrico Nacional"
link: "https://www.coordinador.cl/wp-content/uploads/2025/03/EAF-089-2025.pdf"
report-number: "EAF 089/2025"
accessed: 2026-10-17
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["Critical grid asset selection and restoration targets"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Estudio para análisis de falla EAF 089/2025: Desconexión forzada de la línea 2x500 kV Nueva Maitencillo - Nueva Pan de Azúcar

**Provenance.** Operator's investigation located through its 19 March 2025 delivery announcement to the SEC. Read the initial event description, recovery tables/graph, restoration chronology and failure assessment; visually checked pp. 151–152. No DOI/arXiv identifier shown.

**Who is behind it.** Chile's independent system coordinator assembles coordinated companies' reports, its SCADA records and recorded voice communications (p. 173). It also assesses its own response and allocates responsibility to coordinated companies. Several company reports were missing, incomplete or late; the note preserves those limits rather than treating the timeline as a complete customer census.

## Facts
- The initiating switching occurred at **15:15:41 on 25 February 2025**: "A las 15:15:41 horas del día 25 de febrero de 2025 ocurre la apertura intempestiva" (p. 2). The report's rounded event reference is **15:16**, with **11,066.23 MW** disconnected and a **100%** total-blackout classification (p. 1). The southern island collapsed about **5 seconds** after separation and the northern island about **4 minutes** later (p. 2), so collapse was not simultaneous nationwide. Local event clock as printed; original coordinator reconstruction, as of 2025-03-18. ^f1
- Early recovery is documented at **15:50**: "Unidad N°2 de Central Chapiquiña entra en operación, energizando los consumos en modo isla" (p. 174). This is **34 minutes after the rounded 15:16 reference**, calculated here. The Arica diesel unit was already excited at 15:39 but waiting; Colbún turning at 15:27 was not successful energization. The report also logs Pilmaiquén entering service at 15:50 then tripping (p. 258). **15:50 is a documented early island-service milestone, not a verified unique first black-start unit nationwide.** Original dispatch/company chronology, as of 2025-03-18. ^f2
- At **08:40 on 26 February**, the coordinator instructed Arica consumption normalization and closed its total-blackout event: "dando término al evento de Apagón Total" (p. 176). This is **17 h 24 min after 15:16**, calculated here. The chronology records later confirmations for Pukará **08:51** and Chinchorro **08:52** (p. 175); it also refers to gradual pickup of remaining consumption after the 08:40 instruction. It is therefore not a timestamp for every customer or industrial load restored. Original coordinator event endpoint. ^f3
- The consumption-recovery table gives "Primer 80 %" **8,852.98 MW / 13.95 h** and "100 % Total" **11,066.23 MW / 32.23 h** (p. 151; row/column alignment visually verified). The latter is about **23:30 on 26 February** from the 15:16 reference, calculated with rounded decimal hours. The final listed industrial load has **17.13 h unavailability** but **32.23 h disconnection**; the columns are different. The coordinator says normalization times were reported by the respective companies and zero-duration entries include missing normalization information (p. 151). As of 2025-03-18; original compilation of company data. ^f4
- **Half-load exact time not tabulated in the pages reviewed.** The graph titled "Curva de recuperación esperada v/s recuperación real" (p. 152) places the actual curve's roughly 50% point between the **21:36** and next **02:24** labelled ticks, near late evening on 25 February; this is only a coarse visual bound (**6h20–11h08** after 15:16), not an exact MW threshold. The graph and company-report table warrant a separate extraction of underlying data before claiming a precise national half-load time. As of 2025-03-18; reader interpretation of visually inspected figure. ^f5
- Loss of monitoring and remote control forced field switching: "debiendo enviar personal a terreno para ejecutar maniobras, lo que demoró el proceso de recuperación" (p. 173). Transelec lost SCADA, telecontrol and voice communications, with responsibility for recovery areas covering **86% of available autonomous-start capacity** (p. 350). This is capacity under its recovery role, not a measured fraction of all black-start units that failed. Original coordinator assessment, as of 2025-03-18. ^f6
- The report distinguishes failed generators from failed preparations. Colbún unsuccessful breaker closures continued while a series-compensation bypass and remote isolation were incomplete; bypass completed **18:34**, isolation **18:59**, successful Colbún-area energization **19:14** (pp. 252, 390–391). It also records Pehuenche tripping on underfrequency even with the prescribed plan followed: "aun así la central no fue capaz de mantenerse estable" (p. 390). Original coordinator reconstruction, as of 2025-03-18. ^f7

## Views
- The coordinator attributes much of the unexpected delay to failed monitoring, telecontrol, voice links and inability to execute simultaneous instructions at major control centres (p. 173). Its reasoning is the recorded sequence of incomplete isolation, field dispatch and unsuccessful energization; this is an operator's causal assessment rather than independent adjudication. ^v1

## Summary
The investigation contains two different national endpoints that should remain attached to their definitions. At 08:40 on 26 February the coordinator ended the total-blackout event after the Arica island rejoined; the recorded sequence still contains later consumption confirmations and gradual load pickup. The consumption-recovery table reaches its reported 100% only at 32.23 hours. Some large industrial consumers remained disconnected long after their upstream supplies were available.

Recovery was strongly affected by loss of operational visibility, remote switching and communications. This made it difficult to clear the intended islands before applying black-start generation, required personnel to travel to substations, and left generators facing unsuitable connected load. The report also identifies generator-specific problems, including Pehuenche instability even when the prescribed recovery arrangement was followed. An excited or turning generator therefore does not establish successful black start, and a start failure does not by itself establish a generator defect.

Chapiquiña's 15:50 entry is a documented early supply island, 34 minutes after the rounded event reference. The report contains many parallel local sequences, so this note does not label it the unique national first. Its restoration graph shows recovery percentages, but extracting a precise half-load crossing requires underlying data beyond the coarse visual check made here.

## Key numbers
- 11,066.23 MW interrupted; rounded reference 25 February 15:16 (p. 1).
- Early documented island supply 15:50 (p. 174); total-blackout event ended next day 08:40 (p. 176).
- Reported first 80%: 13.95h; total: 32.23h (p. 151, table visually checked).

## Methods and limits
- Company-reported normalization, coordinator SCADA and voice recordings; missing reports and absent normalization data remain.
- The p.151 calculation uses interrupted MW times disconnection duration for ENS; it is not a direct continuous national-load meter trace.
- Local recorded clocks retained. Event ending, authorization to pick up load, upstream availability and consumption restored are different milestones.
