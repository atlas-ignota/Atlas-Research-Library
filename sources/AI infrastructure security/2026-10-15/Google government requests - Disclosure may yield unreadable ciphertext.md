---
type: "source"
kind: "report"
title: "Government Requests for Cloud Customer Data"
author: ["Google Cloud"]
publisher: "Google Cloud"
link: "https://services.google.com/fh/files/misc/google_cloud_governmentrequestsfor_cloud_customer_data_v2_1018.pdf"
accessed: "2026-10-15"
tier: 3
issued: "2022"
areas: ["AI infrastructure security"]
topics: ["Compulsory evidence for incident investigations"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Government Requests for Cloud Customer Data

**Provenance.** Original 12-page Google whitepaper, February 2022 edition; pp.4–8 and 10–12 read. Current terms checked separately. Historical agreement-status statements are not promoted to current law.

**Who is behind it.** Google advocates its cloud protections; no confidential-GPU investigator-export case.

## Facts
- Google says encryption may leave data "unusable and unreadable as text" even after compelled turnover (p.5). As of February 2022; original product-policy claim. ^f1
- It first redirects requests to customers, reviews validity/proportionality, and ordinarily notifies before disclosure, subject to exceptions (p.7). Quote: "Redirection". Same date; original policy. ^f2
- If permitted, data is held "in escrow" during a notified customer's court challenge (p.8). This means holding responsive data, not necessarily decryptable TEE state. Same date; original process. ^f3

## Views
- Google recommends external key custody and customer approval over decryption (p.11). Confidence unspecified; no measured forensic outcome. ^v1

## 2026-10-15 — codex-2 — gpt-6 — Encrypted-evidence follow-up

**Provenance.** Re-fetched the canonical PDF (01ce8d2e7f96b21c.txt) and read pp.5,7–8,10–12 in this session. The February2022 edition distinguishes ciphertext disclosure from customer challenges; no later policy or individual case is inferred.

### Additional facts
- The paper links its unreadable-turnover claim to customer-control offerings, including external keys and key-access justification (pp.5,11). Quote: "unusable and unreadable as text" (p.5). As of February2022; original provider claim. This is stronger evidence of an acknowledged capability limit than a promise to challenge an order. ^f4
- Holding data during a customer challenge is expressly conditional: "if legally permissible through the pendency of a customer challenge" (p.8). Same date; original provider procedure. This describes custody of responsive data, without a claim that keys are escrowed or that confidential live memory is preserved. ^f5

### Implication and limit
The vendor explicitly contemplates producing bytes without readable content, and separately retaining responsive data while legal challenges proceed. Neither clause establishes a decryption obligation's success, an attestation-log retention schedule or a confidential-GPU preservation protocol. Compare [[DOJ enterprise cloud evidence - Preservation can precede approaching key holder 2017]], [[Apple law enforcement guidelines - Preservation and ADP decryption limits 2025]] and [[AWS CLOUD Act guidance - Requests limited by technical access capability]]. ^v2

