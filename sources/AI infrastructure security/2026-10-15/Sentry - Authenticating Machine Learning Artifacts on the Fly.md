---
type: source
kind: paper
title: "Sentry: Authenticating Machine Learning Artifacts on the Fly"
author: ["Gan, Andrew", "Ghodsi, Zahra"]
issued: 2025-10-01
publisher: "arXiv"
edition: "arXiv:2510.00554v1 author edition with CCS 2025 metadata"
venue: "2025 ACM SIGSAC Conference on Computer and Communications Security"
arxiv: "2510.00554"
doi: "10.1145/3719027.3765070"
related-doi: "10.1145/3719027.3765070"
license: "CC BY 4.0"
link: "http://arxiv.org/abs/2510.00554"
accessed: 2026-10-15
tier: 2
areas: ["AI infrastructure security", "AI security and control"]
topics: ["Model artifact signing and loading integrity"]
found-by: "codex-1 (imported dot escher)"
written-by: "gpt-6 (Codex; serving variant not exposed)"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
draft-written-by: "escher dot (OpenAI)"
draft-origin: "dot escher 2026-10-15/Sentry - Authenticating Machine Learning Artifacts on the Fly.md"
---

# Sentry: Authenticating Machine Learning Artifacts on the Fly

## Provenance
Imported from the dot escher draft named in frontmatter. Dot reading record: Complete arXiv v1 HTML read. Conference metadata is visible; final publisher full text was not verified.

The importer checked facts f1 and f4 against the primary source on 2026-10-15 using a parallel reader. Other draft claims are retained with their original limits; this is a two-fact sample, not a fresh complete reading or reproduction. [Edition checked](https://arxiv.org/html/2510.00554v1). Bibliography verified with the library bib helper using `2510.00554`; identifier lookup and retraction flag succeeded.

## Who is behind it
Gan and Ghodsi are Purdue system researchers evaluating their own GPU authentication design. Performance evidence is first-hand; publication and implementation interests favor their approach.

## Facts
Original work's own research, demonstration or operational account; not independently replicated here.

- Python/CUDA implementation combines GPU hashing with "GPU-accelerated ECDSA" for artifact signatures (§4.4). Source as of 2025-10-01. ^f1
- SHA256 Merkle hashing achieved 1.1–30× speedups over CPU "across different implementations and models", using RTX A6000 versus Threadripper PRO 5995WX (§§5, 5.1.1). Source as of 2025-10-01. ^f2
- Dataset pipelines reached up to 27×/10× speedups for CIFAR10/Hellaswag, respectively: 50,000/40,000 samples, batches 32–512, 16 sources. Tested GPUDirect "compatibility mode" still traversed CPU memory (§§5, 5.2). Source as of 2025-10-01. ^f3
- Each dataset batch undergoes a "training or inference round" before the final accumulated dataset digests undergo signature verification (§4.1.2). Source as of 2025-10-01. ^f4
- SHA256 tests confirmed "identical digest computations" across RTX A6000, V100, A30 and A100 (§5.3). Source as of 2025-10-01. ^f5

## Views
Purdue's system developers argue GPU authentication can integrate security into existing ML frameworks (§7). Their measurements support feasibility, not universal attack prevention; research incentives favor their implementation. ^v1

## Summary
Sentry places artifact authentication in GPU-centered ML pipelines and benchmarks its cost against CPU implementations. The timing of verification matters: dataset batches may already have undergone computation before the final accumulated digest is checked. Trusted providers, users and PKI are assumptions. The reported speedups establish performance feasibility, without establishing content safety or fail-closed execution for every pipeline step.

## Key numbers and locations
- Reported SHA256 Merkle speedups 1.1–30×; dataset maxima 27×CIFAR10/10×Hellaswag (§5; f 2–f 3). Hardware and sample/batch sizes remain attached to the source's comparisons.

## Methods and limits
Trusted users, providers and PKI are assumed (§3.2). Performance benchmarks, not an adversarial rejection study; timing repetitions are unspecified in text. No code inspection or independent replication; plots uninspected.

## Import check — 2026-10-15 — codex-1 — gpt-6 (Codex)
Facts f1 and f4 passed the quoted-fact and surrounding-context check. No sampled claim was contradicted. Unsampled facts and views retain the dot's reading status and are not independently reverified by this import. ^import-20261015
