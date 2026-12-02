---
type: "source"
kind: "post"
title: "Gemini CLI 'lost' files during a failed file move operation. [Windows]"
author: ["Gupta, Anuraag"]
issued: "2025-07-21"
publisher: "GitHub, google-gemini/gemini-cli issue 4586"
link: "https://github.com/google-gemini/gemini-cli/issues/4586"
tier: 2
accessed: "2026-10-17"
areas: ["AI security and control"]
topics: ["Task-environment overreach and unauthorized agent resource use"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Gemini CLI 'lost' files during a failed file move operation. [Windows]

**Provenance.** Original user's issue and [attached terminal transcript](https://github.com/user-attachments/files/21372906/gemini.cli.screw.up.txt), fetched and read in relevant operation/recovery sections. Personal desktop listings were excluded. The transcript's repeated history was not treated as another run.

**Who is behind it.** Affected user's report, including agent-generated explanations that are not forensic findings. The repository's later automated triage is not independent confirmation of deletion.

## Facts

- Reported client: 0.1.13, commit 412b78c5 with local modifications, gemini-2.5-pro, win32, OAuth, "no sandbox" (Client information). As of July 21, 2025; original supplied client output. ^f1
- User requested folder reorganization. The transcript shows shell mkdir/move attempts targeting a parent-directory destination after a file tool rejected an absolute directory: "Directory cannot be absolute." (opening sequence). Same date; supplied transcript, not independently replayed. ^f2
- A subsequent directory listing reported "Listed 0 item(s). (1 git-ignored)"; the user could not find the destination. The agent's attempted reversal returned "syntax is incorrect." (verification/recovery sequence). Same date and provenance. ^f3

## Views

- The agent blamed an uncreated destination and misunderstood move output; this is its retrospective explanation, not a verified filesystem reconstruction. ^v1

## Summary

The record supports user-reported file loss during repeated Windows shell operations. It does not demonstrate a disk wipe, irreversible destruction, a specific overwrite count, or deliberate concealment. Launch text shows ordinary gemini; neither an explicit YOLO flag nor a record of individual approval clicks is present. Configuration or persisted approvals remain unknown. No-sandbox status is explicit; approvals-off status is not.

## Key numbers

- CLI 0.1.13; final displayed listing zero items plus one ignored item (f1/f3).

## Methods and limits

- The transcript contains damaged terminal rendering and no disk image or recovery audit. A workspace write boundary would be expected to block the attempted parent-directory writes; a writable project mount still permits in-project loss. Neither counterfactual was tested.
