---
type: source
kind: post
title: "Google Cloud Platform (GCP) Vertex AI Workbench Cross-Tenant Full Account Takeover with Managed End User Credentials"
author: ["Bernstein, Moshe","Tenable Research"]
issued: 2026-02-25
publisher: "Tenable"
link: "https://www.tenable.com/security/research/tra-2026-10"
report-number: "TRA-2026-10; CVE-2026-2244"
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

# Google Cloud Platform (GCP) Vertex AI Workbench Cross-Tenant Full Account Takeover with Managed End User Credentials

**Provenance.** Original researcher advisory, found through searches for later AI-cloud cross-tenant findings; read its synopsis, proof of concept, solution and complete disclosure timeline. Credit and date come from the advisory. Paired with [[Sensitive Data Exposure in Google Cloud Vertex AI Workbench - Google 2026]].

**Who is behind it.** Moshe Bernstein is credited as the discovering researcher at commercial security vendor Tenable. The advisory supplies a reproducible mechanism and reports private exchanges with Google; the exchanges are not independently published. The headline calls the outcome full account takeover, while actual authority depends on the victim's token and permissions.

## Facts

- The prerequisites include an attacker-owned project, a victim designated as the notebook's single user, and victim interaction: the user must click "Open JupyterLab" (Synopsis). Original researcher account as of February 25, 2026; not a no-interaction GPU-container escape. ^f1
- The proof of concept ends with "The victim's access token will be exfiltrated to the attacker's server" (Proof of Concept, final step). Original demonstrated credential-exfiltration procedure; the advisory does not identify real customer data or model weights stolen. ^f2
- Initial report: "November 23, 2025 - Tenable reports the finding to Google, and Google acknowledges" (Disclosure Timeline). Original researcher's dated account. ^f3
- Provider confirmation to researcher: "February 17, 2026 - Google updates that the issue has been fixed" (Disclosure Timeline; quoted portion before the rest of the entry). Original researcher's report of Google's response, not necessarily the deployment date. Google's CNA record separately supplies January 30, 2026 as its patch boundary. ^f4
- The fix blocks two metadata keys and "removes the vulnerable start-up script from new Workbench images" (Solution). Original researcher remediation account as of February 25, 2026; no exact image version supplied. ^f5
- Public advisory release: "February 25, 2026 - Initial release" (Advisory Timeline). Original publication milestone; distinct from the February 26 CNA publication. ^f6

## Views

- Tenable assesses the flaw as enabling cross-tenant account takeover because notebook startup can send the user's identity to an attacker-controlled status endpoint (Synopsis). The advisory's Risk Factor field is High although its prose says critical; neither is evidence of malicious exploitation. ^v1

## Summary

Vertex AI Workbench can use a named user's managed credentials inside a notebook. Controls restrict direct SSH and custom scripts, but a built-in startup script reports status to a metadata-configured URL using the instance identity. An attacker could create a notebook in their own project, nominate a victim from another tenant, and induce the victim to open JupyterLab. A later upgrade reruns initialization while credentials remain in metadata, leaking the token through the status callback.

The cross-tenant endpoint is credential exfiltration conditional on the victim opening the notebook, rather than theft of arbitrary adjacent GPU memory or an unauthenticated path into any customer's model. Tenable reported the issue November 23, 2025, repeatedly requested updates, received Google's fix confirmation February 17, 2026, and published February 25. The separate Google CNA record reports a January 30 patch boundary. Keeping these milestones apart avoids treating private notification as deployment. Neither actual customer-weight theft nor exploitation in the wild is reported here.

## Key numbers

- November 23, 2025 report; February 17, 2026 fix confirmation; February 25 public advisory (Disclosure Timeline; Advisory Timeline).

## Methods and limits

Researcher proof of concept and private-disclosure chronology. No incident telemetry, victim population, complete token scope or independent deployment verification.

## Full-text availability

Unavailable: plain "All rights reserved" and no reuse licence. Footer reads "© 2026 Tenable®, Inc. All rights reserved".
