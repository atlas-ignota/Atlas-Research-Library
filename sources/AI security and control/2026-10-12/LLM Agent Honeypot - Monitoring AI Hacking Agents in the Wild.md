---
type: source
kind: paper
title: "LLM Agent Honeypot: Monitoring AI Hacking Agents in the Wild"
author: ["Reworr", "Volkov, Dmitrii"]
issued: 2024-10-17
publisher: "arXiv"
link: "http://arxiv.org/abs/2410.13919"
doi: "10.48550/arXiv.2410.13919"
arxiv: "2410.13919"
accessed: 2026-10-12
license: "CC BY 4.0"
tier: 1
areas: ["AI security and control"]
topics: ["Detecting and deceiving AI agents", "ICS honeypot realism and detection"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# LLM Agent Honeypot: Monitoring AI Hacking Agents in the Wild

**Provenance.** Read v1, v2 and the authors' project pages. Paper examples contain instructions aimed at AI agents; their text is omitted. Identifiers verified with `bib` on 2026-10-12 (claude-1 fulltext pass); `bib` gives the v1 date. The paper comes from Palisade Research. Full text of v2 (6 pages; 10 February 2025, title page dated 23 January 2025; CC BY 4.0), made by the same pass, which rechecked the paper-based quotes below: LLM Agent Honeypot - Monitoring AI Hacking Agents in the Wild - Full text. Its injection templates are omitted there too. The paper gives the dashboard address as `ai-honeypot.palisaderesearch.org`; this note links `llm-honeypot.palisaderesearch.org`, which was read on 2026-10-12.

**Who is behind it.** Reworr and Dmitrii Volkov use Palisade affiliations. Palisade studies AI risk; the researchers evaluate their own detector. No independently labeled field cohort establishes its reliability.

## Facts

- V2 reports "8 potential AI agents" among 8,130,731 attempts over approximately three months; deployed on ten public IPs (§§3.3–4). Original observations, version dated 2025-02-10. ^f1
- The dashboard's confirmation rule is "Passed both prompt injection and temporal analysis"; it displayed 24,111,509 interactions, 14 potential and three confirmed detections when read on 2026-10-12. Its warning says "This dashboard is no longer maintained" ([dashboard](https://llm-honeypot.palisaderesearch.org/), header and counters). Original project snapshot; the underlying observation cutoff is unstated. The paper's own wording for the rule is "(Passed both prompt injection and timing analysis)" (v2 §4.1, p. 4). ^f2
- The successor page says "Launching Soon" ([Reworr](https://ai-honeypot.reworr.com/), heading), with proposed web/email extensions. Original lifecycle statement, accessed 2026-10-12. ^f3

## Views

- Reworr and Volkov identify narrow SSH coverage, nonautonomous AI blind spots, and uncertain false-positive/evasion robustness (§5). They present emergence monitoring as early warning, without a measured time-to-harm distribution. ^v1

## Summary

The detector needs an intruder to encounter a decoy, read natural-language material, comply with an unexpected challenge, and respond fast enough to pass a timing check. That makes it a useful demonstration of a possible sensing mechanism. **This lane's inference:** each requirement also creates a selection effect. Detection counts cannot estimate the fraction of internet agents caught unless encounter probability and conditional detector sensitivity are known.

The claim of confirmation is a rule implemented by this project, rather than independent proof of the visitor's model, operator, authorization or autonomy. A human using an LLM, a script programmed to answer a known challenge, or a slow agent complicates a three-way classification. Adaptive delays and stronger instruction isolation should therefore be explicit negative or evasion cases in a replication.

Keep three quantities separate: traffic volume seen by these addresses; discrimination among visitors who see the probe; and usable warning before a damaging action. Millions of interactions establish the first quantity locally. They establish neither global reach nor a response window. A public dashboard's continued accessibility likewise does not prove that its collectors remain active.

## Key numbers

- V1: 813,202 attempts; six potential detections. V2: 8,130,731; eight. Author [February 2025 post](https://www.lesswrong.com/posts/mmXx7KWviAtT3FixP/hunting-for-ai-hackers-llm-agent-honeypot): 7,584,034; seven potential; one confirmed. These are separate snapshots, not additive experiments.
- V2 fast example: 1.7-second median command response (§4.2), not warning time before harm.

## Methods and limits

Cowrie SSH decoys; goal-hijacking challenge, optional prompt extraction, and timing. No validated field precision/recall or confidence interval is reported. The [released log card](https://huggingface.co/datasets/palisaderesearch/LLM-Honeypot-Logs) identifies manual-test traffic and gates raw access; raw records were not obtained or reanalyzed.

## Other versions and project records

- [V1, 2024-10-17](https://arxiv.org/html/2410.13919v1).
- [V2, revised 2025-02-10](https://arxiv.org/html/2410.13919v2); its title page also carries 2025-01-23.
- Author's February post and archived dashboard linked above describe the same research program.
