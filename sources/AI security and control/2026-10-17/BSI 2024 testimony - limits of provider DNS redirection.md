---
type: source
kind: testimony
title: "Stellungnahme der BSI-Präsidentin zum NIS-2-Umsetzungs- und Cybersicherheitsstärkungsgesetz"
author: ["Plattner, Claudia","Bundesamt für Sicherheit in der Informationstechnik"]
issued: 2024-11-04
publisher: "Deutscher Bundestag, Ausschuss für Inneres und Heimat"
link: "https://www.bundestag.de/resource/blob/1038526/Protokoll-04-11-2024-11-00-Uhr.pdf"
accessed: 2026-10-17
tier: 2
areas: ["AI security and control"]
topics: ["State infrastructure disconnection powers and service dependencies"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
report-number: "Ausschussdrucksache 20(4)523 C"
---

# Stellungnahme der BSI-Präsidentin zum NIS-2-Umsetzungs- und Cybersicherheitsstärkungsgesetz

**Provenance.** BSI written submission included at hearing-PDF pp.49–62; read especially submission p.5 / hearing p.53, alongside oral opening. The canonical link is the containing hearing record, not a claim that all 179 pages were reviewed.

**Who is behind it.** The sitting BSI president argues for expanded powers in a parliamentary consultation. Primary on BSI’s stated operational practice and limitations; institutionally interested in wider authority.

## Facts

- BSI states it has for several years implemented botnet defence including "die Umleitung von Domainnamen durch Internetprovider" (submission p.5). Original agency retrospective statement as of November 4, 2024; no operation count. ^f1
- Provider redirection protects only customers of large German ISPs who actually use their prescribed DNS service: "die auch tatsächlich den vorgegebenen DNS-Dienst des Anbieters nutzen" (p.5). DoH and alternative resolution paths limit reach. Original agency description of its own mechanism, as of November 2024. ^f2
- The directed domain remains active internationally: "international aktiv und weiterhin erreichbar" (p.5). Original technical-scope statement; a provider-DNS measure is not authoritative-domain disconnection. ^f3

## Views

- BSI asks to expand direction powers to top-level registries and registrars, including nameserver changes, disconnection and transfer of ownership (submission p.5). It argues authoritative intervention would reach users missed by ISP DNS controls. This is a proposed §17 a, not proof that the proposed power was then enacted. ^v1

## Summary

This submission gives BSI’s own explanation for why provider-level redirection does not provide universal internet protection. Its existing measure changes domain resolution through large German access providers. That works only for customers who actually use those providers’ DNS services. Botnet use of DNS over HTTPS and users’ legitimate alternative resolvers leave other paths open, while the domain remains internationally reachable.

BSI therefore proposed a new power to instruct registries and registrars to change nameserver records, disconnect domains at that level or transfer ownership. It presented that change as an adaptation to evolving botnet techniques and as necessary for continuing effective botnet analysis and neutralization. The requested removal of the resolver-level limitation is informative even without accepting its full claimed effectiveness: it exposes the specific operational dependency of the existing power.

The source has no case-level bypass measurement or executed-order series. Its proposed text must remain separate from enacted law. It is also advocacy by the institution seeking additional authority, rather than an independent demonstration that the broader intervention is proportionate or would protect all users in every configuration.

## Key numbers

Historical coverage condition: ISP customer base above 100,000, plus actual use of that ISP’s resolver (submission p.5; ^f2). No counts of operations or measured bypass.

## Methods and limits

Scoped testimony; prospective power and technical rationale. No judicial interpretation, registry response or observed authoritative takedown follows from the proposal.
