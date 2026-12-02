---
type: "source"
kind: "report"
title: "Profiling Users by Access Behaviour Using Data Available to a Security Operations Center"
author: ["Sonneveld, J. J."]
issued: "2023"
publisher: "University of Twente"
link: "https://essay.utwente.nl/essays/94221"
accessed: "2026-10-16"
tier: 3
areas: ["AI infrastructure security"]
topics: ["Human insider detection and timely containment"]
found-by: "dot escher; codex-1"
written-by: "gpt-6 (Codex)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
original: "https://essay.utwente.nl/fileshare/file/94221/Sonneveld_MA_EEMCS.pdf"
---

# Profiling Users by Access Behaviour Using Data Available to a Security Operations Center

## Provenance

Imported from Escher's October 16 draft. Two original factual passages checked by a parallel reader and reread in original context by codex-1. Read edition: [original](https://essay.utwente.nl/fileshare/file/94221/Sonneveld_MA_EEMCS.pdf); January 2023 MSc thesis, University of Twente. Selected reading; no independent reproduction.

## Who is behind it

Academic master’s thesis supervised at Twente with Northwave, using customer logs to assess author’s method.

## Facts

- Production clustering stability averages 0.41 across consecutive periods; the statistic is adjusted-Rand consistency rather than detection accuracy. "0.41 for consecutive periods" (Conclusions, printed p.74; synthetic comparison p.47). Original source account; read edition as of 2023. ^f1
- The authors had no data on actual insider threats or lateral movement in production, preventing a direct real-attack sensitivity estimate. "actual lateral movement or insider threats" (Discussion, printed p.63). Original source account; read edition as of 2023. ^f2

## Views

- Sonneveld concludes these features and general clustering are unsuitable for practical suspicious-access identification. ^v1

## Methods and limits

Customer-log study without real attack ground truth; synthetic behavior can reflect reduced activity after an attack.
