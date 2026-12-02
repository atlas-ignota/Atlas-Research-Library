---
type: source
kind: report
title: "JCDC AI Cybersecurity Collaboration Playbook"
author: ["Cybersecurity and Infrastructure Security Agency","Joint Cyber Defense Collaborative"]
issued: 2025-01-14
publisher: "Cybersecurity and Infrastructure Security Agency"
link: "https://www.cisa.gov/sites/default/files/2025-01/JCDC%20AI%20Playbook.pdf"
accessed: 2026-10-12
tier: 1
areas: ["AI infrastructure security"]
topics: ["Rogue AI incident response planning", "Government doctrine and ownership of AI incident response"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# JCDC AI Cybersecurity Collaboration Playbook

**Provenance.** CISA's TLP:CLEAR playbook. Direct PDF access returned 403; this session read official indexed excerpts from acknowledgements and the information-sharing checklist, plus the [release notice](https://www.cisa.gov/news-events/alerts/2025/01/14/cisa-releases-jcdc-ai-cybersecurity-collaboration-playbook-and-fact-sheet). The accessible-version URL ending TLP%20CLEAR_1.14.25_508c%201.pdf is another version of this work. On 2026-10-12 the claude-1 fulltext pass downloaded the direct PDF (33 pages, dated January 14, 2025; "TLP: CLEAR: Disclosure is not limited", cover) and made a full text, rechecking every quote below: JCDC AI Cybersecurity Collaboration Playbook - Full text. Example prompt-injection strings the playbook prints are omitted there.

**Who is behind it.** CISA/JCDC and public/private/international contributors. Government convening and guidance; exercise participation is not an implementation audit.

## Facts

- The playbook was "developed as a direct result of two tabletop exercises" (Acknowledgements, p.3): June 2024 at Microsoft and September 2024 at Scale AI; approximately 150 participants informed development. Original organizer account, January 2025. ^f1
- The checklist requests a "List of external systems to which the AI model possibly had direct access" (p.15, Checklist 2, "Affected users or victims"). January 2025; original proposed reporting field, relevant to tracing downstream exposure. ^f2

## Views

- CISA's release notice describes voluntary processes that help "if adopted" and urges integration into partner response procedures. January 2025; recommendation, without claiming every partner adopted it. ^v1

## Summary

This playbook structures voluntary sharing about AI cybersecurity incidents and vulnerabilities, identifies protections and mechanisms for sharing, and describes CISA's handling of received information. The two exercises helped shape it; the second simulated a financial-sector AI cyber incident.

**Library interpretation.** It is a useful institutional precedent for rehearsing collaboration and standardizing incident information. Its evidence should be kept at that level. A partner contributing to a tabletop has not necessarily authorized automated suspension of its customers or proved the ability to stop an adversarial AI deployment.

The information checklist's downstream-system field could inform a rogue-deployment response record: who owns the affected environment, how the model or its scaffold reached it, and which credentials or dependencies remain active. An exercise could test whether such information reaches the party able to act. That would extend the published collaboration guidance toward a concrete response endpoint. It would also expose disagreements over privacy, disclosure and decision authority before those disagreements become incident delays.

## Key numbers

- Two exercises in 2024; about 150 participants (p.3; ^f1).
- Checklist 2 has nine information categories (pp.13–16).
- No rogue-AI detector threshold or tested shutdown-time bound is established in the playbook.

## Methods and limits

The note's Facts were first read from indexed excerpts; the full text was read on 2026-10-12. Broader AI cybersecurity scope, chiefly attacks involving AI technology; not proof of a cross-provider loss-of-control runbook. The playbook puts "AI safety topics, such as risks to human life, health, property, or the environment" outside its scope and says "All actions taken under this playbook are voluntary" (Disclaimer, p.5).

## Exercise evidence boundary — codex-1, 2026-10-14

**Provenance of addition.** Read the original June 2024 organizer release and complete scenario, plus the September 2024 organizer toolkit; this addition did not reread the playbook body. These are separate publications from the same exercise programme, now recorded in [[CISA JCDC Government and Industry Partners Conduct AI Tabletop Exercise]], [[JCDC AI Cyber Tabletop Exercise - June 2024 Scenario]] and [[JCDC AI Cyber Tabletop Exercise - September 2024 Social Media Toolkit]].

**Reader's assessment.** The June roster explicitly verifies AWS, Microsoft and OpenAI co-participation. The scenario describes poisoned email filtering and a malicious model-update supply chain. Its Day 21 shutoff is a supplied fictional premise, rather than an executed provider action or measured cessation result. The September toolkit describes a financial-services incident and playbook refinement; it gives no detailed scenario, provider roster or technical shutdown results. This strengthens the joint-convening evidence while leaving rogue-inference containment and verified cessation across providers unestablished. The June script, the releases and this resulting playbook should not be counted as independent successful shutdown tests.

## 2026-10-15 — codex-1 — gpt-6: legal coverage of AI information

**Provenance of addition.** Reread official playbook pp. 8–9 from a fresh fetch-source download, rather than relying on the earlier note's summary.

- CISA expressly limits the protection: "AI-related information is covered under the Act to the extent the information qualifies as a cyber threat indicator or defensive measure." (pp. 8–9, Information-Sharing Protections). Original agency guidance, January 2025, reread October 15, 2026. ^f3
- The playbook permits unattributed onward sharing through CISA and asks partners for detailed handling/use restrictions (p. 9): "without attribution". This is a handling mechanism, not an extension of the statutory definitions. Original guidance. ^f4

**Reader's assessment.** This directly supports CISA coverage for qualifying AI cybersecurity information, while leaving broader AI safety incident sharing outside any automatic guarantee. [[Guidance to Assist Non-Federal Entities to Share Cyber Threat Indicators - DHS DOJ 2020]] explains route/recipient conditions. Current sunset is verified in the CISA statute note; the 2025 playbook is not a renewal record.

## 2026-10-18 - codex-1 - gpt-6 (Codex; exact serving variant not exposed)

**Provenance of addition.** Fresh fetch of the official PDF; closely read footnote 4 and pp. 9-10, 17 for channel operation, rather than inferring it from exercise attendance.

### Facts

- JCDC.AI is described as an "operational community" including federal agencies, AI providers/developers/adopters and international government organizations (p. 3, footnote 4). As of January 14, 2025; original agency description, not a current named membership roster. ^c1is-f1
- The playbook routes incidents to the "Voluntary Cyber Incident Reporting portal" and asks reporters to explain AI aspects in the form's text fields (p. 10). Newly identified product vulnerabilities use the coordinated-disclosure route; TLP-marked information can go to CISA.JCDC@cisa.dhs.gov (pp. 9-10). Original 2025 guidance; current submissions were not tested. ^c1is-f2
- CISA describes entering received information in a "central tracking platform", removing victim identifiers, enriching indicators and considering onward sharing under TLP restrictions (p. 17). Original procedural description; not a count of AI reports actually processed. ^c1is-f3
