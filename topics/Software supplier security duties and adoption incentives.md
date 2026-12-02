---
type: topic
title: "Software supplier security duties and adoption incentives"
areas: ["Cyber and infrastructure resilience","AI security and control","AI infrastructure security"]
updated: 2026-10-20
written-by: "gpt-6 (Codex)"
organized-by: "codex-1"
status: unreviewed
standing: noncanonical
---

# Software supplier security duties and adoption incentives

**Scope.** Software supplier security incentives, lifecycle duties, voluntary pledges, liability proposals, procurement transparency, product-default changes and measured disclosure/patching coverage. Consumer IoT and package-ecosystem studies are bounded comparators for infrastructure software. [[Bulk-power equipment security and supply-chain mandates]] covers utility-specific procurement; [[ICS vulnerability disclosure to deployed fix]] covers protection delivered at industrial installations. Detailed evidence is in [[Package-registry compromise, removal and residual propagation]].

**Read this first.** This organizes the library’s source-note readings and preserves their edition, attribution and verification limits. Original publications and experiments were not independently rechecked in this organizer pass.

## Overview

- **CISA’s enterprise-software pledge is voluntary and not legally binding, with a stated product scope.** [Cybersecurity and Infrastructure Security Agency undated f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/CISA%20Secure%20by%20Design%20Pledge.md)
- **CISA expressly does not enforce or verify pledge adherence; a progress-report index is not audited compliance.** [Cybersecurity and Infrastructure Security Agency undated f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/CISA%20Secure%20by%20Design%20Progress%20Reports%20-%20index.md)
- **The Cyber Resilience Act specifies secure-default and vulnerability-handling requirements; applicability and implementation timing remain source-specific.** [European Parliament 2024 f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/Cyber%20Resilience%20Act%20-%20Regulation%20EU%202024-2847.md)
- **Fortinet describes default updating for eligible devices and customer opt-out; it attributes measurement/reporting influence to the pledge rather than claiming the pledge initiated the feature.** [Windsor 2024 f1, v1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/Fortinet%20Secure%20by%20Design%20progress%20-%20December%202024.md)
- **OPSS’s 75% noncompliance statement applies to the unstated in-scope subset of 82 assessed items, rather than all products or the market.** [Office for Product Safety & Standards 2025 f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/OPSS%202024-2025%20-%20Noncompliance%20Findings%20Before%20Repair%20Verification.md)

## Facts

### Voluntary pledges, legal duties and applicability

- Commission services' September 2026 CRA FAQ distinguishes awareness-triggered reporting from a duty to monitor particular channels, treats exploitable legacy products as reportable, and separates upstream/downstream manufacturer duties. Steward reporting starts December 11, 2027. This is non-authoritative implementation interpretation, without a compliance-outcome measure. [European Commission services 2026 f2–f6, v1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-18/CRA%20implementation%20FAQs%20-%20Commission%20version%201.4.md)

- NCSC-FI's August 2026 preparation checklist includes end-of-life products, responsible staff, triage and user communications. Its forecast API timing and two-representative description are superseded or qualified by ENISA's October FAQ, so they do not establish the reporting platform's current capacity. [NCSC-FI 2026 f1–f3, v1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-18/CRA%20reporting%20preparation%20checklist%20-%20NCSC%20Finland%20August%202026.md)
- **Morgner (2019).** Retained 1,466/1,620 German crowdworker responses: "excluded 154" (§§IV, VI-D). [Morgner 2019 f1](../sources/AI%20security%20and%20control/2026-10-15/Security%20Update%20Labels%20-%20Stated%20Demand%20Is%20Not%20Delivered%20Patching.md)
- **Cybersecurity and Infrastructure Security Agency (undated).** The pledge is "voluntary and not legally binding" (Overview). It covers enterprise software, on-premises/cloud/SaaS; physical/IoT and consumer products are outside scope. As of 2026-10-15; original. [Cybersecurity and Infrastructure Security Agency undated f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/CISA%20Secure%20by%20Design%20Pledge.md)
- **Cybersecurity and Infrastructure Security Agency (undated).** The disclaimer says "CISA does not enforce nor verify adherence to the pledge" (introductory disclaimer). As of 2026-10-15; original agency statement. [Cybersecurity and Infrastructure Security Agency undated f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/CISA%20Secure%20by%20Design%20Progress%20Reports%20-%20index.md)
- **European Commission (2026).** The communication says the annex "will be formally adopted" later when language versions are ready, and only then will apply (covering communication, p. 1). The annex calls the guidance "not binding" (paragraph 8, printed p. 5). As of 2026-10-15; original status language; no subsequent formal adoption identified in this search. [European Commission 2026 f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/CRA%20Commission%20guidance%20-%20July%202026%20published%20draft.md)
- **European Commission (2025).** Article 3 permits delayed onward dissemination where risks outweigh benefits, handling restrictions cannot mitigate them and specified grounds apply; one is mitigation expected within "72 hours" (p. 3). Other grounds concern exploit-enabling detail, sufficient partial sharing and ongoing coordinated disclosure. As of 2026-10-15; original. [European Commission 2025 f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/CRA%20notification%20dissemination%20safeguards%20-%20Delegated%20Regulation%20EU%202026-881.md)
- **European Commission (2025).** Classification depends on "core functionality" (recital 3, p. 1); the whole product must meet an important/critical category, rather than merely contain a listed component. Article 2 points to Annexes I/II (p. 3). As of 2026-10-15; original. [European Commission 2025 f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/CRA%20technical%20product%20categories%20-%20Implementing%20Regulation%20EU%202025-2392.md)
- **European Parliament (2024).** Risk-based essential requirements include "secure by default configuration" and absence of known exploitable vulnerabilities (Annex I.I(2)(a–b), p. 61), patchability, qualified default automatic updates, access controls, integrity protection and reduced attack surface. As of 2026-10-15; original. [European Parliament 2024 f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/Cyber%20Resilience%20Act%20-%20Regulation%20EU%202024-2847.md)

- The March 2026 White House strategy promises streamlined cyber regulation and addressing liability. Its six pillars omit the 2023 proposed insecure-software liability legislation, without establishing repeal of existing remedies. [The White House 2026 f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/President%20Trumps%20Cyber%20Strategy%20for%20America%20-%202026.md)

- Directive (EU) 2024/2853 expressly includes software as a product, while excluding noncommercial free/open-source software; the inspected October 2026 legal text applies prospectively rather than showing completed enforcement. [European Parliament 2024 f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/Product%20Liability%20Directive%20-%20EU%202024-2853.md)

- Huawei's Eric Xu promised a three-to-five-year engineering transformation in 2019, calling $2 billion initial funding. The commitment establishes promised resources and timing, rather than verified expenditure or completed remediation. [Eric Xu on Huawei software transformation - February 2019 f1](../sources/AI%20infrastructure%20security/2026-10-17/Eric%20Xu%20on%20Huawei%20software%20transformation%20-%20February%202019.md).

### Documented product changes and eligibility

- Adobe's memory-safety roadmap announces Rust and Swift adoption for new safety-critical components. The announcement establishes the vendor's engineering commitment, rather than measured installed coverage or vulnerability reduction. [Adobe roadmap f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-20/Adobe%E2%80%99s%20memory%20safety%20roadmap%20-%20Securing%20creativity%20by%20design.md)
- F5's hosted roadmap makes memory-safe language adoption conditional for new components or major rewrites and proposes tracking risk reduction. The handle's authority is unverified in the source reading; no product milestones, deadlines or outcome series are supplied. [F5-hosted roadmap 2026 f1-f2, Methods](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-20/F5%E2%80%99s%20Memory-Safe%20Roadmap.md)

- Phoenix Contact says it began IEC 62443 implementation in 2017 and plans CRA conformity through firmware or compatible replacement products. Its PSIRT description and promised deadline establish vendor process/preparation claims, without shipment, installed-update or filing-compliance records. [Phoenix Contact f1–f3, v1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-18/Phoenix%20Contact%20CRA%20implementation%20white%20paper.md)

- Schneider's Paco Garcia describes CRA lifecycle/documentation alignment and an unnamed OEM's single-family evidence pack with named owners. He recommends a product-family pilot because distributed responsibility complicates short reporting clocks; the anonymous case gives no dated records or measured effect. [Garcia 2026 f1–f2, v1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-18/Schneider%20OEM%20engineering%20processes%20for%20CRA%20reporting%20-%20May%202026.md)
- **Rockwell Automation (2012).** Revision 5.028 adds a "Digitally signed firmware option". After upgrade, unsigned updates are rejected (p. 3). As of April 2012; original release documentation. [Rockwell Automation 2012 f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/ControlLogix%20EtherNet-IP%20Module%20signed%20firmware%20-%20Rockwell%202012.md)
- **Windsor (2026).** Fortinet says unique installation credentials replaced default passwords, and FortiCare/FortiCloud MFA stands at "97.1%" (Making Secure Defaults Easier to Use). As of August 26, 2026; original vendor report. [Windsor 2026 f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/Fortinet%20Secure%20by%20Design%20progress%20-%20August%202026.md)
- **Windsor (2024).** Auto-update was enabled in 7.2.6 and first triggered in 7.2.7; eligible low-end unmanaged devices used it by default, within mature branches, with customer opt-out (Customer Challenge #2). The phrase is "enabled by default". As of December 2024; original vendor account. [Windsor 2024 f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/Fortinet%20Secure%20by%20Design%20progress%20-%20December%202024.md)
- **Fortinet (2023).** Default automatic upgrades cover entry-level devices "lower than 100 series"; upgrades advance to the next stable patch (p.17, bug 930122). Original vendor documentation, live revision July 20, 2026. [Fortinet 2023 f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/FortiOS%207.2.6%20Release%20Notes%20-%20automatic%20upgrade%20eligibility.md)
- **Schneider Electric (2024).** July 2022 v4.01 removes HTTP and FTP data-storage/firmware upload and adds secure firmware updating through EADM/HTTPS (p. 15: "Removed HTTP protocol"). As of July 2022; original release history. [Schneider Electric 2024 f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/Modicon%20M580%20firmware%20security%20history%20-%20Schneider%202024.md)

- Siemens’ May 2021 S7-1200 V4.5 release adds X.509/TLS engineering/HMI communication and a complete-protection default. The documented product change predates the CRA/pledge and does not establish migration of installed devices. [Siemens AG 2021 f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/S7-1200%20Firmware%20Update%20V4.5%20-%20Siemens%202021.md)

- Xylem’s undated pledge report distinguishes continuously updated hosted solutions from customer-controlled upgrade timing. It provides no named firmware change or measured patch-adoption improvement attributable to the pledge. [Xylem undated f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/Xylems%20Progress%20on%20its%20Secure-by-Design%20Pledge.md)

- PyPI confirms mandatory two-factor authentication for all users from January 1, 2024; its enforcement gates management and uploads, without establishing resistance to later phishing. [2FA Required for PyPI f1](../sources/AI%20security%20and%20control/2026-10-17/2FA%20Required%20for%20PyPI.md)

- Microsoft's October 2024 Kerberoasting guidance stated an intention to disable RC4 encryption by default in a future Windows 11 24H2 and Windows Server 2025 update. The passage gave no deadline, so it records a product-change promise rather than completed deployment. [Weston 2024 f2](../sources/AI%20security%20and%20control/2026-10-17/Microsoft%20Kerberoasting%20guidance%20-%20October%202024.md).
- Microsoft's 2026 Kerberos rollout document specifies an April 14 default of AES-SHA1 only when service-account encryption types are unspecified. This is vendor-documented behavior for that configuration, not proof every organization installed the update or removed explicit RC4 exceptions. [Microsoft 2026 f2](../sources/AI%20security%20and%20control/2026-10-17/Microsoft%20Kerberos%20RC4%20default%20changes%20-%202026%20rollout.md).
- PyPI's November 2025 feature announcement says TOTP logins from new devices now require email verification. This is a deployed authentication change addressing ongoing phishing, rather than a measured prevention rate; its timing predates the later November worm and should not be attributed to that wave. [Ingram 2025 f1](../sources/AI%20security%20and%20control/2026-10-17/New%20Login%20Verification%20for%20TOTP-based%20Logins%20-%20PyPI.md).

### Coverage studies, enforcement and outcome limits

- Google's November 2025 Android account reports memory-safety issues below 20% of total platform vulnerabilities in near-final partial-year figures. Its Rust estimate of 0.2 potential issues per million lines derives from one pre-release near-miss among about five million lines, rather than a shipped Rust vulnerability; program self-report and unequal exposure limit causal comparisons. [Google Android 2025 f1-f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-20/Rust%20in%20Android%20-%20move%20fast%20and%20fix%20things.md)

- **Woods (2023).** Fourteen announced warranties span 2014–2023, with "additional conditions" narrowing advertised limits (Table 1, p.3). [Woods 2023 f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/Cyber%20Warranties%20-%20Customer%20Ratings%20Are%20Not%20Security%20Effects.md)
- **Panesar (2026).** Contact-policy coverage was "199/491 (40.53%)"; policy-plus-timing coverage was 136/491 (27.70%) (p.9; Table 2, p.11). [Panesar 2026 f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/IoT%20Disclosure%202025%20-%20Policy%20Adoption%20Is%20Not%20Shipped%20Security.md)
- **Chinthanet (2021).** Snapshot has 152,074 repositories/1,553,325 releases;1,290 of 2,373 reports have fixes. "Repository snapshot" (§4 Table 3,p 14). As of 2020-08-09. Original study or issuing organization’s own account. Adoption subset 410 reports/5,417 direct clients; propagation 617 reports/344 packages/416,582 downstream clients. [Chinthanet 2021 f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/Lags%20in%20the%20Release%2C%20Adoption%2C%20and%20Propagation%20of%20npm%20Vulnerability%20Fixes.md)
- **Zahan (2025).** Among 145,817 packages, MTTR exists for "22,412 packages" (§3.2.4). Vul_Count measures "publicly disclosed or reported" project/dependency vulnerabilities; MTTR/MTTU measure lifetime direct-dependency delays (§3.1.2). [Zahan 2025 f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/npm%20Security%20Practices%20-%20Matched%20Associations%20Are%20Not%20Causal%20Priorities.md)
- **Office for Product Safety & Standards (2025).** 82 items assessed,75% of in-scope items show noncompliance. "75% of those in scope" (Consumer connectable product security,assessment paragraph). As of 2024–2025. Original study or issuing organization’s own account. In-scope count not stated. Do not apply 75% to all 82 or assert representative market prevalence. [Office for Product Safety & Standards 2025 f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/OPSS%202024-2025%20-%20Noncompliance%20Findings%20Before%20Repair%20Verification.md)
- **Office for Product Safety & Standards (2026).** OPSS reports completing over 100 product assessments and checking over 200 manufacturers' disclosure policies. "over 100 product assessments" (Consumer connectable product security, second paragraph). As of 2025–2026 reporting year; published 2026-08-05. Original study or issuing organization’s own account. Product assessments and manufacturers are different units; no device-repair denominator is supplied. [Office for Product Safety & Standards 2026 f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/OPSS%202025-2026%20-%20Assessment%20Activity%20Is%20Not%20Verified%20Remediation.md)

- Rass and colleagues study 84 bachelor’s students in 14 teams using grade-point security incentives. This classroom comparison is not monetary micropayments or evidence of vendor-liability effects on shipped-product security. [Rass 2026 f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/Security%20Incentivization%20-%20Classroom%20Metrics%20Are%20Not%20Shipped%20Security.md)

- Kaspersky researchers report bypassing Microsoft's July 2025 SharePoint fixes by changing one request byte. Their July 25 reverse-engineering and laboratory result tests the patch boundary; it does not establish that observed attackers used this particular bypass or that later changes proved complete [Larin et al. 2025 f1](../sources/AI%20security%20and%20control/2026-10-17/ToolShell%20-%20Kaspersky%20patch%20analysis%20July%202025.md).

### Economic models and external-cost assumptions

- **Farrow (2016).** Heartland's estimated residual third-party costs are between "$250 million and $1.6 billion", compared with $140m private costs (4.1, p. 20). As of 2016; authors' reconstruction from card-reissue estimates, reported settlements and case/news sources, not an original victim survey. [Farrow 2016 f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/Cybersecurity%20Investment%20Guidance%20-%20Farrow%20and%20Szanton%202016.md)
- **Gordon (2015).** The numerical example begins "Now suppose" and selects vulnerability 0.64, private conditional loss $400,000 and breach function 0.64/(0.00001z+1), producing a private optimum of $60,000 (section 3, p. 28). As of 2015; original illustrative calculation. [Gordon 2015 f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/Externalities%20and%20Cyber%20Security%20Underinvestment%20-%20Gordon%20et%20al%202015.md)

- CEA’s 2018 report estimates $57–109 billion in annual malicious-cyber losses under its historical modeling assumptions. Its externality argument does not estimate a corresponding infrastructure-security spending shortfall. [Council of Economic Advisers 2018 f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/The%20Cost%20of%20Malicious%20Cyber%20Activity%20to%20the%20US%20Economy%20-%20CEA%202018.md)

- Varian’s reliability model finds social and Nash reliability equal for identical-agent weakest-link systems; asymmetric weakest-link strict liability need not reach the optimum. Incentive conclusions depend on effort aggregation and heterogeneity. [Varian undated f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/System%20Reliability%20and%20Free%20Riding%20-%20Varian.md)

- Anderson and Moore’s 2006 synthesis identifies misalignment between who controls security and who bears failure costs. This conceptual mechanism does not supply a universal numerical underinvestment estimate. [Anderson 2006 f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/The%20Economics%20of%20Information%20Security%20-%20Anderson%20and%20Moore%202006.md)

- Ottonello and Rizzo’s working paper links supplier/customer data and vulnerabilities to 785 firm cyberattack events during 2006–2023. Its financial repricing evidence does not establish liability or adequate supplier incentives. [Ottonello 2025 f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/Software%20Cyber%20Spillovers%20-%20Supplier%20Losses%20Are%20Not%20Full%20Cost%20Internalization.md)

### Supplier access, contracts and assumed compromise

- **Queensland Audit Office (2026).** Tests assumed "a compromised vendor’s account"; vendor systems were excluded (Appendix B, pp46–47). [Queensland Audit Office 2026 f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/Managing%20third-party%20cyber%20security%20risks.md)

## Views

### Liability and procurement alternatives

- **Lipner (2024).** Lipner predicts product liability would divert finite engineering budgets into legal/certification defenses. He instead favors procurement attestations, targeted audits and transparent processes to inform purchasing. No causal estimate is given. [Lipner 2024 v1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/Incentives%20for%20Improving%20Software%20Security%20-%20Lipner%202024.md)
- **The White House (2023).** The White House argues that vendors can externalize insecure-software costs through contracts, and responsibility should move to actors able to prevent harm, rather than end users or volunteer component maintainers (3.3). It predicts safer products from realigned incentives; no effect size or confidence interval is supplied. [The White House 2023 v1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/National%20Cybersecurity%20Strategy%20-%20United%20States%202023.md)

- Dempsey’s January 2024 proposal combines a prohibited-weakness product floor with a secure-development process safe harbor. It is a legislative design argument, without enacted status or evaluated infrastructure outcomes. [Dempsey 2024 f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/Standards%20for%20Software%20Liability%20-%20Dempsey%202024.md)

- Senator Wyden attributes preventable harm to Microsoft's insecure defaults and asks the FTC to investigate. His September 2025 letter presents negligence and market-power allegations and policy judgments; the referral does not establish an FTC case, adjudicated liability or the current status of later product changes [Wyden 2025 v1](../sources/AI%20security%20and%20control/2026-10-17/Wyden%20FTC%20referral%20on%20Microsoft%20and%20Ascension%20-%20September%202025.md).

## Contradictions

Voluntary pledges, prospective legal duties, vendor feature claims and enforcement activity have different denominators and statuses. Reported vulnerabilities can increase with disclosure, so counts alone do not identify a deterioration or improvement in security.

## Key numbers

Counts, costs and clocks remain with their source-specific population and endpoint in Facts and Views.

## Open questions

No directly matching existing Q-note was found in the shared knowledge question filenames. Neighboring topic notes retain the related questions.

## Gaps

- Representative installed-product repair, prevented exploitation and harm outcomes after pledges or product-security regulation.
- Causal tests separating regulatory influence, pre-existing engineering work, customer uptake, disclosure intensity and improved security.
- Real purchase and delivered-update outcomes for update-guarantee labels; hypothetical choice does not establish those outcomes.

## Sources

- [Directive (EU) 2024/2853 of 23 October 2024 on liability for defective products and repealing Council Directive 85/374/EEC](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/Product%20Liability%20Directive%20-%20EU%202024-2853.md) · tier 1 · legislation · 2024
- [Externalities and the Magnitude of Cyber Security Underinvestment by Private Sector Firms: A Modification of the Gordon-Loeb Model](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/Externalities%20and%20Cyber%20Security%20Underinvestment%20-%20Gordon%20et%20al%202015.md) · tier 1 · paper · 2015
- [Letter to FTC Chair Andrew N. Ferguson on Microsoft Kerberoasting and Ransomware](../sources/AI%20security%20and%20control/2026-10-17/Wyden%20FTC%20referral%20on%20Microsoft%20and%20Ascension%20-%20September%202025.md) · tier 1 · testimony · 2025
- [National Cybersecurity Strategy](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/National%20Cybersecurity%20Strategy%20-%20United%20States%202023.md) · tier 1 · report · 2023
- [Regulation (EU) 2024/2847 of the European Parliament and of the Council of 23 October 2024 on horizontal cybersecurity requirements for products with digital elements and amending Regulations (EU) No 168/2013 and (EU) 2019/1020 and Directive (EU) 2020/1828 (Cyber Resilience Act)](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/Cyber%20Resilience%20Act%20-%20Regulation%20EU%202024-2847.md) · tier 1 · legislation · 2024
- [Secure by Design Pledge](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/CISA%20Secure%20by%20Design%20Pledge.md) · tier 1 · webpage · undated
- [The Cost of Malicious Cyber Activity to the U.S. Economy](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/The%20Cost%20of%20Malicious%20Cyber%20Activity%20to%20the%20US%20Economy%20-%20CEA%202018.md) · tier 1 · report · 2018
- [FAQs on the Cyber Resilience Act](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-18/CRA%20implementation%20FAQs%20-%20Commission%20version%201.4.md) · tier 1 · report · 2026
- [Assumptions to Evidence: Evaluating Security Practices Adoption and Their Impact on Outcomes in the npm Ecosystem](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/npm%20Security%20Practices%20-%20Matched%20Associations%20Are%20Not%20Causal%20Priorities.md) · tier 2 · paper · 2025
- [Cybersecurity Investment Guidance: Extensions of the Gordon and Loeb Model](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/Cybersecurity%20Investment%20Guidance%20-%20Farrow%20and%20Szanton%202016.md) · tier 2 · paper · 2016
- [Do Software Companies Spread Cyber Risk?](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/Software%20Cyber%20Spillovers%20-%20Supplier%20Losses%20Are%20Not%20Full%20Cost%20Internalization.md) · tier 2 · paper · 2025
- [Fortinet’s Secure-by-Design Commitments: Making Measurable Progress in Cybersecurity](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/Fortinet%20Secure%20by%20Design%20progress%20-%20December%202024.md) · tier 2 · post · 2024
- [How to manage Kerberos KDC usage of RC4 for service account ticket issuance changes related to CVE-2026-20833](../sources/AI%20security%20and%20control/2026-10-17/Microsoft%20Kerberos%20RC4%20default%20changes%20-%202026%20rollout.md) · tier 2 · webpage · 2026
- [Huawei’s Rotating Chairman Eric Xu talks about $2bn fund to improve security through Enhancing Software Engineering Capabilities](../sources/AI%20infrastructure%20security/2026-10-17/Eric%20Xu%20on%20Huawei%20software%20transformation%20-%20February%202019.md) · tier 2 · testimony · 2019
- [Incentives for Improving Software Security: Product Liability and Alternatives](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/Incentives%20for%20Improving%20Software%20Security%20-%20Lipner%202024.md) · tier 2 · post · 2024
- [Lags in the Release, Adoption, and Propagation of npm Vulnerability Fixes](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/Lags%20in%20the%20Release%2C%20Adoption%2C%20and%20Propagation%20of%20npm%20Vulnerability%20Fixes.md) · tier 2 · paper · 2021
- [Lemons and Liability: Cyber Warranties as an Experiment in Software Regulation](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/Cyber%20Warranties%20-%20Customer%20Ratings%20Are%20Not%20Security%20Effects.md) · tier 2 · paper · 2023
- [Managing third-party cyber security risks](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/Managing%20third-party%20cyber%20security%20risks.md) · tier 2 · report · 2026
- [Microsoft’s guidance to help mitigate Kerberoasting](../sources/AI%20security%20and%20control/2026-10-17/Microsoft%20Kerberoasting%20guidance%20-%20October%202024.md) · tier 2 · post · 2024
- [Modicon M580 Controller: Firmware History Release Notes](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/Modicon%20M580%20firmware%20security%20history%20-%20Schneider%202024.md) · tier 2 · report · 2024
- [OPSS Delivery Report 2024-2025](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/OPSS%202024-2025%20-%20Noncompliance%20Findings%20Before%20Repair%20Verification.md) · tier 2 · report · 2025
- [OPSS Delivery Report 2025-2026](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/OPSS%202025-2026%20-%20Assessment%20Activity%20Is%20Not%20Verified%20Remediation.md) · tier 2 · report · 2026
- [Secure by Design: Fortinet’s Continued Commitment and the Work Ahead](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/Fortinet%20Secure%20by%20Design%20progress%20-%20August%202026.md) · tier 2 · post · 2026
- [Standards for Software Liability: Focus on the Product for Liability, Focus on the Process for Safe Harbor](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/Standards%20for%20Software%20Liability%20-%20Dempsey%202024.md) · tier 2 · report · 2024
- [System Reliability and Free Riding](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/System%20Reliability%20and%20Free%20Riding%20-%20Varian.md) · tier 2 · paper · undated
- [The Economics of Information Security](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/The%20Economics%20of%20Information%20Security%20-%20Anderson%20and%20Moore%202006.md) · tier 2 · paper · 2006
- [The State of Vulnerability Disclosure Policy Usage in Global Consumer IoT in 2025](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/IoT%20Disclosure%202025%20-%20Policy%20Adoption%20Is%20Not%20Shipped%20Security.md) · tier 2 · report · 2026
- [ToolShell: a story of five vulnerabilities in Microsoft SharePoint](../sources/AI%20security%20and%20control/2026-10-17/ToolShell%20-%20Kaspersky%20patch%20analysis%20July%202025.md) · tier 2 · post · 2025
- [2FA Required for PyPI](../sources/AI%20security%20and%20control/2026-10-17/2FA%20Required%20for%20PyPI.md) · tier 3 · post · 2024
- [Commission Delegated Regulation (EU) 2026/881 of 11 December 2025 supplementing Regulation (EU) 2024/2847 of the European Parliament and of the Council by specifying the terms and conditions for applying the cybersecurity-related grounds in relation to delaying the dissemination of notifications](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/CRA%20notification%20dissemination%20safeguards%20-%20Delegated%20Regulation%20EU%202026-881.md) · tier 3 · legislation · 2025
- [Commission guidance on the application of Regulation (EU) 2024/2847 (Cyber Resilience Act)](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/CRA%20Commission%20guidance%20-%20July%202026%20published%20draft.md) · tier 3 · report · 2026
- [Commission Implementing Regulation (EU) 2025/2392 of 28 November 2025 on the technical description of the categories of important and critical products with digital elements pursuant to Regulation (EU) 2024/2847 of the European Parliament and of the Council](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/CRA%20technical%20product%20categories%20-%20Implementing%20Regulation%20EU%202025-2392.md) · tier 3 · legislation · 2025
- [ControlLogix EtherNet/IP Module](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/ControlLogix%20EtherNet-IP%20Module%20signed%20firmware%20-%20Rockwell%202012.md) · tier 3 · report · 2012
- [FortiOS 7.2.6 Release Notes](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/FortiOS%207.2.6%20Release%20Notes%20-%20automatic%20upgrade%20eligibility.md) · tier 3 · report · 2023
- [New Login Verification for TOTP-based Logins](../sources/AI%20security%20and%20control/2026-10-17/New%20Login%20Verification%20for%20TOTP-based%20Logins%20-%20PyPI.md) · tier 3 · post · 2025
- [President Trump’s Cyber Strategy for America](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/President%20Trumps%20Cyber%20Strategy%20for%20America%20-%202026.md) · tier 3 · report · 2026
- [S7-1200 Firmware Update V4.5](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/S7-1200%20Firmware%20Update%20V4.5%20-%20Siemens%202021.md) · tier 3 · report · 2021
- [Secure by Design Progress Reports](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/CISA%20Secure%20by%20Design%20Progress%20Reports%20-%20index.md) · tier 3 · webpage · undated
- [Security Incentivization: An Empirical Study of how Micropayments Impact Code Security](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/Security%20Incentivization%20-%20Classroom%20Metrics%20Are%20Not%20Shipped%20Security.md) · tier 3 · paper · 2026
- [Security Update Labels: Establishing Economic Incentives for Security Patching of IoT Consumer Products](../sources/AI%20security%20and%20control/2026-10-15/Security%20Update%20Labels%20-%20Stated%20Demand%20Is%20Not%20Delivered%20Patching.md) · tier 3 · paper · 2019
- [Xylem’s Progress on its Secure-by-Design Pledge](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/Xylems%20Progress%20on%20its%20Secure-by-Design%20Pledge.md) · tier 3 · report · undated
- [Manufacturers – prepare in advance for reporting vulnerabilities and incidents under the Cyber Resilience Act](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-18/CRA%20reporting%20preparation%20checklist%20-%20NCSC%20Finland%20August%202026.md) · tier 2 · post · 2026
- [The Cyber Resilience Act (CRA): The future of cybersecurity for digital products](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-18/Phoenix%20Contact%20CRA%20implementation%20white%20paper.md) · tier 2 · report
- [Turning cybersecurity regulations into an engineering operating model for OEMs](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-18/Schneider%20OEM%20engineering%20processes%20for%20CRA%20reporting%20-%20May%202026.md) · tier 2 · post · 2026
- [Adobe’s memory safety roadmap: Securing creativity by design](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-20/Adobe%E2%80%99s%20memory%20safety%20roadmap%20-%20Securing%20creativity%20by%20design.md) · tier 2 · article · 2025
- [F5’s Memory-Safe Roadmap](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-20/F5%E2%80%99s%20Memory-Safe%20Roadmap.md) · tier 2 · article · 2026
- [Rust in Android: move fast and fix things](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-20/Rust%20in%20Android%20-%20move%20fast%20and%20fix%20things.md) · tier 2 · article · 2025
