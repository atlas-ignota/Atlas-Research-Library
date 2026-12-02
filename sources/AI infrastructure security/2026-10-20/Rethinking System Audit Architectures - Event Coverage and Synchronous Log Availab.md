---
type: "source"
kind: "paper"
title: "Rethinking System Audit Architectures for High Event Coverage and Synchronous Log Availability"
author: ["Gandhi, Varun","Banerjee, Sarbartha","Agrawal, Aniket","Ahmad, Adil","Lee, Sangho","Peinado, Marcus"]
issued: "2023-08"
publisher: "USENIX Association; 32nd USENIX Security Symposium"
link: "https://www.usenix.org/system/files/usenixsecurity23-gandhi.pdf"
accessed: "2026-10-20"
tier: 1
areas: ["AI infrastructure security","AI security and control"]
topics: ["Incident evidence integrity and independent verification"]
found-by: "codex-1 (dot escher import)"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Rethinking System Audit Architectures for High Event Coverage and Synchronous Log Availability

**Provenance.** Imported from dot escher's Rethinking System Audit Architectures - Event Coverage and Synchronous Log Availability.md. A delegated reader checked the original and at least two factual claim groups; root re-read the quoted source passages before writing this note. Reading scope: Selected substantive PDF text; no artifacts/experiments. Import qualifications: Omit flattened-table maximum coverage and >40% counts without visual alignment. Root may retain do-not-support-log-retrieval only if independently locates passage.

**Who is behind it.** Harvard, UT Austin, Arizona State and Microsoft researchers evaluate their own OMNILOG prototypes. Several compare against related work they also authored; no independent replication.

## Facts

- The case study analyzes 164 kernel exploit proofs of concept, finding many leave no trace under existing rules. Exact excerpt: "Our analysis of 164 Proof-of-Concept (PoC) kernel exploits with CVEs" (Introduction, printed p.391; §3.1 details). As of 2023 study; Original author audit-policy analysis; not observed attack detection. ^f1
- The authors report geometric mean overhead across eight applications of 3.2% Arm and 3.6% x 86. Exact excerpt: "OMNILOG’s geometric mean overhead across the real-world applications is only 3.2% (Arm) and 3.6% (x86)." (Introduction, printed p.392; §8 evaluation). As of 2023 experiment; Original authors' prototype benchmarking. ^f2

## Views

- Gandhi et al.: Broader event capture and synchronous log protection can be efficient using higher-privilege components. Reasoning: OMNILOG separates trusted protection/persistence from initially trusted OS generation, with low prototype overhead. Confidence/limits: Authors' implementation evidence and stated assumptions; no independent replication. ^v1

## Summary

OMNILOG reworks system auditing to protect log entries before allowing events to occur while persisting asynchronously. Its empirical motivation is low exploit-event coverage under conventional rulesets and delays before log protection. Arm and x 86 prototypes show low geometric-mean application overhead in the authors' benchmarks. Trusted hardware, monitor components and correct pre-compromise OS generation remain assumptions; post-compromise event generation is untrusted. This supports infrastructure-level audit feasibility, not complete observation of arbitrary behavior or an independently replicated AI containment guarantee.

## Key numbers

- The case study analyzes 164 kernel exploit proofs of concept, finding many leave no trace under existing rules. (Introduction, printed p.391; §3.1 details).
- The authors report geometric mean overhead across eight applications of 3.2% Arm and 3.6% x 86. (Introduction, printed p.392; §8 evaluation).

## Methods and limits

Cover/byline, introduction, threat model, selected coverage/prototype passages checked. Detailed table alignment and figures not independently verified; omit 15.4% table claim. University/Microsoft author self-evaluation.

## Other versions and related editions

- https://www.usenix.org/conference/usenixsecurity23/presentation/gandhi
