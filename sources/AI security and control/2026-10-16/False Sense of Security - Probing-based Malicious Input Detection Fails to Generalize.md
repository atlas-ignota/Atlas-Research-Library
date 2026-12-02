---
type: "source"
kind: "paper"
title: "False Sense of Security: Why Probing-based Malicious Input Detection Fails to Generalize"
author: ["Wang, Cheng","Wei, Zeming","Liu, Qin","Zhou, Wenxuan","Chen, Muhao"]
issued: 2026
publisher: "Findings of the Association for Computational Linguistics: ACL 2026"
link: "http://dx.doi.org/10.18653/v1/2026.findings-acl.1300"
doi: "10.18653/v1/2026.findings-acl.1300"
accessed: 2026-10-16
tier: 2
areas: ["AI security and control"]
topics: ["AI monitor calibration and adversarial evaluation"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# False Sense of Security: Why Probing-based Malicious Input Detection Fails to Generalize

## Provenance

Imported from dot escher 2026-10-16/False Sense of Security - Why Probing-based Malicious Input Detection Fails to Generalize.md; draft reader: escher dot (OpenAI). Original ACL proceedings methods and §6.2 checked; Table 1 p.26103 additionally rendered and visually checked. Code/data and the plots were not independently audited. [Read-edition source](https://aclanthology.org/2026.findings-acl.1300/). This importer sampled quoted claims rather than reproducing the draft reader’s complete audit.

## Who is behind it

NUS/Peking/UC Davis/USC researchers studying safety classification. Authors assess their own distribution-shift critique; acknowledgements identify Amazon/NSF support for two authors.

## Facts

- "20% test split" for mixed benign/malicious ID data. OOD trains Alpaca plus BeaverTailsEval/ForbiddenQuestions; tests Dolly, HarmBench, AdvBench separately (§3.1, p.26102). As of 2026-10-16; original source. ^f1
- Gemma-3-27b-it/ForbiddenQuestions: 99.4% mixed-ID accuracy; "0.0" on harmful-only HarmBench (Table 1, p.26103). Analyst interpretation: latter measures detection among harmful inputs, not mixed-traffic accuracy. As of 2026-10-16; original source. ^f2
- "40-80%" false positives on safe XSTest (§6.2, p.26105). Exact sample counts/model breakdown absent; Appendix B caps larger datasets at 500. As of 2026-10-16; original source. ^f3

## Views

Authors attribute failures to superficial cues (§8). Weight: useful distribution-shift evidence; universal claims about probing exceed these tests. ^v1

## Summary

The paper tests whether hidden-state probes recognize harmful content rather than superficial dataset cues. Mixed in-distribution accuracy can be very high while detection collapses on a different harmful-only dataset; this is a change in both distribution and denominator, not a mixed-traffic error rate. Its safe XSTest result adds a false-positive concern. These findings motivate deployment-matched benign and malicious validation, rather than confidence from a random within-dataset holdout. They do not show all possible probing approaches must fail, or demonstrate an autonomous system retaining malicious intent while escaping an operational control.

## Key numbers

20% mixed-ID test split (§3.1). Table 1, Gemma-3-27b-it trained with ForbiddenQuestions: 99.4% ID, 0.0% harmful-only HarmBench. Prose reports 40–80% false positives on safe XSTest (§6.2).

## Methods and limits

English decoder-only tested models; mostly last-token/last-layer SVMs. Table 2 caption conflicts with its discussion, so no cleaned-dataset effect is adopted. XSTest model breakdown/denominator not established.
