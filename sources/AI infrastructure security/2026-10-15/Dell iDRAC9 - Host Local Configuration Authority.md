---
type: source
kind: webpage
title: "Disabling Access to Modify iDRAC Configuration Settings on Host System"
author: ["Dell Technologies"]
publisher: "Dell Technologies"
link: "https://www.dell.com/support/manuals/en-lc/idrac9-lifecycle-controller-v5.x-series/idrac9_security_configuration_guide/disabling-access-to-modify-idrac-configuration-settings-on-host-system?guid=guid-e80f9281-11d9-47a8-96cc-875c540901b0&lang=en-us"
accessed: 2026-10-15
tier: 3
areas: ["AI infrastructure security"]
topics: ["Hardware control authority and firmware recovery"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Disabling Access to Modify iDRAC Configuration Settings on Host System

## Provenance
Read this complete section of the iDRAC9 Security Configuration Guide, v5.x-series documentation. Found through primary vendor configuration searches. Undated page.

## Who is behind it
Dell documents supported management behavior for its own servers; vendor authority, not an adversarial test or a guarantee for every iDRAC version.

## Facts
- Host administrators and users with F2 POST access can modify iDRAC through Local RACADM/Settings Utility "without being configured as an iDRAC user" (opening paragraph). Original vendor documentation, accessed 2026-10-15. ^f1
- Separate controls disable changes through each local interface; when disabled, configurations remain viewable: "you can still view these configuration settings" (second paragraph and procedure). Same date; original supported configuration. ^f2

## Views
Dell recommends disabling unnecessary management functionality. Library inference: distinct remote BMC credentials alone do not separate host administration from BMC configuration authority; the local paths and effective restrictions must be checked. No quantified confidence or bypass testing. ^v1
