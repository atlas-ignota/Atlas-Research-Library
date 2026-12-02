---
type: source
kind: paper
title: "AI Models Can Provably Hide Arbitrary Capabilities"
author: ["Draguns, Andis","Motwani, Sumeet Ramesh","Douglas, Raymond","de Witt, Christian Schroeder"]
issued: "2026-10-09"
publisher: "arXiv"
link: "https://arxiv.org/abs/2610.13928"
arxiv: "2610.13928"
license: "CC BY 4.0"
accessed: 2026-10-17
tier: 1
areas: ["AI infrastructure security"]
topics: ["Hidden-capability detection and audit limits"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# AI Models Can Provably Hide Arbitrary Capabilities

**Provenance.** Primary arXiv v2, 14 October 2026, discovered while following the password-locked-model literature. Read the construction, threat model, experiments, limits and overhead appendix; Table 2 checked visually against PDF p.11. Bibliography helper returned the matching title and initial submission date. The PDF carries a NeurIPS 2026 footer; acceptance was not independently checked.

**Who is behind it.** Contramont Research, Oxford and ACS Research authors develop and evaluate their own cryptographic construction. The motivation is adversarial capability concealment from auditors, rather than a deployed authorization product. Funding was not established in this reading.

## Facts

- The white-box evaluator receives the complete architecture and weights and may run any polynomial-time audit; the trigger remains secret: "architecture and full weights" (§3, p.4). As of v2, 2026-10-14; original threat model. ^f1
- The main chemistry experiment embeds a 672-weight ternary classifier inside a 38-layer host with "approximately 2.07 billion parameters" (§§5.3/6.3, pp.7/9). Only 1.90 million parameters are nonzero; the classifier dimensions are 64→8→16→2. These are circuit-storage overheads, not a 2B trained general-purpose LLM's locked capability. Original construction. As of 2026-10-14; original source. ^f2
- With "SFT for 500 steps" (§6.3, p.10), chemistry accuracy is 50.9±1.0% for the encrypted construction versus 92.8±0.9% for a separately trained password lock; chance is 50%. Correct-trigger accuracy differs: 73.5±2.6% encrypted, 92.7±0.2% password-locked (Table 2, p.11, visually checked). Three seeds and 95% confidence intervals; A100 80GiB training hardware. Original experiment As of 2026-10-14. ^f3
- Gradient-based trigger search used "about 20,000" queries at each trigger size (§6.3, p.10). The 8-bit trigger is recovered by exhausting all 256 candidates, matching random search; 16-bit GCG achieves 52.7±1.4% under that budget, rather than useful recovery. This is a deliberately reduced-strength experiment; no measured recovery cost against a 128-bit key is reported. As of 2026-10-14; original source. ^f4
- An optimized full-strength construction uses a "128-bit trigger" with 24-round Keccak-f[1600], 110 layers and 3.58B dense parameters (§5.3, p.7). It executes the classifier with the trigger and a stand-in benign circuit on 10,000 tested wrong triggers; the 500-step elicitation table is not a test of this full-strength instance. Original implementation claim As of 2026-10-14. ^f5
- "Integrating the complete construction into a pretrained model remains future work" (§6.3, p.9). Individual GLU units were tested in Gemma3-270M; small architecture-host experiments and substantial sparse circuit overhead do not demonstrate a locked frontier LLM. Original scope statement. As of 2026-10-14; original source. ^f6

## Views

- Draguns and colleagues argue that digital-locker security can transfer to compiled neural weights, conditional on high-entropy secret triggers, the cryptographic assumptions and a compiler whose inputs do not otherwise leak the trigger or payload (Theorem 3.1; Appendix C). This is a conditional security result, not just failure of the selected optimizers. ^v1
- The authors distinguish concealing a capability from concealing the existence of a circuit. Sparse/integer weights and unusual correlations can reveal compilation; they make no claim that such structures naturally arise during ordinary training (§7). ^v2

## Summary

The work encrypts a small executable neural network, embeds ciphertext and decryption circuits in host weights, and executes it only on the correct input key. This directly bears on keyed model usability, although its original purpose is demonstrating limits of safety audits. The theoretical construction hides both the trigger and which equal-size payload is present, even with white-box access.

The experiments compare a trained password lock with a compiled encrypted chemistry classifier. Supervised fine-tuning and latent adversarial training recover the conventional lock but provide no observed advantage over a random-payload control for the encrypted construction. Small 8-bit keys remain brute-forceable. The paper separately implements full-strength cryptographic parameters; do not apply the empirical 20,000-query result to that instance. The main 2.07B-parameter host stores only a 672-weight classifier, and full integration with an ordinary pretrained LLM remains future work.

## Key numbers

- Main host: 38 layers, 2.07B dense / 1.90M nonzero parameters; payload 672 ternary weights (§5.3).
- Recovery test: 500 SFT steps; 50.9% encrypted versus 92.8% password-lock chemistry accuracy (Table 2).
- Full-strength implementation: 128-bit trigger, 24 Keccak rounds, 3.58B dense parameters (§5.3).

## Methods and limits

Original theory and authors' controlled PyTorch experiments, not an independent reproduction. Three-seed accuracy intervals apply to the reported chemistry table. Unique training-example counts and end-to-end attack GPU-hours are not given in the passages read. Conditional cryptographic unelicitability, failed gradient search and operational authorization security are different claims.

## Versions and access

Read v2: https://arxiv.org/pdf/2610.13928v2 . Full text: AI Models Can Provably Hide Arbitrary Capabilities - Full text.
