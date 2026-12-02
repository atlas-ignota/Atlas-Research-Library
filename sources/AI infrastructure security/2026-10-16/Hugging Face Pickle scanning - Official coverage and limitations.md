---
type: "source"
kind: "webpage"
title: "Pickle Scanning"
author: ["Hugging Face"]
publisher: "Hugging Face Hub documentation"
link: "https://huggingface.co/docs/hub/security-pickle"
bib: "page"
tier: 3
accessed: "2026-10-16"
areas: ["AI infrastructure security"]
topics: ["Malicious model artifacts and scanner coverage"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Pickle Scanning

## Provenance
Official scanner documentation, read in the fetched page's Hub Security Scanner section and mitigation discussion. The page has no publication date; accessed October 16, 2026. Its text still calls Safetensors experimental, so it is not a dated specification of the current deployed scanner revision.

## Who is behind it
The hub operator describes its own protection and limitations. This is authoritative for stated design, not an independent performance evaluation.

## Facts
- The operator says the Pickle Import scan “extracts the list of imports referenced in a pickle file” and uses pickletools.genops to avoid executing the payload (Hub Security Scanner → What we have now). Original provider account, accessed 2026-10-16; no throughput, tested-file denominator or recall figure. ^f1
- Its disclaimer says “this is not 100% foolproof” and import lists are “maintained in a best-effort manner” (same section). Original provider qualification, accessed 2026-10-16. This is not a quantified miss rate. ^f2
- GPG commit signing “does not guarantee that your file is safe” (Load files from users and organizations you trust). Original provider statement, accessed 2026-10-16; provenance and safe execution are different claims. ^f3

## Views
- Hugging Face recommends avoiding untrusted Pickle and using trusted publishers/safer loading options (Mitigation Strategies). Confidence is not quantified and the page contains historical implementation suggestions. ^v1
