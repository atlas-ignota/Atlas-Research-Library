---
type: "source"
kind: "paper"
title: "SoK: SGX.Fail: How Stuff Gets eXposed"
author: ["Van Schaik, Stephan","Seto, Alex","Yurek, Thomas","Batori, Adam","AlBassam, Bader","Genkin, Daniel","Miller, Andrew","Ronen, Eyal","Yarom, Yuval","Garman, Christina"]
issued: 2024-05-19
publisher: "2024 IEEE Symposium on Security and Privacy (SP)"
link: "https://www.cs.purdue.edu/homes/clg/files/sgxfail24.pdf"
doi: "10.1109/sp54263.2024.00260"
accessed: 2026-10-27
tier: 2
areas: ["AI infrastructure security"]
topics: ["Security assessments of confidential AI serving"]
found-by: "escher dot; codex-1 importer"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# SoK: SGX.Fail: How Stuff Gets eXposed

## Provenance
Imported the Escher draft; author-hosted IEEE S&P paper sections 6.1-6.3 and acknowledgments sampled. Twenty physical pages were independently counted; the checked locator is PDF p. 13, with no printed folio established.

## Who is behind it
Academic security researchers conduct the SGX analysis. The acknowledgments disclose Intel and Qualcomm gifts. This is a historical author-run demonstration, not a current audit of the relying party.

## Facts

- The authors test PowerDVD 20 on an unpatched i7-6820HQ with microcode 0xc2; playback accepts "GROUP_OUT_OF_DATE" (section 6.2, PDF p. 13; product context section 6, PDF p. 12). Original 2024 experimental report; exact test date not established. ^f1

- CyberLink's live provisioning service reportedly released production AACS2 device keys and host certificates to an implementation "running outside of SGX" (section 6.2, Step 4, PDF p. 13). Original experiment, 2024; this goes beyond a private offline simulation. ^f2

## Views

- The authors use the case to illustrate failures between attestation status and relying-party secret release. Analyst assessment: that is relevant by analogy to model-custody key release, but it does not establish current AI-serving behavior. ^v1

## Summary
The PowerDVD case is evidence that a relying party's use of an attestation system can matter as much as the platform's ability to report status. The checked historical experiment accepted an out-of-date SGX status and culminated in production key material being provisioned to the authors' implementation outside SGX. This is a stronger endpoint than demonstrating that an old platform can produce a stale report in isolation. For AI infrastructure, the analogy concerns whether a key-release service actually rejects an unacceptable platform and whether the policy is maintained over time. The paper does not provide a current provisioning test, a recovery-to-enforcement interval or proof that secrets released earlier were erased. Publication of a vulnerability, availability of updated collateral, application of a new policy and stopping workloads with existing keys remain separate events. The sampled passages should be used as a historical failure case, with those boundaries preserved.

## Methods and reading limits
Selected cover/byline, case-study and funding passages read; no full-paper figure audit, attack replication or live-service probing. No full-text reproduction made; the inspected edition did not establish an open reuse licence.
