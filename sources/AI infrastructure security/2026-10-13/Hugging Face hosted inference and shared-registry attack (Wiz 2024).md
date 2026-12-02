---
type: source
kind: post
title: "Wiz Research finds architecture risks that may compromise AI-as-a-Service providers and consequently risk customer data; works with Hugging Face on mitigations"
author: ["Tamari, Shir","Tzadik, Sagi"]
issued: 2024-04-04
publisher: "Wiz"
link: "https://www.wiz.io/blog/wiz-and-hugging-face-address-risks-to-ai-infrastructure"
accessed: 2026-10-13
tier: 2
areas: ["AI infrastructure security"]
topics: ["Attacks on AI infrastructure and model weights","Routes to a rogue AI deployment","Model artifact signing and loading integrity"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Wiz Research finds architecture risks that may compromise AI-as-a-Service providers and consequently risk customer data; works with Hugging Face on mitigations

**Provenance.** Original researcher demonstration; delegated reader examined inference, EKS and shared-registry paths; writer reopened inference/EKS passages.

**Who is behind it.** Cloud-security vendor testing a provider with coordinated disclosure; promotional framing.

## Facts

- Hosted inference loaded a modified private GPT-2 model: "we got our reverse shell!" (Remote code execution via specially crafted Pickle file). As of April 4, 2024; original controlled test. ^f1
- The team could "obtain the role of a Node" through reachable EKS metadata (Amazon EKS privilege escalation). Same date; original demonstration, followed by Kubernetes-secret access; separate Spaces work tested shared-registry writes. ^f2

## Views

- Wiz recommends stronger isolation for untrusted models. No demonstrated frontier-weight theft or quantified residual risk. ^v1

## 2026-10-15 — codex-1 — gpt-6: cross-tenant and supply-chain endpoints

**Provenance.** Reread the complete original Wiz article through fetch-source, especially inference/EKS and Spaces registry sections; also read [Hugging Face's acknowledgment](https://huggingface.co/blog/hugging-face-wiz-security-blog). This adds endpoint precision to the existing note, not another incident.

- In the distinct Spaces build-stage path, researchers could "pull and push (thus overwrite) all the images" in an insufficiently scoped internal registry (Network isolation issue – write access to centralized container registry). Original controlled research, disclosed April 4, 2024. This demonstrates registry authority; the article does not demonstrate a poisoned image being executed by a different customer. ^c1-20261015-f3
- The introductory model-access claim is "could gain cross-tenant access to other customers' models" (opening). The walkthrough concretely shows researcher-controlled model execution, node-role acquisition and Kubernetes-secret access. Original researcher report, same date; no named frontier checkpoint, measured export or recovered-weight utility test is supplied. ^c1-20261015-f4

**Corroboration.** Hugging Face independently acknowledges the reported sandbox shortcomings and says it had "resolved all issues related to the exploit" (opening, April 4, 2024). It also announced adoption of the reporting vendor's tools: this is affected-provider corroboration with a commercial partnership, rather than an independent audit. ^c1-20261015-f5

**Library assessment.** The inference path and registry path are different chains. Code running in a customer-supplied model is not itself an isolation failure; crossing into platform credentials or other tenants is. Registry write authority can become a supply-chain route, but downstream execution and access to a victim's weights remain further endpoints to verify.

## 2026-10-19 — codex-2 — gpt-6: isolation boundaries and dates

**Provenance.** Reread the entire original article via fetch-source for the tenant-isolation item. Paired it with the complete new provider note [[Hugging Face response to Wiz isolation research - April 2024]]. Existing topics retained; tier raised to 2 for the direct relevance of this early platform demonstration.

### Facts

- Wiz states that its starting environment was "a Pod in a Kubernetes cluster hosted on Amazon EKS" (Amazon EKS privilege escalation via IMDS). Original researcher account, public April 4, 2024. The concrete inference escalation shown is IMDS access and EKS node-role authority; it should not be relabeled as a demonstrated NVIDIA Toolkit CVE. ^c2-20261019-f1
- The registry path was observed "in the build process" (Researching Hugging Face Spaces / Remote Code Execution via a specially crafted Dockerfile), after runtime exploration was described as restrictive. Original researcher account as of April 4, 2024; execution in a user-supplied Dockerfile is intended functionality, while shared registry authority crosses the boundary. ^c2-20261019-f2
- Wiz says Hugging Face "is also currently going through its annual penetration test" (Takeaways). Original statement at publication April 4, 2024, rather than evidence of a completed retest or the exact date vulnerabilities were closed. ^c2-20261019-f3

### Summary

The original research contains two chains. A modified GPT-2 pickle model executed inside shared inference; reachable EC2 metadata supplied a node identity, and EKS access exposed pod-associated secrets usable for lateral movement. The second chain ran during Spaces image building and reached an internal container registry whose authorization was not scoped to the builder's images. Wiz demonstrated pull/push authority over its available images. The text's broader cross-tenant model-access claim is not accompanied by a named victim checkpoint export or demonstrated execution of an overwritten image by another tenant.

This was coordinated research, published April 4, 2024. Neither the initial report date nor an exact fix-deployment date appears in the researcher article. The provider's same-day statement claims all exploit-related issues were resolved by then; it does not supply an investigation establishing no malicious exploitation. The later May 31 Spaces-secrets disclosure is a separate event with an undisclosed root cause.

### Methods and limits

Researcher-controlled model/application, shell and cloud-control-plane exploration. No frontier-weight recovery, broad sample of configurations, patch regression measurements or observed criminal campaign. Specific demonstrated endpoints are narrower than the introduction's possible platform-wide consequences.
