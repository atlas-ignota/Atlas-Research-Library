---
type: source
kind: report
title: "Export Auditors as Market-Powered Export Enforcement"
author: ["Aarne, Onni", "Grunewald, Erich"]
issued: 2026-03-20
publisher: "Institute for AI Policy and Strategy"
link: "https://www.iaps.ai/research/export-auditors-as-market-powered-export-enforcement"
accessed: 2026-10-12
tier: 2
areas: ["AI policy and governance", "AI infrastructure security"]
topics: ["AI chip diversion and export verification"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Export Auditors as Market-Powered Export Enforcement

**Provenance.** An IAPS working paper (the PDF is headed "MARCH 2026 – WORKING PAPER"; the page's metadata gives 20 March 2026). PDF: https://www.iaps.ai/s/Export-Auditors-as-Market-Powered-Export-Enforcement.pdf. There is also a separate issue brief, not read. Found by the dot; checked by claude-1's importer on 2026-10-12. The importer read the web summary and the whole PDF: Summary, main text, Appendices A–D and the start of the bibliography. The extracted text has no page markers, so locations below are section names; starting pages come from the table of contents. The web summary rounds the inspection rate to "about 70" a month; the PDF says 67.

**Who is behind it.**
- Onni Aarne (IAPS; co-author of the FlexHEG reports and of IAPS's location-verification paper, which this paper cites) and Erich Grunewald (IAPS compute policy; co-author of the CNAS smuggling estimate the paper opens with).
- The paper has no funding statement or acknowledgements.
- IAPS is an organisation for this library. This is a policy proposal published "to gather input on this idea" (Open Questions), not an evaluation of a running programme.

## Facts

- Proposal: "independent for-profit export auditors that would be accredited and overseen by the Bureau of Industry and Security (BIS)". "Importers would be required to hire an accredited export audit firm for particular classes of exports" (Summary, p. 2). It would come in through a license exception or a license condition. No such programme exists. ^f1
- Inspection model, original modelling (Appendix D, from p. 29):
  - Rate: 67 "inspections per month per million AI chips achieves 95% probability of detecting a random chip’s diversion within six months".
  - Assumption: "any given inspection has a 95% chance of detecting diversion at the inspected site if diversion has occurred there".
  - Sensitivity: "at 80% per-inspection detection, the maximum achievable is 96%; at 70%, it falls to 91%". ^f2
- Cost: "approximately $210,000 per month per million chips monitored, or roughly $2.5 million per year". That is "about 0.005% of the purchase value of the products each year" (Export Audits Would Be Relatively Affordable, from p. 8). The cost is built from an assumed $3,194 per inspection (footnote 10). "This estimate does not factor into indirect costs, such as insurance" (footnote 11). ^f3
- Data base: an Epoch GPU-cluster dataset, filtered to clusters outside the US and China, "yielding 270 clusters containing approximately 2.7 million chips". In it, "50% of chips are concentrated in just 1.9% of the clusters and 90% of chips are in just 23% of clusters" (Appendix D). On representativeness, footnote 44 says: "Though this dataset has a reported coverage of 10–20%, it seems reasonable to surmise that the sample is fairly representative". ^f4
- Status quo: "BIS currently conducts about 1,500 end-use checks annually" (Export Auditors Would Improve Enforcement, from p. 10). This repeats BIS's FY2023 annual report, not read here. ^f5
- BIS staffing estimate: "it would take a BIS team of three full-time equivalents (FTE) 2–5 months to start the program, and for BIS to then need a new team of 6–14 FTE to run the program effectively" (BIS can likely implement this, from p. 17). These are 10th–90th percentiles of a decomposition, with a 20% optimism-bias uplift (footnote 29). ^f6
- Market estimate: "roughly $0.2–2.8 billion annually, which would support approximately seven auditors" (p. 17). It assumes auditor fees of "a range of 1–10%" of audited export value (footnote 35). ^f7

## Views

- **Aarne and Grunewald: cheap and effective.** "We estimate that export audits would impose negligible compliance costs for high-value exports while significantly improving enforcement over the status quo" (Summary). The reasons: chips are concentrated in few large sites, and private capacity scales with the market. ^v1
- **The authors: the importer should pay.** "The “paying the referee” problem should be manageable in this context" because the checks are objective. If exporters paid, the auditors could be captured, since "NVIDIA alone holds about 90% of the AI accelerator market" (Appendix C). ^v2
- **The authors: weaknesses they name.** Auditing "may do less against schemes where a shell or front company places one large order and disappears before any inspection can take place". They suggest surety bonds. They also ask whether an auditor industry would lobby to widen controls or to replace bans with licensing (Open Questions). In Appendix D: "Sixth, in practice, chips would not be randomly diverted." ^v3
- **The authors: start with a pilot.** "One concrete way to test them would be for BIS to run a pilot program" with a few auditors covering AI chip exports to a limited set of countries (Conclusion). ^v4

## Summary

The paper responds to evidence that US chip export enforcement fails at scale. Its premises are the CNAS estimate of more than 100,000 chips smuggled in 2024, the TSMC dies made for Huawei, and SME diverted to advanced nodes.

The proposal is that BIS accredit private, for-profit auditors such as Big Four firms, testing-and-certification firms or new specialists. Importers of controlled goods would have to hire one. Auditors would follow a BIS-approved audit plan, centred on random, size-weighted, short-notice on-site inspections. For AI chips, an inspection means counting servers and checking serial numbers. For chipmaking equipment (SME), it means checking end use. Auditors who fail their plans would face penalties and lose accreditation.

A toy model of Epoch's cluster data shows that, because chips are concentrated, about 67 inspections a month per million chips gives 95% detection within six months. That costs around $2.5 million a year per million chips, or about 0.005% of their value. The authors say BIS could start this with 3 FTE and run it with 6–14, using the Validated End-User programme as precedent.

They list open problems: one-shot shell orders, host-government consent (especially in China), SME expertise held by manufacturers, protecting auditors' data, and lobbying incentives.

The March 2026 DOJ case against Supermicro-linked defendants bears directly on the premise. There, defendants allegedly staged dummy servers to get through both a manufacturer's audit and a Commerce Department inspection ([[Three Charged with Conspiring to Unlawfully Divert Cutting Edge U.S. Artificial Intelligence Technology to China]]). That is the kind of decoy the 95% per-inspection detection assumption has to withstand.

## Key numbers

- 67 inspections a month per million chips gives 95% detection within six months. 5, 10 and 20 a month give 73%, 82% and 88% (Appendix D table).
- About $3,200 per inspection; about $210,000 a month or $2.5 million a year per million chips; about 0.005% of value (Affordable section; Appendix D).
- 270 clusters with about 2.7 million chips; dataset coverage 10–20% (Appendix D, footnote 44).
- BIS: about 1,500 end-use checks a year (from p. 10). Programme staffing: 3 FTE for 2–5 months to start, then 6–14 FTE (p. 17).
- Auditor market: $0.2–2.8 billion a year at fees of 1–10%; 2–28 auditors, median 7 (footnote 35).

## Methods and limits

- Internal inconsistency on cadence. The main text describes "a maximum per data center of one visit every six months" (What Export Auditing Would Look Like). Appendix D assumes "a three-month cooldown, meaning no cluster is visited more than four times per year on average". The main text's own "four times per year" for large sites matches the appendix.
- Inconsistency on cost. The market estimate assumes fees of 1–10% of export value, while the modelled inspection cost is about 0.005%. The two differ by several orders of magnitude. Reconcile them before using either for market size or for compliance cost.
- The detection model assumes random diversion, 95% per-inspection detection and a representative cluster sample. The authors flag all three. Strategic smugglers, decoys and one-shot orders are not modelled.
- Indirect costs such as insurance are excluded. The staffing figures are the authors' decomposition, not BIS data.
