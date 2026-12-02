---
type: "source"
accessed: "2026-10-13"
areas: ["Cyber and infrastructure resilience"]
topics: ["ICS vulnerability disclosure to deployed fix","Industrial compensating controls and exploit-rejection tests"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
kind: "report"
title: "Ransomware Impacting Pipeline Operations"
author: ["Cybersecurity and Infrastructure Security Agency"]
issued: "2020-02-18"
publisher: "CISA"
link: "https://www.cisa.gov/news-events/cybersecurity-advisories/aa20-049a"
report-number: "AA20-049A"
tier: 1
---

# Ransomware Impacting Pipeline Operations

**Provenance.** CISA's original incident-response account, read through a [National Security Archive preserved agency print](https://nsarchive.gwu.edu/sites/default/files/documents/20706747/07-20200218-ransomware-impacting-pipeline-operations-_-cisa.pdf). May 2021 print of the October 2020 revision; live CISA route inaccessible.

**Who is behind it.** US incident-response agency; anonymous victim and unpublished forensic records limit independent replication.

## Facts
- CISA attributes traversal to failure to implement "robust segmentation between the IT and OT networks" (Network and Assets, print p.2). Original response account, disclosed February 2020. ^f1
- PLCs escaped because the attack was "limited to Windows-based systems" (p.2), not because segmentation stopped it. Same original account. ^f2
- Pipeline shutdown lasted "approximately two days" (Planning and Operations, p.2); transmission dependencies affected other facilities. Same account; operational impact rather than remediation timing. ^f3

## Views
- CISA recommends IT/OT segmentation, controlled conduits and excluding ICS protocols from IT (Technical and Architectural Mitigations, p.3). Recommendations, not observed successful controls. ^v1

## Summary
A boundary failure can harm operations without PLC compromise. Library inference: measuring controller infection alone would miss lost visibility and precautionary shutdown. A resilience test therefore needs service outcomes and dependent sites, as well as packet delivery. This case motivates segmentation but supplies no numerical estimate of its preventive effect.

## Key numbers
- Approximately two-day shutdown; four-hour transition (p.2).

## Methods and limits
Single anonymized responder case; no named CVE, IPS block or deployment interval.
