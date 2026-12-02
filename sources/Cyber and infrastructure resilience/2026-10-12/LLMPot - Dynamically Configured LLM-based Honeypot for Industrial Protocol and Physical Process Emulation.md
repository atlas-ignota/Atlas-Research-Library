---
type: source
kind: paper
title: "LLMPot: Dynamically Configured LLM-based Honeypot for Industrial Protocol and Physical Process Emulation"
author: ["Vasilatos, Christoforos", "Mahboobeh, Dunia J.", "Lamri, Hithem", "Alam, Manaar", "Maniatakos, Michail"]
issued: 2024-05-09
publisher: "arXiv"
link: "http://arxiv.org/abs/2405.05999"
doi: "10.48550/arXiv.2405.05999"
arxiv: "2405.05999"
accessed: 2026-10-12
license: "arXiv perpetual non-exclusive license (v3)"
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["ICS honeypot realism and detection"]
found-by: "codex-1"
written-by: "gpt-6; full-text pass by claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# LLMPot: Dynamically Configured LLM-based Honeypot for Industrial Protocol and Physical Process Emulation

**Provenance.** Read arXiv v3 (2025-05-19), particularly §§3–7 and 9–10. Earlier preprint title: *LLMPot: Automated LLM-based Industrial Protocol and Physical Process Emulation for ICS Honeypots*. [IEEE version](https://ieeexplore.ieee.org/document/11129371/) is the same work. Bibliography checked by bib on 2026-10-12: verified against the arXiv record, not retracted; the publisher field now reads "arXiv" as bib prints it (the IEEE version is linked above). On 2026-10-12 the full-text pass checked f1–f3 and v1 against the arXiv v3 PDF (17 pp.): all quoted wording was found; section labels were converted from Roman numerals (§VII, §IX-C, §IX-D, §VI-B, §X) to the paper's own arXiv numbering (§7, §9.3, §9.4, §6.2, §10) and PDF page numbers added; f2 was reworded ("ten distribution comparisons" → ten repeated KS runs) and qualified, because the paper's own Appendix B Table 6 reports p < 0.05 in 13 of its 40 run-by-condition cells; Key numbers corrected (the KS tests cover set-points 75 and 80 only, not 70–85); v1's location extended to §7. Full text: LLMPot - Dynamically Configured LLM-based Honeypot for Industrial Protocol and Physical Process Emulation - Full text.

**Who is behind it.** NYU Abu Dhabi cyber-security researchers evaluate their own prototype; NYUAD Center support, RRC G1104.

## Facts

- Desalination emulation fails at setpoints "below 70" (§7, p. 11; repeated in Appendix B, p. 16). As of v3, 2025-05-19; original experiment. ^f1
- Ten repeated Kolmogorov-Smirnov runs are reported in §7 as showing "p-values above 0.05" (§7, p. 12), but the underlying Table 6 (Appendix B, p. 17) shows p < 0.05 in 13 of 40 cells: all ten runs at set-point 80 with 1,600 samples (p = 0.00008) and three of ten at set-point 75 with 3,200 samples (p = 0.00082, 0.00000, 0.03322). Nmap confidence is 87% for the decoy versus 95% for WAGO (§9.3, p. 14). Same date; original tests. ^f2
- Throughput reaches "30 requests/sec" on one A100 (§9.4, p. 14). Same date; original measurement. ^f3

## Views

- Authors judge normal-range emulation credible but require deeper process knowledge for complex functions (§6.2 Takeaway 10, p. 11; §7, p. 12); confidence is bounded by tested configurations. ^v1

## Summary

Fine-tuned ByT5 learns protocol responses and contextual process traces. The desalination experiment compares steam-flow distributions for setpoints 70, 75, 80 and 85, using 1,600/3,200 training samples (§7, Figure 13); the statistical tests in Table 6 cover set-points 75 and 80 only.

The method has three parts. A protocol client probes a real PLC with read/write requests chosen by a "boundaries" rule (minimum, maximum and one random intermediate address/value, plus out-of-range requests that trigger exceptions), so a few thousand request/response pairs stand in for an exhaustive space of billions. The captured traffic, as hexadecimal strings, fine-tunes the byte-level ByT5-small model, so no protocol-specific tokenizer is needed. The authors score output with byte-exact accuracy (BCA), packet validity (RVA) and a tolerance version (RVA-ϵ). On Modbus and S7comm, byt5-small reaches about 99% RVA and 85% BCA at 1,600 samples; the larger byt5-base gains nothing, and a tokenized Llama 3.2 produced almost no correct packets. Models reproduce the address ranges they were trained on, so a model trained on one PLC configuration answers corner-case requests as that PLC would, not as a differently configured one.

For process emulation the authors approximate control-logic math functions (better with derivative-weighted sampling; unbounded exponential functions remain hard) and five ICSPatch processes; the anaerobic-digestion and smart-grid processes, with more complex functionality, score lower. In a two-month internet deployment the decoy received 4,895 unique-IP connection attempts and 7,010 requests, of which 1,891 were valid Modbus; it produced 1,496 valid Modbus responses. Nmap gave it an 87% OS-match confidence against 95% for the real WAGO PLC, and Shodan did not label it a honeypot. Single-GPU latency (110–160 ms) is near the roughly 100 ms reported for real PLCs.

**Library assessment:** this supports a buildable emulator, not guaranteed concealment. Failure to reject a distributional difference does not prove equivalence, temporal consistency, or correct responses to unseen interventions — and here the paper's own appendix table rejects equality for a whole set-point/dataset condition, which the main text does not mention. A detector could inspect correlated variables, unusual setpoints, protocol functions outside training, or long stateful sequences. Scanner confidence measures device identification, not an adversary's inability to recognize a decoy. The implementation is an LLM-powered defender; its traffic measurements do not identify AI-powered attackers.

## Key numbers

- Ten KS repetitions at set-points 75 and 80, each with 1,600 and 3,200 training samples; Figure 13 shows set-points 70–85; emulation fails below set-point 70 (§7, pp. 11–12; Appendix B, pp. 16–17; Facts f1–f2).
- p < 0.05 in 13 of 40 KS cells; all ten runs at set-point 80/1,600 samples give p = 0.00008 (Table 6, p. 17; Fact f2).
- Nmap OS confidence 87% for LLMPot vs 95% for the real WAGO PLC (§9.3, p. 14; Fact f2).
- 30 requests/second/A100; 160 ms per response on an RTX 3090 Ti, 110–140 ms on an A100 serving in parallel (§9.4, p. 14; Fact f3).
- byt5-small at 1,600 samples: RVA 99.30 ± 0.62%, BCA 85.31 ± 1.25% (Table 2, p. 6).
- Two months online: 4,895 unique-IP connection attempts; 7,010 requests, 1,891 valid Modbus; 1,496 valid Modbus responses; 441 of 731 repeat Modbus IPs flagged malicious by AbuseIPDB (§9.2, p. 13).

## Methods and limits

PLC probing, fine-tuning, distribution comparisons and scanner tests. Untrained functions (§10) and abnormal operating ranges (§7) remain limitations. No reported blinded adversarial or actor-provenance test. The tests cover two PLCs (WAGO/Modbus and Siemens/S7comm), five ICSPatch processes on one WAGO PFC200, and one hardware-in-the-loop desalination testbed whose process is simulated in Simulink. The KS evidence is mixed (Fact f2), and the main text's summary of it is more favourable than the appendix table. The internet deployment counts interactions; it does not show whether visitors recognised the decoy, and the Shodan result is a single heuristic check. Separate model instances are needed per protocol, and the per-protocol configuration file is still written by hand. The authors evaluate their own system.
