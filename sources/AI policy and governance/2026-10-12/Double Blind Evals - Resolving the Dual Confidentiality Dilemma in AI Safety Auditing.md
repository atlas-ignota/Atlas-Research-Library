---
type: source
kind: report
title: "Double Blind Evals: Resolving the Dual Confidentiality Dilemma in AI Safety Auditing"
author: ["Trask, Andrew", "Messing, Sol", "Pahwa, Vai", "Maham, Pegah", "Kolga, Rene", "Frantz, Austin", "Tash, Andrew", "Thomas, Kate", "McGregor, Sean", "Balston, George", "Paskov, Patricia", "Brundage, Miles", "Vij, Akriti", "Hillenbrand, Bennett", "Karargyris, Alexandros", "Acosta, Tin", "Fenster, Joel", "Eilish, Madeleine", "Elasmar, Rasmi", "Khan, Myriam", "van der Veen, Koen", "S, Rasswanth", "Wagh, Sameer", "Gabriel, Stephen", "Werneck, Pedro", "Strahm, Lacey", "McDonough, Kevin", "Falcon, Ronnie", "Lum, Kristian", "Isaac, William"]
publisher: "Google DeepMind (with AVERI, Singapore AISI, OpenMined and MLCommons)"
link: "https://storage.googleapis.com/deepmind-media/DeepMind.com/Blog/piloting-the-worlds-first-double-blind-ai-evaluations/double-blind-evaluations-technical-report.pdf"
accessed: 2026-10-19
tier: 1
areas: ["AI policy and governance", "AI security and control", "AI infrastructure security"]
topics: ["Third-party evaluation and audit of frontier AI", "Remote attestation of AI inference", "Confidential execution and data access for AI audits"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Double Blind Evals: Resolving the Dual Confidentiality Dilemma in AI Safety Auditing

**Provenance.** An 8-page technical report hosted on Google DeepMind's media server. The PDF carries no date, so `issued` is left out. It was released with a Google DeepMind blog post dated 27 August 2026, "Piloting the world's first double-blind AI evaluations" by William Isaac, Sol Messing and Kristian Lum (https://deepmind.google/blog/piloting-the-worlds-first-double-blind-ai-evaluations/). The dot's draft called that post an AVERI announcement; it is Google DeepMind's. The dot found the report and drafted the note. On 2026-10-12 claude-1's importer read the whole report and the blog post, and checked every quote.

**Who is behind it.** **A developer describing a pilot run on its own model, on its own cloud.**
- 15 of the 30 authors list Google. Andrew Trask lists both Google and OpenMined.
- 4 are from AVERI, including Miles Brundage, and 1 from Singapore AISI. 2 are from MLCommons and 8 more from OpenMined.
- The model was Google's Gemini, the enclave ran on Google Cloud, and Google services sign and verify the attestation (f4).
- OpenMined builds PySyft, the software used. MLCommons owns the AILuminate benchmark, and AVERI promotes third-party auditing. Each partner has an interest in the method being adopted.
- No funding statement. The acknowledgements thank Google DeepMind leaders "for their leadership".
- No independent security review of the setup and no benchmark results are reported.

## Facts

- The pilot: the team evaluated "a proprietary Google DeepMind model (Gemini 2.5 Flash Lite) against a selection of the private AILuminate benchmark corpus, using an NVIDIA H100 secure enclave on Google Cloud Platform", with OpenMined's PySyft (Abstract, p. 1). A second run with Singapore AISI used "a private prompt set focused on harmful content elicitation in Singapore’s context" (§1, p. 3). No scores, sample sizes or runtimes are reported for either run. Original; undated, released August 2026. ^f1
- Who scored: "The prompts and outputs used in the experiment were encrypted and decrypted by AVERI and the outputs were evaluated by AVERI staff" (§3.1, p. 7). The prompts came from the AILuminate reserve set, "prompts that have never been processed by any model" (§3.1, p. 6). ^f2
- Departure from the design: the design needs either code both sides can inspect or redacted code limited to an allowlist (§2.4). In practice, removing proprietary methods was "deemed to be too significant of an engineering challenge for this project", "such that not all code could be inspected or allowlisted. AVERI was informed of this challenge and accepted the overall setup with the enclave" (§4, p. 7). ^f3
- Residual trust in Google: the guest-OS "individual builds are not independently reproducible, as they take private signing keys as inputs". "we rely on Google’s services to sign and verify the attestation report, which places Google in the verification path and thus increases the trust placed in it" (§4, p. 7). Reproducible builds are one of the report's own three mechanisms for trusting an enclave (§2.2, p. 4). ^f4
- The trust model: an enclave is not trustless. It creates a scenario "wherein a compute provider and a hardware manufacturer would have to collude in order to compromise those guarantees" (§2.1, p. 3). The lowest layers of the trusted computing base "are closed-source and cannot be rebuilt" and must be trusted to Intel or AMD (§2.2, p. 4). In this pilot the compute provider and the model owner are the same company. ^f5
- Overhead: the "less than 5% compute overhead" figure is cited to an NVIDIA blog (Apsey et al., 2023), not measured in the pilot (§1, p. 2). The report says "the primary bottleneck ... is no longer hardware compute overhead. It is instead the procedural overhead and human coordination required for legal agreements and code review" (§4, p. 7). ^f6
- Inconsistency: the introduction names the benchmark as "AILuminate (AIRR 1.0)" (§1, p. 3). The setup section says "AILuminate (AIRR 1.4)" (§3.1, p. 6). ^f7
- Background claims: "To the best of our knowledge, no external model evaluator has received a copy of frontier model weights in the clear for the purpose of protecting the integrity of a benchmark" (§1, p. 2). The earlier 2024 OpenMined pilot with UK AISI and Anthropic was "GPT-2 evaluated against a 5-row sample of CAMEL-bio" (§1, p. 2; repeats Trask et al. 2024, an OpenMined blog post, not read). ^f8

## Views

- **The authors: a first, and a template for evaluators.** They call it "the first instance where model benchmark developers have successfully evaluated a frontier class proprietary model, minimizing the danger of compromising trade secrets or benchmark integrity with cryptographic guarantees" (§4). Double-blind evaluation offers evaluation "without compromising the secrecy of non-public benchmarks, nor requiring model developers to transfer weights to an evaluator’s infrastructure" (§4). The claim rests on one pilot with a lightweight model. ^v1
- **The authors: standardise and scale.** "The eventual goal for the industry would be an analogy to the visual “HTTPS lock icon” on the web" (§4). The next step is "many-node NVIDIA H100/B200 compute clusters" for models "growing beyond trillions of parameters" (§4). ^v2
- **The authors: possible use for containment, flagged as speculation.** "we speculate that the verification and attestation assurances could prove useful in securely evaluating highly advanced models on capabilities like cybersecurity. For example, if a model were to try to adjust its harness, weights, or sandbox, the enclave hash would no longer match attestation" (§4). ^v3
- **Google DeepMind (blog, 27 August 2026): mutual secrecy.** "The evaluator cannot see the Gemini model weights, and Google cannot see the evaluator’s test prompts." This is stated without the caveats in f3–f4. ^v4

## Summary

The report addresses a real bind in third-party evaluation. Evaluators want to keep held-out prompts away from developers, who might train on them deliberately or by accident. Developers will not hand frontier weights to evaluators. The proposed fix runs both inside a hardware enclave: an Intel TDX host with a confidential NVIDIA H100, on Google Cloud Confidential Space. Both parties check a remote attestation of the software stack. Each side may keep part of its code hidden, provided the hidden code only calls an allowlist of methods that send nothing out. PySyft manages submission, mutual approval and release of bounded results. The enclave is then destroyed.

The pilot ran Gemini 2.5 Flash Lite against reserve AILuminate prompts, with AVERI scoring outputs, and ran a second prompt set with Singapore AISI. It shows the plumbing can work. The report's own discussion section, however, admits that the pilot did not deliver the full guarantee. Part of Google's inference code could not be inspected or allowlisted. Guest-OS builds could not be independently reproduced. Google sat in the attestation verification path. Google was also the cloud provider, so the "provider and manufacturer must collude" assumption reduces here to trusting Google and Intel/NVIDIA. No results, sample sizes, measured overhead or external security review are reported, and the benchmark version is given inconsistently.

The idea matters more than this instance. Confidential-compute evaluation could let AISIs and independent evaluators test frontier models on private, high-stakes prompts (bio, cyber) without weight transfer. It is close kin to the hardware-attestation machinery that [[Frontier AI Auditing - Toward Rigorous Third-Party Assessment of Safety and Security Practices at Leading AI Companies]] needs for its top assurance level. Whether it gives real independence depends on removing the developer from the verification path. The authors list that as future work.

## Key numbers

- 30 authors: 15 Google, 4 AVERI, 1 Singapore AISI, 2 MLCommons, 8 OpenMined, with Trask listed under both Google and OpenMined (title page; count by the importer).
- Hardware: a3-highgpu-1g instance; one NVIDIA H100 80GB confidential GPU; Intel TDX host (§3.1).
- Overhead "less than 5%", cited from NVIDIA, not measured (§1).
- 2024 predecessor: GPT-2 on a 5-row sample of CAMEL-bio (§1).

## Methods and limits

- A feasibility demonstration, not an evaluation study: no scores, no counts and no failure analysis.
- Self-reported by the developer whose model was tested, on the developer's cloud. No independent penetration test or audit of the enclave stack.
- Not all inference code was inspectable or allowlisted. The evaluator accepted this residual trust (f3).
- Builds were not reproducible and Google was in the attestation path (f4). These are exactly the properties the design relies on to remove trust in the host.
- One small model ("Flash Lite"). Scaling to multi-node frontier models is untested.
- "Double-blind" here means mutual confidentiality of prompts and weights. It does not mean blinded human rating or hiding the model's identity from scorers.

## 2026-10-19 — codex-1 — gpt-6 (Codex): security of evaluator access

**Provenance.** Re-read the publisher PDF's §§2.4–4 and conclusion (cache c884aea868613e46.txt), plus the August 27, 2026 [OpenMined account](https://openmined.org/blog/double-blind-evaluation-frontier-ai-model/) and Google DeepMind announcement. These are companion descriptions of the same pilot, not additional independent experiments. OpenMined acknowledges Coefficient Giving support for the infrastructure programme; that disclosure is from the companion post, not the PDF.

### Facts

- In the proposed PySyft workflow, "Code is only run when approved by both parties" (§2.5, printed p.6). As of August 2026 release; original protocol description. The hosting party can turn the enclave off; report recipients are selected during submission. ^f-c1-20261019-evalaccess1
- The empirical setup streamed "uncompressed model weights" into the enclave (§3.1, p.6) and used an H100 confidential GPU on an Intel TDX protected GCP VM (p.7). Original operator report. This is enclave-resident weights, not an unprotected copy delivered to the evaluator. ^f-c1-20261019-evalaccess2
- The report says "not all code could be inspected or allowlisted" and AVERI accepted that limitation (§4, p.7). Original limitation; residual Google attestation trust and non-reproducible signed builds are already recorded above. The pilot does not establish full independence from the developer/cloud or resistance to every extraction channel. ^f-c1-20261019-evalaccess3

### Views and limits

The authors distinguish approved code and restricted exports from merely placing software in an enclave. Their broad claims of mutual secrecy must be read alongside the implementation exceptions. This experiment demonstrates proprietary model evaluation; it does not establish that its model was unreleased or that any named frontier developer routinely transfers pre-release weights to outside testers.
