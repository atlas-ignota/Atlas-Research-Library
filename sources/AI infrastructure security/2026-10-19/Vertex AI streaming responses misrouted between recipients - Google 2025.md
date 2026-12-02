---
type: source
kind: webpage
title: "Google Cloud security bulletin GCP-2025-059"
author: ["Google Cloud"]
issued: 2025-10-21
publisher: "Google Cloud"
link: "https://docs.cloud.google.com/support/bulletins?hl=en#GCP-2025-059"
report-number: "GCP-2025-059; CVE-2025-11915"
license: "CC BY 4.0 (page content); Apache 2.0 (code samples)"
accessed: 2026-10-19
tier: 1
areas: ["AI infrastructure security"]
topics: ["GPU container and managed-AI isolation failures"]
found-by: "codex-2"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Google Cloud security bulletin GCP-2025-059

**Provenance.** Read the full English GCP-2025-059 entry in Google's support security-bulletin collection, including each model/fix row. This preserves the original Vertex AI wording; a product-specific route now redirects to renamed Gemini Enterprise Agent Platform documentation. Publication October 21 and update October 22, 2025 come from this entry.

**Who is behind it.** Affected cloud provider Google reporting its own discovery, scope and remediation. This is primary evidence of actual unintended response delivery, but the limited-impact characterization and lack of customer counts have not been independently audited.

## Facts

- Discovery: "On September 23, 2025, we discovered a technical issue" in the Vertex AI API that resulted in a limited amount of responses being misrouted between recipients for certain third-party streaming models (Description). Original provider account published October 21, 2025; this describes actual misrouting, not only a possible researcher attack. ^f1
- Some internal proxies mishandled requests with an "Expect: 100-continue header", causing response-connection desynchronization (Description). A response for one request was delivered to a later request. Original provider root-cause statement, as of October 21, 2025. ^f2
- Claude partner models: "fixed as of September 26, 2025, at" "12:45 AM PDT." (What should I do?, Anthropic Partner Model-as-a-Service row). Original provider fix milestone; row and time association checked. ^f3
- Open Model-as-a-Service models: "fixed as of September 28, 2025, at" "2:43 AM PDT." (same section, All Open Model-as-a-Service row). Original separate provider fix milestone. ^f4
- Mistral/AI21 partner models: "fixed as of September 28, 2025, at" "11:00 AM PDT." (same section, Mistral and AI21 row). Original separate provider fix milestone. ^f5
- Specified streaming methods on self-deployed models using public endpoints: "fixed as of September 28, 2025, at" "7:10 PM PDT." (same section, Self-deployed row). Original final listed surface-fix milestone. ^f6
- "Google models, e.g. Gemini, were not impacted." (Description). Dedicated endpoints, the default on Model Garden, and private endpoints were also excluded (end of What should I do?). Original provider scope statement as of October 21, 2025. ^f7
- Google says it added "testing, monitoring, and alerting" and no customer action was needed to prevent recurrence (What should I do?). Original provider remediation assertion; no detection-performance results supplied. ^f8

## Views

- Google grades the issue Medium (Severity). This is vendor severity, not evidence the response contents were harmless or that no sensitive information crossed recipients. ^v1

## Summary

Google's bulletin documents actual cross-recipient streaming-response delivery in Vertex AI. Internal proxy handling of an HTTP expectation header could desynchronize a connection so one request's output was delivered as a later request's response. The provider discovered the issue September 23, 2025. It lists separate fixes for Claude early September 26, open MaaS models early September 28, Mistral/AI21 later that morning, and affected public self-deployed endpoints that evening.

This is useful evidence beyond deliberate container escapes: customers can receive the wrong output because of shared serving-path state even without an identified attacker. The bulletin does not establish malicious exploitation, publish the number of responses or customers affected, or report model-weight access. Google models and dedicated/private endpoints were excluded. The notice appeared October 21, with a CVE link added October 22, after the stated remediation window. Publication, detection and model-specific completion dates should not be merged.

## Key numbers

- Discovery September 23, 2025.
- Fixes September 26 00:45 PDT; September 28 02:43, 11:00 and 19:10 PDT, for the distinct model/surface categories above.
- Published October 21; updated October 22, 2025 (entry header).

## Methods and limits

Provider discovery and patch chronology, with row/time associations checked against the source. Unquantified limited amount of misrouted responses; no affected-customer list, malicious-use evidence or independent assurance test.
