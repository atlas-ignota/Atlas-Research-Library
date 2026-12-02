---
type: "source"
kind: "report"
title: "Mitigating Ransomware’s Impact: Investigative Cybercrime Series, Vol 1"
author: ["Arete","Cyentia Institute"]
issued: "2022-06-02"
publisher: "Arete and Cyentia Institute"
link: "https://areteir.com/resources/mitigating-ransomwares-impact-investigative-cybercrime-series-vol-1"
accessed: "2026-10-16"
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["Cybersecurity control effectiveness and insurance evidence"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Mitigating Ransomware’s Impact: Investigative Cybercrime Series, Vol 1

**Provenance.** Read the original 22-page PDF via the publisher landing page's [live HubSpot download](https://6288364.fs1.hubspotusercontent-na1.net/hubfs/6288364/Website/Other%20Reports/2022-06%20Arete_Vol%201_Mitigating%20Ransomwares%20Impact.pdf). Publication date checked on the landing page. Figures 7–9 and 18–20 visually checked against rendered pp. 10, 18–19. The controls/payment results are in this **Vol 1**, although Woods/Seymour cite the later **Reining in Ransomware**. No explicit redistribution prohibition or confidential notice found. Mitigating Ransomwares Impact - Arete and Cyentia 2022 - Full text

**Who is behind it.** Arete provides incident response, ransom negotiation, recovery and security services; Cyentia is a cyber research/data science firm. Cyentia analyzes Arete's sanitized engagement records. Cases and negotiation examples promote Arete's service, and customers who engage a negotiation firm are selected ransomware victims.

## Facts

- The report covers “1,288 completed” ransomware investigations (p. 3), from about 2.5 years beginning May 2019 (p. 4). The exact closing date and control-subgroup Ns are absent. Unfinished later engagements create an apparent late-2021 falloff. Original investigation records, published June 2022. ^f1
- “Presence of backups” is compared with payment outcomes in Figures 7 and 18 (pp. 10, 18). Payment likelihood was 83% with backups and 78% without; share of demand paid was 53.7% versus 54.4%. The report describes no measurable favorable difference. This measures claimed availability, not offline/immutable configuration, testing or recovery success. Original victim-conditional comparisons. ^f2
- “Ability to recover” separates successful from failed recovery: payment likelihood 65% versus 84%; demand fraction paid 38% versus 54% (Figures 8 and 19, pp. 10, 18). These are a 19 percentage point difference in payment likelihood and 16 points in demand fraction using rounded plot values; neither is total loss reduction. Original comparisons, same selected victim series. ^f3
- “MFA implementation” on at least VPN, email or administrator accounts was associated with 69% payment likelihood versus 81%, and 35% versus 55% of ransom demand paid (Figures 9 and 20, pp. 10, 19). No adjusted prevention effect is estimated; all are already ransomware cases. Original investigation-record comparison. ^f4

## Views

- Arete/Cyentia recommend proving successful recovery rather than merely recording backup ownership. They explicitly question whether the favorable MFA/payment association reflects other characteristics of MFA-adopting organizations (p. 10). Their causal explanation is uncertain. ^v1

## Summary
This source connects operational recovery and recorded controls with ransom behavior, rather than with the chance of an incident. It is useful precisely because it distinguishes nominal backups from an outcome that matters during response. Presence alone is not associated with lower payment likelihood or demand fraction in these cases; successful recovery is associated with both. That does not establish that backup engineering is useless. It shows that an undifferentiated ownership variable poorly captures whether a victim can restore service.

MFA adoption is also associated with less payment despite the attackers already having entered. The authors acknowledge that this may reflect broader security maturity. Successful recovery itself is postincident: lower attack severity, exfiltration threats, and other defenses may affect both recovery and willingness to pay. It cannot be used as an ex ante randomized control variable. The plots show interval bars but do not document their confidence level or construction, and subgroup sample sizes are missing.

Executive-summary descriptions of 12.5% and 19.7% lower payment probability should not silently be repeated as relative risk reductions. The displayed 69/81 and 65/84 percentages imply differences of about 12 and 19 percentage points; any more precise conversion requires the unpublished underlying values. The demand-fraction comparison is likewise not an absolute dollar saving: demands differ across attackers and victims, and total financial harm includes restoration, interruption and other costs.

## Key numbers

- 1,288 completed ransomware cases; approximately May 2019–late 2021, exact end unspecified (pp. 3–4).
- Payment: backups 83/78%; recovery success/failure 65/84%; MFA 69/81% (p. 10).
- Demand paid: backups 53.7/54.4%; recovery 38/54%; MFA 35/55% (pp. 18–19).

## Methods and limits
Investigation records; backup presence characterized as claimed, exact MFA validation unspecified, recovery observed during response. No randomized adoption, matching, multivariable adjustment or selection correction disclosed. Conditional on victimization and engagement, with incomplete later cases. No offline-backup, segmentation, utility or OT-specific causal effect.
