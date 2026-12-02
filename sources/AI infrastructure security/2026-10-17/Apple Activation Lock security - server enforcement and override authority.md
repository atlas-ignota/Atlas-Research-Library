---
type: source
kind: webpage
title: "Activation Lock security"
author: ["Apple Inc."]
issued: 2024-12-19
publisher: "Apple Platform Security"
link: "https://support.apple.com/guide/security/activation-lock-security-sec0f8dfd030/web"
accessed: 2026-10-17
tier: 2
areas: ["AI infrastructure security"]
topics: ["Hardware control authority and firmware recovery"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Activation Lock security

**Provenance.** Original Apple security guide, relevant iPhone/iPad and organization-management sections read from fetch-source text. Page displays publication date December19,2024; this is the currently rendered page accessed2026-10-17, not an immutable 2024 snapshot. Found while resolving actual handset trigger/override authority beyond the California mandate.

**Who is behind it.** Manufacturer and activation-service operator describing its own security architecture. Authoritative product documentation, but no independent attack evaluation or performance audit is provided.

## Facts

- Apple says protection survives erasure: "It remains enabled even if the device is erased" (opening). As displayed 2026-10-17; original manufacturer design claim, not a measured resistance rate. ^f1
- On an unsupervised device, activation depends on account sign-in and Find My; supervised devices are "disallowed by default" unless management allows activation (“Behavior on iPad, iPhone, and Apple Vision Pro”). As displayed; original vendor policy. This differs from an unconditional lock on every sold phone. ^f2
- For supervised/managed devices, management may enable the lock directly at Apple servers: "This is done entirely server-side and has no dependencies on user actions or the state of the device" (same section). As displayed; original designed authority, not proof that a command immediately stops an already active device. ^f3
- Setup requires server authorization: "won’t progress unless a valid certificate can be obtained" (same section, note). Personal Apple Account credentials or a previous device passcode can unlock unsupervised devices; supervised devices have additional managed-account and escrowed-code paths. As displayed; original architecture, no actual secrets or credential values recorded. ^f4
- Registered-organization users with "Manage Device privileges can turn off Activation Lock" (“Managing Activation Lock in Apple School Manager or Apple Business”). Devices must have been registered before locking and not released. As displayed; original vendor-design constraints, no removal count. ^f5

## Views

- Apple presents activation restriction, including extension to supported parts, as making stolen devices harder to use/sell. No quantitative theft-deterrence or abuse estimate accompanies the claim. ^v1

## Summary

The guide explains what a device-level activation lock actually controls. Apple describes persistent activation state that survives erasure and is checked through its activation service. A request for an activation certificate occurs during setup after Wi-Fi selection; setup does not proceed without a valid certificate. This supplies a distinct enforcement point from a cellular operator refusing an IMEI, and it should not be described as an instantaneous engine-like cutoff of an already operating device.

Authority varies with ownership and supervision. On an unsupervised iPhone or iPad, signing into an Apple Account and enabling Find My activates protection. Apple lists the enabling account's credentials and the previously used device passcode as unlock methods. Managed, supervised devices can use additional organizational accounts and management-held bypass codes; management can also enable the lock through a server-side call without depending on a user action or current device state. An organization registered before activation can assign authorized users the right to turn the lock off under specified conditions.

These are deliberate recovery and administration routes, not demonstrated attacker circumventions. The source gives neither counts of activations nor outcomes from compromised accounts, false ownership assertions, hardware tampering or illicit unlocking services. Its claim that erasure does not clear protection is a documented design property, not a quantified security result. The publication-date field is older than the access date and the page is mutable, so historical comparisons should use a dated product edition rather than assume every current paragraph was present in December2024.

## Key numbers

- No invocation, misuse or successful-bypass denominator is supplied.

## Methods and limits

- Current vendor documentation with displayed2024 publication date. No command traces or independent exploit test; authorized override differs from hostile bypass.
