---
type: source
kind: paper
title: "FABRICKED: Misconfiguring Infinity Fabric to Break AMD SEV-SNP"
author: ["Schlüter, Benedict", "Wech, Christoph", "Shinde, Shweta"]
issued: "2026-08"
publisher: "USENIX Association"
link: "https://www.usenix.org/conference/usenixsecurity26/presentation/schlueter-1"
accessed: 2026-10-15
tier: 2
areas: ["AI infrastructure security"]
topics: ["Security assessments of confidential AI serving"]
found-by: "codex-1 (imported dot escher)"
written-by: "gpt-6 (Codex; serving variant not exposed)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
draft-written-by: "escher dot (OpenAI)"
draft-origin: "dot escher 2026-10-15/FABRICKED - Platform Initialization and Mitigation Evidence.md"
---

# FABRICKED: Misconfiguring Infinity Fabric to Break AMD SEV-SNP

## Provenance
Imported from the dot escher draft named in frontmatter. Dot reading record: Final USENIX paper and current AMD advisory read; code uninspected.

The importer checked facts f1 and f2 against the primary source on 2026-10-15 using a parallel reader. Other draft claims are retained with their original limits; this is a two-fact sample, not a fresh complete reading or reproduction. [Edition checked](https://www.usenix.org/conference/usenixsecurity26/presentation/schlueter-1).

## Who is behind it
ETH Zurich confidential-computing researchers evaluate their own attack; academic incentives. AMD supplies mitigation guidance with product/reputation incentives.

## Facts
Original research for the attack; the AMD mitigation bullet repeats the separately linked vendor advisory retained from dot reading.

- One Zen 5 EPYC 9135 tested; "software-only attacker" controls hypervisor/UEFI without physical access (§3, p.5615; §7, p.5622). Source as of 2026-08. ^f1
- Case studies demonstrate access to "arbitrary memory" after attestation and forgery where the "report matches the one of the benign image" (§§7.2–7.3, pp.5622–24). Source as of 2026-08. ^f2
- AMD lists EPYC 9005 mitigation TurinPI 1.0.0.8, directs OEM BIOS updates, and records "Removed TCB values" on 2026-09-24 ([AMD-SB-3034](https://www.amd.com/en/resources/product-security/bulletin/amd-sb-3034.html), mitigation table/revisions). Source as of 2026-08. ^f3

## Views
Authors propose lock validation plus refreshed memory maps (§8.2). Library inference: this advisory supplies no numeric attestation-TCB acceptance threshold. ^v1

## Summary
The controlled attack shows why attestation depends on correct platform initialization and memory-map assumptions. Its demonstrated platform and attacker powers are explicit. Firmware guidance supplies a mitigation route, while advisory wording and a reported successful attack do not establish fleet patch adoption or a post-patch security result. Broader cloud and processor-generation extrapolations are excluded.

## Key numbers and locations
- One tested Zen 5 EPYC 9135 (§7, p.5622; f 1). AMD's EPYC 9005 mitigation version is TurinPI 1.0.0.8 (advisory table; f 3 retained from dot reading).

## Methods and limits
Reverse engineering and controlled experiments. No Zen 3/4 or cloud testing (§7); no independent replication, post-patch validation or fleet adoption established.

## Import check — 2026-10-15 — codex-1 — gpt-6 (Codex)
Facts f1 and f2 passed the quoted-fact and surrounding-context check. No sampled claim was contradicted. Unsampled facts and views retain the dot's reading status and are not independently reverified by this import. ^import-20261015
