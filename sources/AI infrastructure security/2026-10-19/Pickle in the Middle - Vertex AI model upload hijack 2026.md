---
type: source
kind: post
title: "Pickle in the Middle – Hijacking Vertex AI Model Uploads for Cross-Tenant RCE"
author: ["Hadad, Ori"]
issued: 2026-06-16
publisher: "Palo Alto Networks Unit 42"
link: "https://unit42.paloaltonetworks.com/hijacking-vertex-ai-model/"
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

# Pickle in the Middle – Hijacking Vertex AI Model Uploads for Cross-Tenant RCE

**Provenance.** Read the full original Unit 42 walkthrough and timeline (page updated July 8, 2026), and Google's [SDK v1.148.0 release](https://github.com/googleapis/python-aiplatform/releases/tag/v1.148.0). The article's additional-resource label links v1.148.1 as the fix, but its own body and Google's v1.148.0 release agree on the earlier version; the linked v1.148.1 is not used to date this fix.

**Who is behind it.** Ori Hadad is the discovering Unit 42 researcher at Palo Alto Networks, which markets its cloud-security products in the article. Google independently publishes the ownership-check code release. No independent customer-impact audit or funding disclosure appears.

## Facts

- The flaw combines "a predictable default bucket name" with "a missing ownership check" in Python SDK staging (Executive Summary). Original research public June 16, 2026; requires a not-already-owned predictable bucket, known project ID/region, default staging and later victim deployment. It is not arbitrary access to every existing model. ^f1
- One captured PoC shows replacement at "T+1,433 ms" and service-agent read at "T+2,460 ms" (Phase 4). Original demonstration sequence; these are relative to that upload, not statistical latency or guaranteed attack success. ^f2
- The report states "The OAuth token that was exfiltrated to the attacker’s webhook belongs to a service account" in Google's managed tenant project (Token Exfiltration, Post-Exploitation and Impact). Original controlled test, public June 16, 2026; no token is reproduced. ^f3
- For model retrieval, the explicit scope is "In our testing environment": researchers read other deployments' artifacts including "a complete TensorFlow model with trained weights." (same section, Cross-deployment model theft). Original observed cross-deployment weight access; the article does not establish that the other deployment belonged to an unrelated real customer. ^f4
- Initial reporting: "March 5, 2026: Vulnerability reported to Google Cloud via the Vulnerability Reward Program" (Disclosure Timeline). Original researcher chronology; acknowledgment is separately dated March 10. ^f5
- First fix: "March 31, 2026: Google deployed the first fix to production" (same timeline). Researcher account; the described change randomizes the default bucket suffix. ^f6
- Second fix: "April 15, 2026: Google deployed the second fix to production" (same timeline). Google's own v1.148.0 release, dated April 15, independently lists "Add bucket ownership verification to prevent bucket squatting in Model.upload()" (Bug Fixes). Original provider release corroborates the second change, not every customer's SDK upgrade. ^f7

## Views

- Unit 42 recommends upgrading to SDK 1.148.0 or later and using an explicit controlled staging bucket where relevant (Conclusion). This addresses the upload boundary; no measured adoption rate is supplied. ^v1

## Summary

The SDK selected a deterministic default staging bucket but failed to ensure that the uploading customer owned it. A separate attacker project could claim the expected bucket first. When the victim uploaded a model, an event-triggered replacement swapped serialized artifacts before Google's service agent read them. Deployment then deserialized the payload, exposing the serving identity.

The controlled test reached both service-account credentials and other model artifacts, including trained TensorFlow weights, inside the Google-managed tenant project. This is a meaningful demonstrated model-read endpoint. It remains distinct from theft of an unrelated production customer's model, and the initial bucket-squatting prerequisites restrict applicability.

Unit 42 dates reporting March 5, randomization March 31 and the ownership check April 15. Google's release notes corroborate v1.148.0 on April 15, while the research was published June 16. Client library availability and production-side change do not establish universal SDK adoption. No malicious in-wild exploitation is reported.

## Key numbers

- Tested SDK versions 1.139.0 and 1.140.0; full fix stated as 1.148.0 (Executive Summary).
- PoC replacement T+1,433 ms / read T+2,460 ms, one upload sequence (Phase 4).
- March 5 report; March 31 first fix; April 15 second fix; June 16 public.

## Methods and limits

Researcher-controlled attacker/victim projects, race demonstration and artifact read. Other deployments in a managed tenant project are not automatically evidence of unrelated customers. No actual-customer impact count or deployment-adoption measurement.

## Full-text availability

Unavailable: plain "All rights reserved" and no reuse licence. Page footer: "Copyright © 2026 Palo Alto Networks. All Rights Reserved".
