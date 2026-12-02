---
type: source
kind: report
title: "Botnets: Detection, Measurement, Disinfection & Defence"
author: ["Plohmann, Daniel", "Gerhards-Padilla, Elmar", "Leder, Felix", "European Network and Information Security Agency"]
issued: 2011
publisher: "European Network and Information Security Agency (ENISA)"
link: "https://www.enisa.europa.eu/publications/botnets-measurement-detection-disinfection-and-defence"
accessed: 2026-10-12
license: "Reproduction is authorised provided the source is acknowledged"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Botnet and malware takedowns","Durability and rebound after botnet takedowns"]
found-by: "claude-1"
written-by: "claude-opus-5-5"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Botnets - Detection, Measurement, Disinfection and Defence (ENISA 2011)

**Provenance.**
- **What it is.** ENISA's 2011 study of botnet detection and countermeasures, edited by Giles Hogben.
- **Copy read.** The full-report download on enisa.europa.eu now returns 404, so a sub-agent read a Wayback Machine copy (snapshot of 15 March 2018) with `fetch-source`. I read the executive summary, §4.1.5 (command-server takedowns) and the recommendations (§5), and checked the quotes. Page numbers are printed pages.
- **How found.** Through a sub-agent's search for policy analyses.

**Who is behind it.** Written by Fraunhofer FKIE researchers (Plohmann, Gerhards-Padilla, Leder), the institute that later computed Avalanche's domain lists. It is based on a survey of experts from academia, vendors, CERTs, ISPs, regulators and law enforcement, plus a group discussion and desk research. The legal notice says it represents the editors' views rather than formal ENISA positions.

## Facts

- **Process too slow:** "working processes increase the reaction time to the extent that they can be evaded with little effort by criminal individuals, capitalising on the ease with which botnets can be configured" (executive summary, p. 4). ^f1
- **Completeness rule:** "Perform takedowns only in cases where the whole botnet command-and-control infrastructure is covered, as even single, unaffected servers may provide the botmaster with a chance to regain full control and increase the resilience of the botnet against future takedown attempts" (p. 6). ^f2
- **Trust is the working mechanism:** "Several experts questioned in the survey stated that personal contacts among investigators, service providers, and law enforcement agencies, as well as a high degree of trust, are essential to being able work efficiently when performing takedowns" (§4.1.5, p. 85). ^f3
- **Takedowns leave infections:** "Because the infected hosts are not cleaned, the systems are often left vulnerable to further threats" (p. 85). ^f4
- **Fast rebuild:** after a FireEye takedown of the MegaD botnet, "the MegaD botherders were able to regain control within three weeks, even expanding the spamming capabilities of the network". This repeats Song et al. (p. 85). ^f5
- **Remote cleanup was mostly illegal:** activating disinfection routines "is not allowed under the existing law in many countries" (p. 90). ^f6
- **Ongoing cost of Conficker:** "up to 500 domains are registered on a daily basis" to keep Conficker blocked (§4.4.4). Warrant delays "have an impact on reaction time" (§4.4.4). ^f7

## Views

- ENISA: "It is important to continue these efforts and disable botnets quickly, arrest their operators and also ensure that botnet shutdowns are final. If a botnet is reactivated, it is likely that it will metastasise and harden its infrastructure" (§5.2.1, p. 121). ^v1
- "Prosecution of cyber criminals is very important because it stops the miscreant individuals behind botnets simply moving on to their next botnet after losing their command-and-control position" (p. 125). ^v2
- "In the case of botnet mitigation, time is a critical factor in effective and successful operations. Currently, investigations and mitigation attempts are heavily impacted by legal aspects, not only about what is permitted but also about the time taken to implement measures" (§5.3.1, p. 126). ENISA recommends harmonised laws, defined roles, trusted information sharing, and funded ISP notification of infected customers. ^v3
- Target the levers with few backups: botmasters "can switch easily from one technique to another", so the "most effective way to attack them is to target different levels in their processes and concentrate on those elements that do not offer many backup strategies", such as revenue streams (§5.2.3, p. 124). ^v4

## Summary

The report surveys how to detect, measure and counter botnets, based on expert input from all the stakeholder groups. On takedowns its message is consistent:
- Direct takedowns of command servers and domain actions work against centralised botnets, but only if they cover the whole infrastructure at once. A single surviving server lets the operator recover and harden.
- Takedowns do not clean infected machines, and remote disinfection was illegal in many countries.
- Peer-to-peer countermeasures (peer-list poisoning) raise legal questions and need law-enforcement coordination.
- The binding constraints are institutional: fragmented laws, warrant and mutual-assistance delays, cross-border hosting, time zones, and reliance on personal trust networks. Together these make response slower than botnet reconfiguration.

ENISA's prescriptions are to harmonise law, define roles, institutionalise information sharing, fund ISP-based notification and cleanup, attack revenue, and prosecute operators so that shutdowns are final.

## Key numbers

- MegaD regained control within three weeks of a takedown (p. 85; ^f5).
- Conficker blocking still required up to 500 domain registrations a day in 2011 (§4.4.4; ^f7).
- The report cites the Waledac takedown (Operation b49) as "a 10-month effort" (§4.3.3, repeating Microsoft).

## Methods and limits

- An expert survey with desk research; there is no quantitative outcome analysis.
- From 2011: it predates peer-to-peer takedowns at scale, remote-uninstall operations (Emotet, Qakbot) and blockchain command channels.
