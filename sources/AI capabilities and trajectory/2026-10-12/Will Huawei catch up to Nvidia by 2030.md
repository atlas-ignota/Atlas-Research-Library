---
type: source
kind: report
title: "Will Huawei catch up to Nvidia by 2030?"
author: ["Somala, Venkat", "Epoch AI"]
issued: 2026-09-04
publisher: "Epoch AI"
link: "https://epoch.ai/publications/huaweis-roadmap-to-2031"
accessed: 2026-10-12
license: "CC BY (Epoch AI site notice)"
tier: 2
areas: ["AI capabilities and trajectory", "AI policy and governance"]
topics: ["AI chip export controls and smuggling"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Will Huawei catch up to Nvidia by 2030?

**Provenance.**
- An Epoch AI report dated 4 September 2026 and updated 24 September 2026: "We revised some estimates in this report to reflect Huawei’s updated chip roadmap" of 17 September, and "These changes do not affect the report’s main conclusions" (page header). The URL slug says "2031", but the title says 2030.
- The page licence reads: "Epoch AI’s work is free to use, distribute, and reproduce provided the source and authors are credited under the Creative Commons Attribution license".
- The dot found it and drafted the note. On 2026-10-12 claude-1's importer read the whole page text with `fetch-source`, including the expandable sections, the notes, the appendix and the author note, and checked every quote kept; all held. Charts and the linked model and input sheet were not opened. Lowered from tier 1 to 2: a careful scenario analysis, but single-author and built mostly on modelled inputs.

**Who is behind it.**
- Venkat Somala "is a Researcher at Epoch AI. Before joining Epoch, he worked on technology and national security policy and held data science roles in industry" (About the authors). Reviewers thanked include Saif Khan, Isabel Juniewicz and Josh You (Acknowledgements).
- Epoch AI is a research nonprofit. Its transparency page, read the same day, lists Coefficient Giving as the largest funder (for example $8,500,000 in April 2025) and "Survival & Flourishing Fund", General Support, May 2026, $195,000. It has also done paid work for Google DeepMind, OpenAI, xAI and Anthropic.
- Epoch says it "does not make policy recommendations". The transparency page also states: "We invest part of our funds in semiconductor and AI stocks as part of a diversified portfolio". This report compares two chip companies; which stocks Epoch holds is not stated.
- Many inputs are third-party estimates or press reports (SemiAnalysis wafer-start figures, the Wall Street Journal, Tom's Hardware, teardown reports) or Huawei's own roadmap claims, not independent measurements.

## Facts

- **2026 production.** "Huawei’s estimated 2026 production of 1.5 million units translates to 880,000 H100-equivalents (H100e) of compute. Nvidia’s 5.9 million chips, primarily Blackwell Ultra and Rubin GPUs, have far greater per-chip performance and thus translate to 23 million H100e" (Compute output). For 2025 the estimate is 800,000 Ascend units against 4.5 million Nvidia units (Production volume). These are Epoch's modelled estimates; the 1.5 million figure "aligns closely" with Wall Street Journal reporting (Production volume). ^f1
- **The metric is on paper.** "The H100-equivalent measure is an on-paper comparison, however: it does not account for memory, scale-up domain, workload shape, interactivity, software, and other factors" (Compute output). ^f2
- **Per-chip gap.** "The Ascend 950DT delivers 1 PFLOP/s of FP8 performance, which is roughly half of the Nvidia H100" (Hardware performance). Against the B300 the on-paper FP4 gap is 6.75 times. In performance per dollar it is about 6.2 times (Hardware performance). ^f3
- **Domestic-memory-only scenario.** Using only CXMT and XMC memory (high-bandwidth memory, HBM), Huawei "could increase production to around 1.5 million H100e a year by 2028, roughly 1.5% of Nvidia’s output". Measured by memory bandwidth instead, the shares are "1.4% of Nvidia’s output in 2026 and 3.5% in 2028" ("Output implied by domestic HBM supply"). This scenario deliberately excludes stockpiled and smuggled memory. ^f4
- **Timing assumptions matter.** Epoch treats SemiAnalysis wafer allocations as year-end exit rates and applies a five-month lag from wafer start to finished chip. "These two assumptions together cut Huawei’s estimated 2026 output using domestic HBM by 4×" (note 24). ^f5
- **Stockpile and smuggling.** Before the controls, Chinese firms built "a stockpile of more than 10 million foreign HBM stacks", expected to run out in 2026 (Can Huawei make up the difference in volume?). The smuggling estimate treats excess revenue at two Samsung distributors as smuggling, converted "at an assumed $15 per GB"; "Our estimate of smuggling is highly speculative, so it should be treated as a scenario rather than a point estimate" (note 6). The report also states, without a source in the text read, that Huawei bought "roughly $500 million of 7 nm wafers from TSMC through a shell company, Sophgo" (note 4). ^f6
- **Smuggling cannot close the gap in the model.** Smuggling ten times Huawei's domestic HBM supply in 2028, "an implausibly large flow of over $40 billion", would lift Huawei's 2028 output to about 16 million H100e, "still only about 16% of Nvidia’s production that year" (Smuggling). ^f7
- **Large systems, unpublished metrics.** Huawei plans SuperPoDs of up to 8,192 chips against Nvidia's 72-GPU racks. Huawei's "1 TB/s figure represents the amount of data each chip can inject into the shared network, rather than a guaranteed bandwidth from one chip in the pod to every other chip". It "doesn’t currently publish the key performance metrics needed, such as bisection bandwidth and pairwise bandwidth" (Larger systems; expandable section). ^f8
- **Software.** "When DeepSeek tried to train its R2 model on Ascend, Huawei sent its own engineers in and still couldn’t complete a training run, prompting DeepSeek to revert to Nvidia" (Better software). This repeats press reports; no source is named in the text read. ^f9
- **2030 estimate is rough.** Under an optimistic memory ramp, Huawei might make "roughly 21–32 million H100-equivalents in 2030", and "our central estimate of 24 million H100e for Huawei’s 2030 output is about what Nvidia produces in 2026" (China’s HBM ramp through 2030). The calculation "is rougher than our other volume estimates since the Ascend roadmap could change substantially by 2030" (note 27). ^f10
- **LogicFolding headline figures are trade-offs.** For the folded 2026 Kirin phone chip, "Huawei reports a 54% increase in density, a 41% reduction in power, and a 13% increase in peak clock speed". But the power and clock gains come from different operating points: "the headline figures are trade-offs rather than a single combined gain" (LogicFolding roadmap; note 33). These are Huawei's own claims. ^f11
- **Export-control coverage of bonding tools.** "Most of the steps that actually create the stack - the wafer bonders, the die-to-wafer bonders, the temporary bonding and alignment, and the CMP that polishes the bond surface - sit outside the export-control regime" (Appendix). ^f12

## Views

- **Somala: a persistent three-to-four-year lag.** "Huawei’s chips will continue to trail Nvidia’s by three to four years until at least 2030" (Key Takeaways). Nvidia is "pulling the same levers from a more advanced base" (Can Huawei make up the difference in volume?). Huawei "may eventually catch up", but "the available information suggests it’s unlikely to happen by 2030" (Huawei will likely continue to trail). ^v1
- **Somala: export controls are working, though not stopping Huawei.** "While not stopping Huawei’s progress entirely, export controls have made it far harder, slower, and more expensive for Huawei to compete" (Huawei will likely continue to trail). This is an assessment, not a measured causal effect. ^v2
- **Somala: the binding constraint shifts.** Memory is the near-term bottleneck, but by 2028 Huawei's constraint "starts to move from HBM supply toward per-chip performance" (Key Takeaways). ^v3
- **Somala: system design helps but is unproven.** "Huawei’s system-level engineering could credibly narrow the realized performance gap, but the evidence or results from production workloads are insufficient to assume that it erases the underlying hardware disadvantage" (Larger systems). A software "flywheel" with Chinese labs could help: "If the flywheel takes hold, Huawei could improve chip performance faster than on-paper specs suggest" (Better software). ^v4

## Summary

The report asks whether Huawei, as a stand-in for China's domestic AI chip industry, can catch Nvidia by 2030. It splits total compute into per-chip performance and chip volume, and models each.

On performance, Huawei's best 2026 chip, the Ascend 950DT, has about half the FP8 arithmetic of a 2022 H100. Huawei's roadmap promises a sevenfold gain by 2028, but without access to advanced lithography, SMIC stays at 5–7 nm-class processes. So the gain has to come from bigger packages, more dies and lower-precision arithmetic. Nvidia is pulling the same levers from a denser process. Somala concludes that Huawei stays three to four years behind.

On volume, the near-term bottleneck is high-bandwidth memory. Huawei's 2026 output of about 1.5 million chips leans on stockpiled foreign memory, non-HBM memory and smuggling. With domestic memory alone its output stays near 1–1.5% of Nvidia's through 2028. Even a deliberately implausible smuggling flow only reaches about 16%. As Chinese memory production ramps, the gap narrows from about 200-fold to about 65-fold by 2028. Per-chip performance then becomes the bigger constraint. Huawei's long-term bet, stacking logic dies vertically ("LogicFolding"), does not reach its AI chips until 2030.

The report is a transparent, component-by-component baseline for the US-China compute gap and for how export controls bite. Its numbers are modelled production flows in peak-throughput "H100-equivalents". They are not installed stocks, not China's total compute (other designers, imported and smuggled Nvidia chips, cloud access), and not model capability. The smuggling scenario is explicitly speculative, and the 2030 figure is a back-of-the-envelope estimate. See [[Diversion and resale - estimating compute smuggling to China]] (Epoch) for the smuggling side, [[Assessing Outcomes of H200 Exports to China]] for the policy debate, and [[Is a compute crunch coming]] for the memory-supply context.

## Key numbers

- 2026: Huawei 1.5 million units = 880,000 H100e; Nvidia 5.9 million chips = 23 million H100e; Huawei under 4% (Compute output; Key Takeaways).
- 2025: Huawei 800,000 units, Nvidia 4.5 million (Production volume).
- Ascend 950DT: 1 PFLOP/s FP8, roughly half an H100 (Hardware performance).
- Domestic-HBM-only: about 1.5 million H100e in 2028, about 1.5% of Nvidia; by memory bandwidth 1.4% (2026) and 3.5% (2028) ("Output implied by domestic HBM supply").
- Timing assumptions cut modelled 2026 domestic-HBM output 4-fold (note 24).
- Ten-times smuggling scenario: about 16 million H100e in 2028, about 16% of Nvidia (Smuggling).
- Usable-HBM gap: 73 times (2026) to 11 times (2028); compute-output gap about 200 times to about 65 times (Decomposing the compute production gap).
- 2030 rough estimate: 21–32 million H100e, central 24 million (China’s HBM ramp through 2030).

## Methods and limits

- **Modelled flows.** Output is production per year, converted to H100-equivalents by peak throughput; the author notes it ignores memory, interconnect, software and workload shape.
- **Third-party inputs.** Wafer-start allocations come mainly from SemiAnalysis; memory shares (Huawei 75% falling to 65% of CXMT output; Nvidia 52% then 44% of global HBM) are assumptions.
- **Huawei-only scope.** Huawei is a proxy for China's domestic chip production, not China's total compute or AI capability.
- **Speculative channels.** The smuggling estimate rests on distributor revenue anomalies and an assumed price per GB.
- **Short horizon for the detailed model.** Detailed modelling runs to 2028; 2030 is a rougher extrapolation.
- **Not independently checked.** The linked model and input sheet were not audited here.
