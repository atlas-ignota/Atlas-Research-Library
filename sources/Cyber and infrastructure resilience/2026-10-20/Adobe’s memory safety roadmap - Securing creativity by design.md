---
type: "source"
kind: "article"
title: "Adobe’s memory safety roadmap: Securing creativity by design"
author: ["Noeding, Florian","Parent, Sean","Sankel, David","Sass, Jeff","Winters, Titus"]
issued: "2025"
publisher: "Adobe Security Blog"
link: "https://blog.adobe.com/security/adobes-memory-safety-roadmap-securing-creativity-by-design"
accessed: "2026-10-20"
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["Software supplier security duties and adoption incentives"]
found-by: "codex-1 (dot escher import)"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Adobe’s memory safety roadmap: Securing creativity by design

**Provenance.** Imported from dot escher's Adobe’s memory safety roadmap - Securing creativity by design.md. A delegated reader checked the original and at least two factual claim groups; root re-read the quoted source passages before writing this note. Reading scope: Read complete fetched article and visible extracted metadata. Import qualifications: Set issued to 2025 only: raw CardDate2025-03-11 and publication-date11-03-2025 conflict; update2025-11-24 is clear. Raw author meta confirms all five named authors.

**Who is behind it.** Adobe's security-blog authors describe their employer's roadmap, creating vendor presentation incentives; publication-specific funding not checked.

## Facts

- Adobe announces adopting Rust and Swift for new safety-critical components. Exact excerpt: "Adopting Rust and Swift for new safety-critical components" (Adobe's approach to memory safety, 3. Secure-by-Design Development). As of Updated 2025-11-24; read 2026-10-20; Adobe original roadmap self-report. ^f1
- Adobe plans extending sandboxing beyond Acrobat and Reader. Exact excerpt: "Extending sandboxing beyond Acrobat and Reader to isolate file parsing logic." (Adobe's approach to memory safety, 2. Proactive Defenses). As of Updated 2025-11-24; read 2026-10-20; Original Adobe roadmap. ^f2

## Views

- Adobe roadmap authors: Risk-based combination of new memory-safe components, legacy rewrites, fuzzing and sandboxing. Reasoning: File parsing and decoding expose desktop customers to malicious files. Confidence/limits: No quantitative forecast or confidence stated. ^v1

## Summary

Adobe announces a desktop-product memory-safety roadmap combining automated SBOMs, compiler hardening, expanded fuzzing, sandboxing, and Rust/Swift for new safety-critical components. Legacy high-risk components may be rewritten or contained rather than all rewritten. The forward goal is reducing new C/C++ use in safety-critical product areas to a fraction of current levels. The post supplies no dated migration milestones or independently measured vulnerability reduction. It is a vendor's statement of intent, not implementation verification.

## Methods and limits

Vendor-authored roadmap; no implementation artifacts or outcome dataset. Industry 70% is not an Adobe-specific vulnerability denominator.
