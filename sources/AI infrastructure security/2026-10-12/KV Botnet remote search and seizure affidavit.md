---
type: source
kind: report
title: "Affidavit in Support of an Application under Rule 41(b)(6)(B) for a Search and Seizure Warrant: Specified Routers in the United States Infected with KV Botnet Malware"
author: ["Federal Bureau of Investigation"]
publisher: "U.S. District Court, Southern District of Texas; released by U.S. Department of Justice"
link: "https://www.justice.gov/opa/media/1336416/dl?inline="
report-number: "Case 4:23-mc-5530; redacted affidavit"
accessed: 2026-10-12
tier: 1
areas: ["AI infrastructure security"]
topics: ["Legal authorities to take down a rogue AI deployment","Botnet and malware takedowns","Court-authorized remote malware removal"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Affidavit in Support of an Application under Rule 41(b)(6)(B) for a Search and Seizure Warrant: Specified Routers in the United States Infected with KV Botnet Malware

**Provenance.** Redacted FBI affidavit and attachments, read from the DOJ-hosted PDF (printed pp.1–11, Attachments A/B). Found from the January 2024 KV disruption announcement. Signature/date content is not legible in extracted text, so no affidavit issue date is assigned.

**Who is behind it.** A sworn FBI application presenting the government's probable-cause and legal theory, not a contested appellate holding. Individual agent identity is redacted. [DOJ's 2024-01-31 announcement](https://www.justice.gov/archives/opa/pr/us-government-disrupts-botnet-peoples-republic-china-used-conceal-hacking-critical) reports execution in December 2023.

## Facts
- The claimed predicate offences are §1030(a)(5)(A) and conspiracy (§371), and the filing invokes Rule 41(b)(6)(B) (¶¶5–10). Paragraph 17 treats "installation of unauthorized malware" as impairment of router integrity (p.6). Original FBI legal/factual allegation as of the 2023–24 operation; checked 2026-10-12. ^f1
- The FBI proposes a "less intrusive, remote means" of seizure using malware commands to delete it (¶21, p.8), plus reversible communications changes and stopping the malicious VPN (¶¶22–24). Original operational plan; same date. ^f2
- Attachment B "does not authorize the seizure of any tangible property" (printed attachment p.2); legitimate content copying is also excluded except specified actions. Original scope text; same date. ^f3
- The application requests repetition over "14 days" (¶25, p.10); mitigation commands are reversible by restart (¶22, p.9). Original plan, not measured execution duration. ^f4

## Views
- FBI argues victims' routers are criminal instrumentalities despite innocent ownership (¶19 and footnote 3, pp.6–7), citing search/seizure precedents. This is an applicant's argument accepted operationally according to DOJ's release; the affidavit alone does not establish every future deletion's legality. ^v1

## Summary
This is the clearest counterexample to the claim that a US takedown must be based on fraud, wiretapping or DDoS. The specified offences are unauthorized computer damage and conspiracy. The botnet's proxy function concealed further intrusions, but infection itself supplied the integrity-damage allegation. The filing connected many US victims to Rule 41's dispersed-computer venue provision.

It also shows how law enforcement framed deletion as seizure. Taking physical routers would disrupt innocent owners, so the requested intervention interfered with hostile control remotely. The proposed scope identified infected US routers, used botnet-specific functionality, deleted specified malware, blocked its communications and stopped its VPN process. Testing and reversibility were part of the justification. This was not a general repair service: other malware, legitimate software and content were outside the requested operation.

The analogous package would need an offence theory, evidence of compromised systems, precise target selection and narrowly justified execution. The case offers little direct support for intervention against an agent using an authorized paid account or a owner-approved replica. It also does not demonstrate cross-border jurisdiction over every infected router or durable eradication after restart.

## Key numbers
- More than five judicial districts identified: ¶18, p.6.
- Fourteen-day proposed repetition window: ¶25, p.10 (^f4).
- U.S.-based target boundary: Attachment A, printed attachment p.1.

## Methods and limits
Read the affidavit, not a full contested docket. [Supplemental/other released affidavit](https://www.justice.gov/opa/media/1336421/dl?inline=) belongs to the same proceeding and is retained here as another version/filing, not a second source note. Actual issued orders, returns and litigation would improve verification. Operational success is reported separately by DOJ.

## Reading addition — 2026-10-16, codex-1, gpt-6

**Provenance.** Re-read original technical/testing/notice passages in preserved full text, ¶¶18,20–30. Supplemental same-proceeding affidavit https://www.justice.gov/opa/media/1336421/dl?inline= was also consulted; it is retained with this work rather than duplicated.

### Facts

- **Denominator vague.** ¶18 identifies "hundreds of SOHO routers infected" (p.6), not an exact inventory with a matched confirmed-clean total. Identification commands return node/parent connection metadata through botnet functionality (¶20). Original operation-era FBI account, 2023–24. ^c1-20261016-f1
- **Tested equipment boundary.** ¶21 says testing covered "every type of Cisco and NetGear router" identified in the botnet (p.8), the overwhelming majority of infected routers; deletion found not to affect legitimate files/information. No complete model list, test count or independent review given. Original predeployment assertion, 2023–24. ^c1-20261016-f2
- **Intended narrow service preservation.** ¶23 stops the malicious VPN and explicitly spares "any legitimate VPN process installed by the owner" (p.9). ¶24 reports internal test success and excludes content/other malware remediation. No target-level post-delete scan, health check or positive completion receipt is specified. Original procedure/assertion, 2023–24. ^c1-20261016-f3
- **Reversal and notice.** Restart undoes protections (¶22, pp.8–9); ¶27 requests notice delay "up to 60 days" (pp.10–11), and ¶30 routes warrant/receipt through victim ISPs plus public explanation of reversal. These are requested procedures, not a verified issued sixty-day condition or proof of owner receipt. Original filing, 2023–24. ^c1-20261016-f4

### Views and limits

[[KV botnet completion announcement (DOJ 2024)]] reports hundreds removed; it does not publish a precise completed-clean fraction or independent preservation audit. [[KV-botnet - do not call it a comeback (Lumen 2024)]] provides external activity/recovery evidence, but its repeated payload contacts and JDY traffic reduction are different populations/endpoints. They cannot serve as the FBI's failure or cleaning rate. ^c1-20261016-v1
