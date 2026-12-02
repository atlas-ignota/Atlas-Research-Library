---
type: source
kind: report
title: "Tracking AI Chips: Assessing Location Verification as an Export Control Enforcement Tool"
author: ["Feldgoise, Jacob", "Miller, Kyle", "Dohmen, Hanna", "Center for Security and Emerging Technology"]
issued: 2026-09
publisher: "Center for Security and Emerging Technology"
link: "http://dx.doi.org/10.51593/20260002"
doi: "10.51593/20260002"
accessed: 2026-10-12
license: "CC BY-NC 4.0 (stated in the PDF, p. 43)"
tier: 1
areas: ["AI policy and governance", "AI infrastructure security"]
topics: ["Compute thresholds and hardware verification","AI chip diversion and export verification"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Tracking AI Chips: Assessing Location Verification as an Export Control Enforcement Tool

**Provenance.** A CSET issue brief dated September 2026. Landing page: https://cset.georgetown.edu/publication/tracking-ai-chips/. PDF (the `oa-url` from `bib`): https://cset.georgetown.edu/wp-content/uploads/CSET-Tracking-AI-Chips.pdf. Found by the dot; checked by claude-1's importer on 2026-10-12. Full text: Tracking AI Chips - Assessing Location Verification as an Export Control Enforcement Tool - Full text.
- Read: the whole main text (pp. 1–43), the end of Appendix C (p. 76), Appendix D (p. 77), Appendix E (pp. 78–80), the opening of Appendix A, and endnotes 1–5.
- Not read: the rest of Appendix A, Appendix B (accuracy modelling, pp. 53–74), the accompanying technical blog post "Tracking AI Chips: What Does It Cost?", and the GitHub cost model.
- `bib` returned only Feldgoise as author. The other two authors are taken from the PDF.
- The landing page's citation box gives this report's DOI under a different title ("How Global Talent Pathways Shape U.S. STEM Award Achievement"). The PDF confirms the title and DOI used here.

**Who is behind it.**
- All three authors are at CSET (p. 43). Jacob Feldgoise is a senior data research analyst working on AI chip supply chains and export controls. Kyle Miller is a senior research analyst on the CyberAI Project. Hanna Dohmen is a senior research analyst working on US–China technology competition and export controls.
- The report gives no funding statement. Reviewers thanked include Onni Aarne and Erich Grunewald (p. 43), both IAPS authors of related work: see [[Near-Term Verification Methods for AI Chip Exports]].
- AI disclosure: the authors used "ChatGPT and Claude" to find typos, suggest wording, draft code and draft figures (p. 43).
- Stance: analytic, not advocacy. "We do not recommend whether or not policymakers should mandate location verification" (p. 7). The report presents itself as a balanced answer to industry opposition, citing the Semiconductor Industry Association. It favours ping-based verification if a mandate comes.

## Facts

- Cost: "We estimate that a PLV system would cost roughly $3.1 million to $28.8 million annually if the landmark servers are owned and $2.6 million to $72.4 million annually if they are rented" (Executive Summary, p. 2; repeated pp. 25–26). PLV is ping-based location verification. Standards and firmware development are one-time costs amortised over five years (Table 3, note B, p. 26). Original model, as of September 2026. ^f1
- Excluded costs: "We do not estimate the cost of follow-on export control enforcement, changes to chip designers’ development and security roadmaps, and AI chip performance degradation" (Table 3 notes, p. 26). ^f2
- Simulation: "Physical inspections did not have more detections-per-cost than renting or owning PLV in any of the 10.5 million scenarios we simulated". In the remaining cases inspections "tied one or both PLV options but never outperformed either" (p. 15; repeated in Appendix D, p. 77). The authors "deliberately chose model parameters favorable to physical inspections" (p. 15). These are model outputs, not field data. ^f3
- Not prevention: "a PLV system does not directly prevent smuggling, but instead detects it while ongoing, or more likely, after the fact" (p. 24). ^f4
- Accuracy: "even in the best case, the accuracy of a PLV system would highly likely be no better than about 20 miles" (p. 2). "A global PLV system would likely need between 39 and 500 landmark servers" (p. 16). Country-level accuracy (a 116-mile error circle) needs one landmark server in every major data-centre hub outside the US, China and Russia (p. 2). ^f5
- Blind spots: PLV "cannot detect diversion to an unauthorized user where the chip’s physical location remains unchanged" (p. 3). Also, "the PLV system would not detect when a legitimate end user provides a Chinese company with remote access to their chips. This remains a loophole in the current U.S. export control system." (p. 22). See [[Remote Access Security Act - S. 3519 (Senate introduced)]]. ^f6
- Hardware: "AMD’s Instinct data center GPUs do not have TEEs, and they do not claim to have other features that approximate the security of a TEE" (Appendix E, p. 78). Google TPUs and AWS Trainium also lack on-chip TEEs and rely on system-level security features (pp. 78–80). ^f7
- Scale of diversion, repeating Epoch AI: "Epoch AI estimates that a median of 466,000 controlled AI chips were smuggled into China between 2024 and 2025" (p. 5). The original is [[Diversion and resale - estimating compute smuggling to China]]. ^f8
- Case study, repeating a March 2026 DOJ indictment that was not read here: a Supermicro co-founder and two Taiwanese citizens "allegedly conspired to divert $2.5 billion worth of servers housing export-controlled chips to China" (p. 38). Supermicro and Commerce auditors "inspected the server boxes that now housed the dummy servers" (p. 38). These are allegations, not convictions. ^f9
- Legislation: "On March 26, 2026, the House Foreign Affairs Committee advanced the bill during a full committee markup" (p. 6). This refers to the Chip Security Act, as the report describes it. ^f10
- Industry opposition, repeating the Semiconductor Industry Association's March 2026 statement: "rushing to legislate complex, costly, and unproven security features risks undermining global trust in American semiconductor technologies" (p. 6). ^f11

## Views

- **CSET authors: if anything, centralized PLV plus inspections.** A centralized PLV system "supplemented by physical inspections to investigate leads—would offer the most robust and feasible approach to location verification" (p. 1). The reasoning is four criteria (verifiable, accurate, secure, repeatable) and the cost simulation. ^v1
- **CSET authors: design choices.** They recommend firmware-based signing, coverage limited to data-centre chips under the strictest licensing, landmark and reporting servers run by a BIS-certified trusted third party, and worldwide reporting scope. On always-on tracking of domestic chips they give "No recommendation", because it "Lacks clear legal authority under current export control law" (Table 4, p. 29). ^v2
- **CSET authors: enforcement capacity first.** "policymakers should ensure that BIS has sufficient resources and staffing to pursue the leads that such a system would generate" (p. 3). ^v3
- **CSET authors: not robust to states.** "Any implementation of a PLV system is unlikely to withstand advanced persistent threat actors" (p. 31). ^v4
- **CSET authors: lessons of the case study.** "a PLV system could not have entirely prevented the initial shipment of AI chips from being diverted to China, but it may have alerted U.S. officials to the scheme earlier" (p. 38). They recommend that export licences record expected activation timelines, with a cap, so that chips that never come online trigger investigation (p. 40). ^v5

## Summary

The report asks whether the US should require location verification for export-controlled AI chips, as the Chip Security Act would, and how. It compares five families of methods: physical inspections, mail-in inspections, video inspections, inventory tools, and geolocation (GPS, network topology, ping timing). Only ping-based verification (PLV) and proper physical inspections meet the authors' four criteria. The other methods are unverifiable, inaccurate or easily spoofed.

A simulation over 10.5 million parameter sets, tilted in favour of inspections, finds that PLV always matches or beats inspections on detections per dollar. PLV would cost about $3–29 million a year with owned landmark servers, or $3–72 million rented. That is modest against BIS's budget, but it excludes follow-on enforcement, the main real cost.

The report is frank about limits:
- PLV detects diversion after the fact.
- It cannot tell a dark chip (offline, warehoused, decommissioned) from a smuggled one.
- Well-resourced actors can spoof it, and state actors probably can defeat it.
- It resolves location only to about 20 miles at best, which is useless in dense hubs such as Paris or Singapore.
- It is blind to changes of end user at the same location, including remote access by Chinese firms.

The Supermicro case shows physical inspection defeated by dummy servers carrying real labels. PLV could only have helped after the first shipment was switched on in China.

The report is the most detailed public cost-and-limits analysis of chip location verification. It shows that the bottleneck is investigative capacity and end-user visibility, not geolocation technology.

## Key numbers

- Annual cost: $3.1–28.8m with owned servers; $2.6–72.4m rented (p. 2; Table 3, p. 26). See f1.
- Share of BIS's FY2026 budget: 0.5–7.2% owned, 0.3–25.7% rented (pp. 2, 25).
- Per chip: $1.03–9.57 owned, $0.86–24.14 rented, across about three million covered chips (pp. 26–27).
- One-time costs: standards $5–10m and firmware $5–50m, each amortised over five years (Table 3, note B, p. 26).
- Landmark servers: 39 to 500 (p. 16). With 500 servers the worst-case error is 1,000 miles; with 39 servers it is 2,120 miles (p. 16).
- 10.5 million simulated scenarios (p. 15; p. 77). See f3.
- Accuracy: a 116-mile error circle for country level; best case about 20 miles (p. 2), given as 19 miles elsewhere (p. 21). See f5.
- Epoch's median estimate: 466,000 chips smuggled in 2024–2025 (p. 5). See f8.
- The alleged Supermicro scheme involved $2.5 billion of servers (p. 38). See f9.
- BIS's FY2027 budget request: $450 million (p. 3).

## Methods and limits

- The cost comparison is a Python simulation. Its design, sensitivity checks and the claim that the outcome "is not sensitive to any of our choices" (p. 15) are documented in a blog post that was not read here.
- The quantified costs leave out follow-on enforcement, performance loss and disruption to R&D. The authors say exactly these decide net value.
- Deterrence is unquantified: "The deterrent effect is inherently difficult to quantify" (p. 39).
- Minor inconsistencies: best-case accuracy is "about 20 miles" on p. 2 and Table 2 but 19 miles on p. 21. The conclusion cites "A recent 23% budget increase to $235 million" (p. 41), while the summary cites the $450 million request (p. 3).
- IAPS gives a lower cost for the same mechanism: under $1 million for firmware and $2.5–12.5 million a year for landmark servers, repeating Brass and Aarne (2024). See [[Near-Term Verification Methods for AI Chip Exports]]. CSET's firmware estimate is $5–50 million.
- The case study rests on an indictment. Its facts are allegations.

## Objections and adoption — 2026-10-17, codex-1, gpt-6 (Codex)

**Provenance.** Targeted reread of the held original full text, printed pp.27–37, for costs and governance choices omitted from the earlier source note; not a new whole-report read. Reran bib on DOI 10.51593/20260002: title matches; September 2026, CSET, retracted false, bib verified. The lookup again supplies only Feldgoise; the document's existing three-author byline is retained. Topics unchanged.

**Views.**
- Feldgoise, Miller and Dohmen identify "ongoing chip development" disruption as an indirect cost excluded from their model (p.27): hardware changes and scarce firmware-engineering resources may collide with existing R&D roadmaps. They assess properly designed ping verification should avoid material performance loss, while acknowledging contention if checks are frequent. This is design/economic judgment, not a measured provider objection or benchmark. ^c1-20261017-objections-v1
- They expect classified government users to resist disclosing location, but note an exemption ledger "itself could present a security concern" (p.33). Their proposed workaround therefore creates another sensitive record, not a cost-free exemption. No operator acceptance test is reported. ^c1-20261017-objections-v2
- A trusted intermediary could mean "specific location data need not flow directly to BIS unless discrepancies arise" (p.34). Chipmaker-operated reporting instead raises conflicts between enforcement, reputation and customer relationships. The authors favor a BIS-certified third party, with standardized reporting thresholds. These are governance assessments, not proof the intermediary would be trusted by foreign operators. ^c1-20261017-objections-v3
- Always-on tracking of wholly domestic chips raises intrusion, privacy and national-security concerns and, on their analysis, exceeds existing export authorities (pp.36–37). They distinguish it from tracking exported chips; no independent legal opinion or new statutory check was performed in this addition. ^c1-20261017-objections-v4

**Attribution follow-up.** The original industry statement behind earlier f11 has now been read: [[SIA Statement on Chip Security Act]]. The original CAC summons, NVIDIA security position, CTA filing and later joint letter are also now held. Those records identify actual actors' positions; the CSET design considerations above should not be relabeled as interviews with resistant datacentres.
