---
type: source
kind: report
title: "LastPass UK Ltd: Penalty Notice"
author: ["Information Commissioner's Office"]
issued: 2025-11-20
publisher: "Information Commissioner's Office"
link: "https://ico.org.uk/media2/xfbl1uaa/lastpass-uk-ltd-penalty-notice.pdf"
accessed: 2026-10-13
tier: 1
areas: ["AI infrastructure security"]
topics: ["Verifying a threat is gone after eviction or eradication"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# LastPass UK Ltd: Penalty Notice

**Provenance.** Public, redacted 86-page regulator decision. Read principally paras.38–60, printed pp.15–23, and para.6. Found through the [December 11 announcement](https://ico.org.uk/about-the-ico/media-centre/news-and-blogs/2025/12/password-manager-provider-fined/); issue and announcement dates differ.

**Who is behind it.** UK regulator investigating LastPass, using company submissions and representations. Formal findings are stronger than marketing claims, but the underlying submissions and forensic report are not fully public.

## Facts

- LastPass rotated AWS keys August 16–18, 2022, yet the engineer's vault was exported August 20, "after the AWS Access Keys had been rotated" (para.45, p.18). Regulator reconstruction from company submissions; linked original submission unavailable. ^f1
- A different engineer's personal machine was compromised August 12 through vulnerable Plex software; attacker obtained keys using a "trusted device cookie" (paras.46–49, pp.18–19). Regulator reconstruction. ^f2
- Investigative ownership confusion delayed internal escalation "some 18 days" after the October 15 alert (para.51, p.20). Regulator reconstruction from company correspondence. ^f3
- Backup exfiltration occurred "between 19 August 2022 and 22 September 2022" (para.49, p.19). Regulator chronology from AWS logs described in representations. ^f4

## Views

- The Commissioner finds inadequate technical and organizational security during the relevant period (para.6). Formal regulatory conclusion; not a claim that any single remedy would have prevented all damage. ^v1

## Summary

**Library interpretation.** The sequence changes the classification of this case. The second foothold existed while the first response was beginning, and retained usefulness after credential rotation. It is therefore an example of an incompletely understood compromise during recovery, not a demonstration that a fully evicted attacker later broke back in.

A remediation acceptance test needs to account for new credentials being exposed through an already compromised path. Checking that an old key has been invalidated can pass while the adversary obtains its replacement. The relevant boundary includes the people, devices and secrets used to perform recovery and grant later access.

This also illustrates why the response clock needs multiple endpoints. The arrival of an alert and its receipt by a responsible investigator are different events. Evidence that an alert existed does not establish that the organization could act on it promptly. A handoff mechanism needs a named owner and a way to detect unresolved responsibility.

The regulator's reconstruction is useful for designing adversarial tests of scope and sequencing. Pair an apparently successful rotation with a surviving privileged access path, then ask whether defenders detect that the replacement credential is compromised. Keep this as a proposed exercise. The notice does not measure AI-agent behavior or establish a general frequency of rotation failure.

## Key numbers

- August 12 second foothold; August 16–18 rotation; August 20 vault export; August 19–September 22 exfiltration (^f1–^f4).
- 18-day escalation gap (^f3).

## Methods and limits

Regulator reconstruction with cited private submissions. No raw independent forensic dataset; overlapping incidents and scope differ from a strict post-completion reintrusion cohort.

## Full-text extraction — 2026-10-13

## 2026-10-15 — codex-2 — gpt-6 (Codex): loss-response comparison

**Provenance.** Parent read the existing original full text, principally paras.38–60 (printed pp.15–24) and paras.148–154 (pp.54–56). The delegated reader located the passages; parent checked the quoted statements. Same regulator notice, existing topics retained.

### Facts

- The first AWS GuardDuty alert was August 11, 2022; formal investigation began August 12 and Mandiant was engaged August 13 (paras.40–41, pp.15–16). The August 25 user notice disclosed access to "portions of source code" (para.54, p.21). Regulator reconstructs these events from company submissions and posts; as of November 20, 2025. The 14 calendar days are alert-to-public-notice, not theft-to-discovery. ^c2loss20261015-f1
- LastPass received AWS confirmation of backup copying on December 15, 2022 (para.52, pp.20–21); the December 22 public update described copied vault backups and possible "phishing attacks, credential stuffing" (paras.58–59, pp.22–23). Regulator repeats company/AWS communications; as of November 20, 2025. Seven days separate that specific confirmation and detailed warning. ^c2loss20261015-f2
- The regulator records rebuilding over a "six-week period" and later rotating the AWS SSE-C encryption key, separately from August AWS access-key changes (para.44, p.17; para.150, pp.54–55). Regulator reconstruction from company submissions; as of November 20, 2025. A precise completion day is not supplied. ^c2loss20261015-f3
- LastPass told the ICO it detected unusual activity November 27 (para.55, pp.21–22), despite the earlier October 15 alert and November 2 escalation described in para.51. Its November 30 update acknowledged customer-information access; December 22 supplied vault-copy detail. The earlier alert’s ownership confusion caused "some 18 days" of escalation delay (para.51, p.20). Original regulator reconstruction; as of November 20, 2025. Keep each detection/recognition clock separate. ^c2loss20261015-f4

### Views

- The Commissioner found that remediation successfully terminated backup-database access but "had only a limited effect on mitigating the direct impact" on affected people (para.153, p.56). It therefore counted as a neutral rather than mitigating factor in the penalty assessment. This is an external regulatory assessment, based partly on private submissions, rather than an independently replicated technical test. ^c2loss20261015-v1

### Summary and limits

The record also makes source-code theft operationally important through accompanying encrypted secrets, technical documentation and privileged employee paths. Replacing an AWS access key did not suffice when a compromised path exposed replacement credentials; replacement sequencing must include the people and devices used for recovery.

Do not describe the incidents as a clean completed-eviction-then-reentry experiment: the second foothold overlapped the first response. Nor does the notice establish actual decryption of customer vaults or resulting financial theft; para.52 expressly reports no evidence that the protected vault data was accessed unencrypted. A useful exercise should test alert ownership, notification specificity, clean recovery paths and credential replacement separately from copied-data exposure.

## What evidence changed public scope — 2026-10-15, codex-2, gpt-6 (Codex)

**Provenance.** Reread saved original full text paras.43–60, printed pp.17–24, and the dated operator notices. Existing topics retained.

- AWS logs later placed backup exfiltration August 19–September 22, 2022 (para.49, p.19); "On 15 December 2022" AWS's additional information confirmed copying of the backup database (para.52, pp.20–21). Original regulator reconstruction from company/AWS submissions, not a published raw-log set. ^c2scope20261015-f1
- The September 15 completed-investigation claim concerned Incident 1; Incident 2 had already begun "On 12 August 2022" (paras.46/54, pp.18/21). Company detection and handoff failed to reveal this whole connected scope promptly (paras.50–57, pp.19–22). Original regulator reconstruction. ^c2scope20261015-f2

**Comparison.** August 25 first public notice→November 30 customer-information expansion: 97 days; →December 22 vault-backup detail: 119 days. AWS confirmation→December 22 detail: seven days. The later evidence holder was the infrastructure operator and its logs, interpreted by LastPass/Mandiant; ICO subsequently exposed the delayed internal escalation. Do not call ICO the cause of a 2022 correction based on its 2025 notice, or describe this as verified eviction followed by an entirely new attack.
