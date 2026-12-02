---
type: source
kind: post
title: "Most Neoclouds Suck At Security"
author: ["Nanos, Jordan","Harshe, Sam","Bhatt, Pratt","Cao, Billy","Carson, Jack","Patel, Dylan"]
issued: 2026-08-30
publisher: "SemiAnalysis"
link: "https://newsletter.semianalysis.com/p/most-neoclouds-suck-at-security"
accessed: 2026-10-19
tier: 2
areas: ["AI infrastructure security"]
topics: ["GPU container and managed-AI isolation failures"]
found-by: "codex-2"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Most Neoclouds Suck At Security

**Provenance.** Read the accessible original article's customer-perspective security-testing sections through fetch-source; the final subscription-only material was not read. Title, six authors and date were checked on the page/metadata. The article contains text addressed to AI readers; that text is omitted from this note and was not followed.

**Who is behind it.** SemiAnalysis is a commercial semiconductor/AI-infrastructure research and benchmarking publisher developing ClusterMAX. Authors report first-hand provider tests and interviews, but also sell related analysis/tools and favor strong editorial framing. Most affected providers are anonymous; neither raw evidence for every finding nor independently published provider statements are supplied.

## Facts

- ClusterMAX 3.0 testing ran April–July 2026 over about four months (Our ClusterMAX 3.0 Testing Experience). The disclosed extensive-testing denominator is "25 providers and 32 clusters" (Before we go any further…). Additional single-GPU/light tests are outside that count. Original authors' sample description, public August 30, 2026. ^f1
- They report "cross-tenant RCE, which we demonstrated between two tenants that we owned" (Our ClusterMAX 3.0 Testing Experience). Original controlled test; own-account demonstration is not a malicious intrusion into another customer's workload. ^f2
- They also report cross-tenant reads on publicly serving inference endpoints (same section). Exact source phrase: "Read data cross-tenant, including on inference endpoints serving traffic publicly". Original field-test claim, August 30, 2026; provider and artifact-level mapping are not disclosed. ^f3
- One severe exposure was patched "within a week" and the authors say they verified that patch (same section, parenthetical following affected-organization categories). Original authors' remediation account; no dated/provider-specific report-to-fix record is given. ^f4
- Across findings, the confirmation standard was "either received written confirmation of an upgrade/patch being rolled out, or verified the fix ourselves" (Before we go any further…). Original disclosure statement, August 30, 2026; not all remediations were independently retested or shown fleet-complete. ^f5
- Their NVIDIAScape tests "got root on the underlying host VM" but "we didn’t follow that up by breaking out of the host VM." (Running Arbitrary Container Images on Shared Infrastructure). Original 2026 test report; a remaining VM boundary constrained the demonstrated reach. ^f6

## Views

- The authors argue that stale software, shared Kubernetes control-plane/node design and insufficient network/storage authorization combine into cross-tenant compromise (How Neoclouds Fail). Their examples support mechanisms, but the article supplies no per-provider failure-rate table or unbiased population estimate. ^v1
- They argue that a dedicated VM boundary and a continuing patch-management system reduce blast radius (Running Arbitrary Container Images; In Summary). No measured universal comparative risk reduction is established. ^v2

## Summary

This is a later field-testing complement to the initial GPU CVEs. Rather than claiming novel zero-days, SemiAnalysis describes applying known vulnerability checks and customer-perspective tests to GPU providers. In one anonymized shared-Kubernetes environment, old software, incomplete network policy and publicly reachable kubelets led to a second research tenant being compromised. Other examples include metadata exposure, mis-scoped monitoring access and cross-tenant inference endpoint reads.

The disclosed extensive sample is 25 providers and 32 clusters during April–July 2026, plus additional lighter tests. The authors do not provide a matched result table assigning every finding to a provider or denominator. Their strongest explicit execution proof uses two accounts they controlled; actual other-tenant metadata exposure and broader potential consequences need separate treatment.

The NVIDIAScape section reports host-VM root in 2026 while expressly stopping short of a VM escape. This is evidence of patch/configuration lag and of the residual boundary in the tested environment, not proof of unrestricted physical-host takeover. The disclosure section distinguishes written provider confirmation from researcher retesting. One issue was fixed within a week, but provider-specific dates and fleet-completion telemetry remain unavailable.

## Key numbers

- April–July 2026; 25 providers / 32 extensively tested clusters, plus unspecified lighter tests (Testing Experience; Before we go any further…).
- One controlled cross-tenant RCE between two owned tenants; one separately described patch within a week. No population failure percentage can be calculated.

## Methods and limits

Original customer-side tests/interviews and selected screenshots, with anonymized providers, mixed checking depth and no public reproduction package inspected here. Accessible portion only; final paid section unread. No criminal campaign or named customer checkpoint theft established. The general phrase about container/VM breakouts elsewhere in the article does not change the specific NVIDIAScape test's explicit no-VM-escape limit.
