---
type: "source"
kind: "post"
title: "Introducing Patch the Planet"
author: ["Trail of Bits"]
issued: "2026-06-22"
publisher: "Trail of Bits"
link: "https://blog.trailofbits.com/2026/06/22/introducing-patch-the-planet/"
accessed: "2026-10-16"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Defensive preparation during coordinated disclosure and restricted AI access"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Introducing Patch the Planet

**Provenance.** Read the first-week operator account and checked totals in its linked [public issue/PR inventory](https://gist.github.com/patch-the-planet/69fd1aa925c8e73edea9e6e967043cbb), timestamped June 22 at 11:00 ET. The inventory is a supporting dataset, not independent replication.

**Who is behind it.** Trail of Bits engineers, working through an OpenAI partnership, report their own outcomes. Security consultancy and model provider have promotional interests.

## Facts
- First-week work covered 19 projects, with 64 PRs, 37 merged, plus 51 issues, 19 closed with a fix (opening; We brought patches). As of June 22, 2026; original work tally, corroborated by its linked inventory. "37 are already merged" describes upstream code, not installation. ^f1
- aiohttp maintainers merged eight fixes within hours, "seven of them inside a single five-hour window" (Highlights). Original timing account. ^f2
- Engineers added a zizmor scanning workflow at python.org and "integrated it into their CI" (We brought patches). Original deployed-workflow claim; its linked PR was listed as merged, but no workflow execution log was audited here. ^f3

## Views
- Trail of Bits argues validation, severity correction and accepted fixes have become more limiting than finding candidates. Its productivity comparisons are estimates. ^v1

## Summary
Engineers used GPT-5.5-Cyber and other tools to validate findings, supply patches and improve fuzzing and CI. This records restricted-access work and upstream remediation speed. The tally includes correctness/features/tests as well as vulnerabilities; it does not count deployed systems protected before unrestricted access.

## Key numbers
- 19 projects; 37/64 PRs merged; eight aiohttp fixes (f1–f2).

## Methods and limits
Private disclosures omitted from the public tally. No end-user package adoption, exposed fleet size or causal comparison with public models.
