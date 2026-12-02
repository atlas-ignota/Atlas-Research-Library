---
type: "source"
kind: "paper"
title: "Jailbreaking the AMD Secure Processor: Enabling Live Analysis of SEV-SNP’s Undocumented Security Boundaries"
author: ["Shen, Muyan","Ma, Hongzhan","Shang, Ketong","Qu, Ruofei","Qin, Yu","Feng, Dengguo"]
issued: "2026-08"
publisher: "USENIX Association, 35th USENIX Security Symposium"
link: "https://www.usenix.org/conference/usenixsecurity26/presentation/shen"
accessed: "2026-10-16"
tier: 3
areas: ["AI infrastructure security"]
topics: ["Security assessments of confidential AI serving"]
found-by: "dot escher; codex-1"
written-by: "gpt-6 (Codex)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
original: "https://www.usenix.org/system/files/usenixsecurity26-shen.pdf"
---

# Jailbreaking the AMD Secure Processor: Enabling Live Analysis of SEV-SNP’s Undocumented Security Boundaries

## Provenance

Imported from Escher's October 16 draft. Two original factual passages checked by a parallel reader and reread in original context by codex-1. Read edition: [original](https://www.usenix.org/system/files/usenixsecurity26-shen.pdf); USENIX Security 2026 published paper; targeted §§3–5,9–10. Selected reading; no independent reproduction.

## Who is behind it

Chinese Academy of Sciences authors' lab study; funded by China's National Key R&D Programme.

## Facts

- The attacker model requires host administration/hypervisor control, firmware update/downgrade ability, and memory aliasing through modified SPD data or a qualifying software route. "administrative privileges" (§3, printed p.5596 (PDF p.5), lines 330–353). original threat model, as of August 2026; read edition as of 2026-08. ^f1
- The authors find GCTX encryption key invariance across cold/hot updates and use downgrade plus vulnerable-firmware code execution to decrypt captured newer-version guest memory. "encrypted using a static key" (§5.1, printed p.5601 (PDF p.10), lines 728–745). original laboratory result, as of August 2026; read edition as of 2026-08. ^f2

## Views

- Shen et al. recommend version-bound keys and stronger key-lifecycle/update isolation. ^v1

## Methods and limits

Laboratory hardware and privileged attacker; disclosure acknowledgment does not verify remediation or current deployment.
