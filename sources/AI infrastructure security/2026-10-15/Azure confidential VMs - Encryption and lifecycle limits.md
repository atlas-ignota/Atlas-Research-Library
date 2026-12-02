---
type: "source"
kind: "webpage"
title: "About Azure confidential VMs"
author: ["Microsoft"]
publisher: "Microsoft Learn"
link: "https://learn.microsoft.com/en-us/azure/confidential-computing/confidential-vm-overview"
accessed: "2026-10-15"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Forensic preservation of GPU clusters and agent runtimes"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# About Azure confidential VMs

**Provenance.** Official overview; read encryption, attestation and feature-support sections. No original publication date inferred from the update footer.

**Who is behind it.** Microsoft's product documentation; authoritative for advertised configurations, with a commercial incentive to emphasize protection.

## Facts
- Confidential OS-disk encryption is "optional" (Confidential OS disk encryption), with platform-managed or customer-managed keys, or a VM without that additional encryption. As of 2026-10-15; original specification. ^f1
- It binds disk keys to the VM's TPM, making protected content accessible "only to the VM" (same section). Same date; original architectural claim. ^f2
- Temp-disk encryption is opt-in; without it, data there "may be accessible to the host" (Confidential temp disk encryption). Same date; original warning. ^f3
- The unsupported-feature list includes "Live migration" and boot-diagnostic screenshots; supported sizes include NCCadsH100v5 (Limitations). Same date; original support statement. ^f4

## Views
- Library inference: confidentiality of memory is insufficient to infer confidentiality of every disk, swap file or log. Protection requires the actual disk configuration and key custody. ^v1

## Summary
Azure's VM boundary protects execution from its virtualization stack. Persistent storage is separately configured: confidential OS-disk encryption, optional encrypted temporary storage and guest encryption of additional data drives are distinct controls. Confidential disk encryption uses a TPM-bound path and keys under platform or customer management. That is stronger than assuming ordinary storage encryption supplies the same host-exclusion guarantee.

A small virtual machine guest state disk (VMGS) persists security state, including the vTPM and UEFI bootloader. The overview does not describe that disk as a snapshot of application RAM, GPU memory or CUDA execution state. Attestation verifies platform settings and firmware/OS measurements before boot; it is not a semantic account of the running model.

The page's broad backup-preview statement needs the narrower dedicated backup documentation: the latter excludes v5-series. Neither should be read as a supported host-readable forensic export for H100 VMs.

## Key numbers
- VMGS is described as several megabytes (Encryption pricing differences); this is security-state storage, not the workload's memory size.
- H100 confidential GPU family listed: NCCadsH100v5 (f4).

## Methods and limits
Product documentation, no measured recovery experiment. TPM-bound disk access is not a claim that every customer/platform key manager or backup path is outside the complete trusted computing base.
