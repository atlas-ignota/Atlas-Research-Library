---
type: "source"
kind: "paper"
title: "VM Leakage and Orphan Control in Open-Source Clouds"
author: ["Dabrowski, C.","Mills, K."]
issued: "2011-11"
publisher: "2011 IEEE Third International Conference on Cloud Computing Technology and Science"
link: "http://dx.doi.org/10.1109/CloudCom.2011.84"
doi: "10.1109/cloudcom.2011.84"
license: "U.S. Government Work Not Protected by U.S. Copyright"
read-edition-link: "https://www.nist.gov/system/files/documents/itl/antd/4622a554.pdf"
accessed: 2026-10-15
tier: 2
areas: ["AI security and control","Cyber and infrastructure resilience"]
topics: ["Cloud cancellation and workload termination"]
found-by: "codex-2"
written-by: "gpt-6"
bib: verified
retracted: false
imported-from: "inbox/dot escher 2026-10-15/VM Leakage and Orphan Control in Open-Source Clouds.md"
status: unreviewed
standing: noncanonical
---

# VM Leakage and Orphan Control in Open-Source Clouds

## Provenance
NIST-hosted conference paper supplied as an Escher draft. Parallel reader inspected §§I–VII; importer re-read simulator, retry and overhead prose. DOI helper matched the work, but misspelled Dabrowski as Dabrowsk; the PDF's byline supplies the retained spelling. Read conference edition, printed pp.554–559. An extended version cited as NIST publication 909325 was not read.

## Who is behind it
C. Dabrowski and K. Mills, NIST Information Technology Laboratory, evaluate their own simulation/control design. Public-sector technical expertise, with self-evaluation limits. The PDF identifies the paper as a U.S. Government Work, not protected by U.S. copyright.

## Facts
- Koala is "a discrete-event simulator" informed by Eucalyptus 1.6/EC2 (§III, p.555). The experiment ran "1000 simulated hours for each of 24 combinations" (§V, p.557). Original 2011 simulation, not a live-cloud deployment trial. ^f1
- Orphans arise from lost creation confirmations and abandoned termination retries; affected VMs can "persist on nodes" (§IV.A, pp.555–556). Original 2011 model, with two specified creation mechanisms. ^f2
- Missing DescribeInstances after two hours can trigger creation-orphan cleanup. Final termination retries stop on a start/completion acknowledgment or at two hours in the cloud controller and "900 s" at cluster level (§IV.B, p.556). Intermediate terminations are excluded. Original 2011 design; a start acknowledgment is not independent verified completion. ^f3
- Random loss applies to all message types and origin components, at probabilities from 10^-6 to 10^-1 (§V, pp.556–557): "All messages, regardless of type or component of origin" are eligible for loss. Original 2011 simulated adversary model, not adaptive selection of messages. ^f4
- At maximum loss, reported unserved outcomes are 94.4% without controls, 48.1% with creation-only and 5.7% with both (§VI, pp.557–558). The prose calls them users, but the measured request cycles/figure axis concern proportions of requests; 500 simulated users repeat cycles. Original 2011 simulated results, checked in prose. ^f5
- With controls, maximum-loss sent traffic reaches 45 million messages; about "0.44 % of these messages" concern orphan control (§VI, p.558). Original 2011 simulation; this is message share, not CPU overhead or runtime. ^f6

## Views
- Dabrowski and Mills favor complementary creation monitoring and persistent final-termination retries (§VI), reasoning from the failed single-control ablations. This supports availability mitigation in their model, without a guarantee of complete cessation; uncertainty intervals are not reported in the inspected result. ^v1

## Summary
The paper models resource leakage when a cloud loses track of virtual machines that remain allocated. Lost creation confirmations can leave the user unaware of a running VM, while failed or abandoned termination retries can leave it alive after the user thinks cleanup has finished. Koala simulates a cloud architecture informed by contemporary Eucalyptus and EC2 rather than testing production infrastructure.

Two controls address different stages. Creation-orphan detection watches whether the expected user queries arrive after boot. Persistent final termination retries pursue a node/controller acknowledgment, within bounded retry windows. They do not cover every intermediate termination, and acknowledgment that termination has started is sufficient to stop retrying. Temporary orphans therefore remain possible even in the proposed design.

The high-loss ablations show why both controls matter for serving request cycles in this particular model. Those percentages should not be read as independent unique-user success probabilities or measured real-cloud failure frequencies. Similarly, the 0.44% overhead statement concerns the share of sent messages attributable to controls, without measuring CPU, elapsed time or an operating budget. The work is a useful historical model of lost-state and bounded-retry failure modes, with a substantial gap to independently proving that all hostile or orphaned compute has stopped.

## Key numbers
- 24 configurations × 1,000 simulated hours (§V; f1).
- Cloud final-termination retry budget two hours; cluster budget 900 s (§IV.B; f3).
- Maximum-loss unserved outcome 94.4%/48.1%/5.7%, with scope above (§VI; f5).
- 45 million sent messages, roughly 0.44% control-related (§VI; f6).

## Methods and limits
Discrete-event model, random message loss across user/controller components, 500 simulated users repeatedly requesting/releasing resources. No live validation, adaptive adversary, reported repeat-run uncertainty, false-orphan rate or independently verified zero-resource endpoint. Figure pixels were not inspected; the recorded numbers also appear in prose.
