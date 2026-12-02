---
type: "source"
kind: "post"
title: "Safety Without Compromising on Privacy"
author: ["McCann-Sayles, Daniel","Servan-Schreiber, Sacha","Verma, Tanya"]
issued: "2026-09-14"
publisher: "Tinfoil"
link: "https://tinfoil.sh/blog/2026-09-14-safety-without-compromising-privacy"
tier: 1
accessed: 2026-10-15
areas: ["AI infrastructure security"]
topics: ["Remote attestation of AI inference", "Adoption of outside AI-security controls"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Safety Without Compromising on Privacy

**Provenance.** Provider post, live policy/FAQ/pricing, and versioned safeguard README and router configuration read. Post updated September 28; router v0.0.157 and sidecar v0.1.0 inspected. The configuration contains a policy prompt addressed to an AI model; that instruction text is not copied here. Full text wanted.

**Who is behind it.** Tinfoil's team describes its own confidential-AI product. Deployment and privacy claims are firsthand vendor statements; this session did not connect to and attest a live server.

## Facts

- Tinfoil states chat safeguards run inside secure enclaves and that pipeline code/policy can be verified through attestation (post, Model evaluations / runtime safeguards): "the entire pipeline code is public". As of updated post 2026-09-28; original provider claim. ^f1
- Coverage is restricted: "Safeguards apply only to Tinfoil Chat, not the Inference API or Containers." ([FAQ](https://tinfoil.sh/security-and-privacy-faq), chat safeguards). As of access 2026-10-13; original service contract description. ^f2
- The versioned [sidecar README](https://raw.githubusercontent.com/tinfoilsh/confidential-safeguards/v0.1.0/README.md) says "Nothing is classified on the request path." (What happens to a conversation, step 1). It queues completed turns, expires/evicts entries and drops conversations on model-call errors (steps 2–5). As of inspected v0.1.0; original implementation documentation. ^f3
- The [router configuration](https://raw.githubusercontent.com/tinfoilsh/confidential-model-router/v0.0.157/tinfoil-config.yml) pins the sidecar image and safeguard-policy prompt, but "the router tolerates the sidecar being unreachable." (comment above safeguards). Defaults: 10,000-entry queue, one-hour TTL, four workers. As of inspected v0.0.157; original configuration. ^f4
- Private Chat is "$20/month" ([pricing](https://tinfoil.sh/pricing), Private Chat). As of access 2026-10-13; original bundled tariff, not incremental monitoring expenditure. ^f5

## Views

- Tinfoil argues that public policies and enclave-run monitors can combine privacy with safety (post). No independently audited classifier-completion guarantee or measured marginal cost is supplied. ^v1

## Summary

This is the strongest operational safeguard-attestation lead found in the run. The published stack runs a policy monitor beside a model router inside an enclave, uses attested model connections for classifier and reviewer inference, and records confirmed violations for account enforcement. Its released configuration pins both the sidecar image and the literal policy prompt. The versioned README identifies GPT-OSS-Safeguard-120B as the first pass and Kimi-K3 as the reviewer.

The important endpoint is asynchronous conversation monitoring. Responses are already complete when submitted for review. Queue replacement combines successive turns, older content can be truncated, and expiration, eviction or failed model calls can discard checks. The router continues when the safeguard service is unreachable. These are concrete differences from a requirement that each delivered response carry evidence of a completed classifier evaluation before release.

The deployment demonstrates an implementation owner, a product surface, a verifiable configuration path and some adoption evidence. It does not yet supply a per-response completion receipt, a completeness audit, independent bypass testing, or itemized cost. The $20 subscription is useful purchase evidence, but cannot be converted into the cost of attesting or checking a request without usage and internal cost data.

## Key numbers

- Queue 10,000, TTL one hour, four workers; classifier/reviewer timeouts five/ten minutes (versioned configuration; f4).
- Transcript cap 320,000 bytes, oldest turns dropped (configuration and README).
- $20/month bundled Chat subscription (f5).

## Methods and limits

Provider documents corroborated with pinned release artifacts; no live verification or production coverage measurement. Attesting an approved pipeline is weaker than proving that a particular conversation finished its check. No per-response completion receipt was located in the inspected material.

## Full-text upkeep — 2026-10-14

Tinfoil blog post retrieved. The linked software's open-source licensing is not treated as a license for the post.

Checked route: [https://tinfoil.sh/blog/2026-09-14-safety-without-compromising-privacy](https://tinfoil.sh/blog/2026-09-14-safety-without-compromising-privacy). The library does not contain a new complete reproduction from this pass.
