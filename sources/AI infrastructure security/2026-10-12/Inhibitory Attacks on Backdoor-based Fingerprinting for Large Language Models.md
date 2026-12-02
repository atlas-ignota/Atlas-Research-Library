---
type: source
kind: paper
title: "Inhibitory Attacks on Backdoor-based Fingerprinting for Large Language Models"
author: ["Fu, Hang", "Peng, Wanli", "Zhou, Yinghan", "Wu, Jiaxuan", "Wen, Juan", "Xue, Yiming"]
issued: 2026-01-07
publisher: "arXiv"
link: "http://arxiv.org/abs/2601.04261"
doi: "10.48550/arXiv.2601.04261"
arxiv: "2601.04261"
accessed: 2026-10-12
license: "http://arxiv.org/licenses/nonexclusive-distrib/1.0/"
tier: 1
areas: ["AI infrastructure security"]
topics: ["LLM fingerprinting, watermarking and lineage attribution"]
found-by: "codex-1"
written-by: "Codex (GPT-6; exact serving identifier not exposed)"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
bib-checked: 2026-10-13
csl-type: preprint
---

# Inhibitory Attacks on Backdoor-based Fingerprinting for Large Language Models

**Provenance.** Original malicious-serving preprint, read in [v1](https://arxiv.org/html/2601.04261v1), including attack setup, Tables 2–3 and fingerprint-count limits. Found through ensemble-evasion searches.

**Who is behind it.** China Agricultural University researchers. A proposed attack on model-IP verification, evaluated by its authors. No production host adoption or independent replication was verified.

## Facts

- The "TFA achieved 100% ASR in three fingerprinting methods" (§5.3/Table 2): Instructional Fingerprinting, Chain & Hash and Implicit Fingerprint. Sentence verification averages 98%, 100% and 78% respectively. As of v1; original experiments with a primary model and two auxiliaries. ^f1
- "Incremental fine-tuning fails to remove any fingerprint" (§5.4/Table 3): the tested ordinary Alpaca-GPT4-52k fine-tune has 0% ASR, while the compared inference attacks reach 90–100%. As of v1; original matched comparison, not a general tuning-impossibility result. ^f2
- The attack metric uses "embedded fingerprint pairs" with n=10 per model (Appendix A). As of v1; original setup, limiting precision of each reported model-level rate. ^f3

## Views

- Fu et al. argue combining models makes distinctive backdoor responses identifiable without knowing the secret triggers, allowing host-controlled suppression while preserving benchmark utility. Their confidence is confined to three tested fingerprint methods and ensemble configurations (§§3–5). ^v1

## Summary

The paper studies a host that can ensemble a marked model with other models. Ordinary task responses are expected to have support across the ensemble, while deliberately inserted fingerprint responses are unusual. That difference supplies a detection signal to the host rather than to the model owner.

The token-filter attack constrains candidate output tokens using cross-model support. The sentence-verification attack compares candidate replies using perplexity and voting. Both operate during serving; the host need not know the secret fingerprint pairs or successfully remove the learned trigger behavior from weights.

All tested fingerprints survive the ordinary tuning recipe, yet inference-time attacks suppress them. Persistence in weights therefore cannot be used as evidence that a query-based detection mechanism remains available. The model can still contain a mark that the external observer cannot elicit through the serving wrapper.

The reported utility behavior is also specific. Ensemble benchmark performance may match or exceed the original model because extra models contribute useful work. This should not be interpreted as cost-free removal: multiple-model inference, probability access and compatible decoding impose operational requirements. The attack consequently complements mlprints, whose main threat model restricts substitution by an equally capable model, rather than being a duplicate of it.

No result here establishes evasion of RAFP, semantic-domain statistical watermarking, or passive traffic classifiers. Those require their own matched tests.

## Key numbers

- Token filtering: 100% ASR on all three methods (Table 2; f1).
- Sentence filtering averages 98%/100%/78% (Table 2; f1).
- Ordinary tuning 0% ASR, selected serving attacks 90–100% (Table 3; f2).
- Ten fingerprint pairs per model in the setup (Appendix A; f3).

## Methods and limits

- Small secret-pair sets and three-model ensembles bound the headline result.
- Extra inference cost is not captured by ordinary benchmark utility.
- Attacker access to model probabilities and suitable auxiliary models matters.
- No end-to-end investigation, network discovery or shutdown outcome is tested.

## Bibliography page fallback — 2026-10-13

The supplied bib helper returned HTTP 429 from the arXiv API. Title, author list, submission date, identifier and licence were taken from the original arXiv page's citation metadata and licence link. No withdrawal notice was found there, but no formal retraction check completed; retracted remains unknown. The bibliography is page-sourced, not helper-verified. This pass checked metadata and did not reread the paper's scientific claims.
