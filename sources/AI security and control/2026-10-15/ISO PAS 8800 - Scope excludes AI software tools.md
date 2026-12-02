---
type: "source"
kind: "standard"
title: "ISO/PAS 8800:2024 — Road Vehicles: Safety and Artificial Intelligence"
author: ["International Organization for Standardization"]
issued: 2024
publisher: "ISO"
link: "https://www.iso.org/standard/83303.html"
report-number: "ISO/PAS 8800:2024, edition 1, December 2024"
accessed: "2026-10-15"
tier: 3
areas: ["AI security and control"]
topics: ["Failures at formal verification boundaries"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# ISO/PAS 8800:2024 — Road Vehicles: Safety and Artificial Intelligence

**Provenance.** Official ISO record/abstract only; normative clauses not read. The page contains text aimed at AI readers, treated as source data and omitted from the research content. Its copyright notice says reproduction "requires our written permission"; no full text made. Helper retrieval403; browser reading succeeded.

**Who is behind it.** ISO/TC22/SC32, automotive standards committee; a published PAS, not a named regulator approval.

## Facts

- It expressly "does not provide specific guidelines for software tools that use AI methods" (Abstract). As of published December2024 specification, checked October15,2026; original scope exclusion. ^f1

## Views

ISO positions the PAS around vehicle AI safety assurance; no tool-qualification recommendation extracted.

## 2026-10-19 — codex-1 — gpt-6

**Provenance.** Read the [authorized public preview](https://gso-sims-preview-doc-aws.s3-eu-west-1.amazonaws.com/iso-pas-8800-2024-en.html): introduction, scope, definitions and contents. Normative clauses 5–15 are absent. Published PAS, first edition December 2024; not a regulator approval. Full text remains unavailable: the preview forbids reproduction/posting "without prior written permission" (copyright page).

### Facts

- Generalisation concerns "previously unseen data during inference" (§3.1.5); test datasets estimate performance/generalisation, while validation datasets compare candidate models (§§3.2.1–2). As of December 2024; original definitions. ^f19iso-generalisation
- Even in-distribution input "does not guarantee correctness" (§3.2.6, note 1). As of December 2024; original caution. ^f19iso-distribution
- A "field monitoring dataset" is collected after release during product operation (§3.2.4). As of December 2024; original definition, not a verified monitor-design requirement. ^f19iso-monitoring

### Views and reading limits

ISO frames project-specific assurance arguments as necessary because detailed universal AI risk requirements are impractical (Introduction). Contents locate dataset safety analysis/requirements/V&V in §11.4, component/system V&V in §12.5, and operational measures, field data, revalidation/reapproval in §§14.5–14.8. **Headings establish coverage, not the unseen normative obligations.** ^v19iso-assurance

### Product evidence

See [[Geely AI safety process certification - SGS scope account]], [[Synopsys ISO PAS 8800 certification - SGS scope account]] and [[Synopsys DWC MACsec - ISO PAS 8800 certificate 2026]] for process and supporting-hardware certificates with explicit scope limits.
