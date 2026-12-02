---
type: source
accessed: "2026-10-15"
areas: ["AI infrastructure security"]
topics: ["GPU runtime freezing and state preservation"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
kind: "post"
title: "Enhanced vMotion for vGPU VMs in VMware Cloud Foundation 9.0"
author: ["Murray, Justin"]
issued: "2025-06-19"
publisher: "Broadcom VMware Cloud Foundation Blog"
link: "https://blogs.vmware.com/cloud-foundation/2025/06/19/enhanced-vmotion-for-vgpu-vms-in-vmware-cloud-foundation-9-0/"
tier: 2
---

# Enhanced vMotion for vGPU VMs in VMware Cloud Foundation 9.0

**Provenance.** Read original article through fetch-source and inspected its results-table image directly. Found while searching GPU VM migration measurements.

**Who is behind it.** Justin Murray is a Broadcom product marketing engineer. Broadcom engineers ran the reported comparison; this is vendor performance evidence with no independent replication or reported repetitions/tails.

## Facts

- During stun, "the application and the model runtime are stopped" (§VCF 9.0 vMotion Stun Time Improvements). As of June 2025; original vendor description. Precopy proceeds while the application runs. ^f1
- Table heading "vGPU Memory Consumed" distinguishes active memory from provisioned framebuffer. Llama3.1-70B with eight H100s uses576 GB of 640 GB provisioned; VCF 9.0 stun is21 s, while8.0U3 exceeds its default 100 s timeout. Same date; original vendor test. ^f2
- Dedicated100 Gb/s NICs "peaked at 69 Gbps" (same section). Same date; original test configuration/observation. ^f3

## Views

- Murray argues that moving static weights during precopy makes large vGPU migrations practical for maintenance/load balancing. Confidence is promotional, without an adversarial or cluster-wide preservation claim. ^v1

## Summary

The VCF 9.0 optimization copies relatively static framebuffer contents before stopping the VM, leaving frequently changing state for the final stun. The article estimates a70/30 split between cold weights and changing KV-cache/activation data for its inference discussion. That workload-specific proportion should not be generalized to training or arbitrary GPU code.

Tests compare individual VMs with one, two or eight GPUs, running Llama3.1 inference. They establish an observed preservation downtime as low as1.8 s and as high as21 s in the listed configurations. They do not establish how soon stun begins after an administrative request, because precopy occurs beforehand. They also do not coordinate snapshots across VMs participating in a distributed job.

GPU memory and VM state move to a destination, enabling continued execution. This is promising for a prepared virtualization estate with trusted host management. The article does not test compromised hosts, malicious dirtying, persistent kernels, readable confidential-VM evidence or an indefinitely held stop. Its statement that applications are unaware of migration is a transparency claim about normal use, not a measured inability to detect a timing gap.

## Key numbers

| Llama3.1 model | GPUs | Consumed framebuffer |8.0U3 stun|VCF 9.0 stun|
|---|---|---:|---:|---:|
|8B|1×L40S|40 GB|5.4 s|1.8 s|
|8B|2×L40S|80 GB|10.2 s|2.3 s|
|8B|2×H100|144 GB|24.5 s|6.3 s|
|70B|8×H100|576 GB|>100 s, timeout|21 s|

Results image, §VCF 9.0 vMotion Stun Time Improvements. Host driver 570.95; guest550.127.06.

## Methods and limits

Single-VM, two-host migration; exact server count/repetition distribution not given. No command-to-halt or many-node latency measurement. Durable forensic acquisition and post-pause enforcement were not evaluated.
