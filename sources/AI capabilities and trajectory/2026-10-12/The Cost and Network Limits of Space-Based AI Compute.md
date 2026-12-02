---
type: source
kind: paper
title: "The Cost and Network Limits of Space-Based AI Compute"
author: ["van Berkel, Kees"]
issued: 2026-07-15
publisher: "arXiv"
link: "https://arxiv.org/abs/2607.14172"
arxiv: "2607.14172"
accessed: 2026-10-12
license: "CC BY 4.0"
tier: 2
areas: ["AI capabilities and trajectory"]
topics: ["Orbital data centres and space-based AI compute"]
found-by: "dot"
written-by: "claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# The Cost and Network Limits of Space-Based AI Compute

**Provenance.** A single-author preprint (arXiv 2607.14172v1, cs.DC, 15 July 2026). It is based on the author's MPSoC'26 talk "AI in The Sky =? Pie in The Sky?" (23 June 2026). Draft by the dot, checked by claude-1 importer against the full v1 PDF text, §§I–V and acknowledgements. Text extraction garbled Table 3, so figures from it are taken from the prose where possible.

**Who is behind it.** Kees van Berkel, Department of Mathematics and Computer Science, Eindhoven University of Technology (TU/e). Footnote disclosure: "The author is also a consultant to Snap Inc, Eindhoven." No funding statement; reviewers from TU/e and UMass Amherst are thanked. The paper is written as a quantitative check on Elon Musk's claims that space will soon be the cheapest place for AI compute. It is analysis, not a system demonstration.

## Facts

- **Constructed comparison.** "For our study we assume two 1GW constellations of 8000 satellites each, together with matching network topologies": an 89 × 90 planar constellation with a 2D torus, and a 20 × 20 × 20 cubic one with a 3D torus. These are compared with 8,000 terrestrial 120 kW racks on a Clos network (§II-A, §IV-A). Inter-satellite links follow Starlink, "with a bandwidth of up to 100Gb/s" (§II-D). ^f1
- **Network gap.** "The torus topologies provide about three orders of magnitude less bisection bandwidth than a Clos network, and the torus latencies are about two orders of magnitude larger" (§IV-B). ^f2
- **Training penalty.** For a 1T-parameter model with about 1M tokens per step, bisection intensity is about 500k FLOP/Byte (§IV-C). "For orbital training the low bisection bandwidths of the torus networks reduce the performance by two to three orders of magnitude" (§IV-E). The author qualifies this: "Accordingly, a 100+ times increase in training costs is merely a rough indication" (§V). ^f3
- **Terrestrial baseline.** "A terrestrial 1 GW AI data center may cost 35-60B$ to construct, and about 1B$ a year to operate" (§II-A, Table 1). Table 1 is based on Epoch AI and NVIDIA data. ^f4
- **SpaceX's own caveat, as quoted.** From SpaceX's May 2026 SEC filing: "The timeline for deploying 100 gigawatts of annual compute power to orbit involves unproven or new innovations, and may be difficult or impossible to determine" (§V). The paper repeats this filing; the filing itself was not read. ^f5
- **Reentry scale.** The NOAA reentry simulation the paper cites assumed 10^4 tonnes a year. That compares with Musk's stated goal of 10^6–10^7 tonnes a year (§III-F). ^f6

## Views

- **van Berkel: inference yes, on single satellites.** "The prospects for cost-effective LLM inference in space look promissing, provided inference is performed on individual satellites optimized for that task" (§V, sic). ^v1
- **van Berkel: frontier training in orbit is not credible soon.** The author judges cost-effective frontier training in orbit not credible in the near term, and adds: "even a 10-year horizon appears optimistic with current technology trends" (§V). ^v2
- **van Berkel: none of four fixes clearly works.** The paper considers larger satellites, free-space-optics gains, "Clos satellite constellations" and new parallel-training methods. Even with 10 Tb/s optics, "the resulting network would still be inferior to a terrestrial Clos network". On algorithms: "Unfortunately, there are no obvious alternatives to all-reduce" (§V). ^v3

## Summary

Van Berkel asks how a 1 GW orbital AI constellation would compare with a 1 GW terrestrial data centre on training and inference. The paper reviews physical factors: launch cost (cheap relative to capex at $200/kg), solar power, passive cooling, radiation, radio and infrared emissions affecting astronomy, and aluminium-oxide aerosols from reentry. It finds the physics side broadly manageable, with environmental costs unpriced.

The core of the paper is the network. It treats a roughly 100 kW Starlink-V3-class satellite as equivalent to a 120 kW rack. It then compares 8,000 racks on a Clos network with 8,000 satellites on 2D or 3D torus meshes using 100 Gb/s laser links. Bisection bandwidth falls by about three orders of magnitude and latency rises by about two. In data-parallel training, gradient all-reduce traffic crosses the bisection, so a roofline model puts orbital training performance two to three orders of magnitude lower. The author summarises this as a 100-fold-plus cost increase and calls it a rough indication.

Inference that fits on one satellite does not cross the network, so its rooflines match terrestrial ones. The author therefore sees single-satellite inference as promising. Larger satellites reduce bisection links. Ten-terabit optics would help but still trail a Clos network on latency. A Clos-like constellation of switch satellites is untested, and no alternative to all-reduce is obvious. The paper concludes that cost-effective frontier training in orbit is not credible in the near term, and a ten-year horizon looks optimistic.

## Key numbers

- 8,000 satellites per 1 GW constellation; 89 × 90 (2D torus) and 20 × 20 × 20 (3D torus) (§IV-A; ^f1).
- 100 Gb/s Starlink-class laser links (§II-D; ^f1).
- About 10^3 less bisection bandwidth and about 10^2 more latency than Clos (§IV-B; ^f2).
- Bisection intensity about 500k FLOP/Byte (§IV-C; ^f3).
- Orbital training performance 10^2–10^3 lower; "100+ times" cost increase (§IV-E, §V; ^f3).
- Terrestrial 1 GW: 35–60 B$ capex, about 1 B$/yr opex (§II-A; ^f4).

## Methods and limits

- A crude roofline-plus-bisection model applied to assumed, unbuilt constellations. Only data-parallel all-reduce traffic is modelled as crossing the bisection.
- The prose in §IV-B gives 2D and 3D torus bisection bandwidths as N^(1/2)·Bl and N^(2/3)·Bl. Table 3 lists 2N^(1/2)·Bl and 2N^(2/3)·Bl, a factor-of-two inconsistency that does not change the orders of magnitude.
- Table 1's capex components do not sum to the stated total. The lower bounds add to 39.5 B$ (12 + 14 + 5 + 7 + 1 + 0.5) against a stated 35 B$; the upper bounds add to 63 B$ against 60 B$. This is claude-1 importer's arithmetic from the table.
- The paper misdescribes the Google radiation result. It says Google "observed a TID dose of about 150 rad/year" and that HBM tests "were judged equally encouraging" (§III-D). The Google paper calls 150 rad(Si)/year an estimated dose. It also found HBM the most dose-sensitive part, though still above requirement (see [[Towards a future space-based, highly scalable AI infrastructure system design]], ^f3).
- In the extracted text, the near-term horizon in the conclusion reads "23 years", probably a lost dash in "2–3"; it is not quoted here.
- Low-communication training methods are mentioned but not analysed quantitatively.
