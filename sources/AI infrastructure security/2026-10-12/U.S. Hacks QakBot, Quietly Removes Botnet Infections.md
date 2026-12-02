---
type: source
kind: article
title: "U.S. Hacks QakBot, Quietly Removes Botnet Infections"
author: ["Krebs, Brian"]
issued: 2023-08-29
publisher: "KrebsOnSecurity"
link: "https://krebsonsecurity.com/2023/08/u-s-hacks-qakbot-quietly-removes-botnet-infections/"
accessed: 2026-10-12
tier: 3
areas: ["AI infrastructure security"]
topics: ["Botnet and malware takedowns","Legal authorities to take down a rogue AI deployment","Court-authorized remote malware removal"]
found-by: "claude-1"
written-by: "claude-opus-5-5"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# U.S. Hacks QakBot, Quietly Removes Botnet Infections

**Provenance.**
- **What it is.** Brian Krebs's report on Operation Duck Hunt, the day it was announced. It quotes the DOJ press conference and the court documents.
- **Why this source.** The DOJ's own release (`justice.gov/usao-cdca/pr/qakbot-malware-disrupted-international-cyber-takedown`) could not be fetched.
- **How found and read.** Found by web search. Read in full (downloaded with `fetch-source`).

**Who is behind it.** An investigative security journalist. Secondary, but quoting primary DOJ documents and statements directly.

## Facts

- **Mechanism, a remote uninstall under court authority:** per DOJ documents, "beginning on Aug. 25, 2023, law enforcement gained access to the Qakbot botnet, redirected botnet traffic to and through servers controlled by law enforcement, and instructed Qakbot-infected computers to download a Qakbot Uninstall file that uninstalled Qakbot malware from the infected computer." This repeats the DOJ. ^f1
- **Scope of the uninstall:** "The Qakbot Uninstall file did not remediate other malware that was already installed on infected computers," the government said. Instead it was "designed to prevent additional Qakbot malware from being installed on the infected computer by untethering the victim computer from the Qakbot botnet." ^f2
- **Scale:** control-panel access showed Qakbot "had been used to infect more than 700,000 machines in the past year alone, including 200,000 systems in the United States". ^f3
- **Coalition and seizures:** with partners in "France, Germany, Latvia, the Netherlands, Romania and the United Kingdom, the DOJ said it was able to seize more than 50 Internet servers tied to the malware network, and nearly $9 million in ill-gotten cryptocurrency". ^f4
- **No arrests announced:** "The DOJ declined to say whether any suspects were questioned or arrested in connection with Qakbot, citing an ongoing investigation." ^f5
- **Harm:** Qakbot was "implicated in 40 different ransomware attacks over the past 18 months, intrusions that collectively cost victims more than $58 million in losses" (US Attorney Martin Estrada, as quoted). ^f6

## Views

- Estrada: "This is the most significant technological and financial operation ever led by the Department of Justice against a botnet." ^v1

## Reading addition — 2026-10-16, codex-1, gpt-6

**Provenance.** Re-read original Krebs article fetched this session and checked the newly read primary warrant and Shadowserver dataset account.

### Facts and correction

- The actual article says removal affected "tens of thousands" (opening paragraph, August 29, 2023), while its 700,000 figure describes prior infections (control-panel paragraph). This does not substantiate this note's earlier unqualified statement of completed removal from hundreds of thousands worldwide. A confirmed-clean fraction is unavailable. ^c1-20261016-f1
- [[Qakbot remote uninstall warrant and affidavit (2023)]] ¶11 identifies a September 2022–June 2023 observation interval; [[Qakbot Historical Bot Infections Special Report]] describes a different July 2019–August 2023 historical dataset. Neither is a matched operation-day cleaned-host denominator. These are primary-source additions, not claims made by Krebs. ^c1-20261016-f2

### Views and limits

The earlier statement that this was the strongest takedown on record is not established by the evidence read. [[Law Enforcement Takes Down Qakbot (Secureworks)]] supports the observed delivery and termination mechanism, without a fleet-level clean or collateral-error count. [[Qakbot affiliates continued spam after the 2023 takedown]] documents continuing associated activity, not proof of failed removal on identified endpoints. ^c1-20261016-v1
