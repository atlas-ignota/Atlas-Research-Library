---
type: "source"
kind: "standard"
title: "Investigation of Protected Electronic Information: Revised Code of Practice"
author: ["United Kingdom Home Office"]
issued: "2018-08-15"
publisher: "Home Office"
link: "https://assets.publishing.service.gov.uk/media/5ba378d540f0b605084c94cf/RIPA_Part_III_Code_of_Practice.pdf"
accessed: "2026-10-15"
tier: 1
areas: ["AI infrastructure security"]
topics: ["Compulsory evidence for incident investigations"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
license: "Open Government Licence v3.0, except where otherwise stated"
---

# Investigation of Protected Electronic Information: Revised Code of Practice
**Provenance.** August 2018 code under RIPA Part III, presented pursuant to s71(4). The GOV.UK publication record states it took effect August 15 and was last updated September 20, 2018. Key definitions, recipient selection, disclosure duties and offenses read (§§3.24–3.30,4.3–4.13,6.5–6.16,10.1–10.7); complete PDF converted. This is a different regime from IPA technical capability notices.

**Who is behind it.** Official Home Office statutory code directs authorities using protected-information powers. It explains required considerations and duties rather than measuring compliance outcomes. Crown copyright with an explicit Open Government Licence v3.0 notice, except identified third-party material.

## Facts
- The code expressly recognizes temporary session keys: "They are often ephemeral and usually unknown to their users." (§3.29). As of the August 2018 code; original official guidance about technical constraints, not proof of any particular TEE's key lifecycle. ^f1
- Applicants contemplating corporate disclosure must determine the recipient can comply (§4.5), and consult about technical ability, time, cost, disruption and security (§4.7). Quote: "technically able to meet the proposed requirement" (§4.7). As of the code; original procedural guidance. ^f2
- Split keys may require notices to enough different holders (§3.24); possession can include controlled employees or an immediately accessible third party (§3.30). Quote: "split-keys" (§3.24). As of the code; original custody/recipient rules. ^f3
- Where a recipient cannot make information intelligible without an absent key, §6.12 specifies disclosure of keys actually possessed at the relevant time; §6.16 requires available facilitative information when a former key is gone. Quote: "in his possession at a relevant time" (§6.12). As of the code; original statement of duties, not a claim all inability excuses all disclosure. ^f4
- Evidence raising lack of key possession puts the contrary burden on the prosecution "beyond reasonable doubt" (§10.5). Temporary impracticability is a defense only with disclosure as soon as practicable (§10.6). As of the code; original guidance; not a fresh review of every subsequent statutory amendment. ^f5

## Views
- The Home Office instructs officials to weigh collateral intrusion and business effects when demanding a key that could unlock other material (§§6.5–6.7). It allows considerations of trust, timeliness and practicality to justify key disclosure rather than recipient-supplied plaintext, with the required authority. ^v1

## Summary
The code explicitly treats recipient capability and key custody as prerequisites to a useful demand. It distinguishes long-term and session keys, recognizes ephemeral keys that users may never know, and describes procedures for corporate recipients and split-key systems. Before imposing a corporate disclosure requirement, officials must determine the firm can comply; consultation should address practical ability, disruption, security, time and cost.

The duties are more nuanced than simply requiring plaintext in every case. When the recipient lacks the protected information or cannot decrypt without a key outside its possession, section 6.12 specifies a duty to disclose a key it does possess. Someone who no longer possesses a formerly held key can still be required to disclose information that helps recover it or make the material intelligible. A requirement can therefore reach useful recovery information without proving that recovery will succeed. The offense provisions also distinguish knowingly failing to comply, lack of possession and a temporary inability followed by prompt eventual compliance.

A notice cannot itself demonstrate that a party can recover a destroyed ephemeral hardware key. But the code also prevents a simplistic inference that any provider assertion of not holding a key ends investigation: control over employees, accessible custodians, shares and recovery information can matter. None of these passages establishes a confidential-GPU export mechanism. The separate Apple controversy concerns IPA capability notices, so these rules should not be silently transferred to that dispute.

## Key numbers
- August 15, 2018 effective date per [GOV.UK publication history](https://www.gov.uk/government/publications/code-of-practice-for-investigation-of-protected-electronic-information).
- Section 3.24 covers sufficient shares, without a fixed threshold; §4.7 supplies no universal compliance deadline. No empirical time-to-decryption series.

## Methods and limits
Primary statutory guidance, with inspected sections stated above. Historical edition remains linked by GOV.UK as of access. Does not independently verify current notice practice, all amendments, or particular hardware feasibility.
