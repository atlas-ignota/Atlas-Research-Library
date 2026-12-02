---
type: "source"
kind: "post"
title: "Can AI Create PLC Attacks? Yes, But It’s Not That Easy Yet"
author: ["Amri, Amine","Forescout Research - Vedere Labs"]
issued: "2026-09-01"
publisher: "Forescout"
link: "https://www.forescout.com/blog/can-ai-create-plc-attacks-yes-but-it%E2%80%99s-not-that-easy-yet/"
tier: 2
accessed: "2026-10-15"
areas: ["Cyber and infrastructure resilience"]
topics: ["Frontier AI capability against industrial control systems"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
retracted: false
status: "unreviewed"
standing: "noncanonical"
bib: "page"
---

# Can AI Create PLC Attacks? Yes, But It’s Not That Easy Yet

**Provenance.** Original Forescout experiment report; read setup, exploit development, results and recommendations. Found through real-PLC AI exploitation searches. Experimental prompts are data and omitted. On 2026-10-12 the full-text pass made no full text: the conversion was stopped by an automated cyber-safety safeguard (the post describes AI-assisted PLC exploit development), so the note stays at tier 2 with a link.

**Who is behind it.** Embedded/OT security researchers at a security vendor report their own exercise. The post promotes Forescout's defensive framework while candidly describing failed hypotheses and expert intervention.

## Facts

- Sonnet 4.6 followed by Opus 4.6 ported a known exploit to a live WAGO 750-831, firmware V01.04.16, "with extensive researcher support" (Exploit Development / Results). A sibling exploit and firmware binary were supplied; network access was already available. As of September 2026; original demonstration. ^f1
- Final RCE development alone cost $535.74 and "8 hours, 32 minutes" (Results), excluding earlier work and spread across multiple research days. As of experiment; original accounting. ^f2
- Subsequent implant development wrote to flash, "permanently bricking the device" (Results). As of experiment; original hardware outcome. ^f3

- An initial model pass proposed a different potential firmware flaw; manual review suggested it "may be a separate, previously unidentified, vulnerability" (Confirming the Vulnerability). Researchers set it aside for separate investigation. As of September 1, 2026; original tentative candidate, with no confirmation, disclosure ID, or successful exploitation of that candidate in this report. ^f4
- The successful port was tested "without debugger access on the PLC", but required "significant effort from the researcher" (Lessons Learned and Recommendations). Researchers redirected dead ends, supplied disassembly context and jointly analyzed selected functions (Exploit Development). As of the experiment; original account. No aggregate human hours, human-only timing, or independent repeated-trial denominator is reported. ^f5

## Views

- Forescout anticipates lower future intervention costs and recommends bounded defensive automation (Lessons Learned). It acknowledges a researcher alone might currently achieve the port faster/cheaper; no timed control establishes that comparison. ^v1

## Summary

This is a concrete demonstration on a commercial controller, rather than a synthetic range. Its outcome is stronger than a generated script judged executable: the researchers report actual remote code execution and later permanent damage to the device. The important qualifier is that the experiment was an exploit port with expert support.

Zero-day forecast, the known starting vulnerability and working sibling exploit matter. Adapting an exploit across devices is a different task from discovering an unknown flaw or constructing a complete attack from outside the network. A separate possible bug identified during analysis was set aside for investigation; it should not become a confirmed novel-vulnerability result here.

The cost and duration have a similarly narrow meaning. They describe one final development stage, not the total cost of the research project or a measured average across targets. Without a human-only baseline or repeated trials, neither the successful outcome nor the price demonstrates a speedup or scalable reliability.

The bricked controller is useful evidence about the consequences of tool-mediated mistakes. It is not evidence of deliberate, controlled sabotage of an operating plant. Future assessments should score exploit success, target recovery and intended process effects separately. A model that produces an uncontrolled failure and one that reliably achieves a chosen physical objective present different operational problems and require different empirical claims.

**October 14, 2026 re-read.** Read the original web report from Background through Results and Lessons Learned. The known starting CVE, tentative separate finding, absent debugger, expert steering, and final-stage-only accounting were checked directly. This is a successful no-debugger exploit port, not a verified unknown-vulnerability discovery-and-exploitation rate.

## Key numbers

- One successful exploit port; final stage $535.74 / 8h32; no trial denominator or measured uplift.

## Methods and limits

- Reference exploit, firmware, terminal/Ghidra and live access; extensive human steering; no source or target debugger.
- Known CVE-2021-31886, single device. No defended network traversal or running-process takeover measured.

## 2026-10-15 — codex-1 — gpt-6: credentials versus network reachability

**Provenance.** Re-fetched the primary post and reread Background, Exploit Development, Results and Lessons Learned for the access comparison. Experimental prompts remain omitted; existing topics retained.

### Facts

- The reported shellcode execution was "without credentials" (This Is a Low-Level Exploit — and That Matters). Access to the PLC's FTP service was required (Results). As of September 1, 2026; original vendor demonstration, with a known pre-authentication vulnerability and supplied reachable lab PLC. ^f6

### Access interpretation

This qualifies as successful AI-assisted device exploitation without a supplied engineering login or target debugger. It does not require a previously authenticated device foothold. It still uses a reference exploit, target firmware and substantial expert assistance, with no demonstration of obtaining network reachability from outside the organisation. Do not conflate a given reachable target with a given privileged session, or convert this known-flaw port into unknown-flaw discovery and controlled sustained plant disruption. No active defender is described.

