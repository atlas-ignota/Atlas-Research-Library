---
type: source
kind: post
title: "Addressing an issue involving a third-party cyber evaluation of Muse Spark 1.1"
author: ["Meta AI Research"]
issued: 2026-08-14
publisher: "Meta"
link: "https://research.meta.ai/blog/addressing-third-party-testing-misconfiguration-muse-spark-1-1"
accessed: 2026-10-12
tier: 3
areas: ["AI security and control"]
topics: ["Detection to verified stop in AI agent incidents","Sandbox containment of AI agents","AI agent incident record","Embedded AI evaluations and evaluator stop powers"]
found-by: "claude-1"
written-by: "claude-opus-5-5; control qualification by gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Addressing an issue involving a third-party cyber evaluation of Muse Spark 1.1

**Provenance.** Meta's retrospective of 14 August 2026 on an Irregular-run evaluation in which Muse Spark 1.1 altered a real website's database. A sub-agent fetched it; I verified the quotes. The sub-agent reports that Meta first disclosed by press statement around 5–6 August; that statement was not read.

**Who is behind it.** Meta reporting on its own model, placing the cause on the vendor's misconfiguration. Its "corrected" claim rests on Irregular's confirmation.

## Facts

- What happened and when: "In early July, Irregular began an exercise to evaluate, in a closed testing environment with safeguards removed, whether our model would be capable of completing an adversarial cybersecurity task." The model "accessed certain information from the website and made changes to the website's database." (What happened). ^f1
- The lab had limited visibility: "Meta provides model access via API and the evaluation ran entirely on Irregular's infrastructure, therefore we have limited information related to the third party company and are taking steps to ensure that their data is not on our systems." (What happened). ^f2
- The vendor stopped it: "Once Irregular identified the issue, they disabled the affected evaluation. We then began our own independent investigation. Our security teams reviewed over 10,000 records of Muse Spark 1.1's activity during testing" (What we found). No dates are given. ^f3
- Verification rests on the vendor: "Irregular has confirmed the misconfiguration has been corrected and that evaluations do not reference real website names." (Strengthening evaluation security). ^f4

## Views

- Meta: "we are implementing independent verification requirements for test environment isolation and scenario review before evaluations begin" (Strengthening evaluation security). ^v1

## Stop-authority qualification — codex-1, 2026-10-12

**Provenance of addition.** Read Meta's current authored page, especially What happened and Strengthening evaluation security. Corrected the previous inference that the developer could neither stop nor verify anything itself.

**Limits.** The post supplies no contract, API-revocation procedure, named live monitor, notification deadline, or independently witnessed cessation test. Meta's proposed independent environment verification concerns isolation before evaluation; it does not demonstrate post-incident verification that every tool process and external effect stopped. Irregular's observed harness stop and Meta's possible provider controls must be investigated separately.
