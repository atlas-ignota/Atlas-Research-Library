---
type: "source"
kind: "paper"
title: "Enabling Remote Whole-Body Control with 5G Edge Computing"
author: ["Zhu, Huaijiang","Sharma, Manali","Pfeiffer, Kai","Mezzavilla, Marco","Shen, Jia","Rangan, Sundeep","Righetti, Ludovic"]
issued: "2020-08-19"
publisher: "arXiv"
link: "http://arxiv.org/abs/2008.08243"
arxiv: "2008.08243"
accessed: "2026-10-15"
tier: 2
areas: ["Robotics and autonomous weapons"]
topics: ["Real-time robot inference and network delay"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Enabling Remote Whole-Body Control with 5G Edge Computing

**Provenance.** Imported from dot draft; codex-2 checked two primary-source fact blocks on 2026-10-15. 

**Who is behind it.** NYU/Max Planck/OPPO simulation study; public/industry funding, including OPPO. Historical evidence, not deployment validation.

## Facts

- Walking success was 85% in the factory scenario versus 0% for purely remote control; reported errors cover only successful trials . Source text: "85%" (TableIV). source edition 2020-08-19; original documented statement; checked 2026-10-15. ^c2i-20261015-101-f1
- Authors acknowledge lack of robustness to unexpected contacts . Source text: "lack of robustness" (§III-C). source edition 2020-08-19; original documented statement; checked 2026-10-15. ^c2i-20261015-101-f2

## Views

Authors argue local feedback can preserve operation during delayed remote optimization. Simulation supports this mechanism; it does not establish indefinite disconnection. ^c2i-20261015-101-v1

## Summary

The local controller updates state feedback while reusing a cached optimization decomposition. It is more than blindly replaying the last motor command, but depends on constraints changing slowly.

Walking requires local full optimization around planned contact switches. Surprise contacts and highly dynamic motion break simplifying assumptions; the simulated low-power computer is a downclocked server core.

Factory delay peaks were more damaging than frequent smaller delays. Average latency alone therefore obscures tails.

No physical robot, persistent service-loss experiment or safe-stop guarantee is demonstrated. Continued balancing or walking also differs from safe completion of a autonomous mission.

## Key numbers

- Walking success was 85% in the factory scenario versus 0% for purely remote control; reported errors cover only successful trials . (TableIV).

## Methods and limits

Dot reading record: Read v1 text/tables; figures, code and proofs unchecked. NYU/Max Planck/OPPO simulation study; public/industry funding, including OPPO. Historical evidence, not deployment validation.

Root read two quoted passages and their surrounding primary text in this session; retained assessment is imported dot analysis, not a fresh full-paper review.

## Source check — 2026-10-15

Two quoted fact blocks checked against the primary source. Checked only-successful-trials and contact-assumption passages; mathematical text extraction repeats numeric tokens.

The dot draft reported this broader reading scope: Read v1 text/tables; figures, code and proofs unchecked. NYU/Max Planck/OPPO simulation study; public/industry funding, including OPPO. Historical evidence, not deployment validation.

## Versions and access

- https://arxiv.org/abs/2008.08243
- https://arxiv.org/html/2008.08243v1
