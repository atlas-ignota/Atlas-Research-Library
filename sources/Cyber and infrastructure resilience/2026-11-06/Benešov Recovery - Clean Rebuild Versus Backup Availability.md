---
type: source
kind: paper
title: "The Cybersecurity of Healthcare: The Case of the Benešov Hospital Hit by Ryuk Ransomware, and Lessons Learned"
author:
  - Filipec, Ondřej
  - Plášil, David
issued: 2021-06-15
publisher: Obrana a strategie (Defence & Strategy)
link: http://dx.doi.org/10.3849/1802-7199.21.2021.01.027-052
doi: 10.3849/1802-7199.21.2021.01.027-052
accessed: 2026-11-06
license: CC BY 4.0 (publisher bibliography metadata)
tier: 2
areas:
  - Cyber and infrastructure resilience
topics: ["Application recovery, backup access and failure recurrence"]
found-by: codex-1
written-by: gpt-6
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# The Cybersecurity of Healthcare: The Case of the Benešov Hospital Hit by Ryuk Ransomware, and Lessons Learned

## Provenance

Participant case study found in the dot draft; original English PDF and recovery chronology read. Its printed p.27 says published online 15 June 2021, overriding the helper’s 20 June date. The document subtitle supplements the helper’s abbreviated main title; the DOI identifies the same work. Followed its apparent recovery-percentage citation into the original Shabu interview.

Read edition: [https://www.obranaastrategie.cz/filemanager/files/1492295.pdf](https://www.obranaastrategie.cz/filemanager/files/1492295.pdf).

## Who is behind it

Filipec is at Palacký University Faculty of Law, Department of Politics and Social Sciences; Plášil heads hospital Information Technologies and Healthcare Technics. Jean Monnet Network Project funding acknowledged on p.28. Participant account with one response-team member; source restricts some incident details for investigative/security reasons.

## Facts

- After the 11 December 2019 attack, staff initially expected backup restoration within "two or three days". The authors report NUKIB advice to treat backups as infected until the intrusion time was known; this precaution is not a demonstrated failed restore. (p.42, The First Five Days). As of 2021-06-15; original author research/account. ^f1
- The new-domain recommendation is dated "Monday 16 December"; STAPRO/LEKIS launch is dated "On Friday, 20 December". The authors report reinstalling approximately "400 computers out of 600" and restoring main systems in five days; that clock concerns rebuilding rather than complete recovery from the attack. (pp.42–44, Mid-term Response and Recovery). As of 2021-06-15; original author research/account. ^f2
- The introduction says key systems recovered "within a week", while p.42’s four-day wording does not align clearly with its dated recommendation and the detailed chronology. The source does not establish a single unambiguous recovery duration. (pp.29,42,44). As of 2021-06-15; original author research/account. ^f3
- The paper reports "70% of the systems" online on 20 January 2020. This repeats cited media: the apparent original Shabu interview was published 16 January and reports 60–70% at an interview held Monday. The later date/precision is unsupported by that citation; separate intranet/personnel components reportedly remained incomplete a year later. (p.46, Mid-term Response and Recovery; footnotes 55–56). As of 2021-06-15; Repeats [Shabu’s interview](https://www.lidovky.cz/domov/ukliknuti-stalo-nemocnici-v-benesove-40-milionu-kyberutok-zacal-kliknutim-na-prilohu.A200115_201359_ln_domov_vlh), independently read; one-year residual status is the participant account. ^f4

## Views

- Filipec and Plášil recommend separate data/station backups and a prioritized recovery plan. They describe security improvements from clean rebuilding, but do not provide independent eradication tests, a corrective retest protocol or evidence of present readiness. ^v1

## Summary

The paper reconstructs the Benešov hospital’s December 2019 Ryuk response using the experience of a coauthor who led hospital IT, alongside public reporting. It distinguishes early containment, the decision to rebuild a clean domain, restoration of major applications and longer-term infrastructure work. Staff had expected to recover from backups quickly, but treated them as potentially infected while the intrusion timeline was uncertain (p.42). This explains a clean rebuild decision rather than documenting a failed backup test.

The detailed chronology places the new-domain decision on 16 December and pharmacy/main-system restoration on 20 December. Approximately 400 of 600 computers were reinstalled (pp.42–44). Other phrases in the paper imply different clocks, so they should not be merged into one recovery duration.

The paper’s approximately 70%-online claim for 20 January cites media (p.46). Its apparent original interview, published 16 January, instead describes 60–70% at a Monday interview. That mismatch remains explicit, with the interview separately recorded. The source also describes components unfinished a year later. As a participant account, it is useful for sequencing operational decisions, while its selective disclosure, source inconsistencies and absence of independent assurance tests constrain conclusions about complete recovery or lasting security.

## Key numbers

- Approximately 400 of 600 computers reinstalled in the main rebuilding sequence (p.44).
- Paper: approximately 70% on 20 January 2020 (p.46); cited interview: 60–70% at a Monday interview published 16 January.

## Methods and limits

- Participant account with some investigative/security details withheld; not an independent incident audit.
- Footnote references are stale: the Shabu entry is numbered 43 while preceding reference text says 41. Citation recovery does not validate its later date.

## Related source

[[Benešov Recovery Interview - Partial ICT Service in January 2020]] records the original interview and its earlier recovery snapshot.
