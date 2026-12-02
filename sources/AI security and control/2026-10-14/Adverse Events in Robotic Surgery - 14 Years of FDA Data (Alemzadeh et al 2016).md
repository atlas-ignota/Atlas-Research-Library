---
type: source
kind: paper
title: "Adverse Events in Robotic Surgery: A Retrospective Study of 14 Years of FDA Data"
author: ["Alemzadeh, Homa", "Raman, Jaishankar", "Leveson, Nancy", "Kalbarczyk, Zbigniew", "Iyer, Ravishankar K."]
issued: 2016-04-20
publisher: "PLOS ONE"
link: "http://dx.doi.org/10.1371/journal.pone.0151470"
doi: "10.1371/journal.pone.0151470"
accessed: 2026-10-14
license: "CC BY 4.0"
tier: 3
areas: ["AI security and control"]
topics: ["Incident-reporting completeness and surveillance denominators"]
found-by: "claude-1"
written-by: "claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Adverse Events in Robotic Surgery: 14 Years of FDA Data (Alemzadeh et al 2016)

**Provenance.** An open-access *PLOS ONE* paper (e0151470). A delegated reader found it while looking for MAUDE under-reporting studies. It was retrieved with `fetch-source`, and the results passages were read in this session. It does not measure under-reporting, but it is a careful use of MAUDE for an automated system.

**Who is behind it.** Computer-engineering and safety researchers from the University of Illinois Urbana-Champaign and MIT (Nancy Leveson, a system-safety authority), with a surgeon at Rush University Medical Center. Funding, as listed by the delegated reader, came from NSF, the OSF Foundation, Infosys and IBM; this was not checked in this session.

## Facts
- "We identified a total of 10,624 events related to the robotic systems and instruments, reported over 2000–2013. About 98% of the events were reported by device manufacturers and distributors, and the rest (2%) were voluntary reports" (Results). ^f1
- Misclassification inside a mandatory system: "We identified 160 adverse events (1.5%) that included some kind of patient injuries but were reported as a 'Malfunction' or 'Other.'" (Results). ^f2
- Of the events, "1,535 (14.4%) adverse events with significant negative patient impacts, including injuries (1,391 cases) and deaths (144 cases), and over 8,061 (75.9%) device malfunctions" (Results). ^f3

## Views
- The authors acknowledge that "The FDA MAUDE database, as a spontaneous reporting system, suffers from underreporting and inconsistencies". They nonetheless write: "We assumed that the rate of underreporting for injury and death events are low and are independent from the type of surgery, because the device manufacturers are required and monitored by the FDA to report serious injury and death events" (Methods). This is an assumption, not a measurement. They also say non-device-related events, "e.g., caused by human errors", are "less likely to be reported", so their per-procedure estimates "are likely to be lower than the actual numbers" (Limitations). ^v1
