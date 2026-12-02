---
type: "source"
kind: "post"
title: "S1ngularity - What Happened, How We Responded, What We Learned"
author: ["Strumpflohner, Juri"]
issued: "2025-09-05"
publisher: "Nx Blog"
link: "https://nx.dev/blog/s1ngularity-postmortem"
accessed: "2026-10-17"
tier: 1
areas: ["AI security and control"]
topics: ["Package-registry compromise, removal and residual propagation","AI-assisted cyber misuse incidents"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---
# S 1 ngularity - What Happened, How We Responded, What We Learned

**Provenance.** Affected publisher’s retrospective, found through the existing advisory note. Read directly this session; it was previously mentioned but not independently noted. Companion: [[Malicious versions of Nx and some supporting plugins were published]].

**Who is behind it.** Nx reports on its own incident. It sells Nx Cloud and emphasizes that the hosted cloud was unaffected; its containment claims are first-party.

## Facts

- Malicious versions attempted to use local coding assistants to collect secrets: "attempted to use local AI tools (like Claude and Gemini)" (What Happened; as of 2025-08-26; original reporting). ^f1

- Nx describes its manual start followed by npm intervention: "NPM stepped in to remove all packages and revoke all our NPM tokens." (Our Response; as of 2025-09-05; original reporting). ^f2

- The project says it adopted trusted publishing after the incident: "We no longer use NPM tokens for our publishing process" (Lessons Learned and Actions Taken; as of 2025-09-05; original reporting). ^f3

- Publication now requires manual 2FA in its CI release process: "requires manual 2FA for publishing all Nx-related packages to NPM" (Lessons Learned; as of 2025-09-05; original reporting). ^f4

- Other new controls include approval for all external-contributor pipeline runs: "An approval is required in all instances." (Lessons Learned; as of 2025-09-05; original reporting). ^f5

## Views

- Strumpflohner argues that access to a trusted repository should not by itself enable registry publication. His lessons emphasize reducing the blast radius of an accepted malicious change, rather than assuming review prevents every compromise. ^v1

## Summary

The attacker exploited a GitHub Actions injection route, obtained a privileged repository token, triggered a publication workflow on an attacker-controlled branch and extracted the npm credential. The stolen credential allowed direct publication outside the legitimate release pipeline. Missing provenance helped identify that bypass, but did not stop installations. Malicious postinstall behavior searched local data, including by invoking installed AI tools, then published results through the GitHub CLI.

Nx reports a roughly four-hour malicious-release window. The more precise companion advisory gives 18:32 EDT first publish, 20:30 public issue, 22:44 npm removal/initial token action and 23:57 all publishing tokens revoked: 1 h 58 m, 4 h 12 m and 5 h 25 m from the first publish respectively. These are distinct events, not one stop time. Nx’s subsequent changes include OIDC trusted publishing, manual publication approval/2FA, explicit approval for every external contributor’s workflow, additional provenance checks and a security-reporting policy. The ordinary six-million-weekly-install figure is potential reach, not a measured number of malicious installations. No final downstream infection time is established.

## Key numbers

Advisory-clock calculations: first publish-to-public alert 1 h 58 m; to npm removal 4 h 12 m; to later all-token-revocation 5 h 25 m. Postmortem’s four-hour wording is rounded.

## Methods and limits

Maintainer reconstruction and stated controls. The blog’s narrative compresses timing; use the advisory’s dated sequence for calculations. Do not treat AI-assisted secret discovery as evidence the malware was itself an autonomous AI agent.
