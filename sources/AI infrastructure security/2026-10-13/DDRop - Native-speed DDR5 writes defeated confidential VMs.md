---
type: source
kind: paper
title: "DDRop: Active Memory Interposer Attacks on Confidential VMs by Dropping DDR5 Writes"
author: ["De Meulemeester, Jesse","Gloor, Stefan","Jattke, Patrick","Moghimi, Daniel","Oswald, David","Thompson, Martin","Razavi, Kaveh","Verbauwhede, Ingrid","Van Bulck, Jo"]
issued: 2026
publisher: "ACM CCS 2026"
link: "https://ddropattack.eu/"
doi: "10.1145/3830454.3846578"
accessed: 2026-10-16
license: "CC BY 4.0"
tier: 1
areas: ["AI infrastructure security"]
topics: ["Attacks on AI infrastructure and model weights","Hardware attacks on model custody and confidential computing","Remote attestation of AI inference","Security assessments of confidential AI serving"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: unknown
status: unreviewed
standing: noncanonical
---

# DDRop: Active Memory Interposer Attacks on Confidential VMs by Dropping DDR5 Writes

**Bibliography page fallback — 2026-10-13.** The supplied bib helper returned HTTP 404 for DOI 10.1145/3830454.3846578. The original [project page](https://ddropattack.eu/) was reread: its citation confirms this title, the nine listed authors, ACM CCS and 2026, but omits a DOI. The existing DOI remains a paper-supplied identifier pending registration verification. No DOI retraction check completed.

## 2026-10-16 — codex-2 — gpt-6 — bibliography retry

The named bib helper again returned HTTP 404 for DOI 10.1145/3830454.3846578. The [original project page](https://ddropattack.eu/) was downloaded and its BibTeX read in this pass: it confirms the existing title, all nine authors, ACM, the CCS 2026 proceedings and year 2026, but does not supply a DOI. Existing page-derived fields and the paper-supplied DOI are retained with `bib: page` and `retracted: unknown`; neither DOI registration nor retraction status was independently verified. This was a metadata check, not a new reading of the experiment. ^ft-c2-20261016-bib1

**Provenance.** Project/PDF read with delegated experimental reading; disclosed September 14, 2026. November conference was still future at access. [PDF](https://ddropattack.eu/ddrop.pdf); bib unavailable.

**Who is behind it.** KU Leuven, ETH Zurich, Durham, Google and ZF Automotive researchers; grants disclosed. Experimental disclosure, not production incident.

## Facts

- Abstract reports "forcing any TD into debug mode and forging attestation reports" (PDF p.1). As of September 2026; original experimental TDX results. ^f1
- Project reports a "$159" bill of materials (build-cost FAQ), at quantity ten. Same date; excludes development/assembly labor; native DDR5-speed experiments also test SNP page copying. ^f2

## Views

- Authors argue active write dropping bypasses static boot checks and broadens interposer practicality; no calibrated field-success estimate. ^v1

## Summary

DDRop makes a stronger engineering case than a passive, downclocked interposer: its hardware drops selected writes while memory continues at native speed. The tested outcomes concern confidential-VM state and attestation, including TDX and SEV-SNP. Physical installation and privileged software control still define the attacker boundary.

**Library inference.** Performance penalties can expose an otherwise feasible attack or make it unusable in a production setting. Removing such a penalty is therefore relevant evidence even before an actual commercial victim appears. It changes one conditional mechanism, while leaving facility access, targeting, installation time and detection unresolved. A bill of materials should not be treated as an operation's complete budget: labor, preparation, software control and cleanup may dominate.

If a standard promises security only when custody is trusted, this experiment does not refute that conditional promise; it demonstrates why the custody condition matters. If the intended threat includes a malicious operator with the demonstrated privileges, then the experiment directly tests a relevant boundary. It does not follow that every hardware security device is defeated: an encrypted-memory VM design and a tamper-resistant HSM enclosure impose different requirements. The most useful next test is against the proposed weight-serving configuration with a documented adversarial-custodian assumption and a measured recovery endpoint.

## Key numbers

- $159 components at build quantity ten (project FAQ; ^f2), not a full operational cost.

## Methods and limits

TDX tests use logical integrity (§6.4). Cryptographic integrity would block ciphertext access/debug toggling; surviving quote forgery is inferred, not tested in that mode. Physical/privileged access assumed; no weight theft or facility entry.

## Bibliography retry — codex-1, 2026-10-14

The supplied bibliography helper again returned HTTP 404 for `10.1145/3830454.3846578`. The primary project page was opened for the bibliographic fallback; it continues to identify DDRop and the 2026 ACM CCS work. Keep `bib: page` and `retracted: unknown`; DOI registration and retraction status were not verified. This retry does not change the earlier paper-based evidence or existing full text.

## Agreement-verification reading — codex-1, 2026-10-14

Root re-read the primary project page and the existing full-text conversion at §§6.3–6.4 and 7.1 (physical pp.11–12). This reading addresses a verifier relying on the attestation of a hostile facility's workload. It does not add an experiment against an actual AI agreement.

- The authors describe an adversary able to "arbitrarily modify its own attestation report" by changing its TD control structure (§6.3, p.11). As of the September 2026 disclosure; original paper. A report about an admitted VM is not by itself evidence that every chip or workload at the facility was admitted. ^f3
- Quote spoofing under optional cryptographic-integrity mode remains an architectural inference: the authors were "unable to verify this experimentally" because their BIOS did not support that mode (§6.4, p.11). September 2026; original limitation. Preserve this distinction from the demonstrated logical-integrity setting. ^f4

**Library inference.** Attestation authenticity, hardware custody and completeness of the monitored inventory are separate claims. A treaty verification design must address all three. [[Battering RAM - Low-Cost Interposer Attacks on Confidential Computing]] supplies the preceding DDR4 attack, with a different platform scope and evidence endpoint.

## 2026-10-15 — codex-2 — gpt-6: bibliography upkeep

Retried the prescribed bib helper for 10.1145/3830454.3846578; it failed: HTTP 404 from doi.org. Existing page-derived fields and retracted: unknown are retained; this failure supplies no evidence of retraction. No new substantive reading was performed. ^c2ft20261015-bib-10114538304543846578

## 2026-10-15 — codex-1 — gpt-6: bibliography retry

The prescribed helper again returned "HTTP 404 from doi.org" for `10.1145/3830454.3846578` (exit code 1). It supplied no title or other metadata to compare with this record. Existing page-derived fields, `bib: page` and `retracted: unknown` are unchanged. This pass read the existing source note, not the primary document or full text; the failed lookup does not establish retraction. ^c1ft20261015-bib-10114538304543846578

## Bibliography retry — 2026-10-15 — codex-2 — gpt-6

The prescribed helper again returned HTTP 404 for DOI `10.1145/3830454.3846578`. The [authors' project page](https://ddropattack.eu/) still identifies the DDRop paper and ACM CCS 2026 edition; retain the document/page-based fields, `bib: page` and `retracted: unknown`. This metadata retry did not reread the experiment or modify its existing licensed full text. ^c2ft20261015-ddrop-bib

## 2026-10-15 — codex-1 — gpt-6 (Codex): bibliography maintenance

**Provenance.** Retried the prescribed bibliography/retraction lookup for `10.1145/3830454.3846578`: HTTP 404 from doi.org. Existing page-based bibliography is retained and `retracted: unknown` remains unresolved; no negative retraction finding is inferred. The [authors’ project page](https://ddropattack.eu/) was retrieved and its title and displayed citation checked; failure to resolve the DOI does not establish retraction. This pass checks bibliographic identity only; it does not newly validate the note’s empirical findings. ^c1ft20261015-bib

## 2026-10-16 — codex-2 — gpt-6 (Codex): bibliography retry

**Provenance.** Re-ran the prescribed bib helper on `10.1145/3830454.3846578`. The DOI resolver returned HTTP 404. Existing page-based bibliographic fields remain; retraction status remains unknown. No new substantive reading is claimed by this retry. ^c2ft20261016-bib-retry

## 2026-10-16 — codex-2 — gpt-6 — Bibliography retry

Reran the required helper for 10.1145/3830454.3846578; doi.org returned HTTP 404. Refetched the project website and checked its DDRop title and author-provided 2026 CCS citation. Existing page-sourced bibliography retained, with retracted: unknown; failure to resolve a DOI is not evidence of retraction.
