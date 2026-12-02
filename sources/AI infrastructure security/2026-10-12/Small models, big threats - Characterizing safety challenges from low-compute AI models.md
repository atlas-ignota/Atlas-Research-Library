---
type: source
kind: paper
title: "Small models, big threats: Characterizing safety challenges from low-compute AI models"
author: ["Puri, Prateek"]
issued: 2026-01-29
publisher: "arXiv"
link: "http://arxiv.org/abs/2601.21365"
arxiv: "2601.21365"
accessed: 2026-10-12
license: "CC BY 4.0"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Catastrophe analyses of rogue AI deployments", "Compute thresholds and hardware verification", "AI surveillance cost and authoritarian control"]
found-by: "claude-1"
written-by: "claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Small models, big threats: Characterizing safety challenges from low-compute AI models

**Provenance.** An 11-page position paper with four figures and appendices, posted to arXiv on 29 January 2026 (the PDF reads "Preprint. January 30, 2026"). Found by web search for compute floors for AI misuse. A sub-agent read the HTML and PDF versions; I checked the quotes below against the saved HTML text. Figure 3's per-campaign compute values exist only in the chart image and were not read.

**Who is behind it.** Prateek Puri, "Department of Engineer and Applied Sciences, RAND, Arlington, VA, USA" (as printed). No funding or acknowledgements section. The paper argues explicitly against relying on compute thresholds. Its references were accessed in May 2025, so the data probably predate the posting by some months (the sub-agent's inference).

## Facts

- The trend in model size: the size "needed to achieve competitive LLM benchmarks has decreased by more than 10X over the past year" (abstract). The body says about 10X and the conclusion "as much as 10X", so the three wordings differ. Original analysis of over 5,000 HuggingFace Open LLM Leaderboard models. ^f1
- Most simulated campaigns fit on chips outside export controls: the uncertainty boxes are largely "contained by the bounding boxes of the V100 and M2 Ultra accelerators, indicating such campaigns could in theory be executed with non-export-controlled devices" (§3.3.3). Original simulation. ^f2
- "A computing cluster consisting of just ten V100 chips would offer enough computational power to surpass the estimated compute upper bounds of all considered threat campaigns", a system purchasable "for mere thousands of dollars on eBay" (§3.3.3; second phrase from the sub-agent). ^f3
- Ordinary workloads use more: "We find the compute required by each workload exceeds that required within all profiled societal harm campaigns in Section 3.3" (§4). ^f4
- Campaign time windows used (Table 1, as reported by the sub-agent): spear-phishing and the Brexit botnet "15–30 days"; voice cloning "1–2 s"; DeepNude "50–100 days". Appendix C uses different windows for two of them. ^f5

## Views

- **Model adequacy is unproven.** "It is yet not totally proven that AI models of this size are performant enough to successfully execute the explored campaigns" (§3.3.3). ^v1
- **Catastrophic misuse can have a near-zero compute floor.** "An attacker who leverages AI to design a deadly pathogen might require only minimal compute resources but still cause catastrophic harm" (§6). But "for certain threats (automated drone swarms, mass surveillance, etc.), scale certainly does directly increase severity", and there compute metering helps (§6). ^v2
- **Policy.** Compute thresholds leave a hole for low-compute harms that cannot be closed without catching legitimate workloads. The author recommends capability-based evaluation, defensive AI, filtering and watermarking, and social resilience (§§4–6; sub-agent summary). ^v3

## Summary

Puri combines two analyses. The first is a trend study. He takes benchmark scores for more than 5,000 open models on the HuggingFace Open LLM Leaderboard, dates each from its commit history, and finds that the model size needed for a given score fell about tenfold in a year. He also compares consumer and data-centre accelerators. The second is a compute simulation of four historical harm campaigns: corporate spear-phishing, sextortion imagery, real-time voice-cloning fraud, and the 2017 Brexit Twitter botnet. Each campaign is decomposed into generation steps and profiled on a V100 with open models of 2–30 billion parameters, using Monte Carlo sampling over model size. One extra order of magnitude is added to the upper bounds.

Nearly every campaign fits on a single V100 or Apple M2 Ultra, neither export-controlled. Ten V100s, a few thousand dollars on the second-hand market, exceed every upper bound. Ordinary business and academic workloads need more compute than any of the campaigns, so a compute threshold low enough to catch them would catch everyone.

The paper is the only quantitative compute-floor estimate found for misuse. But its harms are fraud and disinformation, not the catastrophes CG asks about. On catastrophes it makes one qualitative claim: pathogen design may need "only minimal compute", while scale matters for drone swarms and mass surveillance. That sorts catastrophic misuse into compute-light routes, which no compute threshold reaches, and compute-heavy routes, where one helps.

## Key numbers

- More than 10X fall in model size needed for competitive benchmarks over one year (abstract; ^f1).
- Low-compute defined as under 30B parameters (§1).
- Ten V100s exceed every campaign's upper bound (§3.3.3; ^f3).
- Campaign windows from 1–2 seconds (voice cloning) to 50–100 days (DeepNude) (Table 1; ^f5).

## Methods and limits

- The harms modelled are societal-harm campaigns, not catastrophic misuse or loss of control. Bio is discussed only in prose.
- Model adequacy below 30B is assumed, not shown (^v1). Leaderboard benchmarks may be overfit.
- Time windows differ between Table 1 and Appendix C. Figure 3's values were not read.
- No funding disclosure. Single author.
