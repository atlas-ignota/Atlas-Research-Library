---
type: "source"
kind: "standard"
title: "American Science Cloud (AmSC) Acceptable Use Policy (AUP)"
author: ["American Science Cloud"]
issued: "2026-10-05"
publisher: "American Science Cloud / U.S. Department of Energy"
link: "https://docs.amsc.energy.gov/assets/files/AmSC_Acceptable_Use_Policy_v1.0-9b82806ea3b0bbaa5942b705dc53f67c.pdf"
report-number: "Version 1.0"
accessed: "2026-10-17"
tier: 1
areas: ["AI infrastructure security"]
topics: ["Hosted model safeguards and divided provider control"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# American Science Cloud (AmSC) Acceptable Use Policy (AUP)

**Provenance.** Original AmSC policy linked from its public documentation; all ten PDF pages read. Footer gives version 1.0 and last updated October 5, 2026. Policy text concerns actual user acceptance and resource governance; it is not an accreditation package.

**Who is behind it.** AmSC/DOE publishes the baseline for participating infrastructure partners, including NERSC/LBNL, OLCF/ORNL and ALCF/ANL (§1.1). Laboratory/managing contractors and PIs administer access. The operator sets its own rules; no external audit of compliance is supplied.

## Facts

- The baseline covers users, project administrators and automated agents; more restrictive site/service/program rules "shall control" (§1, p.1). As of October 5, 2026; original policy applicability. ^f1
- Resources support approved open scientific work; proprietary results/data need authorization "in writing" by the AmSC/Facility director or designee (§2, p.2). As of October 5, 2026; original default and exception authority. ^f2
- Foreign nationals may be permitted subject to law, DOE/site/export controls; identity proofing, sponsorship and restrictions can vary by site/user (§3.3, p.3, "Access for foreign nationals may be permitted"). As of October 5, 2026; original access rule, not universal citizenship/clearance restriction. ^f3
- Sensitive categories are subject to "Default prohibition" unless "an explicit written exception exists" (§5.1 heading, p.4; list p.5). These include classified, CUI, export-controlled, UCNI/NNPI and unauthorized proprietary data, or anything beyond the specific resource's authorized posture. As of October 5, 2026; original default, not a claim no participating resource can ever receive a scoped exception. ^f4
- Authentication uses approved identity providers and "MFA as required by the Facility/resource" (§7, p.6); users may not share accounts/secrets, and automated credentials must be authorized, protected and minimally scoped. As of October 5, 2026; original user duty. ^f5
- Resources are government systems or operated on its behalf; the facility may monitor and "Access ﬁles and communications as necessary" for operation, security, compliance or investigation (§8, p.6; original ligature retained). It may share with DOE, operating contractors and incident-response/law-enforcement organizations (p.7). As of October 5, 2026; original administrator-access authority, not an exhaustive roster of who can read weights. ^f6
- PIs/project administrators must authorize and review project memberships; external services/integrations require "prior Facility approval" (§11, p.8). Security-driven suspensions can occur "without prior notice" (§14, p.9). As of October 5, 2026; original project/termination rules. ^f7

## Views

- The facility frames openness and project-scoped scientific access as the default mission (§2), while preserving resource-specific security decisions. No efficacy or insider-risk reduction estimate is stated. ^v1

## Summary

The AUP supplies concrete access governance for the American Science Cloud rather than a generic statement that Genesis is secure. It covers human users and automated workflows, conditions use on approved projects and permits more restrictive local rules. Access may be reviewed by laboratories, managing contractors, institutions, PIs and government authorities. Foreign nationals are not categorically excluded; required approval and identity procedures vary.

Its most important sensitivity rule is a default ban on handling classified, controlled, export-restricted and other prohibited information without an explicit written exception. A particular resource's authorization and operating posture bound what an exception can permit. This prevents treating all AmSC services as classified while also preventing the opposite overstatement that the baseline prohibits every export-controlled use of a separately authorized resource such as Lux.

Government/operator administrative access is expressly retained. Files, communications and logs can be accessed or preserved for authorized operational, security, compliance and investigative purposes, and project access can be transferred or terminated. The policy constrains users and gives administrators powers, but does not enumerate technical administrator privileges, separation of duties, encryption-key custody or which people can retrieve a given model's weights.

## Key numbers

- Version 1.0, October 5, 2026 (document footer); no measured security outcome.

## Methods and limits

Whole policy read; no site-specific written exception, authorization package or implementation audit obtained. PDF ligature artifacts are retained where quoted; ordinary line wrapping is joined. General access policy is distinct from each provider's contract and each facility's physical access controls.
