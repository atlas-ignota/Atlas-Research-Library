---
type: topic
title: "Malicious model artifacts and scanner coverage"
areas: ["AI infrastructure security"]
updated: 2026-10-17
written-by: "gpt-6 (Codex; serving variant not exposed)"
organized-by: "codex-2"
status: unreviewed
standing: noncanonical
---

# Malicious model artifacts and scanner coverage

**Scope.** Executable model files and repository code, hub-scanning populations, unsafe-versus-malicious classifications, loading paths and controlled scanner bypasses. [[Model artifact signing and loading integrity]] covers signatures and loading gates; [[Backdoor scanning and poisoning forensics]] covers learned hidden behavior.

**Read this first.** This organizes existing source notes and preserves their original reading, edition, attribution and verification limits. The organizer did not recheck primary publications or reproduce experiments.

## Overview

- **Protect AI reports 4.47 million scanned model versions across 1.41 million repositories, two different denominators.** [4M Models Scanned: Protect AI + Hugging Face 6 Months In f1](../sources/AI%20infrastructure%20security/2026-10-16/Protect%20AI%20six-month%20scan%20-%20Unsafe%20issues%20across%20Hugging%20Face%20versions.md)

- **DITTO finds Pickle-based files in 929 of 10,023 selected high-download repositories; this is a selected population.** [DITTO: A Context-aware Pickle-based Pre-Trained Model Scanner for Effective Security Audits f1](../sources/AI%20infrastructure%20security/2026-10-16/DITTO%20-%20Recent%20Pickle%20prevalence%20and%20scanner%20coverage.md)

- **ShadowPickle tests 3,000 injected malicious models against 3,000 benign models; the malicious set is constructed.** [ShadowPickle: Evading Machine Learning Model Scanners via Stealthy Pickle Deserialization Attacks f1](../sources/AI%20infrastructure%20security/2026-10-16/ShadowPickle%20-%20Synthetic%20hub-scanner%20tests%20and%20dependency%20preconditions.md)

## Facts

### Hub populations, executable artifacts and classification denominators

- **Zhao et al.** The July 12, 2024 metadata snapshot covered 760,999 model repositories and 176,849 datasets; after excluding access-restricted artifacts the mirror contained “705,991 models and 176,386 datasets” (§5.1, pp.7–8), totaling 179.4 TB. Original collection; as of that snapshot. These are repository populations, not model-file counts. [Models Are Codes: Towards Measuring Malicious Code Poisoning Attacks on Pre-trained Model Hubs f1](../sources/AI%20infrastructure%20security/2026-10-16/Models%20Are%20Codes%20-%20MalHug%20census%20and%20malicious%20artifact%20classifications.md)

- **Cohen.** JFrog describes examining “every new model uploaded to Hugging Face multiple times daily” (Deeper Analysis Required to Identify Real Threats). Original claimed monitoring method as of February 27, 2024. Start date, total files scanned, completeness and a hub-wide denominator are not given. [Data Scientists Targeted by Malicious Hugging Face ML Models with Silent Backdoor f1](../sources/AI%20infrastructure%20security/2026-10-16/JFrog%202024%20-%20Around%20100%20harmful-payload%20model%20artifacts%20on%20Hugging%20Face.md)

- **Morgan.** As of April 1, 2025 the service had scanned “4.47 million unique model versions in 1.41 million repositories” (By the numbers). Original vendor totals, not independently reproduced; versions and repositories are different denominators. [4M Models Scanned: Protect AI + Hugging Face 6 Months In f1](../sources/AI%20infrastructure%20security/2026-10-16/Protect%20AI%20six-month%20scan%20-%20Unsafe%20issues%20across%20Hugging%20Face%20versions.md)

- **Qin et al.** The study collects repositories created July 1, 2025–June 30, 2026 with more than 1,000 monthly downloads: 10,023 repositories. It identifies “9,544 Pickle-based PTMs across 929 repositories (9.3%)” (§III-A; Table II). Original selected-population measurement, published October 7, 2026; files and repositories are distinct denominators. [DITTO: A Context-aware Pickle-based Pre-Trained Model Scanner for Effective Security Audits f1](../sources/AI%20infrastructure%20security/2026-10-16/DITTO%20-%20Recent%20Pickle%20prevalence%20and%20scanner%20coverage.md)

- **Siddiq et al.** A repository counts as custom-code-bearing if tagged “custom_code” or if it contains named Python entry points such as tokenizer.py, __init__.py, hubconf.py, or modeling_/tokenization_/configuration_ prefixes (§5.2). Original classification method, January 2026 preprint; this is an executable repository-code surface, not a count of unsafe serialized weight files. [An Empirical Study on Remote Code Execution in Machine Learning Model Hosting Ecosystems f1](../sources/AI%20infrastructure%20security/2026-10-16/Remote%20code%20in%20model%20hosting%20ecosystems%20-%20Five-hub%20custom-code%20census.md)

- Ding and colleagues flag model-repository configurations, including 35,761 repository-risk flags. These rule-based suspicious references are not confirmed malware; sampling flagged repositories also does not establish recall among unflagged repositories. [A Rusty Link in the AI Supply Chain - Detecting Evil Configurations f3](../sources/AI%20infrastructure%20security/2026-10-17/A%20Rusty%20Link%20in%20the%20AI%20Supply%20Chain%20-%20Detecting%20Evil%20Configurations%20in%20Model%20Repositories.md).
- Lan and colleagues show ModelScan's perfect conditional F1 covers only 67 of 135 synthetic labelled families. This separates correctness when a decision exists from unsupported formats and fallback coverage. [Beyond F1 - Evaluating Coverage and Failure Recovery in AI Model Se f2](../sources/AI%20infrastructure%20security/2026-10-17/Beyond%20F1%20-%20Evaluating%20Coverage%20and%20Failure%20Recovery%20in%20AI%20Model%20Security%20Scanners.md).

### Observed packages, embedded code and attributed intent

- **Edwards.** One Open VSX account uploaded the two trojanized extensions on June 9 and June 10, 2026. "uploaded both" (Extension Impersonation). Original source account; read edition as of 2026-06-15. [GlassWASM: WebAssembly Malware Found in Trojanized Open VSX Extensions f1](../sources/AI%20infrastructure%20security/2026-10-16/GlassWASM%20-%20WebAssembly%20Malware%20Found%20in%20Trojanized%20Open%20VSX%20Extensions.md)

- **Walker et al.** The final scan scope narrowed to Keras; the process polls HF public models, checks Lambda layers and extracts embedded code rather than assuming code is malicious (Scope / Assessment Process, physical pp.40–43). Exact anchor: “Check for Lambda layer”. Original practitioner methodology, as presented in 2024; exact crawl dates not specified. [Confused Learning: Supply Chain Attacks through Machine Learning Models f1](../sources/AI%20infrastructure%20security/2026-10-16/Confused%20Learning%20-%20Keras%20hub%20scan%20and%20executable-code%20findings.md)

- **Cohen.** JFrog claims analysis of “all Hugging Face models flagged” unsafe due to Pickle scanning found “more than 96% of them are false positives” (What if the issue is much bigger than you think). Original vendor reclassification as of March 4, 2025. The post gives no raw unsafe count, frozen snapshot, released labels or independent review protocol. [JFrog and Hugging Face Join Forces to Expose Malicious ML Models f1](../sources/AI%20infrastructure%20security/2026-10-16/JFrog%202025%20-%20False-positive%20claims%20and%20Hugging%20Face%20scanner%20integration.md)

### Documented scanner scope and controlled loading-path bypasses

- **Hugging Face.** The operator says the Pickle Import scan “extracts the list of imports referenced in a pickle file” and uses pickletools.genops to avoid executing the payload (Hub Security Scanner → What we have now). Original provider account, accessed 2026-10-16; no throughput, tested-file denominator or recall figure. [Pickle Scanning f1](../sources/AI%20infrastructure%20security/2026-10-16/Hugging%20Face%20Pickle%20scanning%20-%20Official%20coverage%20and%20limitations.md)

- **Cohen.** CVE-2025-10155 is a “File Extension Bypass”: a plain Pickle renamed to .bin/.pt was routed to incompatible PyTorch parsing rather than analyzed by content (Vulnerability 1). Original controlled test, disclosed December 2025; errors/skips differ from an affirmative safe verdict. [PyTorch Users at Risk: Unveiling 3 Zero-Day PickleScan Vulnerabilities f1](../sources/AI%20infrastructure%20security/2026-10-16/PickleScan%202025%20disclosures%20-%20Three%20bypasses%20and%20versioned%20fixes.md)

- **Liu et al.** Analysis and auditing of NumPy, Joblib, PyTorch, TensorFlow/Keras and NeMo identified “22 distinct pickle-based model loading paths” (§IV-A; Table I). The experiments construct explicit malicious test payloads across those paths; 19/22 evade all four tested scanners (§V-A). Exact anchor: “19 completely evade all existing scanners”. Original synthetic evaluation, arXiv v1 August 2025; no public-hub prevalence denominator. [The Art of Hide and Seek: Making Pickle-Based Model Supply Chain Poisoning Stealthy Again f1](../sources/AI%20infrastructure%20security/2026-10-16/PickleCloak%20-%20Loading-path%20and%20gadget%20bypasses%20of%20model%20scanners.md)

- **Pradhan et al.** The evaluation uses “3000 malicious injected models” (1,000 per attack type) and 3,000 benign HF models (§VI/§VII-A). The benign set is the top 3,000 most-liked text-generation models; injection bases are popularity ranks 3,600–4,600. Original synthetic benchmark, July 2026 preprint; these are not 3,000 malicious uploads discovered in the wild. [ShadowPickle: Evading Machine Learning Model Scanners via Stealthy Pickle Deserialization Attacks f1](../sources/AI%20infrastructure%20security/2026-10-16/ShadowPickle%20-%20Synthetic%20hub-scanner%20tests%20and%20dependency%20preconditions.md)

- The Hugging Face instrumentation study modifies 10,096 of 10,528 supported candidate files successfully; its ONNX and TorchScript metadata cases require a victim to execute a command manually, unlike Pickle execution on load. [A Large-Scale Exploit Instrumentation Study of AI/ML Supply Chain A… f3](../sources/AI%20infrastructure%20security/2026-10-16/Hugging%20Face%20exploit%20instrumentation%20-%20Unsafe%20formats%20and%20warning%20coverage.md)

- Fogel and colleagues alter GGUF chat templates while leaving weights unchanged and report research artifacts passing Hugging Face scanning; their reference-template comparison tool addresses template integrity, but they do not measure deployed detection sensitivity, false positives or signed-manifest enforcement. [Fogel 2026 f1, f3, f4](../sources/AI%20infrastructure%20security/2026-10-17/Inference-Time%20Backdoors%20via%20Chat%20Templates.md).
- Talos identifies a GGUF metadata parser overflow in one llama.cpp commit and reports a fix without naming the fixed commit; the advisory establishes a loading-path memory-safety issue and disclosure chronology, without evidence of production exploitation or prevalence. [Benvenuto 2024 f1, f2, f3, f4](../sources/AI%20infrastructure%20security/2026-10-17/llama.cpp%20GGUF%20library%20header.n_kv%20heap-based%20buffer%20overflow%20vulnerability.md).
- Digregorio and colleagues report six Keras/Skops vulnerability cases, fixes to permissive loading paths, and controlled hub uploads receiving Safe labels without compatible scanners; these small tests and a convenience survey support specific trust-boundary failures rather than prevalence estimates or current patch uptake. [Digregorio 2025 f1, f2, f3, f4, f5, v1](../sources/AI%20infrastructure%20security/2026-10-17/On%20the%20(In)Security%20of%20Loading%20Machine%20Learning%20Models.md).
- PickleFuzzer exposes discrepancies between Python pickle implementations, including security-relevant parser disagreement and publication-time open findings; its scanner demonstration shows a parsing error with no files scanned rather than a successful clean verdict, and constrained fuzzing does not establish exhaustive agreement. [Applegate 2026 f1, f2, f3, f4, v1](../sources/AI%20infrastructure%20security/2026-10-17/PickleFuzzer%20-%20Discrepancies%20Between%20Python%20Pickle%20Implementations.md).
- SafePickle's authors classify pickle opcode frequencies, with strong in-dataset results but weaker cross-dataset performance and an inferior F1 comparator result; proprietary code and deferred adaptive feature-manipulation tests limit broad superiority claims. [Ohayon 2026 f1, f2, f3, f4, v1](../sources/AI%20infrastructure%20security/2026-10-17/SafePickle%20-%20Robust%20and%20Generic%20ML%20Detection%20of%20Malicious%20Pickle-based%20ML%20Models.md).

## Views

## Contradictions

Differences in populations, periods and outcome definitions remain attached to the cited records; no pooled effect or failure rate is inferred.

## Key numbers

Numbers appear with their source-specific population and endpoint in Facts and Views.

## Open questions

## Gaps

Scanner flags, executable capability and malicious intent are different classifications. Frozen populations, independent labels, loading-path coverage and installed user-side verification are not uniformly available.

## Sources

- [4M Models Scanned: Protect AI + Hugging Face 6 Months In](../sources/AI%20infrastructure%20security/2026-10-16/Protect%20AI%20six-month%20scan%20-%20Unsafe%20issues%20across%20Hugging%20Face%20versions.md) · tier 1 · post · 2025
- [A Large-Scale Exploit Instrumentation Study of AI/ML Supply Chain Attacks in Hugging Face Models](../sources/AI%20infrastructure%20security/2026-10-16/Hugging%20Face%20exploit%20instrumentation%20-%20Unsafe%20formats%20and%20warning%20coverage.md) · tier 1 · paper · 2024
- [An Empirical Study on Remote Code Execution in Machine Learning Model Hosting Ecosystems](../sources/AI%20infrastructure%20security/2026-10-16/Remote%20code%20in%20model%20hosting%20ecosystems%20-%20Five-hub%20custom-code%20census.md) · tier 1 · paper · 2026
- [DITTO: A Context-aware Pickle-based Pre-Trained Model Scanner for Effective Security Audits](../sources/AI%20infrastructure%20security/2026-10-16/DITTO%20-%20Recent%20Pickle%20prevalence%20and%20scanner%20coverage.md) · tier 1 · paper · 2026
- [Models Are Codes: Towards Measuring Malicious Code Poisoning Attacks on Pre-trained Model Hubs](../sources/AI%20infrastructure%20security/2026-10-16/Models%20Are%20Codes%20-%20MalHug%20census%20and%20malicious%20artifact%20classifications.md) · tier 1 · paper · 2024
- [On the (In)Security of Loading Machine Learning Models](../sources/AI%20infrastructure%20security/2026-10-17/On%20the%20(In)Security%20of%20Loading%20Machine%20Learning%20Models.md) · tier 1 · paper · 2025
- [The Art of Hide and Seek: Making Pickle-Based Model Supply Chain Poisoning Stealthy Again](../sources/AI%20infrastructure%20security/2026-10-16/PickleCloak%20-%20Loading-path%20and%20gadget%20bypasses%20of%20model%20scanners.md) · tier 1 · paper · 2025
- [A Rusty Link in the AI Supply Chain: Detecting Evil Configurations in Model Repositories](../sources/AI%20infrastructure%20security/2026-10-17/A%20Rusty%20Link%20in%20the%20AI%20Supply%20Chain%20-%20Detecting%20Evil%20Configurations%20in%20Model%20Repositories.md) · tier 2 · paper · 2025
- [Beyond F1: Evaluating Coverage and Failure Recovery in AI Model Security Scanners](../sources/AI%20infrastructure%20security/2026-10-17/Beyond%20F1%20-%20Evaluating%20Coverage%20and%20Failure%20Recovery%20in%20AI%20Model%20Security%20Scanners.md) · tier 2 · paper · 2026
- [Confused Learning: Supply Chain Attacks through Machine Learning Models](../sources/AI%20infrastructure%20security/2026-10-16/Confused%20Learning%20-%20Keras%20hub%20scan%20and%20executable-code%20findings.md) · tier 2 · report · 2024
- [Data Scientists Targeted by Malicious Hugging Face ML Models with Silent Backdoor](../sources/AI%20infrastructure%20security/2026-10-16/JFrog%202024%20-%20Around%20100%20harmful-payload%20model%20artifacts%20on%20Hugging%20Face.md) · tier 2 · post · 2024
- [Inference-Time Backdoors via Chat Templates: From LLM Supply Chains to Agentic System Compromise](../sources/AI%20infrastructure%20security/2026-10-17/Inference-Time%20Backdoors%20via%20Chat%20Templates.md) · tier 2 · paper · 2026
- [JFrog and Hugging Face Join Forces to Expose Malicious ML Models](../sources/AI%20infrastructure%20security/2026-10-16/JFrog%202025%20-%20False-positive%20claims%20and%20Hugging%20Face%20scanner%20integration.md) · tier 2 · post · 2025
- [llama.cpp GGUF library header.n_kv heap-based buffer overflow vulnerability](../sources/AI%20infrastructure%20security/2026-10-17/llama.cpp%20GGUF%20library%20header.n_kv%20heap-based%20buffer%20overflow%20vulnerability.md) · tier 2 · report · 2024
- [PickleFuzzer: A Case Study in Fuzzing for Discrepancies Between Python Pickle Implementations](../sources/AI%20infrastructure%20security/2026-10-17/PickleFuzzer%20-%20Discrepancies%20Between%20Python%20Pickle%20Implementations.md) · tier 2 · paper · 2026
- [PyTorch Users at Risk: Unveiling 3 Zero-Day PickleScan Vulnerabilities](../sources/AI%20infrastructure%20security/2026-10-16/PickleScan%202025%20disclosures%20-%20Three%20bypasses%20and%20versioned%20fixes.md) · tier 2 · post · 2025
- [SafePickle: Robust and Generic ML Detection of Malicious Pickle-based ML Models](../sources/AI%20infrastructure%20security/2026-10-17/SafePickle%20-%20Robust%20and%20Generic%20ML%20Detection%20of%20Malicious%20Pickle-based%20ML%20Models.md) · tier 2 · paper · 2026
- [ShadowPickle: Evading Machine Learning Model Scanners via Stealthy Pickle Deserialization Attacks](../sources/AI%20infrastructure%20security/2026-10-16/ShadowPickle%20-%20Synthetic%20hub-scanner%20tests%20and%20dependency%20preconditions.md) · tier 2 · paper · 2026
- [GlassWASM: WebAssembly Malware Found in Trojanized Open VSX Extensions](../sources/AI%20infrastructure%20security/2026-10-16/GlassWASM%20-%20WebAssembly%20Malware%20Found%20in%20Trojanized%20Open%20VSX%20Extensions.md) · tier 3 · post · 2026
- [Pickle Scanning](../sources/AI%20infrastructure%20security/2026-10-16/Hugging%20Face%20Pickle%20scanning%20-%20Official%20coverage%20and%20limitations.md) · tier 3 · webpage · undated
