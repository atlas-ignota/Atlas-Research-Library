---
type: source
kind: webpage
title: "WDDM support for timeout detection and recovery"
author: ["Microsoft"]
issued: 2025-11-05
publisher: "Microsoft Learn"
link: "https://learn.microsoft.com/en-us/windows-hardware/drivers/display/timeout-detection-and-recovery"
tier: 3
bib: page
accessed: 2026-10-17
areas: ["AI infrastructure security"]
topics: ["GPU runtime freezing and state preservation"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
retracted: false
status: unreviewed
standing: noncanonical
---

# WDDM support for timeout detection and recovery

## Provenance
Read Microsoft's complete TDR overview, timeout, preparation and desktop recovery sections, following McAfee's 2015 GPU-malware discussion. Date is the page's displayed last-update date.

## Who is behind it
Windows platform vendor documentation for driver developers. Intended recovery behavior, not independent security testing.

## Facts
- The scheduler tries to preempt a task; default wait is "two seconds" (Timeout detection in WDDM). As read 2026-10-17; original Windows default, not a universal CUDA/Linux bound. ^f1
- Recovery "purges all allocations from video memory" (Desktop recovery), resets hardware state and requires applications to recreate device objects. Same date; original destructive recovery behavior. ^f2
- OS and driver collect "hardware and other state information" (Preparation for recovery). Same date; diagnostic collection, not a promised complete resumable checkpoint. ^f3

## Views
Microsoft presents TDR as restoring desktop responsiveness after hangs; no malicious-resistance success rate or latency guarantee beyond configured detection behavior. ^v1

## Control and evidence limits
Depends on WDDM and a functioning OS/driver. No kernel intentionally resisting reset or compromised-driver/root test is described. Default configuration and successful recovery are separate questions.
