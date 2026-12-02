---
type: "source"
kind: "report"
title: "Operational resilience in a macroprudential framework"
author: ["Adeney, Rachel","Hitchins, Adrian","Lane, Claudia","Mehta, Harsh","Quashie, Alison"]
issued: "2024-08-27"
publisher: "Bank of England"
link: "https://www.bankofengland.co.uk/financial-stability-paper/2024/operational-resilience-in-a-macroprudential-framework"
report-number: "Financial Stability Paper No. 50"
accessed: "2026-10-19"
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["Payment and settlement infrastructure outages and recovery"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Operational resilience in a macroprudential framework

**Provenance.** Original Bank staff paper, found while searching for public official accounts of ICBC's settlement effects. Read the executive summary and operational-contagion/concentration discussion (sections 4.2-4.3), plus relevant policy discussion; this is a focused reading. Date, authors and report number come from the page.

**Who is behind it.** Five named Bank of England staff authors. Their expertise is systemic financial resilience; this is analytical work rather than an ICBC forensic investigation. The paper supports the Bank's macroprudential approach and draws on public incidents rather than publishing a transaction-level event study.

## Facts

- In the November 2023 ICBC incident the firm disconnected from BNY Mellon and had "no access to the electronic settlement platform" for US Treasury securities (section 4.3, Operational contagion). As of August 2024; the Bank's retrospective account, not an original technical incident log or a measure of platform-wide unavailability. ^f1
- The same account says clients had to "reroute their trades" and that there was "some backlog of settlements" (4.3). As of the November 2023 incident; official secondary account. The passage supplies no count, value or precise outage window and no linked primary incident record; the SEC order supplies the regulatory connection/records evidence separately. ^f2

## Views

- The authors judge that alternative ways to trade in the wider Treasury market limited the systemic consequences of ICBC's client-clearing disruption (4.2, Concentration and lack of substitutability). They use this as an example of substitutability supporting resilience; no estimated causal effect or confidence interval is given. ^v1
- The authors argue that disconnecting to protect an institution can cause operational contagion even when malicious code does not spread. ICBC's clients' rerouting/backlog exemplifies this mechanism (4.3). ^v2

## Summary

The paper distinguishes a firm's own resilience from the system's ability to maintain important financial services. Concentration at clearing nodes and difficult substitution can amplify local disruptions; links between institutions can also transmit damage through financial effects, operational dependence and confidence. Protective actions taken by one institution can have costs for others.

Its ICBC example makes two useful distinctions. First, loss of the broker-dealer's access to a Treasury settlement platform is different from the platform failing for all participants. Second, isolation can protect other institutions against cyber spread while still interrupting clients' service. The authors say clients rerouted trades and settlement backlogs occurred, but alternative trading routes limited wider market damage.

For the present question, this is an official interpretation of market effects and substitution, complementary to the SEC's later findings and contemporaneous reporting. It is not an independent forensic report establishing ICBC's entry vector or recovery clock. No ICBC-specific transaction total, exact critical-service resumption time, or two-hour compliance conclusion appears in the relevant discussion. The paper's wider policy framework should therefore be used as an attributed explanation of propagation and recovery channels, rather than a quantitative evaluation of the November outage.

## Key numbers

- No ICBC-specific outage duration or settlement-quantity estimate in the passages used. The paper supplies qualitative propagation/substitution evidence.

## Methods and limits

- Analytical framework illustrated with selected historical cases; no identified counterfactual for the ICBC case, underlying reconnect log or observed two-hour recovery test. Attribution to the Bank does not convert a qualitative judgement into a measured market effect.
