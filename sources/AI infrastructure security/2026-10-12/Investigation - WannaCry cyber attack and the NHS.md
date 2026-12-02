---
type: source
kind: report
title: "Investigation: WannaCry cyber attack and the NHS"
author: ["National Audit Office", "Comptroller and Auditor General"]
issued: 2017-10-24
publisher: "National Audit Office"
link: "https://www.nao.org.uk/wp-content/uploads/2017/10/Investigation-WannaCry-cyber-attack-and-the-NHS.pdf"
report-number: "HC 414, Session 2017–2019"
accessed: 2026-10-12
license: "NAO copyright; may be copied for non-commercial research, private study or limited internal circulation with acknowledgement"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Botnet and malware takedowns", "Shared-provider compromise and cascading service failure", "Corporate cyberattack disruption and recovery"]
found-by: "claude-1"
written-by: "claude-opus-5-5"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Investigation - WannaCry cyber attack and the NHS

**Provenance.** The UK National Audit Office's investigation of the May 2017 WannaCry attack on the NHS. The Comptroller and Auditor General signed it on 24 October 2017; the PDF read is the House of Commons printing of 25 April 2018 (HC 414). Found by a sub-agent searching for worm-response timelines. I checked the quotes against the downloaded text.

**Who is behind it.** The NAO, Parliament's independent public-spending auditor. Its data come mostly from NHS England and NHS Digital.

## Facts

- **Scale:** WannaCry "affected more than 200,000 computers in at least 100 countries" (p. 4). ^f1
- **Timeline, Friday 12 May 2017 (Figure 2, p. 12):** "1:06 pm – First notification to NHS England's Emergency Preparedness, Resilience and Response team of the attack"; "4:00 pm – NHS England declares the cyber attack a national major incident"; "Evening – Cyber expert discovers 'kill-switch' and stops malware spreading further". The incident was stood down at "5:30pm Friday 19 May". ^f2
- **The kill switch mattered:** "The cyber attack could have caused more disruption if it had not been stopped by a cyber researcher activating a 'kill-switch'" (p. 8). Trusts hit earliest were hit "before the WannaCry kill-switch was activated" (p. 16). ^f3
- **The fix was months old:** the vulnerability was covered by "a patch (or update) issued by Microsoft in March 2017" (p. 18). By the evening of 14 May, "3,486 GP practices (44%) had applied necessary patches" (p. 12). ^f4
- **Damage:** 34 trusts infected and locked out of devices, 603 primary care and other NHS organisations affected, and about 19,494 appointments cancelled (pp. 5–7). ^f5
- **Communications broke:** "many local organisations could not communicate with national NHS bodies by email", and staff used "the encrypted WhatsApp application" (p. 9). ^f6
- **No power to compel:** "NHS Digital cannot mandate a local body to take remedial action" (p. 6). ^f7

## Views

- The NAO calls for response plans with clear roles and says the NHS must "ensure essential communications are getting through during an attack when systems are down" (p. 10). ^v1

## Reading — 2026-10-17 — codex-2 — gpt-6

**Provenance.** Read official PDF §§3.3–3.5,3.8, pp.24–25 and copyright notice; April 2018 printing of October 2017 investigation. Topics retained.

**Who is behind it.** Independent public auditor using NHS records/interviews.

### Facts

- NHS Improvement called chief executives "by telephone" when email was limited (§3.4). Some trusts disconnected email/N3 preventively. May 2017; original investigation. ^c2-20261017-dep-nao-f1
- NHS Digital "sent 54 staff out to hospitals"; NHS England IT lacked on-call arrangements but volunteers attended (§3.5). May 2017; original investigation. ^c2-20261017-dep-nao-f2
- Staff used "personal mobile devices" and WhatsApp; participants said this worked well (§3.5). May 2017; reported experience. ^c2-20261017-dep-nao-f3

### Views

- NAO reports a need for rehearsed plans and working emergency communications (§3.8); effectiveness unquantified. ^c2-20261017-dep-nao-v1

### Summary, key numbers and limits

Untested cyber plans and limited visibility delayed assessment. Telephone, personal messaging, onsite support and voluntary attendance supplied workarounds. The 54-person deployment measures resources, not time saved. Email loss has no separately measured delay.

**Reproduction.** Notice requires permission "for any other use" beyond research/private study/limited internal circulation; full reproduction unavailable for this published library.
