---
type: "source"
kind: "report"
title: "Final Notice: Royal Bank of Scotland Plc, National Westminster Bank Plc, Ulster Bank Ltd"
author: ["Financial Conduct Authority"]
issued: "2014-11-19"
publisher: "Financial Conduct Authority"
link: "https://www.fca.org.uk/publication/final-notices/rbs-natwest-ulster-final-notice.pdf"
accessed: "2026-10-20"
tier: 2
areas: ["Cyber and infrastructure resilience","AI infrastructure security"]
topics: ["Payment and settlement infrastructure outages and recovery", "Application recovery testing and backup integrity"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Final Notice: Royal Bank of Scotland Plc, National Westminster Bank Plc, Ulster Bank Ltd

**Provenance.** Imported from the October 20 Escher dot draft. Checked the FCA's final notice, dated 2014-11-19, particularly §§4.6–4.8, 4.15, 4.24–4.25 and 4.42. This is the regulator's original settled findings concerning the June 2012 incident, informed by a Skilled Person assessment; underlying workpapers were not read.

**Who is behind it.** The FCA is the financial regulator making formal enforcement findings. Its notice establishes a documented regulatory account, not an independently replicated recovery experiment or proof of later remediation.

## Facts

- The deployed patched upgrade was incompatible with rollback to the prior version: "They had not tested the consequences of backing out Version 2A to Version 1" (§4.8, p. 8). Tests also lacked representative queue volumes/types (§4.24(3), p. 13). As of June 2012, established in the 2014 notice; original regulatory finding. ^f1

- Digital Banking "remained technically available" despite intermittent login outages and incorrect balances (§4.15(2), p. 9). Its Ulster Bank NI endpoint was "9 July 2012", with the system "not fully functional for 20 days" in that same row. As of the June–July 2012 incident; original regulatory account, specific to Digital Banking rather than all services. ^f2

- The 2010 internal audit's workpapers could not fully test controls because underlying documentation was missing; its final report did not disclose that testing lacked a "complete audit trail" (§4.42, p. 15). As of the 2010 audit, established in the 2014 notice; original regulatory review of audit evidence. ^f3

## Views

- The FCA judges Technology Services' incident response satisfactory despite its responsibility for the preceding control failures (§4.25, p. 13). The favorable response assessment and adverse prevention/audit findings should be retained together. ^v1

## Summary

The notice gives a concrete version-fidelity failure: staff tested rollback of the unpatched upgrade while the deployed version included a patch, and the representative workload was missing from the test environment. The resulting batch disruption affected customer-visible correctness as well as access. Technical availability of Digital Banking did not imply customers could log in, transact or see accurate balances; the Ulster Bank NI service was not fully functional for twenty days (§4.15(2)). A separate historical internal audit illustrates why a completed audit report does not establish that underlying controls were fully tested: workpapers recorded absent rollback/change documentation, but the final report did not surface this limitation. The FCA still judged the technical response satisfactory. This is a historical software-change incident, rather than an adversarial cyberattack; its contribution is the documented relationship among test fidelity, service correctness and audit evidence. The notice distinguishes the banks and individual channels, with different restoration dates for ATMs, Digital Banking and other functions. A single outage duration would conceal these differences. It also separates the operational response from the quality of earlier governance and assurance, allowing competent recovery efforts to coexist with serious findings about prevention and the evidential basis of internal audit.

## Key numbers

- Twenty days without full Digital Banking functionality for Ulster Bank NI, through July 9, 2012 (§4.15(2)); other services and banks have different endpoints.

## Methods and limits

Regulatory account rather than access to original logs, internal workpapers or the Skilled Person report. Later resilience and retests were not verified. Service-specific dates must not be generalized into one bank-wide outage duration.
