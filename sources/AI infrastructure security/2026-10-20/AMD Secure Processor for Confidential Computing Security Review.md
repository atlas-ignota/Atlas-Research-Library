---
type: "source"
kind: "report"
title: "AMD Secure Processor for Confidential Computing Security Review"
author: ["Cohen, Cfir","Forshaw, James","Horn, Jann","Brand, Mark"]
issued: "2022-05"
publisher: "Google Project Zero and Google Cloud Security"
link: "https://storage.googleapis.com/gweb-uniblog-publish-prod/documents/AMD_GPZ-Technical_Report_FINAL_05_2022.pdf"
edition: "May 2022 technical report"
accessed: "2026-10-20"
tier: 1
areas: ["AI infrastructure security","AI security and control"]
topics: ["Security assessments of confidential AI serving"]
found-by: "codex-1 (dot escher import)"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# AMD Secure Processor for Confidential Computing Security Review

**Provenance.** Imported from dot escher's AMD Secure Processor for Confidential Computing Security Review.md. A delegated reader checked the original and at least two factual claim groups; root re-read the quoted source passages before writing this note. Reading scope: Cover/byline, Overview, threat-model limitations and conclusion. Import qualifications: Draft full-text unavailable solely because reuse permission unestablished is unsupported by standing policy. No all-rights/no-redistribution notice found in inspected PDF text; freely published original qualifies for full text. Draft summary page44 appears inconsistent with actual PDF contents listing Summary45; use section locators until printed pages verified.

**Who is behind it.** Google Project Zero and Cloud Security reviewers partnered with AMD firmware engineers; reviewers are external to AMD but Google deploys the technology commercially.

## Facts

- Google/AMD review used manual design/source inspection, custom fuzzers and hardware tests over multiple months. Exact excerpt: "We manually reviewed the design and source code implementation, wrote custom fuzzers, and ran hardware security tests." (Overview). As of 2022-05; Original reviewer account. ^f1
- Review excludes physical attacks and architectural limitations; guest availability is not guaranteed. Exact excerpt: "Note, guest availability cannot be guaranteed." (Background, SEV-SNP threat model). As of 2022-05; Original reviewer limitation. ^f2

## Views

- Google Project Zero and Google Cloud Security authors: SNP firmware meets a high security bar despite the findings. Reasoning: Firmware mitigations, recovery paths and RMP integrity protection cover broad attacks. Confidence/limits: Reviewer assessment, not certification or current-fleet assurance. ^v1

## Summary

Google Project Zero/Cloud reviewers partnered with AMD to assess Milan secure-processor firmware using code/design inspection, fuzzing and hardware testing. They found exploitable security issues and report AMD fixed applicable issues and Google included the resulting fixes. The report nonetheless concludes SNP firmware meets a high security bar. Its threat model explicitly excludes physical attacks and some architectural limitations; the hypervisor can still deny availability. The account provides concrete implementation-review evidence with vendor collaboration and commercial deployment interests, not universal TEE assurance or current production validation.

## Methods and limits

External-to-AMD reviewers collaborate with vendor; no replication, present firmware validation or deployment inventory.
