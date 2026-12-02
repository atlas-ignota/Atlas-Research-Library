---
type: source
kind: paper
title: "Stealing AI Model Weights Through Covert Communication Channels"
author: ["Barbaza, Valentin", "Diaz-Rizo, Alan Rodrigo", "Aboushady, Hassan", "Raptis, Spyridon", "Stratigopoulos, Haralampos-G."]
issued: 2025-09-30
publisher: "arXiv"
link: "https://arxiv.org/abs/2510.00151v1"
doi: "10.48550/arXiv.2510.00151"
arxiv: "2510.00151"
accessed: 2026-10-15
license: "arXiv.org perpetual non-exclusive license (v1)"
tier: 1
areas: ["AI infrastructure security"]
topics: ["Security assessments of confidential AI serving"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Stealing AI Model Weights Through Covert Communication Channels

**Provenance.** Imported from the October 14 escher dot draft; read v1 HTML threat model, implementation boundary, case-study table and experimental results (§§II–VII). Bibliography verified by the prescribed helper. No code or hardware was run.

**Who is behind it.** Hardware-security researchers at Sorbonne/CNRS LIP6 evaluate their own demonstrator. The read preprint acknowledges EU Resilient Trust and dAIEDGE support. Its experimental scope is edge hardware, and its generality claims are the authors’ assessments.

## Editions

Read edition: September 30, 2025 arXiv v1. A [journal version](https://doi.org/10.1109/TVLSI.2026.3684645) is a lead for this same work; its publisher returned a robot-check page during this session. The dot’s claimed journal date, additional authors and five-model count have not been independently verified here. Do not transfer v1 measurements to an unread final edition.

## Facts

- The prototype says "we omit the AI hardware accelerator" (§V-A), supplying model weights externally instead. Original implementation description, as of September 30, 2025; this limits what integrated-device compromise the demonstrator establishes. ^f1
- The largest tested parameter storage is 21,932,128 bytes, with a table duration of 1h58m. The duration is for one pass, "assuming a throughput" of 3,105 bytes/second (§VII-A, Table IV; derived throughput in §V-E). Original experiment/calculation, as of September 30, 2025. ^f2
- Evaluation targets "baseline accuracy", which can coexist with imperfect recovered weights (§III, §VII). YOLO11n evaluation uses COCO8’s eight images (§VI-4). Original evaluation, as of September 30, 2025; it does not establish bit-exact recovery or comprehensive task equivalence. ^f3

## Views

- Barbaza and colleagues argue that the mechanism can generalize across accelerator and model architectures because it accesses stored parameters (§III). This is a mechanism argument broader than the implemented integration, with no quantified confidence or frontier-datacenter demonstration. ^v1

## Summary

The study demonstrates a hardware-enabled communication channel for taking weights from an edge-device setting. Its threat model begins with a compromised design or fabrication process and an adversary who already knows the model architecture. A nearby wireless receiver then collects information during ordinary transmissions. These prerequisites matter: the experiment is evidence about a possible supply-chain loss route, rather than a method that starts from ordinary remote access to a secured model provider.

The implementation uses programmable radio hardware and externally supplied weights. It does not integrate the AI accelerator whose memory would be accessed in a deployed device. The tested models span several edge workloads, with the largest parameter storage measured in tens of megabytes. Recoverability is assessed by inference performance under different communication error levels. Preserving that performance does not require every recovered bit to match the original.

The table’s leakage durations combine storage size with an assumed communication throughput. Noise can require repeated collection, and interrupted legitimate traffic can spread collection across batches. Thus the shortest tabulated time is not a general elapsed recovery time or a defender’s response deadline. The small YOLO evaluation also narrows what unchanged task performance demonstrates.

The work gives an experimentally grounded edge example, while leaving frontier checkpoint scale, integrated deployment and operational containment untested.

## Key numbers

- Largest parameter storage: MobileNetV3-Large, 21,932,128 bytes; single-pass table duration 1h58m at the assumed 3,105 bytes/second (§VII-A, Table IV; fact 2).
- COCO8 evaluation: eight images (§VI-4; fact 3). The table includes both ordinary and quantized LeNet5, alongside three other architectures.

## Methods and limits

- Author-run hardware channel evaluation; preexisting design/foundry compromise, architecture knowledge and a nearby receiver are assumptions (§II).
- Accelerator omitted from the prototype (§V-A); no frontier model checkpoint tested.
- Communication errors, repetitions and intermittent traffic affect elapsed collection time (§VII-D).
- Journal methods and edition differences remain unread; no independent replication or primary artifact audit here.
