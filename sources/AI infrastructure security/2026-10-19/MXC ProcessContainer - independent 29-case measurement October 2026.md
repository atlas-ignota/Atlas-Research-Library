---
type: "source"
kind: "post"
title: "MXC のポリシーは、何を拒否するのか――ファイル、環境変数、ネットワークを、Windows 11 の ProcessContainer で 29 ケース測った"
author: ["タネ"]
issued: "2026-10-18"
publisher: "note"
link: "https://note.com/tane_log/n/n4e456b55c0ac"
tier: 2
accessed: "2026-10-19"
areas: ["AI infrastructure security"]
topics: ["MXC and OpenShell containment contracts"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: unreviewed
standing: noncanonical
---

# MXC のポリシーは、何を拒否するのか――ファイル、環境変数、ネットワークを、Windows 11 の ProcessContainer で 29 ケース測った

**Provenance.** Japanese original read via fetch-source. Page date is October 18, 2026 at 17:24; the author states acquisition/testing date in JST. English explanations here are paraphrases; quotations retain the original Japanese or literal English result lines. No DOI/arXiv identifier or separate replication package found in the article read.

**Who is behind it.** Self-described employed engineer publishing as タネ (Tane), with Python/personal-development experience and mainly Docker measurements. The employer is not named, so organizational independence and funding are not established. This is a pseudonymous, self-published external test; no independent audit or security-specialist credential checked.

## Facts

- The tested environment is "Windows 11 Pro 25H2(ビルド 26200.9711)、@microsoft/mxc-sdk 1.0.1" with ProcessContainer (結論). As of October 18, 2026 JST; original tester report. The methods divide 29 request cases into nine file, two environment and eighteen network cases. ^f1
- F7 reports "F7 exit 1, stdout: '' deniedPaths: read a file inside the denied folder (granted parent)"; F6 successfully reads the adjacent non-denied child (ファイルの結果). Same date; original dummy-file test with an allowlisted-parent/denied-child control, not a filesystem-escape attempt. ^f2
- E1 reports "stdout: '[%DUMMY_HOST_SECRET%]'" while E2 reports "stdout: '[DUMMY-ENV-VALUE]'" (環境変数の結果). Same date; original dummy environment-variable result. E2 explicitly supplies the variable with inheritDefaultEnvironment true; it does not establish that every host credential source is inaccessible. ^f3
- N10 reports "N10 connected loopback, egress default deny with no rule, ingress.hostLoopback allow" (ネットワークの結果). Same date; original host-local test, consistent with separate host-loopback control rather than evidence that internet egress policy was bypassed. ^f4
- Limitations include "ポリシーの突破や回避。試していません" (測っていないこと): no policy escape/evasion attempted. Other hosts/internet, UI policy, other backends, child processes and denial-capture/audit modes are expressly untested (same section). Same date; original scope statement. ^f5

## Views

- Tane advises confirming behavior on the actual backend and withholding hostLoopback allow if host services should remain inaccessible (ポリシーを書くときの指針). Reasoning is limited to observed cases; no general MXC production-safety endorsement. ^v1

## Summary

The author passes commands and policies to the SDK and records exit codes, output and host-side file creation. File results distinguish absent grants, read-only access, read/write grants and denied children under allowed parents; a positive control permits the same previously unreadable file. Directory enumeration is refused even when direct file reading succeeds. A dummy host-process environment variable is absent until explicitly supplied.

The network matrix uses only a server on the same host, addressed through loopback or the host's LAN address. In the tested requests, hostLoopback permission determines connectivity, including one connection with egress deny and no egress allow rule. The author correctly says these cases cannot independently confirm default internet-egress denial, destination-rule filtering or deny precedence. A blocked baseline may already be explained by host-loopback denial.

This is useful independent measurement of ordinary policy semantics on one host and SDK version. It is not an adversarial assessment, frontier-agent test, universal backend comparison or stopping-time measurement. The author ran an incrementally expanded suite five times and says overlapping results agreed; this is not five complete independent 29-case replications.

## Key numbers

- 29 cases = 9 file + 2 environment + 18 network requests (測り方, f1).
- One Windows build and SDK 1.0.1 (結論, f1); no reported stop latency.

## Methods and limits

cmd.exe/curl.exe, dummy content, SDK run requests and host-local server only. No hostile policy bypass, other host, credential-extraction or child-process tests. Results were read, not rerun by this lane.
