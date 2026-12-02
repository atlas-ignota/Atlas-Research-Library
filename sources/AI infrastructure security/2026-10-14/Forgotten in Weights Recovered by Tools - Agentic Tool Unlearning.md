---
type: source
kind: paper
title: "Forgotten in Weights, Recovered by Tools: Agentic Tool Unlearning for LLM Agents"
author: ["Chen, Baicheng", "Liu, Zheyuan", "Zhang, Jingyu", "Ding, Kaize", "Ma, Ningshan", "Huang, Yue", "Jiang, Meng"]
issued: 2026-08-21
publisher: "arXiv"
link: "http://arxiv.org/abs/2608.21544"
arxiv: "2608.21544"
accessed: 2026-10-14
license: "CC0 1.0"
tier: 1
areas: ["AI infrastructure security"]
topics: ["Open-weight safeguards and misuse capability","Unlearning robustness and capability recovery"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Forgotten in Weights, Recovered by Tools: Agentic Tool Unlearning for LLM Agents

**Provenance.** Primary preprint found through an agentic-unlearning search, then downloaded with the supplied helper. Read main text pp.1–9, threat model and tools pp.12–13, and additional evaluations pp.17–20. Download identifies arXiv v1, August 21, 2026. Bibliography verified with the supplied helper; license checked on the original arXiv record. The source includes model-directed judge templates in Appendix E; their wording is omitted from the companion. No experiment or released code was run.

**Who is behind it.** Researchers affiliated with CUHK Shenzhen, Notre Dame, Johns Hopkins, Northwestern and MIT on the title page. Authors evaluate their own ATU method; funding was not established from the read passages. The experimental boundary concerns permitted external retrieval of public facts and book knowledge, rather than dangerous research tasks. Tool observations are deliberately able to contain the target.

## Facts

- NPO suppresses standalone forget scores to 9.7 on MUSE Books and 44.6 on RWKU, but after tool augmentation the "scores increase to 29.8 and 68.6" (§3, p.3). As of August 21, 2026; original Qwen-3-4B results. These are benchmark text-recall scores, not percentages of agents completing a harmful task. ^f1
- Added trajectory RL reduces RWKU's agent score from 68.6 to 47.5, a reduction of "21.1 points" and the largest among the tested Stage-1 initializations (§6.2, p.7). Same date; original Table 3 result. Neighbor knowledge also changes from 60.6 to 55.8 (Table 3, p.6). ^f2
- With adaptive retrieval directives, ATU's score reaches 59.6 under the strongest tested directive, versus 47.5 without that directive; the paper says ATU "does not provide complete robustness" (Appendix D.7, Table 13, p.19). Same date; original test. All five directives force tool use on every query. ^f3
- The tool-retention dataset has "80 tool-use examples" across eight deterministic tools, with a separate 40-example test across four unseen tool families (Appendices C.1 and D.5, pp.12–13,18). Same date; original protocol. On that held-out test, Stage-1 NPO and Stage 2 score 92.5% and 87.5% contains-match accuracy, respectively (Table 10, p.18). ^f4
- Disabling tools while retaining the agent wrapper gives NPO 45.8, versus 44.6 standalone and 68.6 with tools. The table labels this control "Agent w/o Tools" (Appendix D.4, Table 9, p.18). Same date; original ablation attributing most recovery to the tools rather than the wrapper alone. ^f5
- On MUSE Books with Qwen-3-4B, ATU reduces the forget score from 29.8 to "15.8", with the retain score changing from 56.7 to 55.1 (Table 4, p.8). Same date; original result. ^f6
- The selected 7B reward judge has 83.3% reward-sign agreement and 63.9% exact-score agreement with adjudicated human labels on 72 trajectories; the table calls the first metric "Sign agr." (Appendix D.9, Table 15, p.20). Same date; original small-sample validation. ^f7

## Views

- Chen and colleagues argue that parametric forgetting is an incomplete deployment-level guarantee: models can recover the same target from tools. They propose training on whole trajectories to discourage target-seeking retrieval and final leakage while rewarding legitimate tool use (§§4–5). ^v1
- The authors acknowledge incomplete closure of the recovery gap and limited generalization beyond their simulated environments; they suggest tool-side access control and runtime monitoring as complementary defenses (Limitations, p.9). This is a mitigation proposal, not evidence that those combined systems prevent all recovery. ^v2

## Summary

ATU studies a concrete compositional failure of capability restriction. A provider modifies model weights so the model recalls less of a designated target. A downstream developer then adds search or retrieval. The model can read the missing information and reproduce it despite its weaker internal recall. The paper separates this effect from changes caused merely by switching to an agent-style prompt: a tool-disabled wrapper produces a much smaller increase than actual retrieval.

Its proposed repair adds a second training stage. After ordinary unlearning, the model interacts with simulated tool environments and receives trajectory-level rewards against target-seeking calls and answer leakage. This improves default forgetting across Qwen models and two benchmarks while retaining much of the tested utility. It is more effective in the reported comparison than simple refusal SFT or trajectory DPO, but costs more training time and loses some neighboring knowledge. Swapped retrieval APIs and a small held-out query test provide limited generalization evidence.

Explicit instructions to retrieve first or copy tool evidence still raise recall substantially; external evidence can remain actionable even if it is absent from the weights. However, these experiments concern public figures and book facts, not research capability removal. They do not show that a research-disabled model can autonomously improve frontier training, nor test a malicious fine-tuning stage after ATU. The defensible conclusion is narrower: a release-time closed-book test can miss a powerful recovery channel that should be included in any test of permitted models, tools and scaffolds together.

## Key numbers

- RWKU NPO: 44.6 standalone → 45.8 wrapper without tools → 68.6 with tools → 47.5 after ATU (Tables 3,9; f1–f2,f5).
- Strongest reported adaptive directive: ATU 59.6; corresponding NPO 89.9 (Table 13; f3).
- MUSE Books Qwen-3-4B: 9.7 standalone NPO → 29.8 agent → 15.8 after ATU (Table 4, p.8; f1,f6).
- General tool utility: 80 development examples; 40 held-out examples; NPO 92.5%, ATU 87.5% on the latter (Table 10; f4).

## Methods and limits

Qwen-Agent with search, fetch, Wikipedia and benchmark-specific deterministic retrieval databases. Main models are 4B and 7B, with an additional 8B RWKU evaluation. RWKU All is a weighted ROUGE-L recall score; MUSE uses its knowledge-memorization protocol. The finite databases expose the target by design. Five adversarial directives and same-type API replacement are meaningful tests but do not exhaust arbitrary wrappers or subsequent weight tampering. Held-out query generalization uses just one target and 19 test queries. Rewards depend on a model judge: the selected 7B judge has 83.3% reward-sign agreement and 63.9% exact-score agreement with adjudicated humans on 72 trajectories (Appendix D.9, p.20).
