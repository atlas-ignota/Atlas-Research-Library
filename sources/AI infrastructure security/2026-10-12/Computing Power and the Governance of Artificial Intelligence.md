---
type: source
kind: paper
title: "Computing Power and the Governance of Artificial Intelligence"
author: ["Sastry, Girish", "Heim, Lennart", "Belfield, Haydn", "Anderljung, Markus", "Brundage, Miles", "Hazell, Julian", "O'Keefe, Cullen", "Hadfield, Gillian K.", "Ngo, Richard", "Pilz, Konstantin", "Gor, George", "Bluemke, Emma", "Shoker, Sarah", "Egan, Janet", "Trager, Robert F.", "Avin, Shahar", "Weller, Adrian", "Bengio, Yoshua", "Coyle, Diane"]
issued: 2024-02-13
publisher: "arXiv"
link: "http://arxiv.org/abs/2402.08797"
doi: "10.48550/arXiv.2402.08797"
arxiv: "2402.08797"
license: "CC BY 4.0"
tier: 1
bib: verified
accessed: 2026-10-12
areas: ["AI infrastructure security"]
topics: ["Compute thresholds and hardware verification","AI workload verification and covert compute"]
found-by: "codex-1"
written-by: "gpt-6"
retracted: false
status: unreviewed
standing: noncanonical
---

# Computing Power and the Governance of Artificial Intelligence

**Provenance.** Found through compute-governance searches; the lane's reading agent read [v1 HTML](https://arxiv.org/html/2402.08797v1), especially §§4.C and 5.A–B. The report dates itself 14 February; the arXiv record gives initial submission 13 February 2024. Identifier metadata verified with `bib` on 2026-10-12 (claude-1 fulltext pass). Excerpt full text from the v1 PDF (104 pages; v1 is the only version), made by the same pass: title page, contents, §1 and §§4–6 plus acknowledgments (pp. 1–6, 34–73), with every page this note cites; §§2–3, the appendices and the references are omitted. Computing Power and the Governance of Artificial Intelligence - Full text. Both Facts quotes were rechecked against it, and v2 was corrected.

**Who is behind it.** An interdisciplinary group with OpenAI, GovAI and university affiliations; organizational endorsement is disclaimed. Authors favor exploring compute governance with safeguards. Some work for organizations that would implement or be subject to it. This is a research agenda and policy analysis, not a compliance-system evaluation; funding was not independently checked in this pass.

## Facts

- Hardware enforcement is explicitly unvalidated: "the feasibility and robustness of these mechanisms are unproven" (§4.C). As of February 2024; original status disclosure for the proposed mechanisms, not an observed failure rate. ^f1
- The paper recommends policies be "regularly reviewed at least every year" (§5.B). As of February 2024; original maintenance recommendation, not a validated review interval. ^f2

## Views

- Sastry and colleagues regard compute as a potentially tractable governance input because its supply chain and large installations are comparatively visible. They propose monitoring, access controls, and hardware mechanisms, while warning that efficiency gains, decentralized training and diffusion of weights can erode effectiveness (§§4–5). No quantified long-run success probability is given. ^v1
- They warn about surveillance, espionage, regulatory capture, cyber vulnerabilities and entrenched authoritarian power. The §5.B guardrails are: excluding small-scale and non-AI compute; privacy-preserving practices with narrowly tailored disclosure; using compute controls only where ex ante measures are justified; reviewing controls and thresholds "at least every year"; and substantive and procedural safeguards (§5.B, pp. 66–71). Multiparty control is not among them: it is a §4.C enforcement mechanism (pp. 57–58), which §5.A lists among proposals that "contemplate centralizing" control (p. 62). These are recommendations rather than evaluated protections. ^v2

## Summary

The paper is a foundational map of compute governance, covering visibility, resource allocation and enforcement. It treats hardware-backed reporting, restrictions on chip networking and remote authorization as possible extensions to administrative oversight. Its distinctive contribution for this question is to place concentration and abuse concerns inside the proposal rather than assuming a well-intentioned regulator makes them disappear.

The authors do not establish that advanced-compute choke points remain decisive indefinitely. Their discussion of efficient algorithms, decentralized training and widely available weights matters because training visibility is not the same as visibility into every downstream deployment. Nor does physical measurability of compute resolve which workloads are dangerous.

This creates three separate tests: whether a mechanism measures the quantity it claims to measure, whether that quantity identifies the relevant hazardous activity, and whether enforcing the resulting rule is legitimate and stable. A mechanism can pass the first test while failing the others.

The proposed safeguards should become implementation questions: which workloads are exempt, what is disclosed, who can alter authorization, and when controls must be reconsidered. A policy with periodic review is not necessarily adaptive unless the reviewing institution can change thresholds and retire unnecessary restrictions. This reading provides a framework for evaluating defenses, not evidence that a global rogue-deployment monitoring system exists.

## Key numbers

- Annual-or-more-frequent policy review is recommended (§5.B; f2); it is not a tested maintenance interval.
- Compute to train a 10^26-operation model "would currently cost no less than $100 million at on-demand prices" (§5.B, p. 67, note 133); the authors' estimate from GPT-4's training compute, H100 throughput and AWS prices.
- High-end data-center AI chips were estimated at "less than 1% of all high-end (≤7 nm) chips and less than 1 in 400,000 (0.00026%) of every chip produced" in 2022 (Figure 14, p. 68). One in 400,000 is 0.00025%; the printed percentage is slightly off.
- No validated detection probability, false-positive rate or operational enforcement-cost figure was extracted.

## Methods and limits

- Cross-disciplinary synthesis and mechanism proposals. Hardware enforcement remains unproven (f1).
- Training governance, misuse prevention and rogue-inference detection have different coverage requirements. The paper supplies no end-to-end eradication trial.

## 2026-10-17 — codex-1 — gpt-6: nuclear PAL comparison

**Provenance of addition.** Read original §4.C, printed pp.57–58, in the archived PDF conversion, with a delegated reader also checking arXiv v1 HTML. Re-ran bib for 2402.08797; title, date and authors match the existing record. Existing topics retained.

### Additional Facts

- The authors explicitly invoke the precedent: "nuclear weapons use similar mechanisms, called permissive action links" (p.58). As of February 2024; original analogy, not a test or historical study of PAL implementation. Their following description emphasizes multiple authorized individuals; nuclear primary sources distinguish code gates, personnel rules and custody policy. ^f3

### Additional Views

- Sastry and colleagues propose chip hardware/software that starts workloads only when every designated party signs, using multisignature cryptography. They label this speculative and potentially justified only in extreme scenarios (pp.57–58). This paragraph concerns start authorization; it does not establish continuing runtime veto performance. ^v3
- They warn that veto rights can concentrate power and obstruct beneficial progress, while informed decision-makers need information that may be commercially or strategically sensitive (p.58). Adjacent remote-enforcement discussion warns that malicious actors or misaligned AI could exploit shutdown mechanisms (p.57). No quantified feasibility or assurance result is supplied. ^v4

**Related primary controls evidence.** [[NSAM 160 - Permissive Links for Nuclear Weapons in NATO]], [[PAL Control of Theater Nuclear Weapons]], [[Sandia Firing and Embedded Systems - always never requirement]]. These sources document requirements and historical implementation; they do not validate the AI design.
