---
type: "source"
kind: "standard"
title: "Remote ATtestation procedureS (RATS) Architecture"
author: ["Birkholz, H.","Thaler, D.","Richardson, M.","Smith, N.","Pan, W."]
issued: "2023-01"
publisher: "RFC Editor"
link: "http://dx.doi.org/10.17487/RFC9334"
doi: "10.17487/rfc9334"
report-number: "RFC 9334"
bib: "verified"
accessed: "2026-10-13"
tier: 3
areas: ["AI infrastructure security"]
topics: ["Attestation evidence, appraisal and admission policies","Remote attestation of AI inference"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Remote ATtestation procedureS (RATS) Architecture

**Provenance.** Official RFC; introduction, architecture roles and ML-protection use case read after following AIR's references. DOI helper succeeded.

**Who is behind it.** IETF consensus architecture, published as Informational. Standards authors describe a framework; this is not an inference-service benchmark.

## Facts

- The Verifier assesses evidence: "appraises Evidence via appraisal policies" (§1). As of January 2023; original architecture. Evidence, appraisal results and a relying party's decision are distinct. ^f1
- ML decryption can depend on attestation: "releases either the model or a key to decrypt a model" (§2.2). Same date; original illustrative use case, without reported deployment or price. ^f2

## Views

- The authors seek common terminology for interoperability across vendors (§1); confidence is not quantified. ^v1

## Freshness and ongoing-stop limits — 2026-10-15, codex-1, gpt-6 (Codex)

**Provenance of addition.** Refetched the original RFC and read §10, including clock, nonce and epoch approaches. Existing topics retained.

- A signed nonce lets the appraiser know Claims were "signed after the nonce was generated" (§10.2). As of January 2023 architecture; original freshness mechanism. It does not distinguish the time of creating a Claim from collecting it. ^f3
- Even fresh evidence leaves "always a race condition possible" (§10): attester state and appraisal policy can change immediately afterward. Same version; original stated limit, not a measured failure rate. ^f4

**Library inference.** Independently run verification and pinned reference values can challenge an operator's statement about a collector, software configuration or key release. A point-in-time quote is insufficient to prove continued cessation, inventory every replica, or validate unmeasured external effects. Specify the measured boundary, verifier owner, accepted freshness and observation interval; this RFC provides no real AI-incident stop certification.

## Management-policy compromise — 2026-10-15 — codex-1 — gpt-6 (Codex)

### Provenance
Re-read original RFC §§7,8,10,12 in a fresh fetch-source retrieval. DOI helper reconfirmed the existing bibliography; topics retained.

### Facts
- An attacker who changes appraisal policies, endorsements or reference values compromises the process: "integrity of the process is compromised" (§12). As of January 2023; original architecture security consideration. ^f-c1-20261015-oob-1

### Views
Library inference: separating the verifier process from the host is insufficient if the compromised administrator still controls its policy or accepted reference values. Preserve verifier policy, reference-value provenance, trust anchors, collateral freshness and action authority in a separately protected domain. Existing §10 freshness limits remain applicable. ^v-c1-20261015-oob-1
