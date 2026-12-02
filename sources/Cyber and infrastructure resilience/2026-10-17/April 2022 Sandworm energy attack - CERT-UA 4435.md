---
type: source
kind: report
title: "Кібератака групи Sandworm (UAC-0082) на об’єкти енергетики України з використанням шкідливих програм INDUSTROYER2 та CADDYWIPER (CERT-UA#4435)"
author: ["CERT-UA"]
issued: 2022-04-12
publisher: "CERT-UA"
link: "https://cert.gov.ua/article/39518"
accessed: 2026-10-17
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["Electric-grid cyber incident reporting and observed impacts"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
report-number: CERT-UA#4435
status: unreviewed
standing: noncanonical
---

# Кібератака групи Sandworm (UAC-0082) на об’єкти енергетики України з використанням шкідливих програм INDUSTROYER2 та CADDYWIPER (CERT-UA#4435)

**Provenance.** CERT-UA's original Ukrainian advisory CERT-UA#4435, found via ESET and targeted search. The normal page and fetch-source text are only an Angular shell. Read the actual article through the site's public API, https://cert.gov.ua/api/articles/byId?id=39518, with JSON requested. The SSSCIP English summary is a related official digest: https://cip.gov.ua/en/news/poperedzhena-masshtabna-kiberataka-na-energetichnii-sektor-ukrayini . No DOI/arXiv; bibliography from the returned article, dated 12.04.2022. The public advisory is preserved in the companion linked below; its reproduction basis is stated in the Converter notes.

**Who is behind it.** Ukraine's national incident response team, an original responder. Public wartime government account; no utility identity or underlying full forensic record. Acknowledges Microsoft and ESET.

## Facts

- The initial compromise was no later than February 2022: "не пізніше лютого 2022 року" (§Загальна інформація, attack-waves paragraph). Original; as of 2022-04-12. This gives a latest initial-entry bound, not a precise entry day or an OT-access date. ^f1
- Substation shutdown and enterprise disruption were planned for the evening of Friday 2022-04-08: "8 квітня 2022 року" (same paragraph). Original; as of 2022-04-12. ^f2
- CERT-UA says implementation of the malicious plan had been prevented: "вдалося запобігти" (same paragraph). Original responder claim as of 2022-04-12; does not quantify damage already done to IT or independently measure customer supply. ^f3
- The intended targets include high-voltage substations, Windows user/server/industrial workstations, Linux servers and active network equipment: "електричних підстанцій" and "активного мережевого обладнання" (§Загальна інформація, target list). Original; as of 2022-04-12. A target list does not prove each asset class was disabled. ^f4
- INDUSTROYER2 executables contained substation-specific parameters; the files' compilation date was 2022-03-23: "23.03.2022" (target list). Original malware metadata; as of 2022-04-12. Compilation is not deployment or initial compromise. ^f5
- Cross-segment movement used SSH tunnel chains, and remote commands used IMPACKET: "SSH-тунелів" and "IMPACKET" (movement paragraph). Original; as of 2022-04-12. ^f6
- Indicators, YARA rules and malware samples were sent to a limited set of partners and Ukrainian energy companies: "міжнародних партнерів" (sharing paragraph). Original completed sharing claim; as of 2022-04-12. The publicly described TLP:AMBER package is distinct from this public advisory; that private package was not obtained. ^f7

## Views

- CERT-UA attributes the operation to Sandworm/UAC-0082 in the title. The public note provides technical indicators and thanks responders, but does not expose the entire attribution chain or a numerical confidence estimate. ^v1

## Summary

The government advisory establishes a bounded chronology and the intended scope of a multi-system disruption. It places initial compromise no later than February and the planned attack on April 8 evening. INDUSTROYER2 targeted high-voltage substations using parameters embedded for the specific substations; CADDYWIPER targeted Windows systems, while destructive scripts targeted Linux equipment. Group policy distributed and scheduled the Windows wiper, with SSH tunnels providing movement between segments and IMPACKET remote execution.

The published outcome is prevention of the overall malicious plan, which should not be expanded into an assertion that nothing was compromised or damaged. The following day's government press-conference account separately acknowledges already-affected IT systems and recovery work: [[April 2022 grid attempt containment and sensors - SSSCIP briefing]]. The public alert reports subsequent sharing of technical material with partners and energy companies, but no verification of their resulting installations or procedures.

## Key numbers

No later than February 2022: initial compromise bound (f1). March 23: compilation (f5). April 8 evening: planned disruption (f2). April 12: public advisory, not detection or restoration (Provenance).

## Methods and limits

Public incident advisory and malware indicators. No initial-alert timestamp, initial access mechanism, customer interruption measurements, restoration duration, breaker-operation record or post-incident configuration audit. Keep its prevention claim alongside the disputed earlier-report account in [[April 2022 grid attempt disputed preliminary report - MIT Technology Review]].

## 2026-10-17 — codex-2 — gpt-6

**Full-text acquisition.** Preserved the public advisory through its official API. The companion states the reproduction basis and conversion limits. The ordinary page is an application shell; the article body and public indicators were verified separately. The private TLP:AMBER sharing package was neither retrieved nor reproduced. April 2022 Sandworm energy attack - CERT-UA 4435 - Full text ^ft-c2-20261017-1
