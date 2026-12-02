---
type: "source"
kind: "report"
title: "2025 InsurSec Rankings: Email and Remote Access"
author: ["At-Bay"]
issued: "2025-10"
publisher: "At-Bay"
link: "https://www.at-bay.com/wp-content/uploads/2025/10/At-Bay_2025-InsurSecRankingsReport.pdf"
accessed: "2026-10-16"
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["Cybersecurity control effectiveness and insurance evidence"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# 2025 InsurSec Rankings: Email and Remote Access

**Provenance.** Read the official PDF, especially introduction, VPN comparisons and methodology; found through insurer claims searches. [Publisher landing page](https://www.at-bay.com/2025-insursec-rankings-report/). No explicit redistribution or confidential notice found. At-Bay 2025 InsurSec Rankings - email and remote access - Full text

**Who is behind it.** At-Bay combines cyber insurance with security services including MDR, MDR for Email and fraud defense. The report promotes those products. Its researchers have insured technology and claims records; interpretation is commercially interested and not independent product testing.

## Facts

- The full report analyzes “more than 100,000 policy years” from 2021–Q1 2025 (p. 4); the VPN ranking specifically covers January 2024–Q1 2025 (p. 18). Product-specific policies, insured time, claims counts and uncertainty intervals are not disclosed. Original insurer analysis, October 2025. ^f1
- Cisco and Citrix SSL VPN users were each 6.8 times as likely to have a ransomware claim compared with businesses “without a VPN detected” (p. 18). This is detected technology versus an observed detection category, not proof of the effect of removing a VPN or adopting a named substitute. Original frequency association. ^f2
- Methods describe data collected at “initial underwriting, throughout the policy year” and during claims (p. 23); p. 26 describes technology environments observed before incidents through security scans. Thus this is a mixed insurer/technology-detection dataset, not purely self-reported control adoption. The report does not document the source or timing of every product indicator. Original methods disclosure. ^f3
- The methods acknowledge “other on-premises systems” could explain VPN-associated claims (p. 24), including older stacks or attacker targeting. No matching, covariate adjustment or normalization formula is disclosed. Original caveat, 2025. ^f4

## Views

- At-Bay recommends moving from complex on-premises VPN appliances toward cloud/SASE approaches and more actively managed defenses. Its mechanism is patch/configuration complexity and exposure to direct attack, while the observational comparison does not establish a causal effect or an adjusted SASE benefit. ^v1

## Summary
The principal useful outcome is ransomware frequency by detected remote-access technology. It has a clearer absent-detection comparator than Coalition's portfolio-average denominator. It also supplies explicit alternative explanations: the associated VPN need not have been the entry vector for a claim, and older technology stacks may drive the relationship.

Nevertheless, comparable risk is not established. VPN choice can correlate with organization size, legacy infrastructure, remote-working requirements, administration and underwriting. Product prevalences differ and external scans may miss cloud/API-based controls; no detected VPN does not necessarily mean no remote access. At-Bay's descriptions of normalized email frequencies do not disclose enough to reconstruct adjusted comparisons, and six email tools are retained as sufficiently prevalent without reporting their Ns.

The report has an internal denominator/label ambiguity worth preserving. Prose states a 3.7× association for any on-premise VPN versus cloud/no detected VPN, while the extracted Figure 8 labels the 3.7× category as other on-premise VPN. That figure's alignment was not visually verified in this reading, so this note does not rely on 3.7× as a pooled estimate. The prose-supported Cisco/Citrix 6.8× comparison is kept separately. Neither vendor ranking establishes which specific control would lower a utility's total losses.

## Key numbers

- >100,000 policy-years overall, 2021–Q1 2025; vendor-specific N absent (p. 4).
- January 2024–Q1 2025: Cisco/Citrix 6.8× versus no VPN detected (p. 18).
- 3.7× pooled-versus-other-VPN wording ambiguity retained; not used as a clean effect.

## Methods and limits
Externally observable product detection enriched by underwriting and investigation records; exact indicator ascertainment mixed/unspecified. No disclosed causal adjustment, product sample counts or comparable configuration verification. No control-specific severity coefficient, utility cohort or OT endpoint. Company sells the promoted security services.
