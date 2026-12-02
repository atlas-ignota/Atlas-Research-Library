---
type: "source"
kind: "legislation"
title: "Internet Information Service Algorithmic Recommendation Management Provisions (互联网信息服务算法推荐管理规定)"
author: ["Cyberspace Administration of China", "Ministry of Industry and Information Technology, China", "Ministry of Public Security, China", "State Administration for Market Regulation, China"]
issued: "2021-12-31"
publisher: "Cyberspace Administration of China"
link: "https://www.cac.gov.cn/2022-01/04/c_1642894606364259.htm"
accessed: "2026-10-19"
tier: 2
areas: ["AI security and control"]
topics: ["AI shutdown capability duties and verification"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: "page"
retracted: false
report-number: "Joint Order No. 9 of 2021; effective 2022-03-01"
status: "unreviewed"
standing: "noncanonical"
---

# Internet Information Service Algorithmic Recommendation Management Provisions (互联网信息服务算法推荐管理规定)

**Provenance.** Delegated reader fetched and read the official original Chinese text, especially Articles 2, 7–8, 17, 31 and 35. Joint Order No. 9 dated December 31, 2021, posted January 4, 2022, effective March 1, 2022. English title/glosses below are own translations. Found while distinguishing stopping a service to a user from shutting down an entire model.

**Who is behind it.** Four Chinese national regulatory agencies; official text establishes duties and remedies, not their technical success. This is an internet-information recommendation regime with broad algorithm types; it is not solely a frontier-AI law.

## Facts

- **Choice is disjunctive.** Article 17: "算法推荐服务提供者应当向用户提供不针对其个人特征的选项，或者向用户提供便捷的关闭算法推荐服务的选项。" Own translation: providers must offer an option not targeting the user's personal characteristics, **or** a convenient option to switch off recommendation services. As issued December 31, 2021, in force March 1, 2022, read October 19, 2026; original rule. Do not turn the or into a duty to offer both options. ^f1
- **Immediate user-level cessation.** Next sentence: "用户选择关闭算法推荐服务的，算法推荐服务提供者应当立即停止提供相关服务。" Own translation: when a user selects switch-off, the provider must immediately stop providing the relevant service. Same dates; original provider duty. The stopped unit is the user's recommendation service, not every model/platform instance. ^f2
- Article 2 covers domestic internet-information services using recommendation algorithms including generation/synthesis, personalized pushing, ranking/selection, search/filtering and scheduling/decision types. Articles 7–8 require "定期审核、评估、验证" (own translation: regular review, evaluation and verification), and governance/technical measures for safety assessment, monitoring/emergency response and regular review/evaluation/verification. Same dates; original rule. These general duties do not themselves specify an Article-17 stop-completion test. ^f3
- Article 31 expressly includes Article 17 violations: other applicable laws govern; otherwise warning, public criticism and correction deadline, with refusal/serious violations permitting suspension of information updating and "一万元以上十万元以下罚款" (own translation: RMB 10,000–100,000 fine). Same dates; original enforcement provision. ^f4

## Views

No technical effectiveness assessment. Library reading: a user opt-out, a provider's unlawful-content stop and a public-order model shutdown operate on different scopes and should not be counted as equivalent kill switches. ^v1

## Summary

Article 17 is a concrete service-switch rule, but a narrow one. It requires an option that does not target personal characteristics or a convenient way to switch off algorithmic recommendation. If the user chooses switch-off, the provider must immediately cease the relevant service. This protects a particular user's service choice; it is not a command to stop all inference or revoke every copy of an AI model.

The rule sits in a broader governance regime covering different recommendation techniques, including generation/synthesis. Providers have system-review, safety-management, monitoring and emergency-response responsibilities. Article 31 attaches enforcement consequences to Article 17 violations, including correction measures and, under specified conditions, service-update suspension and a fine. These are relevant practical obligations but do not amount to an independently certified end-to-end shutdown capability.

The provision was effective in March 2022 and precedes the generative-AI interim measures. Its trigger is a user's switch-off choice, not dangerous autonomous behaviour or a regulator's emergency finding. A future general shutdown-capability proposal would need to specify its own controlled object and endpoint rather than treating this narrower opt-out as an existing universal mechanism.

## Key numbers

- Order December 31, 2021; publication January 4, 2022; effective March 1, 2022 (preamble/Article 35).
- RMB 10,000–100,000 conditional fine (Article 31, f4).

## Methods and limits

Original rule read, own translations. No actual provider implementation, maximum latency measurement or model-copy reach verified. The provider-option clause is disjunctive and must remain so in downstream summaries.
