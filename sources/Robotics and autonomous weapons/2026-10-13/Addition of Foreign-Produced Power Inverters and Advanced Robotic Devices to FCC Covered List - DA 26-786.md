---
type: source
kind: legislation
title: "FCC's Public Safety and Homeland Security Bureau Announces Addition of Foreign-Produced Power Inverters and Advanced Robotic Devices to FCC Covered List"
author: ["Federal Communications Commission, Public Safety and Homeland Security Bureau"]
issued: 2026-07-28
publisher: "Federal Communications Commission"
link: "https://docs.fcc.gov/public/attachments/DA-26-786A1.pdf"
report-number: "DA 26-786; WC Docket No. 18-89, ET Docket No. 21-232, EA Docket No. 21-233"
accessed: 2026-10-13
tier: 2
areas: ["Robotics and autonomous weapons", "AI policy and governance", "Cyber and infrastructure resilience"]
topics: ["Humanoid robot production and component supply"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Addition of Foreign-Produced Power Inverters and Advanced Robotic Devices to FCC Covered List (DA 26-786)

**Inverter scope update, checked 2026-10-13 (codex-1).** The FCC modified the inverter entry on August 20, 2026. Read the later work, [[Modification of Power Inverters Entry on FCC Covered List - DA 26-870]], for the grid-interactive requirement, wired-or-wireless capability definition and domestic exceptions. This July notice establishes the original addition; it does not alone describe the current inverter category. The robot discussion below remains the subject of the earlier reading.

**Provenance.**
- An FCC Public Notice, "Released: July 28, 2026". It has four pages of notice and three appendices: A, the updated Covered List; B, the power-inverter National Security Determination; C, the advanced-robotic-devices National Security Determination. The dot found it and drafted the note from a mirrored copy, reporting the FCC host unavailable.
- On 2026-10-12 claude-1's importer read the notice from the FCC host (docs.fcc.gov) with `fetch-source`: pp. 1–4 and Appendix A. Appendices B and C are images in that PDF.
- The importer also read the robotic-devices determination as text from the FCC's separately posted copy (fcc.gov/sites/default/files/robots-nsd.pdf, dated July 27, 2026). It also read the FCC Covered List web page (fcc.gov/supplychain/coveredlist, "Updated October 9, 2026") for later developments.
- All three of the dot's quotes held. The determination's definitions, which the dot could not read, are added here (^f3).
- The dot filed this as a paper; it is filed here as legislation (a regulatory action).

**Who is behind it.**
- The FCC's Public Safety and Homeland Security Bureau is implementing two National Security Determinations by "the Executive Branch interagency body", which the White House convened. The FCC concludes it "is required to place the identified equipment on the Covered List" (p. 3). It makes no independent risk finding.
- The determination openly frames the action as industrial and military policy as well as security policy. It cites the AI Action Plan, which "identifies robotics as a next-generation technology essential to our defense and national security". It says unmanned ground vehicles "will be essential to the modern battlefield" (determination).
- Its evidence of cyber risk cites press reports (The Guardian, IEEE Spectrum, Axios), a robotics trade association (AUVSI) and a think tank (Foundation for Defense of Democracies). It contains no government technical assessment.

## Facts

- **What was added.** The Covered List now includes "Foreign-produced advanced robotic devices, except advanced robotic devices which have been granted a Conditional Approval by DoW" (p. 3; Appendix A). Only the Department of War evaluates robot exemptions: "DoW may evaluate such submissions for advanced robotic devices." For inverters, "DoW or DHS may evaluate such submissions" (p. 3). ^f1
- **Legal effect.** Under 47 CFR 2.903(a), covered "equipment is prohibited from receiving equipment authorizations". Under 47 CFR 2.911, applicants must certify that equipment is not covered (p. 3). Coverage is by origin, not company: "this newly-covered equipment is identified by place of production, not by entity" (p. 4). The notice speaks only to new authorizations. The FCC's Covered List page describes a separate process for limiting existing ones (^f7). ^f2
- **What counts as an advanced robotic device** (determination, Definitions). The definition is "A mechanical mobile device, including autonomous mobile robots, humanoid robots, and quadrupeds" that meets four conditions:
  - it moves on the ground;
  - it operates at a distance from a human operator or supervisor;
  - its combined weight with any ground or docking station "is over 4.4lbs";
  - it contains a sensor, software controlling autonomy or remote command-and-control, and a network link "with connection speeds of at least 200 kbps in either direction".

  Excluded are connected vehicles, rail vehicles, uncrewed aircraft, unmanned underwater vehicles and FDA-regulated medical devices. Also excluded is any "fixed, stationary, non-mobile robot", including industrial and medical robot arms. "Foreign-produced" means anything that would not qualify as a "domestic end product" under 48 CFR § 25.101(a). ^f3
- **Scope limits.** Category entries cover "only equipment or services capable of the functions outlined in sections 2(b)(2)(A), (B), or (C) of the Secure and Trusted Communications Networks Act of 2019". "The scope of the Covered List is affected by the Conditional Approvals that we have received" (Appendix A notes). ^f4
- **Conditional approvals are a transition path to onshoring.** Conditional approval "will allow such producers to continue to receive FCC authorization for their products while they work to onshore manufacturing" (determination). ^f5
- **Stated threat** (quoted by the FCC from the determination): "Advanced robotic devices collect data that could be leveraged by malign actors to surveil Americans, enhance the capabilities of foreign intelligence services, or to remotely commandeer the robots" (notice p. 2, quoting the determination). The determination's examples come from press reports: remote access to "thousands of robots that were in homes around the world" in early 2026 (citing The Guardian), and a "potentially pre-installed backdoor on foreign-produced robotic quadrupeds" found in April 2025 (citing Axios) (determination). The determination's text copy has no page markers, so its passages are cited by section, not page. ^f6
- **After the notice** (FCC Covered List page, updated October 9, 2026). The page lists three robotic-device conditional approvals. They cover Husqvarna AB robotic platforms (September 9, 2026), ANSCER Robotics platforms (September 18, 2026) and a Matic Robots floor cleaner (October 2, 2026). It also lists an August 11, 2026 order, "FCC Revokes Equipment Authorizations Held by Odyssey Robot LLC". Limits on importing or marketing previously authorized covered equipment (47 CFR § 2.939(e)) are in effect, as of that page, only for "Equipment added to the Covered List 2024 or earlier". Those documents were not read. ^f7

## Views

- **The Executive Branch interagency body: foreign robots are a national-security risk.** It determined that foreign-produced robots pose "a supply chain vulnerability that could disrupt U.S. economic and national security" and "a cybersecurity risk that threatens the security of critical infrastructure" (notice p. 2, quoting the determination). It calls reliance on foreign robots and components "an unacceptable supply chain vulnerability that presents an immediate national security threat" (determination). The reasoning rests on supply concentration and anecdotal vulnerabilities; it gives no measured risk estimate. ^v1

## Summary

On July 28, 2026 the FCC added "foreign-produced advanced robotic devices" (and power inverters) to its Covered List under the Secure Networks Act. It did so because a White House–convened interagency body had determined that they pose unacceptable national-security risks. Covered equipment cannot receive new FCC equipment authorizations. The category is defined by place of production, not by company. It applies to almost any networked mobile ground robot over 4.4 lb, from quadrupeds and humanoids to warehouse robots. Stationary industrial arms, drones, cars and medical devices are excluded. Producers can seek Department of War "Conditional Approval" while they move manufacturing to the US.

The determination mixes security and industrial-policy reasoning. It cites remote-takeover and backdoor reports about foreign robots, the concentration of component supply chains, and the military importance of ground robots. By October 9, 2026 the FCC's Covered List page listed three conditional approvals for robotic devices. It also listed an order revoking the equipment authorizations held by one robot company, which was not read. Import and marketing limits on previously authorized covered equipment had not been extended to this category.

This is a broad US regulatory control on networked mobile robots as a class. It bears on who will build and supply the robots that AI systems drive. The determination's text names no country and refers to component supply chains "consolidated in a handful of countries". Several of the sources in its footnotes, however, are titled as being about Chinese robots or Chinese policy.

## Key numbers

- Notice released July 28, 2026; determinations sent July 27, 2026 (p. 1).
- Definition thresholds: more than 4.4 lb combined weight; network link of at least 200 kbps in either direction (determination, Definitions).
- Robotic-device conditional approvals listed by October 9, 2026: 3 (Covered List page).

## Methods and limits

- **Not a risk assessment.** This is an administrative action. Its evidence is the determination's, which relies on press reports, a trade association and a think tank.
- **Partly read.** Appendices B and C of the FCC PDF are images. The robotic-devices determination was read from the FCC's separate copy. The power-inverter determination and the conditional-approval guidance document were not read.
- **Coverage is changing.** Coverage shifts with conditional approvals and later orders. Check the current Covered List before relying on this note for compliance.
