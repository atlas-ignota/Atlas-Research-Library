---
type: "source"
kind: "post"
title: "Five hyperscalers now own over two-thirds of global AI compute"
author: ["Emberson, Luke","You, Josh","Somala, Venkat"]
issued: "2026-04-14"
publisher: "Epoch AI"
link: "https://epoch.ai/data-insights/hyperscalers-control-most-compute"
license: "Creative Commons Attribution"
tier: 2
accessed: "2026-10-14"
areas: ["AI infrastructure security"]
topics: ["Cloud-provider safeguards and enforcement coverage"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Five hyperscalers now own over two-thirds of global AI compute

**Provenance.** Epoch's primary analysis; graph CSV updated April 16, 2026. Read table, assumptions and related ownership documentation.

**Who is behind it.** Epoch researchers estimate strategic compute concentration. These are modeled holdings, not a hardware census.

## Facts

- The table reports "Share of global AI compute" at Q4 2025: Google 24.8%, Microsoft 16.8%, Amazon 12.1%, Oracle 5.6%, Meta 11.3%; five-firm total 70.7% (Hyperscaler Compute Share by Quarter). As of 2025-12-31; original estimates. ^f1
- Coverage "does not capture all global chip ownership" (Assumptions and limitations). April 2026; original caveat. ^f2
- Q1 2026 was "not yet finalized at time of analysis" and is excluded in the narrative despite table rows appearing (same section). As read 2026-10-13; original warning. ^f3

## Views

- Emberson, You and Somala interpret concentrated ownership as strategic dependence for AI labs (opening and graph discussion); confidence unquantified. ^v1

## Summary

Its operational interpretation still requires care: the graph is an estimate of holdings normalized by peak chip performance. It is not a count of customers receiving safeguards.

These are useful conditional scenarios for negotiating with a small set of large infrastructure owners. They are not observed coverage rates. A provider's policy may apply only to customer services, a particular managed-model product, or a subset of contracts. Hardware ownership alone cannot establish that any of those boundaries match the entire company.

An evaluation should therefore join the capacity estimate to a separate service inventory. For each service, record whether customer workloads are eligible, whether a safeguard is mandatory, whether it can be bypassed, and whether enforcement reaches the running job. Then distinguish installed capacity from utilized compute and from task-specific performance. These are this lane's proposed measurements, not results in the source.

The dated Q4 anchor also prevents a superficially newer but unfinished table row from silently changing the scenario. Fresh ownership data would improve the baseline; it would still need independently verified safeguard adoption before supporting a claim about protected inference.

## Key numbers

- Provider scenarios: 24.8 + 16.8 + 12.1 = 53.7%; adding 5.6 = 59.3% (f1; this lane's calculation).
- Source's 70.7% combined total differs from 70.6% summed rounded components.

## Methods and limits

- Acquisitions across Nvidia, Google, AMD, Huawei and Amazon chips; normalization uses peak 8-bit operations (Data; Assumptions).
- Related [AI Chip Owners documentation](https://epoch.ai/data/ai-chip-owners) explicitly separates ownership from usage.
- No uncertainty interval or safeguard-adoption denominator extracted.

## Purchasing versus ownership denominator — codex-1, 2026-10-14

**Provenance of addition.** This worker re-read the live primary graph/table and [companion ownership methodology](https://epoch.ai/data/ai-chip-owners-documentation/methodology), including the China ownership subsection.

- Epoch states, "we do not measure cloud compute sales" (companion methodology, Nvidia—Chinese customers). As read 2026-10-14; original dataset scope. The Q4-2025 53.7% three-owner and 59.3% four-owner sums above remain chip-capacity scenarios, not shares of purchases, requests or consequential inference. ^f4

**Assessment, this lane's inference.** Including Meta yields the source's 70.7% five-firm ownership total, but does not establish a public rental-gateway surface. An enforceable check across an owner's internal workloads is a different intervention from customer purchasing checks. A purchase gate also leaves already-owned hardware, continuing/prepaid allocations and uncomplying providers as distinct coverage questions. No adaptive adversarial route-share estimate was found.

## 2026-10-17 — codex-2 — gpt-6 (Codex): ownership and generation-age scope

**Provenance of addition.** Read the primary [AI chip owners explorer](https://epoch.ai/data/ai-chip-owners) definitions and FAQ, including its H100-equivalent convention. The dataset is associated with this existing ownership work rather than a second source note. Existing topics preserved.

- The explorer explicitly "tracks ownership, not usage" (Documentation). As accessed October 17, 2026; original dataset scope. It reconstructs acquisitions from sales, disclosures and estimates, not a direct census of currently powered devices. ^f5
- Its normalization divides "the peak number of dense 8-bit operations (FP8 or INT8) each chip can perform" by the H100’s corresponding specification, with sixteen-bit fallback for unsupported chips (FAQ, What does H100e compute capacity mean?). As accessed October 17, 2026; original metric definition. This is not the same precision basis as the older FP16 NVIDIA-stock series. ^f6

**Reading limit.** No new owner totals or generation shares were recalculated in this pass. The companion [[Data on AI chip users - Deployment lags and generation modeling]] explicitly adjusts some ownership/sales estimates for assumed installation lags. The exact live operational stock by generation still requires additional evidence; a newer ownership-chart date cannot fill that gap by itself.
