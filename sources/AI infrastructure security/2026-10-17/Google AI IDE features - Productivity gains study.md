---
type: source
kind: paper
title: "Achieving Productivity Gains with AI-based IDE features: A Journey at Google"
author: ["Tabachnyk, Maxim","Shu, Xu","Frömmgen, Alexander","Sychev, Pavel","Meimand, Vahid","Krets, Ilia","Pyatykh, Stanislav","Araujo, Abner","Molnár, Kristóf","Chandra, Satish"]
issued: 2026-01-27
publisher: "arXiv"
link: "http://arxiv.org/abs/2601.19964"
arxiv: "2601.19964"
accessed: 2026-10-17
license: "CC BY-NC-ND 4.0 (arXiv v1)"
tier: 1
areas: ["AI infrastructure security"]
topics: ["AI coding tools and software delivery"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Achieving Productivity Gains with AI-based IDE features: A Journey at Google

**Provenance.** Read primary arXiv v1 productivity/method sections, with a delegated reader also reading the study. Parent ran bib and matched the work. Accepted for LLM4Code ’26. Source cache 9498372cce8d73f0.txt; figures' numeric claims checked against surrounding original prose.

**Who is behind it.** Google authors analyzing internal tools; Molnár had moved to Databricks and Chandra to Meta by publication. This is company research, not an outside audit.

## Facts

- Study population: "36k developers" adopting Transform Code during January–December 2024 and "18k developers" not adopting by December; analysis spans November 2023–December 2024 (§4.2). Original internal panel. ^f1
- Difference-in-differences estimate: reviewed/submitted changelists per user-month increased "17.5%" (95% CI 15.9–19.0%); investigation-session duration −3.6%, CI −3.9 to −3.2%; active coding time per changelist has no significant change (§4.3). Original estimates for Google engineers, not DeepMind-specific researchers. ^f2
- Authors caution "our analysis remains based on observational data" (§4.4). Work phase may affect adoption despite measured covariates and parallel-trend checks. As of January 2026 publication. ^f3

## Views

- The authors regard persistent positive output effects as evidence of useful internal AI tooling while declining to guarantee the precise effect size (§4.4). ^v1

## Summary

The study examines code completion and an inline editing feature, with its productivity panel focused on Transform Code. It adjusts for observed engineer characteristics and code context using staggered-adoption difference-in-differences. It adds sustained production evidence beyond a one-task RCT, with weaker causal identification than random assignment.

## Key numbers

- 36,000 adopters/18,000 controls; +17.5% changelist throughput (f1–f2).

## Methods and limits

One feature's engineering-output effect is distinct from all-AI productivity, value, autonomous research, or the proportion of a lab's work performed by models. Unobserved adoption confounding remains.

