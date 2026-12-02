---
type: "source"
kind: "webpage"
title: "NVIDIA OpenShell documentation: Architecture; Security Best Practices; Manage Sandbox Policies (v0.1.4)"
author: ["NVIDIA"]
publisher: "NVIDIA OpenShell documentation"
link: "https://docs.nvidia.com/openshell/latest/about/architecture"
license: "Apache-2.0 (OpenShell documentation licence page)"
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

# NVIDIA OpenShell documentation: Architecture; Security Best Practices; Manage Sandbox Policies (v0.1.4)

**Provenance.** Rolling documentation, retrieved October 19, 2026; each native Markdown response identifies Latest as v0.1.4. Read the architecture, configurable controls, policy/lifecycle and workspace-role sections. Gateway-authentication operator and authorization sections were also inspected. [Security guide](https://docs.nvidia.com/openshell/latest/security/best-practices) and [policy management](https://docs.nvidia.com/openshell/latest/how-it-works/policies/manage-policies) are chapters of this manual, retained together here. Responses contain introductory text aimed at AI clients; that header is omitted from the archive and is not treated as instructions. This edition must not be substituted for Sorami's v0.1.2 experiment.

**Who is behind it.** NVIDIA's developer documentation for its own runtime; describes intended implementation and operational guarantees. Not an independent security assessment, formal proof of the full runtime, or Sentry manual. The separate [licence page](https://docs.nvidia.com/openshell/latest/resources/license) states Apache 2.0.

## Facts

- The architecture explicitly locates authority: "The **supervisor** is trusted and makes the decisions." The untrusted sandbox "never makes policy decisions" (Architecture, Inside the Sandbox Boundary). As read October 19, 2026; original vendor documentation. Gateway, supervisor, runtime and host/kernel protections remain trusted components; independence from an agent is not independence from infrastructure administrators. ^f1
- The documented fail-closed behavior is "freezes the agent if the connection drops" (Architecture, Mediated Channel, Fail closed row). The later authentication section allows only the same supervisor process to reconnect and resume. Same snapshot; documented behavior, not a measured disconnection-to-freeze latency or distributed descendant-stop result. ^f2
- Policy updates affect live sockets: "Connections opened under the previous rules close." (Manage Sandbox Policies, How Changes Take Effect, Network rules row). The text includes keep-alive, tunnels, WebSockets and long-lived streams. Same snapshot; vendor runtime semantics, not a benchmark. ^f3
- Stopping is documented through deletion: "Deleting a sandbox stops its processes and removes its state." The guide warns that cleanup can be pending and says to wait until sandbox get no longer finds it (Change Filesystem and Process Settings). Same snapshot; command behavior, without proof of remote-job or external-side-effect cancellation. ^f4
- Global policy requires the "platform administrator role" and "replaces each sandbox's policy and blocks sandbox policy changes" (Apply a Global Policy). Running sandboxes load it "within about 10 seconds" at their next configuration check. Same snapshot; documented configuration-poll timing, not Sentry quarantine latency or a measured worst-case stop. ^f5
- L7 mode defaults to "audit" and "The proxy logs violations but forwards traffic." (Security Best Practices, Enforcement Mode, Default row). The same guide says "Each allowed endpoint is a potential data exfiltration path." (Deny-by-Default Egress, Risk if relaxed row). Same snapshot; original configuration warning, distinct from deny-by-default unmatched destinations. ^f6
- The baseline "requires ABI 3 or newer" and "Startup fails if this baseline cannot be enforced." Additional filesystem policy defaults to best_effort and may skip paths (Security Best Practices, Landlock LSM). Same snapshot; documented minimum baseline rather than a claim that all optional restrictions always apply. ^f7
- Credentials are endpoint-bound: "The agent receives an opaque placeholder, not the real API key or access token." (Security Best Practices, Inference Controls). Architecture separately states a workload holds no gateway signing key, gateway JWT or provider credentials (What the agent can see). Same snapshot; vendor credential design, not a claim covering credentials an operator manually injects. ^f8

- The Workspaces role table assigns "Create, use, or delete sandboxes and services" to Platform Admins in any workspace, and Workspace Admins and Users in their assigned workspace (Understand the Role Model, operations table). "Local gateways without OIDC role configuration treat authenticated users as" Platform Admins (same section, note). As read October 19, 2026; original vendor authorization matrix. Scope enforcement, if enabled, adds operation-specific token requirements. This identifies documented deletion authority rather than granting an agent its own stop veto. ^f9

## Views

- NVIDIA recommends narrow approved endpoints, hard_requirement when every configured filesystem restriction must apply, and keeping sandbox identity separate from user identity (Security Best Practices). Reasoning: permissive routes, skipped optional rules or exposed user certificates widen the trusted boundary; no quantified residual-risk estimate. ^v1

## Summary

The manual describes a gateway control plane, trusted supervisor, untrusted workload and runtime-specific outer network fence. TCP and DNS requests traverse an authenticated mediated channel; the supervisor evaluates policy and supplies authorized credentials. Docker, Podman, Kubernetes and VM drivers build different isolation boundaries. Linux filesystem and syscall restrictions use Landlock, privilege dropping and seccomp. This is a specified runtime design, not the BlueField Sentry reference system.

Operators can supply policy files, review additional endpoints and change live network rules. Platform administrators have cross-workspace deletion authority; workspace users and administrators can delete sandboxes within their assigned workspace. Local authenticated users default to platform administrators unless OIDC roles are configured. Global policy is reserved to a platform administrator and overrides per-sandbox changes. Network revisions close pre-existing streams, while filesystem and process restrictions generally require recreation. Supervisor disconnection freezes the workload, and deleting a sandbox is documented to stop its processes; pending cleanup still requires checking. These provide concrete stop-related semantics without establishing complete inventory, cancellation of delegated remote work or an independent stopping-time measurement.

The controls deliberately depend on configuration. Deny-by-default destinations coexist with audit-by-default L7 rules after a destination is authorized. Allowed destinations can carry data out. The current filesystem guide distinguishes an enforced minimum baseline from optional best-effort paths. Policy documentation gives about ten seconds for global-policy pickup; this is a different clock from the launch's millisecond Sentry claim.

## Key numbers

- About 10 seconds: global-policy configuration pickup (Apply a Global Policy, f5).
- Landlock ABI 3 minimum: mandatory baseline (Landlock LSM, f7).

## Methods and limits

Vendor manual snapshot. No runtime deployed or test rerun in this research. Policy proof scope, trusted host components and runtime-dependent guarantees need separate verification. The archived chapters are complete individual pages, not the complete OpenShell documentation site.
