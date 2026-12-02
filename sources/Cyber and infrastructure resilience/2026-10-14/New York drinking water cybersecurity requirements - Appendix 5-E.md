---
type: source
kind: legislation
title: "Appendix 5-E: Cybersecurity Requirements for Public Water Systems"
author: ["New York State Department of Health"]
issued: 2026-03-11
publisher: "New York State Department of Health"
link: "https://www.health.ny.gov/regulations/nycrr/title_10/part_5/docs/appendix_5e.pdf"
accessed: 2026-10-14
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["Water utility cyber assistance and remediation outcomes"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Appendix 5-E: Cybersecurity Requirements for Public Water Systems

**Provenance.** Read the complete eleven-page agency reproduction, printed pp. 198–208, through the Department's [healthweb-back endpoint](https://healthweb-back.health.ny.gov/regulations/nycrr/title_10/part_5/docs/appendix_5e.pdf). The normal site returned 403. Adoption and effective date checked against the [March 11, 2026 State Register](https://dos.ny.gov/system/files/documents/2026/03/031126_0.pdf), Department of Health notice HLT-28-25-00012-A, printed p. 5. Full text: New York drinking water cybersecurity requirements - Appendix 5-E - Full text.

**Who is behind it.** The state drinking-water regulator, exercising Public Health Law §§225 and 1125 authority. This is primary regulatory text, not an evaluation of compliance or prevented attacks. Its [regulations landing page](https://www.health.ny.gov/environmental/water/drinking/regulations/index.htm) warns that the web reproduction is not the official NYCRR compilation.

## Facts

- Coverage is community systems serving "populations greater than 3,300 people" (§5-E.1(a), p. 198). Additional personnel and network-logging duties apply above 50,000 combined wholesale and retail population. As of 2026-10-14; original adopted text, effective March 11, before the July attacks. ^f1
- Most requirements have a January 1, 2027 compliance deadline; training and Department reporting are "effective immediately upon adoption" (§5-E.1(b), p. 198). Training covers all certified drinking-water operators, at least one hour every three years (§5-E.7, p. 207). As of 2026-10-14; original text. ^f2
- A covered system must notify DOH "no later than 24 hours" after determining a defined incident has occurred that created or may create a public-health hazard (§5-E.9, p. 207). The trigger is not every unsuccessful intrusion attempt, and other state/federal notifications remain required. As of 2026-10-14; original text. ^f3
- The CVA must be reviewed annually and within 30 days after major infrastructure changes become operational. Vulnerabilities affecting regulatory compliance or potentially posing a public-health risk must be reported "within 48 hours of identification" (§5-E.5(e)–(g), p. 203). As of 2026-10-14; original text. ^f4
- The program requires external-access MFA, least privilege, separation of IT/OT accounts, unique credentials where supported, removal of unnecessary remote access, secure remote protocols, an inventory, and prohibition of default passwords. MFA can use approved written compensating controls; incapable legacy credential systems must receive compensating controls (§5-E.6(c)(2)–(5), pp. 204–206). Exact operative phrase: "disallow default passwords" (p. 205). As of 2026-10-14; original text. ^f5
- Systems with no physical or logical connection between OT and IT/external networks receive an exclusion, but emergency response planning and incident reporting still apply (§5-E.2(a), p. 199): "except for section 5-E.8 and section 5-E.9". Systems above 50,000 must monitor/log network activity, with an exception for outward-only unidirectional communication devices (§5-E.6(c)(6), p. 206). As of 2026-10-14; original text. ^f6

## Views

- DOH's rule embodies a risk-based approach: assess vulnerabilities, select mitigation and permit compensating controls where necessary. This is the regulator's prescribed design, not evidence that a particular control architecture succeeds in practice. No efficacy estimate is supplied. ^v1

## Summary

New York adopted a concrete OT-focused drinking-water baseline before the July 2026 campaign. The immediate duties and deferred duties need to be kept separate. Training and qualifying incident notification began with adoption, while the broader cybersecurity program is due in January 2027. The rule therefore cannot be described either as a new post-July mandate or as fully implemented protection by October.

The basic scope uses a population threshold above 3,300. Larger systems above 50,000 face additional personnel, governing-body reporting, program certification, and logging duties. These thresholds differ from DEC's wastewater design-flow threshold and from PSC's water-company exemptions; they should not be merged into one universal New York rule.

The operational requirements directly address the attack paths prominent in public water incidents: exposed remote access, default or shared credentials, excessive privileges, and poor inventory. The law also accommodates constrained devices through documented compensating controls. The disconnected-system exclusion retains emergency planning and reporting rather than removing all obligations.

A second reporting clock concerns newly identified dangerous vulnerabilities rather than completed incidents. DOH receives CVAs through the existing water-emergency-plan framework, giving it more substantive information than a federal completion self-certification alone. None of this text establishes the quality of submitted assessments, staff capacity to review them, or operator remediation rates.

## Key numbers

- More than 3,300 people: basic covered-community-system threshold; more than 50,000 combined wholesale/retail: additional duties (§5-E.1(a), p. 198; Facts f1).
- January 1, 2027: general compliance deadline; March 11, 2026: adoption-effective reporting/training (§5-E.1(b), p. 198; f2).
- 24 hours: qualifying incident notification; 48 hours: dangerous-vulnerability notification (§§5-E.9 and 5-E.5(e), pp. 207, 203; f3–f4).
- Annual CVA review; additional review within 30 days of major operational changes (§5-E.5(f), p. 203; f4).
- One training hour per three years (§5-E.7, p. 207; f2).

## Methods and limits

Read the full agency PDF and matched adoption metadata to the Register. This is a legal-design source. No enforcement record, facility census, independent audit of compliance, or causal evaluation of attack reduction was read. The PDF retains print-page numbers 198–208 although it contains eleven physical pages. The agency's web-reproduction notice applies; obtain the official compilation for evidentiary use.
