---
type: "source"
kind: "paper"
title: "Paper Agents, Paper Gains: An Empirical Analysis of DeFi Investment Agents"
author: ["Yu, Jay","Zhao, Amy","Sui, Danning"]
issued: "2026-05-27"
publisher: "arXiv"
link: "https://arxiv.org/abs/2605.29174"
arxiv: "2605.29174"
license: "CC BY 4.0"
tier: 1
bib: "verified"
accessed: "2026-10-17"
areas: ["AI infrastructure security"]
topics: ["AI-agent income claims and financial custody"]
found-by: "codex-1"
written-by: "gpt-6"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Paper Agents, Paper Gains: An Empirical Analysis of DeFi Investment Agents

**Provenance.** Original empirical preprint, found by the treasury reader through searches for ElizaOS/Virtuals funds. Read v1 main analysis, architecture, treasury selection, PnL methodology and maturity criteria. Bibliography verified with the helper; Table 2 checked on a rendered original PDF page. Full text: Paper Agents, Paper Gains - DeFi Investment Agents - Full text.

**Who is behind it.** Jay Yu is affiliated with Pantera Capital and Stanford, Amy Zhao with IC3 and Ava Labs, Danning Sui with Pantera Capital. Crypto-investment/infrastructure affiliations are relevant interests. Two framework-contributor interviews supplement public-data analysis; named individual interviewees are not provided. Project self-descriptions determine inclusion as AI-branded, not proof of AI execution.

## Facts

- Across four sampled projects with public addresses, the researchers could not independently determine whether transactions were autonomous or manually signed: “On-chain data reveals what an agent did, but not who or what initiated the action” (§3.2, p. 6). As of the 2026-05-27 preprint; original audit limit, not proof that no autonomous execution occurred. ^f1
- Table 2 (p. 10) reports peak treasury AUM of $22,963,939 for ai16z/Eliza, $171,956 for Aiccelerate DAO, $27,470 for Vader AI, $2,244 for Axelrod and $25,317 for Ribbita. The table calls the column “Peak AUM”. Row alignment visually verified. These are holdings valuations, not earned income or realized profit; the adjacent ATH dates refer to token market-cap peaks, not necessarily AUM dates (§4.2, pp. 9–11). Original on-chain-derived estimates. ^f2
- ElizaOS trading is optional through selected plugins, with developer-controlled configuration; “not all deployed ElizaOS agents can execute on-chain transactions” (§4.1, p. 8). Same edition; original architecture analysis plus cited framework documentation, not an audit of each deployed configuration. ^f3
- PnL is inferred from daily net balance changes. “transfers, mints, and airdrops are indistinguishable from purchases” (§5.1, p. 13). Same edition; original methodological warning. This prevents reading its PnL totals as independently established agent trading income. ^f4
- The final performance sample comprises 11 Solana platform treasuries, while Virtuals/Base agents are excluded from that PnL analysis because shared VIRTUAL routing complicates attribution (§5, p. 11). “11 Solana-based AI agent platform projects” describes this distinct denominator, not the ten-project architecture/treasury table. Same edition; original selection. ^f5

## Views

- Yu, Zhao and Sui recommend verifiable decision-to-execution records, sustained risk-adjusted evaluation and clear links between treasury performance and token-holder returns (§6). Public wallets alone are insufficient. The framework is a recommendation, not a demonstrated deployed verifier. ^v1
- Unnamed Eliza/Virtuals contributors emphasize human trading expertise and describe many visible agents as basic integrations (§4.1). These are interested interviewees' qualitative assessments; the sample is not representative of all agents. ^v2

## Summary

The paper is useful for disentangling three quantities commonly mixed in agent-finance reporting: the market capitalization of an agent-labelled token, the assets in an associated treasury, and investment gains. It surveys a broad AI-branded project pool, selects ten examples for qualitative comparison, inspects ElizaOS and Virtuals architecture, and analyzes public-wallet data for a separate eleven-platform Solana sample.

Its ai16z/Eliza treasury has a reported peak asset value near $23 million. That is much smaller than the associated token's peak market capitalization, and neither quantity establishes how much an AI earned. Smaller Virtuals examples have observable treasuries but similarly lack independently verified attribution of signing decisions to agent logic. Developer-controlled plugins and private execution configurations leave a substantial observation gap.

The daily-balance PnL method treats net increases as purchases and decreases as sales. It cannot separate gifted tokens, minted tokens or transfers from trades, and collapses intraday activity. Accordingly, its modeled gains cannot establish autonomous commercial income, cash proceeds or profitability net of operating costs.

The strongest reusable result is the explicit distinction between public execution and verifiable agency. Its proposed remedies would link off-chain decision processes with transactions, but the paper does not show payment processors, exchanges or platforms detecting that an account lacks a human principal.

## Key numbers

- Peak AUM: ai16z/Eliza $22,963,939; Vader AI $27,470; Axelrod $2,244; Ribbita $25,317 (Table 2, p. 10); exact peak AUM dates are not supplied there.
- Ten selected projects in the landscape comparison; eleven Solana platform treasuries in the PnL analysis (§§3, 5).

## Methods and limits

Purposive sampling; public addresses attributed from project materials and explorers; daily Dune balances/prices; targeted contributor interviews. The stated October 2024–November 2025 study window coexists with an end-February 2026 latest snapshot in §5.3. That section also gives conflicting peak aggregate-user-gain figures ($3.85 billion versus over $2.4 billion), so these headline totals are not adopted here. §3.2 calls Truth Terminal insufficiently address-observable while §5 later includes it in the treasury sample without fully resolving the difference. The notes preserve these issues rather than treating the preprint as an audited earnings ledger. On-chain analysis was not reproduced in this run.
