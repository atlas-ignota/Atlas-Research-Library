---
type: source
kind: article
title: "Hacker Disables More Than 100 Cars Remotely"
author: ["Poulsen, Kevin"]
issued: 2010-03-17
publisher: "WIRED"
link: "https://www.wired.com/2010/03/hacker-bricks-cars/"
accessed: 2026-10-17
tier: 2
areas: ["AI infrastructure security"]
topics: ["Product recalls and safety-stop implementation"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Hacker Disables More Than 100 Cars Remotely

**Provenance.** Original WIRED reporting, read from the article's complete helper-extracted text. Found by searching for documented starter-interrupt misuse.

**Who is behind it.** Security reporter Kevin Poulsen interviews the dealer manager and device-provider co-owner and cites a police affidavit. The latter was not independently obtained. Provider and dealer have incentives to minimize the security failure; their accounts of nighttime honking conflict. Criminal conduct is alleged at arrest, not a conviction established here.

## Facts

- More than 100 drivers had either a disable or uncontrolled horn: "cars disabled or the horns honking out of control" (opening paragraph). As of 2010-03-17; original interviews/reporting. The headline's 100 must not become 100 confirmed ignition blocks. ^f1
- Webtech Plus used dealer website commands relayed through a pager network; "The system will not stop a running vehicle" (paragraph beginning “The dealership used”). As of publication; provider/dealer description, not a reporter-controlled test. ^f2
- The ex-employee's own account was closed, but he "allegedly got in through another employee's account" (account paragraph); the accessible database covered "all 1,100 Auto Center customers whose cars were equipped with the device" (same paragraph). As of 2010-03-17; original interview allegations, not proof all 1,100 were targeted. ^f3
- Complaints ended after five days when the dealer "reset the Webtech Plus passwords for all its employee accounts" (complaints paragraph). As of publication; dealer account. Police reportedly traced logs to the suspect; affidavit not separately read. ^f4

## Views

- Provider co-owner Jim Krueger calls this the first abuse of its no-start system and describes retained credentials as the cause; no independently audited incident history supports the “first” claim. He disputes nighttime horn activation, saying it was restricted to 9 a.m.–9 p.m. ^v1

## Summary

This report concerns an alleged malicious use of an ordinary commercial repossession-control system. Webtech Plus let dealer employees select a customer's car on a website, block its ignition or activate its horn, with commands transmitted through a wireless pager network. The reported no-start function did not stop an already running vehicle. The device provider and dealer held complementary roles: the dealer selected targets through employee accounts, while Pay Technologies operated the service infrastructure.

According to the dealer manager and police-affidavit reporting, an employee laid off in February used a different employee's account after his own had been closed. He could access a database of 1,100 equipped customers, changed records, and sent disable/horn commands. More than 100 drivers experienced one or the other effect; the article does not disaggregate the two. Customers reportedly missed work, paid for towing or disconnected batteries to stop honking. Complaints stopped when the dealer reset all employee passwords, five days after the onset.

The case illustrates compromise of trigger authority rather than defeat of the vehicle-side immobilizer. Disconnecting a battery to silence a horn is not evidence that a disabled engine was restarted. The article also exposes a dispute between the dealer and vendor about the times when horns could sound. No conviction, complete command ledger or rate of ordinary versus malicious activations appears in the material read, so the episode supports a bounded incident account rather than a fleet-wide misuse probability.

## Key numbers

- >100 affected drivers, mixed horn/disable outcomes; 1,100 equipped customers accessible; five-day incident before password reset (f1, f3–f4).

## Methods and limits

- Interview-based incident reporting with an attributed police affidavit. No independent system test or follow-up legal disposition.
