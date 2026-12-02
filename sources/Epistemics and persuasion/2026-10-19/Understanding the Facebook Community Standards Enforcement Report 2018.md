---
type: "source"
kind: "report"
title: "Understanding the Facebook Community Standards Enforcement Report"
author: ["Schultz, Alex","Rosen, Guy"]
issued: "2018-05-15"
publisher: "Facebook"
link: "https://about.fb.com/wp-content/uploads/2018/05/understanding_the_community_standards_enforcement_report.pdf"
tier: 1
accessed: "2026-10-19"
areas: ["Epistemics and persuasion"]
topics: ["Social bot prevalence and detection"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; serving variant not exposed)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Understanding the Facebook Community Standards Enforcement Report

**Provenance.** Original companion to the Q4 2017–Q1 2018 preliminary CSER, found through searches for its denominator definition. Read title, overview and enforcement/measurement sections, especially pp. 21–34; remaining pages preserved without a claim of substantive review. The date appears on printed p. 21. This is the historical guide, not a current-method guarantee.

**Who is behind it.** Facebook's VP of Data Analytics Alex Schultz and VP of Product Management Guy Rosen explain their employer's systems. Privileged operational knowledge; commercial and reputational incentives favor positive enforcement accounts. No independent verification supplied by this document.

## Facts

- Fake-account prevalence is an explicit exception to views-based content prevalence: "For fake accounts, we estimate the percentage of monthly active Facebook accounts that were fake" (p. 25). As of May 2018; original definition. The denominator is monthly active Facebook accounts, not content views, all registered accounts, or people across Meta products. ^f1
- For this exception, "We sample monthly active users and label them as fake or not" (p. 32). MAU is a registered Facebook user logging in and visiting Facebook or using Messenger, if also a registered Facebook user, "in the last 30 days as of the date of measurement" (p. 32). Original historical sampling frame and activity window. ^f2
- Proactivity measures the "percentage of all content or accounts acted on that we found and flagged before users reported them to us" (p. 26). As of May 2018; original denominator is actioned items/accounts, not all actual violations. ^f3
- The guide warns: "Historical comparisons may be imperfect as metric calculations evolve" (p. 8). Original May 2018 methodological qualification. ^f4

## Views

- Facebook argues that actioned counts describe the scale of enforcement but cannot alone reveal detection speed, user exposure, or effectiveness; bulk attacks can raise the count without increasing exposure (p. 25). It treats prevalence as an impact proxy, while acknowledging that the fake-account version assumes harm scales with active fake accounts even if nobody encounters them (p. 25). No quantified validation of this harm assumption. ^v1

## Summary

The founding CSER guide separates three units that later commentary sometimes merges. For most content policies, prevalence is a proportion of content views. For fake accounts, it is a proportion of monthly active Facebook accounts. Actioned totals count enforcement against content or accounts; proactive rate asks which of those actions originated with Facebook's detection rather than a prior user report. None is a direct measure of unique operators or the fraction of interactions generated automatically.

The fake-account passage describes sampling the MAU population and manually deciding whether accounts are fake. The general views-based stratified sampling explanation on pp. 29–32 should therefore not be assigned wholesale to this special account measure. The guide recognizes reviewer error and the difficulty of deciding whether a sparse profile is fake. Its preliminary status and explicit warning about evolving calculations make it useful for interpreting early CSER and SEC figures, but insufficient to overwrite the changed labels in Meta's 2025–2026 EU submissions.

## Key numbers

- MAU activity window: preceding 30 days (f2); this is a window definition, not a reported headcount.

## Methods and limits

Platform-authored methodological account, not independently sampled validation. No fake-account prevalence estimate is taken from this guide. See [[How Does Facebook Measure Fake Accounts]] for the later explicit boundary between precreation blocks and immediate postcreation disables.
