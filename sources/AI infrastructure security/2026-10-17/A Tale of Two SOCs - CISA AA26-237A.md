---
type: source
kind: report
title: "A Tale of Two SOCs: Insights From Two Red Team Assessments"
author: ["Cybersecurity and Infrastructure Security Agency"]
issued: 2026-08-25
publisher: "Cybersecurity and Infrastructure Security Agency"
link: "https://www.cisa.gov/news-events/cybersecurity-advisories/aa26-237a"
report-number: "AA26-237A"
accessed: 2026-10-17
license: "U.S. federal government publication; TLP:CLEAR"
tier: 1
areas: ["AI infrastructure security"]
topics: ["Cybersecurity control effectiveness and insurance evidence"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# A Tale of Two SOCs: Insights From Two Red Team Assessments

**Provenance.** Newer primary CISA advisory found by searching forward from the assigned assessment series. Read official HTML through its response descriptions, Table 1 and lessons. Full text: A Tale of Two SOCs - CISA AA26-237A - Full text.

**Who is behind it.** CISA's red team assessed two unnamed organizations simultaneously: Government Services and Facilities (A), and Water and Wastewater Systems (B). Publication was coordinated with them. A useful contrast from the same assessor, but not randomized or matched organizations, and CISA's judgments are not an independent audit.

## Facts

- CISA used "similar tradecraft" in two simultaneous assessments (Introduction). Both ultimately had domain and cloud compromise, but B's later activity followed a deliberately supplied foothold. Neither total exercise duration nor the exact dates of execution are stated in the read account. Original evidence, published August 2026. ^f1
- At A, medium/low-severity red-team EDR alerts were obscured by "Thousands of false positive alerts"; a real SCCM alert was ultimately marked a false positive after staff could not establish ownership/function (Organization A's Response). Red team access to SOC email, Teams and workstations supplied direct visibility of these failures. Original observations; not a measured product false-positive rate. ^f2
- At B, three phishing executions generated the alert "An executable file loaded an unexpected DLL file." Staff manually isolated the three hosts "within 10, 2, and 20 minutes", terminating C2 (Organization B, Initial Access). Before one isolation, the red team still enumerated AD. These are observed host-containment intervals for three attempts, not a distribution over all capable attacks. Original assessment. ^f3
- B's defenders "removed their initial foothold", after which trusted agents executed a supplied payload on a standard-user host under an "assume breach model" (same section). Subsequent full domain compromise is conditional on that new access; it is not evidence that the three isolated footholds secretly survived. Original exercise design. ^f4
- At B's OT bastion, outbound controls prevented C2 callback and a payload alert led to host quarantine (Operational Technology Network; Table 1). This demonstrates blocked egress plus human action, not completed OT-device compromise. The intended objective was to demonstrate possible OT access without actually accessing OT systems (Overview). Original assessment. ^f5
- Microsoft's alert led B to block the compromised cloud account, yet the red team "compromised a different account" and accessed Entra through Seamless SSO (Table 1). It then used excessive application permissions/client secrets to retrieve email. Both organizations "lacked processes for revoking compromised access/refresh tokens" (Lessons Learned). Account blocking did not certify cloud-wide eviction. Original assessment. ^f6
- B's response to the three hosts included analysis and reimaging before return to service (Table 1). The advisory contrasts these executed actions with recommended tightening of cloud permissions, credential hygiene and procedures, for which no post-remediation test is published. Original response record. ^f7

## Views

- CISA attributes the contrast partly to alert tuning, a baseline that made anomalies visible, communication and staff authority. At A, silos and unclear escalation authority delayed action; B's staff could triage, investigate and coordinate remediation (Lessons Learned). This is a plausible assessor explanation, not causal identification of each control's effect. ^v1
- CISA recommends conditional access for workload identities and processes to detect, remediate and revoke compromised tokens (Key Actions; cloud lessons). These recommendations address persistence beyond host and account containment; the advisory does not measure the resulting revocation coverage or timing. ^v2

## Summary

This assessment provides a valuable successful-response comparison to the earlier CISA accounts. Both organizations had exploitable identity and application permissions, yet their reaction to similar initial activity differed sharply. A accumulated alerts without understanding or escalating them. B manually isolated all three detected phishing footholds within minutes and removed that entry route.

CISA continued B's exercise through an explicitly supplied standard-user foothold. From there, excessive permissions and credential exposure permitted domain compromise and cloud access. B again blocked activity at its OT boundary and during an initial cloud login, but the team switched accounts and authentication methods to reach cloud data.

For interpreting monitoring evidence, the key distinction is between detecting and containing an individual attempt, defeating the initial campaign path, and preventing every later attack under a changed assumed-breach condition. The comparison supports study of alert noise, organizational authority and cloud response gaps. It does not give a production-wide detection percentage, an all-techniques denominator or a verified complete-eviction latency. Reimaging and account blocking are documented victim actions; additional policy and token changes remain recommendations.

## Key numbers

- Two simultaneous assessments in different sectors (Overview).
- Three initial B footholds manually isolated in 10, 2 and 20 minutes (Initial Access).
- A's thousands of false-positive alerts are an unnormalized case observation, not a false-positive percentage (A's Response).

## Methods and limits

Selected organizations and similar rather than identical tradecraft. B's initial access was successfully removed, then supplied anew for later testing. Publication in 2026 does not establish the exercise year. No total-duration or per-technique execution/alert/investigation/containment matrix. No completed OT-device intrusion or validation that cloud access tokens were fully revoked.
