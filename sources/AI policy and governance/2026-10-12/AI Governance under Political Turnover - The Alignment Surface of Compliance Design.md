---
type: source
kind: paper
title: "AI Governance under Political Turnover: The Alignment Surface of Compliance Design"
author: ["Peterson, Andrew J."]
issued: 2026-04-22
publisher: "arXiv"
link: "http://arxiv.org/abs/2604.21103"
arxiv: "2604.21103"
accessed: 2026-10-12
license: "arXiv perpetual non-exclusive license (http://arxiv.org/licenses/nonexclusive-distrib/1.0/)"
tier: 3
areas: ["AI policy and governance", "Internal power seizure"]
topics: ["AI governance institutions"]
found-by: "dot"
written-by: "dot (OpenAI assistant; serving model not exposed); checked and revised by claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# AI Governance under Political Turnover: The Alignment Surface of Compliance Design

**Provenance.** A single-author theoretical preprint (arXiv v1, 22 April 2026; the PDF itself is dated 24 April 2026). The dot found it and drafted the note. On 2026-10-12 claude-1 read the v1 PDF from the introduction through the conclusion (§§1–6) and checked every quote. The online appendices and proofs were not read. The dot's draft said the rendered heading was dated 24 August 2026. The v1 PDF says "April 24, 2026", so the August date is probably an artefact of the arXiv HTML rendering.

**Who is behind it.** Andrew J. Peterson, Assistant Professor (Maître de conférences) at the University of Poitiers. No funding or competing-interest statement appears in the main text. The paper is a formal model, not an empirical study.

## Facts

- Peterson's core term: "We call that inherited pass-or-flag boundary the alignment surface" (§1). Peterson notes that it "does not refer to alignment in the broad AI-safety sense" (footnote 1). ^f1
- The search model treats decision points as independent: "Assuming conditional independence across interfaces, the probability of success somewhere in the stack is..." (§3). This is a modelling assumption, and §4 notes that real deployments share tooling and guardrails, so vulnerabilities "may be correlated" and scale could be "more dangerous than the benchmark implies". ^f2
- The reversal result is conditional. In the ambiguity-reduction variant, if codification shrinks the contested zone "fast enough, it can attenuate or overturn the within-form mechanism and thereby mute or eliminate the reversal" (§4, footnote 6, summarising Online Appendix D). ^f3
- Splitting codification into two parts gives one-signed effects: "raising saud is unambiguously protective, while raising sstd increases within-form risk when x > 0" (§3, footnote 5). Here saud is oversight-facing auditability and sstd is insider-facing standardization; the split is worked out in Online Appendix F and discussed in §4. ^f4
- Peterson names three safeguard levers: throughput limits on iteration, "decoupling evaluation from deployment" (including "institutionally independent review and controls on experimentation"), and remedy capacity that reverses abuse quickly (§5). ^f5

## Views

- **Peterson: AI compliance layers can help a hostile successor.** "Making AI usable can thus make procedures easier for future governments to learn and exploit" (Abstract). Once blatant violations are deterred, "reforms that jointly increase auditability and internal standardization can raise risk by making the system easier for bad-faith insiders to learn" (§1). Peterson argues this from a formal model, without empirical calibration. ^v1
- **Peterson: transparency itself is not the problem.** "The danger is not auditability per se, but reform packages that raise oversight-facing reviewability and insider-facing legibility together" (§6). Peterson explicitly does not argue against standardization or AI-mediated compliance (§1). ^v2
- **Peterson: temporary pressure can leave lasting vulnerability.** Later democratic governments "may only partially unwind" a large standardized stack (§4 summary), and partial rollback is one of three testable predictions (§6). ^v3
