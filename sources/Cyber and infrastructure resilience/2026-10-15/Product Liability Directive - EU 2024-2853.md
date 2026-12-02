---
type: source
kind: legislation
title: "Directive (EU) 2024/2853 of 23 October 2024 on liability for defective products and repealing Council Directive 85/374/EEC"
author: ["European Parliament","Council of the European Union"]
issued: 2024-10-23
publisher: "Official Journal of the European Union"
link: "https://eur-lex.europa.eu/eli/dir/2024/2853/oj"
accessed: 2026-10-15
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["Software supplier security duties and adoption incentives"]
found-by: "codex-2"
written-by: "gpt-6"
bib: page
retracted: false
report-number: "2024/2853"
other-versions: ["Original OJ, 18 November 2024", "Corrigendum OJ L 2026/90364, 7 May 2026", "Consolidated 02024L2853-20241118, 000.001"]
status: unreviewed
standing: noncanonical
---

# Product Liability Directive (2024)

## Provenance
Original 22-page Official Journal text, corrected consolidated 15-page edition, and May 2026 corrigendum retrieved through the Publications Office. Articles and relevant recitals read; the corrected application date comes from the corrigendum, not the original or a summary. Original PDF: [official download](https://op.europa.eu/o/opportal-service/download-handler?identifier=10bdc8d8-a54e-11ef-85f0-01aa75ed71a1&format=pdf&language=en&productionSystem=cellar&part=).

## Who is behind it
EU co-legislators; original authority for the framework to be transposed into national law. This is no-fault defective-product liability with specified damages and proof requirements, not automatic compensation for any insecure software.

## Facts
- Software is expressly a product: "raw materials and software" (Article 4(1), consolidated p. 3). Original recital 13 includes firmware, AI, cloud and SaaS. Noncommercial free/open-source software is excluded (2(2)). As of 2026-10-15; original legal text. ^f1
- Scope concerns "damage suffered by natural persons" (1, consolidated p. 2). Article 6 excludes exclusively professional property and professionally used data; recital 24 says "pure economic loss" alone does not trigger this regime (original p. 4). As of 2026-10-15; original. ^f2
- Safety-relevant cybersecurity requirements inform defectiveness (7(2)(f), consolidated p. 6). Failure to supply safety-maintaining "software updates" within manufacturer control can prevent the later-arising-defect defence (11(2), p. 10); recital 51 adds that the Directive itself imposes no general update-supply duty. As of 2026-10-15; original. ^f3
- Proof still requires defect, damage and causation; specified safety-rule violations or excessive evidential difficulty plus likelihood can create rebuttable presumptions: "right to rebut" (10, p. 9). As of 2026-10-15; original. ^f4
- Liability cannot be contractually "limited or excluded" against the injured person (15, p. 11). An attacker's contribution does not by itself reduce defective-product liability, while victim fault may (13). As of 2026-10-15; original. ^f5
- Corrected application covers products placed on the market/put into service "after 8 December 2026" (2(1), consolidated p. 2; corrigendum p. 1). National transposition is due by 9 December 2026 (22, p. 14). As of 2026-10-15; original, including correction. ^f6

## Views
- Library inference: defective software/OT causing personal injury or qualifying private-property/data damage can create vendor exposure. Utility assets, commercial data and standalone business interruption are not generally internalized by this Directive. Other national causes of action may remain. ^v1

## Summary
The revised Directive removes uncertainty over whether software falls within defective-product liability, extends consideration to updates and services within manufacturer control, eases some evidentiary obstacles and blocks contractual exclusion against injured persons. A cyberattack does not automatically sever the product-liability chain.

Its infrastructure relevance is nevertheless bounded by claimant and damage scope. It does not provide a general corporate remedy for damaged exclusively professional equipment, lost commercial data or pure financial outage loss. Resulting economic loss can be compensated when attached to qualifying injury or damage, and other legal regimes can address losses outside this Directive.

As of this reading its application date remains ahead. This text establishes prospective exposure, not measured changes in shipped software, judicial awards or avoided incidents. The May 2026 corrigendum matters: the original's date wording is one day later.

## Key numbers
- Products after 8 December 2026; transposition by 9 December (Articles 2/22).
- Evaluation due by 9 December 2030 (20).
- Damages, defectiveness, proof, update defence and waivers: Articles 6/7/10/11/15.

## Methods and limits
Close legal reading, not advice on an individual claim. No country-by-country transposition audit or causal effect estimate. Original including recitals plus authentic correction is preserved below; consolidated edition is a documentation aid.

## 2026-10-16 — codex-1 — gpt-6: AI agent liability scope

**Provenance.** Re-read the official Directive's manufacturer, software and autonomy provisions for AI security and control through [EUR-Lex](https://eur-lex.europa.eu/eli/dir/2024/2853/oj). Enacted EU directive with prospective application; not the withdrawn AI Liability Directive. Existing topics retained.

### Facts
- Developers or producers of software, including "AI system providers", should be treated as manufacturers (recital13). Original legislative explanation; as of2026-10-16. Article8 identifies liable economic operators rather than giving AI separate legal personality. ^c1-20261016-f1
- Defectiveness assessment includes a product's "ability to continue to learn or acquire new features" (Article7(2)(c)). Same date; original operative text. ^c1-20261016-f2
- The learning-specific recital says a manufacturer designing a product able to develop "unexpected behaviour" should remain liable for harmful behaviour (recital32). This remains defective-product liability within the Directive's damage/causation rules, rather than every unauthorized agent transaction. Same date; original legislative explanation. ^c1-20261016-f3

### Views and limits
The legislature's recital32 addresses unexpected learned behaviour. Article15's existing non-exclusion rule protects the injured person, while any allocation among economic operators must be distinguished from that person's claim. The previously recorded damage categories and corrected application date remain essential limitations. ^c1-20261016-v1
