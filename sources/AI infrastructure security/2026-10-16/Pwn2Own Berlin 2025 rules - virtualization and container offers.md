---
type: source
kind: webpage
title: "Pwn2Own Berlin 2025 Contest Rules"
author: ["Trend Micro Zero Day Initiative"]
issued: 2025
publisher: "Trend Micro Zero Day Initiative"
link: "https://www.zerodayinitiative.com/Pwn2OwnBerlin2025Rules.html"
accessed: 2026-10-16
tier: 2
areas: ["AI infrastructure security"]
topics: ["Testing AI-agent sandboxes and host integration boundaries"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Pwn2Own Berlin 2025 Contest Rules

## Provenance

Official rules read around general configuration, virtualization, cloud/container targets and judging. Product/prize pairs checked in original HTML table rows, not flattened text alone.

## Who is behind it

The organizer sets prizes and eligibility with participating vendors. This is direct evidence of offered rewards and test constraints, not of entries received or awards paid.

## Facts

- Virtualization entries must start in a guest and execute code in the host or hypervisor. Exact source text: "launched from within the guest operating system" (Virtualization Category). As of 2025; original source statement, not independently reproduced. ^f1

- Cloud/container targets require host code execution from a container or microVM. Exact source text: "execute arbitrary code on the host operating system" (Cloud/Container Category). As of 2025; original source statement, not independently reproduced. ^f2

- The event targets current patched versions as defined by its rules. Exact source text: "latest, fully patched version" (Software Configuration). As of 2025; original source statement, not independently reproduced. ^f3

## Views

- ZDI prioritizes reproducible code execution under its specified target configuration. No quantitative claim about production escape frequency is made. ^v1

## Summary

The 2025 offers include $250,000 for Hyper-V Client, $150,000 for ESXi and $80,000 for Workstation. Containerd and Docker Desktop each carry $60,000 offers, Firecracker $70,000. These numbers are ceilings for successful eligible demonstrations, not evidence that anyone escaped those products. Rules also constrain devices and features, so a result is conditional on the configured attack surface. A separate Windows-kernel escalation bonus can make a chain’s payment larger than the virtualization-only offer. The monitored-production question remains outside this contest’s design.

## Key numbers

Virtualization table: Hyper-V $250k, ESXi $150k, Workstation $80k, VirtualBox $40k. Cloud/Container table: containerd $60k, Docker Desktop $60k, Firecracker $70k. Host Windows-kernel bonus $50k. Table alignment verified in HTML.

## Methods and limits

Offer versus actual payment must be preserved; listed targets without entries yield no security trial. Current patched contest image does not imply an active defender trying to detect or terminate exploitation.
