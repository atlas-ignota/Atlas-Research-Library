---
type: "source"
kind: "webpage"
title: "Microsoft eXecution Container documentation: README, containment policy 1.0.0, container lifecycle and ProcessContainer networking"
author: ["Microsoft"]
publisher: "microsoft/mxc"
link: "https://github.com/microsoft/mxc/tree/706c1b90c45bf977bf6df6610886c510959c54b9"
license: "MIT"
tier: 1
accessed: "2026-10-19"
areas: ["AI infrastructure security"]
topics: ["MXC and OpenShell containment contracts"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: unreviewed
standing: noncanonical
---

# Microsoft eXecution Container documentation: README, containment policy 1.0.0, container lifecycle and ProcessContainer networking

**Provenance.** Original repository documentation read as an October 19, 2026 snapshot. GitHub tree API resolves main to 706c1b90c45bf977bf6df6610886c510959c54b9; policy, lifecycle and networking pages fetched at that commit. README fetched from main in the same session. [WSLc guide](https://github.com/microsoft/mxc/blob/706c1b90c45bf977bf6df6610886c510959c54b9/docs/backends/wslc/wsl-container-getting-started.md) network sections were also inspected. The repository SECURITY.md gives disclosure routing, not a formal threat model.

**Who is behind it.** Microsoft's open-source implementation documentation, under the inspected MIT licence covering software and associated documentation. Documents intended guarantees and unsupported cases, not independent validation of all backends. No runtime or security test executed by this lane.

## Facts

- "MXC is an SDK dependency that builds into your app." "Your application specifies" container type, rules and workload (README, What is MXC?). As read October 19, 2026; original technical documentation. The caller application selects the boundary; the contained code is not the documented policy authority. ^f1
- Stable contract 1.0.0 warns "A schema-valid request may still be rejected if the selected backend or host cannot enforce it." deniedPaths enforcement is "backend-specific" (Containment policy language, introduction; Process and filesystem). Same snapshot; accepted schema alone is not a security guarantee. ^f2
- The stable contract says "VM, MicroVM, Hyperlight, and Windows Sandbox are **not** selections in this contract." (Backend selection and settings). README's broader backend inventory therefore includes implementations outside stable 1.0.0 selections. Same snapshot; original version-scope distinction. ^f3
- "IsolationSession cannot restrict networking" and requires all three directional actions explicitly allow. WSLc supports only all-deny isolated or all-allow bridged postures and rejects per-destination rules (1.0.0 policy, Backend selection and settings). Same snapshot; documented limitations, not an experimentally demonstrated escape. ^f4
- ProcessContainer GA excludes "Durable DNS-name rules" and "Encrypted-payload inspection" (Process Container Networking Configuration, §1.1). Its egress selectors are numeric destinations/protocols/ports; proxy filtering is supplied by the caller. Same snapshot; original backend scope. ^f5
- AppContainer fallback rejects unsupported explicit egress rules, proxy-peer identity or host-loopback allows with a "typed unsupported-policy error" (Networking, §2). PSEC supplies directional WFP rules; AppContainer capability fallback is not equivalent to that path. Same snapshot; documented fail-closed selection, not tested here. ^f6
- The SDK exposes "stopContainer" / "MxcLifecycle.StopContainer" / "container::stop_container" (Container Lifecycle, Public SDK API). Stop takes the opaque ContainerId and returns state Running → Provisioned (Lifecycle table). Stable 1.0.0 persistent operations exist for "IsolationSession and WSLc only" (policy, Container lifecycle operations). Same snapshot; calling application can request stop, but these pages do not specify an external independent monitor or every caller's OS authorization. ^f7
- README warns that audit "turns off all sandbox security for the workload being" analyzed (Audit mode; line wraps removed in this quotation). Policy 1.0.0 captureDenials mode allow "permits and records otherwise denied access" (Backend settings table). Same snapshot; policy discovery/recording is not an enforced adversarial test. ^f8
- The WSLc guide calls its proxy a "Cooperative model, not enforcement." Clients ignoring proxy variables "are **not** contained" (Network, proxy caveats). Same snapshot; the all-allow bridged proxy setup must not be represented as mandatory per-host network containment. ^f9

## Views

- Microsoft recommends proxy-only ProcessContainer egress when suitable and rejects configurations whose requested semantics cannot be preserved on the available OS tier (Networking §§1–2). These are design choices, without measured all-backend residual risk. ^v1

## Summary

MXC embeds in a trusted calling app and translates a versioned request into a backend-specific runtime boundary. Stable 1.0.0 exposes native process isolation, LXC, Seatbelt, IsolationSession and WSLc; the README additionally lists experimental backends, which are not automatically valid stable-contract choices. Filesystem and UI semantics vary, and unsupported controls should be rejected.

For Windows ProcessContainer, the documented stronger PSEC path owns WFP-filter lifetime and can scope direct egress or caller-provided proxy access. Downlevel AppContainer uses capabilities and refuses requests it cannot preserve. Numeric network rules do not provide durable DNS-name or encrypted-payload policy. WSLc's proxy route is cooperative rather than a hard filter, while the stable session backend cannot restrict networking. Thus identical-looking SDK usage does not imply identical protection.

The lifecycle API supplies opaque container handles and explicit stop/deprovision requests for supported persistent backends. This is concrete stop functionality in the integrating application's control. It does not itself identify a separate safety actor, prove descendants and delegated cloud tasks have stopped, or measure time to verified cessation. No publicly available repository security advisory was returned by the GitHub API on this date; an empty list is not proof that there are no vulnerabilities or private assessments.

## Key numbers

- Stable containment contract 1.0.0; inspected main commit recorded in Provenance.
- No measured detection, containment or verified-stop latency in these chapters.

## Methods and limits

Vendor documentation, with policy/backend/OS support as separate conditions. WSLc network excerpts were read; complete WSLc setup guide is not archived. The four archived pages are complete individual documents, not all of the repository. No source-code proof, deployed-product coverage test or benchmark rerun.
