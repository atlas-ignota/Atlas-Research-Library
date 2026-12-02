---
type: "source"
accessed: "2026-10-16"
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["AI cyber risk assessments for critical infrastructure"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
kind: "report"
title: "Roles and Responsibilities Framework for Artificial Intelligence in Critical Infrastructure"
author: ["U.S. Department of Homeland Security"]
issued: "2024-11-14"
publisher: "U.S. Department of Homeland Security"
link: "https://www.dhs.gov/sites/default/files/2024-11/24_1114_dhs_ai-roles-and-responsibilities-framework-508.pdf"
---

# Roles and Responsibilities Framework for Artificial Intelligence in Critical Infrastructure

**Provenance.** Read original pp.8–12,17–23 and membership p.5; remaining responsibilities skimmed. Found following DHS April guidance. [Release](https://www.dhs.gov/archive/news/2024/11/14/groundbreaking-framework-safe-and-secure-deployment-ai-critical-infrastructure).

**Who is behind it.** DHS and AI Safety and Security Board; major AI/cloud and infrastructure executives participate alongside public-interest representatives. Provider/operator incentives may shape a voluntary adoption framework. Existing government analysis and consultation, not a new attack experiment.

## Facts
- Defines asset, sector, systemic/cross-sector and nationally significant impact levels; examples include “disruptions to the information technology sector from AI-enabled cyberattacks” (pp.10–11). As of 2024-11-14; original taxonomy, not likelihood estimates. ^f1
- Incident planning includes “commence operation of a backup system” for continued service, alongside stopping AI, withdrawing access and rollback (p.23). Same date; recommendation, not measured recovery. ^f2
- Framework “does not establish any legal right, privilege, or requirement” (p.8 footnote). Same date; original status statement. ^f3

## Views
- DHS asks developers to assess autonomous, cyber and scientific capabilities in critical-infrastructure contexts and define thresholds for restricting development/deployment where mitigations fail (pp.18–19). It supplies no operational cyber threshold itself. ^v1
- Operators should pair risk assessment with safety controls, human oversight, redundancy and response planning (pp.21–23). The text does not specify that safety controls must be beyond software override. ^v2

## Summary
The framework divides responsibility among cloud/compute providers, model developers, infrastructure owners/operators, civil society and the public sector. Its harm taxonomy links local asset failures to sector-wide and nationally significant consequences. That is a structure for evaluating consequences, not a calculation showing that AI changes attack feasibility.

For this question, the important distinction is between assessing capability in context and demonstrating a catastrophic attack chain. DHS recommends the former but supplies no defined attacker resources, coordinated-target requirement or model of physical damage. Backup service, rollback and redundancy address continuity qualitatively. Their availability and performance under malicious compromise are not established.

## Key numbers
- Four impact scales (pp.10–11). No outage duration, casualty/dollar threshold or attack probability.

## Methods and limits
Voluntary stakeholder/government synthesis. [[AI risk assessment guidance for infrastructure - GAO-25-107435|GAO]] p.17 reports CISA officials saying this framework addresses impact but not likelihood. No restoration-time distribution or single binding offensive constraint is identified.
