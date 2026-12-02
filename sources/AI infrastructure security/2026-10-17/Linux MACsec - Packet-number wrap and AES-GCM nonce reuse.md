---
type: "source"
kind: "post"
title: "[PATCH net v2] macsec: prevent AES-GCM nonce reuse after packet number wrap"
author: ["Jean, Jérémy"]
issued: "2026-10-08"
publisher: "Linux netdev mailing list"
link: "https://lkml.iu.edu/2610.1/00351.html"
report-number: "netdev patch v2; 94d51c59f0a8"
accessed: "2026-10-17"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Datacentre transport encryption and interception boundaries"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# [PATCH net v2] macsec: prevent AES-GCM nonce reuse after packet number wrap

**Provenance.** Read the original author's v2 message and code diff in a public mailing-list mirror, then the October 16 patchwork-bot application notice. Same work's September 30 v1: https://lists.openwall.net/linux-kernel/2026/09/30/2690. Commit link: https://git.kernel.org/netdev/net-next/c/94d51c59f0a8 (direct commit viewer inaccessible here).

**Who is behind it.** Kernel contributor with French cyber-agency mail domain; patch credits LLM assistance. Mailing-list engineering claim, not a peer-reviewed attack evaluation.

## Facts
- In-flight TX packets can pass the activity check before SA deactivation and subsequently reuse a packet number/nonce after wrap: "reuse of the AES-GCM nonce corresponding to value 1" (v2 explanation), covering both 32-bit and 64-bit counter types. October 8, 2026; original implementation finding. ^f1
- The patch keeps next_pn at zero after wrap, making allocations "return 0" and dropping the corresponding packets (v2 explanation/diff). Same date; proposed code change. ^f2
- [Patchwork notice](https://lists.openwall.net/netdev/2026/10/16/31) says it "was applied to netdev/net-next.git (main)" (October 16, 2026). Original automated integration notice, not proof of stable-release deployment. ^f3

## Views
- Jean treats nonce reuse as requiring a fix; no measured plaintext-recovery experiment or cloud applicability estimate provided. ^v1

## Summary
The problem depends on packet-number exhaustion plus queued transmission or SA reactivation. It is an implementation state-management weakness, distinct from Cisco's authentication bypass. The patch covers both numbering widths, but the note does not infer practical time-to-wrap for 64-bit XPN or exposure of hardware offload paths.

## Key numbers
- Both 32-bit and 64-bit counters discussed; commit 94d51c59f0a8.

## Methods and limits
Code not executed. No affected-distribution census or stable backport verified.
