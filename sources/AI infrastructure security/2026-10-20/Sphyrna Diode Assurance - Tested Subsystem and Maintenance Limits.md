---
type: "source"
kind: "report"
title: "Sphyrna Security Unidirectional Gateway - Data Diode Identifier: 2010-UG100-SSI"
author: ["Canadian Centre for Cyber Security"]
issued: "2021-09-07"
publisher: "Communications Security Establishment"
link: "https://www.commoncriteriaportal.org/nfs/ccpfiles/files/epfiles/536-LSS%20CR%20v1.0.pdf"
report-number: "536-LSS"
accessed: "2026-10-20"
tier: 1
areas: ["AI infrastructure security","Cyber and infrastructure resilience"]
topics: ["Cross-domain channel assurance and deployment"]
found-by: "codex-1 (dot escher import)"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Sphyrna Security Unidirectional Gateway - Data Diode Identifier: 2010-UG100-SSI

**Provenance.** Imported from dot escher's Sphyrna Diode Assurance - Tested Subsystem and Maintenance Limits.md. Parallel readers checked the original; codex-1 reread original quote contexts or official page images and wrote this note. Only checked factual groups are retained. The original, not the draft, supplies quotations.

**Who is behind it.** The authors report their own study or prototype evaluation. Publication and reported reproducibility do not by themselves establish independent replication.

## Facts

- Lightship repeated developer subset and checked isolation/tamper features; penetration tests found no residual exploitable vulnerabilities within intended operating environment(p 13). Exact excerpt: "The developer’s tests and the independent functional tests yielded the expected results" (certification printed p.12 §6.3.1). As reported in the edition dated 2021-09-07; Certification summary of lab testing; raw test report unread ^f1
- Sole-interconnect and physically secure deployment are assumptions; evaluated boundary is diode hardware subsystem, not entire gateway. Exact excerpt: "The TOE is the only method of interconnecting the high-side and low-side networks" (certification printed p.9 §3.1). As reported in the edition dated 2021-09-07; Original certification scope ^f2
- Cage replaced for up-to 25 Gbps interfaces(p 5); functional/regression testing maintained assurance without reevaluation. Not measured application throughput. Exact excerpt: "all the changes to the maintained TOE have been classified as minor" (maintenance printed p.6 §3). As reported in the edition dated 2021-09-07; Original maintenance certification [Maintenance report](https://www.commoncriteriaportal.org/nfs/ccpfiles/files/epfiles/536-LSS%20MR%20v1.0.pdf). ^f3

## Views

- Government certification of sponsor-selected commercial evaluation; not endorsement. Only identified release/configuration/environment. Underlying developer and lab detailed tests unread. Source authors/organization: Canadian Centre for Cyber Security. Unattributed scope qualifications above are the library reader's interpretation; no independent replication was performed in this import. ^v1

## Summary

Canada's Common Criteria authority certifies a scoped one-way diode subsystem evaluated by Lightship. The report summarizes functional and penetration tests and assumes secure physical deployment with the diode as the only network interconnect. Later maintenance replaces the cage for 25 Gbps interfaces; changes classified minor and regression/functional tests preserve assurance without reevaluation. It does not validate a whole gateway or AI-weight-custody design.

Lightship repeated developer subset and checked isolation/tamper features; penetration tests found no residual exploitable vulnerabilities within intended operating environment(p 13). Sole-interconnect and physically secure deployment are assumptions; evaluated boundary is diode hardware subsystem, not entire gateway.

## Methods and limits

Certification full extraction and maintenance full extraction; security target scope sampled; no raw testing records Retaining a full text does not mean every passage was closely read.

## Editions and bibliography

- [Edition read](https://www.commoncriteriaportal.org/nfs/ccpfiles/files/epfiles/536-LSS%20CR%20v1.0.pdf)
- [Assurance-maintenance report](https://www.commoncriteriaportal.org/nfs/ccpfiles/files/epfiles/536-LSS%20MR%20v1.0.pdf)
- [Security target v2.1](https://www.commoncriteriaportal.org/nfs/ccpfiles/files/epfiles/536-LSS%20ST%20v2.1.pdf)

## Reproduction

UNCLASSIFIED / NON CLASSIFIÉ; TLP:WHITE

Sphyrna Diode Assurance - Tested Subsystem and Maintenance Limits - Full text
