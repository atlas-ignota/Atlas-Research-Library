---
type: "source"
kind: "report"
title: "SB 1047 — Assembly Committee on Privacy and Consumer Protection analysis, hearing June 18, 2024"
author: ["California Assembly Committee on Privacy and Consumer Protection"]
issued: "2024-06-18"
publisher: "California State Assembly"
link: "https://apcp.assembly.ca.gov/system/files/2024-06/sb-1047-wiener-apcp-analysis_0.pdf"
accessed: "2026-10-19"
tier: 2
areas: ["AI security and control"]
topics: ["AI shutdown capability duties and verification"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# SB 1047 — Assembly Committee on Privacy and Consumer Protection analysis, hearing June 18, 2024

**Provenance.** Official committee PDF found while following shutdown implementation analyses. Delegated reader read cover/synopsis, printed pp. 2–6 and 16–18; root inspected retrieved document text. The cover specifies SB 1047 as amended June 5, 2024, as proposed to be amended, hearing June 18. It is an intermediate legislative analysis; final enrolled text is [[SB 1047 - Enrolled full shutdown capability and control boundary]].

**Who is behind it.** Assembly Committee on Privacy and Consumer Protection, Rebecca Bauer-Kahan, Chair; no individual analyst byline identified. An official explanation supporting proposed safeguards and clarifications. It quotes CalChamber objections; those are stakeholder claims, not the committee's findings. Listed bill sponsors are Center for AI Safety Action Fund, Economic Security California Action and Encode Justice; that does not establish who funded this committee report.

## Facts

- Committee amendments are explained as permitting shutdown implementation "into hardware used to train or run a model, rather than the model itself" (printed p. 17, *Clarifying the scope of a full shutdown*). Original legislative explanation, as of June 18, 2024; describes a proposed amendment, not enacted law or a remotely revocable model-weight requirement. ^f1
- The committee says the amendments "exclude covered model derivatives that are outside of the developer’s control" (same section, p. 17). Same date/status; original explanation of this intermediate proposal. Final enrolled text separately limits both the covered model and derivatives by developer control. ^f2

## Views

- The committee presents this clarification as answering open-source stakeholders' concern about responsibility for copies a developer cannot control (p. 17). It distinguishes control over training/running hardware from embedding the function in model code. No empirical effectiveness evidence. ^v1

## Summary

This report is useful because it explains implementation intent instead of relying on a kill-switch label. At the June 2024 stage, the committee explicitly intended to allow control in hardware used for training or execution. Its response to industry objections was to narrow derivative coverage to what the developer controlled. The report therefore does not support the claim that the proposal necessarily required a hidden revocation channel in every publicly released weight file.

The report is also a version-control caution. Its third-party certificate mechanism and January 2028 date on printed p. 18 belong to the proposal then under discussion. The final September 2024 bill used different audit machinery and dates. The legal baseline must use that final enrolled text plus the veto record; this source adds contemporaneous interpretation, not replacement operative language.

## Key numbers

- June 18, 2024 hearing; June 5 bill version as proposed to be amended (cover).
- Hardware/control explanation p. 17; intermediate third-party mechanism p. 18.

## Methods and limits

Official committee analysis, selected substantive sections read; redlined appended bill not used to derive operative language because extraction mixes deleted and added passages. Describes a draft later amended and vetoed. No actual implementation/test result.
