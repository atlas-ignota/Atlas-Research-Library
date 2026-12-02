---
type: "source"
kind: "report"
title: "Microsoft Active Directory Disaster? Recover at Least Five Times Faster with Quest Recovery Manager"
author: ["Poller, Jack","Falk, Eve"]
issued: "2021-11"
publisher: "The Enterprise Strategy Group, Inc."
link: "https://interactive.esg-global.com/Global/FileLib/Reports/ESG-Tech-Review-Quest-RMADDRE-Nov-2021.pdf"
accessed: "2026-10-15"
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["Identity-system recovery and trusted backup state"]
found-by: "codex-2"
written-by: "gpt-6 (Codex)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
read-edition-link: "https://interactive.esg-global.com/Global/FileLib/Reports/ESG-Tech-Review-Quest-RMADDRE-Nov-2021.pdf"
---

# Microsoft Active Directory Disaster? Recover at Least Five Times Faster with Quest Recovery Manager

## Provenance

Dot Escher draft sampled against ESG’s November 2021 report, especially pp.4–5 and p.9. This pass verified recovery scope and the prepared-machine timing, not all comparison totals.

## Who is behind it

ESG analysts Jack Poller and Eve Falk report a vendor-commissioned technical review. Hands-on access is useful, while vendor sponsorship and a selected test environment limit independence.

## Facts

- Six virtual controllers across three domains were destroyed; initial recovery restored three, "one for each domain" (pp. 4–5). Original source; as of 2021-11. ^f1

- Clean-OS used "pre-staged systems": eight-minute verification, then 31 minutes after Start Recovery (p. 9). Original source; as of 2021-11. ^f2

## Views

- Library assessment: prepared recovery can improve a specific restoration stage. Trustworthy administration and complete business-service recovery need their own acceptance criteria. ^v1

## Summary

The test recovers one controller per domain first and then supports a further recovery phase. Its clean-OS procedure starts with prepared Windows Server machines; the reported verification and recovery intervals occur after those machines exist. This is useful evidence about a recovery tool’s operation under favorable preparation assumptions. It is insufficient to establish total time from a destructive incident to a usable enterprise. Host provisioning, trust in backups, application dependencies and other administrative services remain separate questions. Nor does directory replication alone prove that historical attacker changes or persistence have been excluded. Keep the measured recovery stage and starting condition beside any speed comparison.

## Key numbers

Three controllers initially recovered, one per domain (pp.4–5; f1). Clean-OS verification 8 min and recovery after Start Recovery 31 min, using pre-staged systems (p.9; f2).

## Methods and limits

Controlled historical lab using virtual domain controllers. No repetition count, independent field trial or adversarial integrity test was verified. The sample checks do not validate the title’s five-times comparison.

## Reproduction limit

The report restricts “Any reproduction or redistribution” without ESG’s express consent. No full text was made.
