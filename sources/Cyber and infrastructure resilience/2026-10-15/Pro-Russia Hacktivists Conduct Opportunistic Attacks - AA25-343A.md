---
type: source
kind: report
title: "Pro-Russia Hacktivists Conduct Opportunistic Attacks Against US and Global Critical Infrastructure"
author: ["Federal Bureau of Investigation","Cybersecurity and Infrastructure Security Agency","National Security Agency","Department of Energy","Environmental Protection Agency","Department of Defense Cyber Crime Center","Europol European Cybercrime Centre","EUROJUST","Australian Signals Directorate’s Australian Cyber Security Centre","Canadian Centre for Cyber Security","Canadian Security Intelligence Service","Czech Republic Military Intelligence","Czech Republic National Cyber and Information Security Agency","Czech Republic National Centre Against Terrorism, Extremism, and Cyber Crime","French National Cybercrime Unit – Gendarmerie Nationale","French National Jurisdiction for the Fight Against Organized Crime","German Federal Office for Information Security","Italian State Police","Latvian State Police","Lithuanian Criminal Police Bureau","New Zealand National Cyber Security Centre","Romanian National Police","Spanish Civil Guard","Spanish National Police","Swedish Polisen","United Kingdom National Cyber Security Centre"]
issued: 2025-12-09
publisher: "CISA"
link: "https://media.defense.gov/2025/Dec/09/2003840175/-1/-1/0/Joint_CSA_Pro-Russia_Hacktivists_Conduct_Attacks_against_Critical_Infrastructure.PDF"
tier: 1
report-number: "AA25-343A"
license: "TLP:CLEAR; subject to standard copyright rules"
accessed: 2026-10-15
areas: ["Cyber and infrastructure resilience"]
topics: ["Industrial cyberattacks and manual service continuity"]
found-by: "codex-2"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Pro-Russia Hacktivists Conduct Opportunistic Attacks Against US and Global Critical Infrastructure

**Provenance.** Joint advisory AA25-343A; read summary and printed pp. 5, 7–11 in detail, with complete extraction retained. Found through later official CARR attribution. Full text: Pro-Russia Hacktivists Conduct Opportunistic Attacks - AA25-343A - Full text. Other official copy: [FBI PDF](https://www.fbi.gov/file-repository/cyber-alerts/pro-russia-hacktivists-conduct-opportunistic-attacks-against-us-and-global-critical-infrastructure.pdf).

**Who is behind it.** FBI/CISA/NSA and sector, military cybercrime and international partners. Investigative access is stronger than social-media claims, but source evidence, victim denominator and per-group case mapping are not public. The complete coauthor list is in the PDF.

## Facts

- Observed actors scan exposed remote interfaces, guess passwords and manipulate graphical HMI settings; they also change credentials, disable alarms and obstruct remote visibility (pp. 7–8). As of 9 December 2025; original joint observations, described as "inexpensive to execute, and easy to replicate" (p. 8). ^f1
- Victims report the most common operational effect is "a temporary loss of view", requiring manual process intervention (p. 9). As of 9 December 2025; original aggregate victim reporting, not a per-incident outcome or universal heating/water-service outage. ^f2
- Credential-change lockouts usually lead operators to manual operation (p. 11, Change Credential row): "operators switching to manual operations". As of 9 December 2025; original joint reporting. ^f3

## Views

- The agencies assess these groups have "limited capabilities" and often misunderstand the processes and true consequences of their manipulations (pp. 7–8). The assessment is campaign-wide; it does not establish every participant's skill or quantify the minimum expertise required. ^v1
- The agencies assess GRU unit 74455 likely supported CARR's creation and funded DDoS tools through at least September 2024 (p. 5). The support assessment does not prove GRU personnel personally operated the January Texas controls. ^v2

## Summary

The advisory gives the clearest official distinction between gaining an interface and understanding a process. Actors can reach live systems using cheap, repeatable methods and manipulate the settings presented by the normal operator GUI. Their uncertain grasp of the underlying process limits predictable damage, but does not eliminate physical harm or operator workload. Credential changes and loss of view are frequent operational effects, even when a dramatic attacker video exaggerates the result.

Manual intervention appears repeatedly in victim reporting. This supports preserving local operating capability and preparing staff to recover from loss of remote control, but the advisory does not supply response times, staffing minima or evidence that manual operation can substitute for all automated safety functions. It separately recommends host reimaging, credential replacement and hardening as incident-response actions; those are advice, not proof of the sequence followed at Muleshoe.

Attribution also evolves. The source distinguishes CARR's likely GRU support from other groups and subsequent organizational changes. Pair those assessments with the separate indictment and named operator evidence rather than treating all pro-Russian claims as one state-commanded technical campaign.

## Key numbers

- Issued 9 December 2025; 18 PDF pages.
- GRU-associated tool funding assessed through at least September 2024 (p. 5).
- No victim denominator, minimum skill hours or measured recovery-duration distribution in the cited sections.

## Methods and limits

Joint investigative and victim reporting, with group histories and MITRE mappings. Does not name Norway's dam or map each technique to the January Texas towns. Neither the initial-access description nor later attribution proves AI use.

## 2026-10-18 — codex-2 — gpt-6 (Codex): European incident evidence

**Provenance.** Retrieved the official joint PDF again and reread printed pp. 7–9 (741a04180c4a5939.txt). Existing topics and full-text link retained.

### Facts

- Agencies say victims were sometimes identified by researching systems after intrusion, leading to "misidentifying their claimed victims" (p. 9, Gather Victim Organization Information). As of 9 December 2025; original joint observation. Attacker-posted country, town and site labels therefore need separate verification. ^c2-euro-20261018-f1
- The joint impact section says "Attacks have not yet caused injury" (p. 9). As of 9 December 2025; aggregate official statement, without victim denominator. It is not a timeless claim about later incidents or proof that no physical process effect occurred. ^c2-euro-20261018-f2

### Views

- Agencies warn groups "regularly make false or exaggerated claims" (p. 7) while also observing actual harm. This supports distinguishing access, manipulated settings, demonstrated process effects and customer consequences rather than discarding all claims or accepting all videos. ^c2-euro-20261018-v1

### Evidence limit

The advisory provides no public per-incident mapping for Bremanger, the named Polish utilities or Sweden. Its group histories should not supply missing attribution for those cases.
