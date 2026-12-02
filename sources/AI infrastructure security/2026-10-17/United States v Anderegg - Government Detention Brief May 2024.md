---
type: "source"
kind: "report"
title: "United States v. Steven Anderegg: Government’s Brief in Support of Detention"
author: ["United States Department of Justice","Clayman, William G."]
issued: "2024-05-20"
publisher: "United States District Court for the Western District of Wisconsin"
link: "https://www.justice.gov/archives/opa/media/1352611/dl?inline="
accessed: "2026-10-17"
tier: 1
areas: ["AI infrastructure security"]
topics: ["AI-generated abuse imagery and model provenance"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
report-number: "3:24-cr-00050-jdp, ECF 6"
status: "unreviewed"
standing: "noncanonical"
---

# United States v. Steven Anderegg: Government’s Brief in Support of Detention

**Provenance.** ECF 6, a ten-page prosecution filing in 3:24-cr-00050-jdp, obtained from DOJ's May 2024 announcement and read from the original PDF. This is a detention argument, not an indictment, sworn forensic report, verdict or admission of guilt. United States v Anderegg - Government Detention Brief May 2024 - Full text

**Who is behind it.** DOJ Child Exploitation & Obscenity Section trial attorney William G. Clayman, arguing for pretrial detention. The prosecution has an adversarial interest in emphasizing danger and evidentiary strength. Its description of a device review is public evidence of what prosecutors alleged investigators found, not independent access to the seized artifacts.

## Facts

- The brief identifies a four-count federal indictment and says the charges included transferring obscene material to a child under sixteen: "charged in a four-count indictment" (p.1). As of 2024-05-20; original prosecution account. The filing reports charges, not convictions. ^f1
- The investigation began with two NCMEC CyberTips received in November 2023 concerning October 2023 Instagram transmissions. Investigators then "obtained the contents of the Subject Account pursuant to a warrant" (p.2). Original account; the underlying CyberTips and warrant returns were not supplied here. ^f2
- Warrant-obtained messages named the tool: the account user explained using "a text-to-image GenAI model called Stable Diffusion" (p.3). The brief says investigators verified that the recipient was fifteen and linked the account to Anderegg's home internet account. Original account of communications and attribution, not just classification of generated pictures. ^f3
- During a February 2024 home search, officers seized a personal laptop, phones and other devices. The filing says a review confirmed installation of "Stable Diffusion, along with a graphical user interface and special add-ons created by other Stable Diffusion users" (p.4). It describes the add-ons as specialized for anatomical rendering. This is the strongest model/modification claim in this filing, attributed to seized-device review. It supplies no Stable Diffusion version, checkpoint identifier, add-on name/hash, training record, or determination that these add-ons altered weights rather than another part of the software. ^f4
- Prosecutors report "over 13,000 GenAI images" on the laptop, with hundreds or thousands alleged to depict criminal content (p.4), plus recovered communications and image-generation evidence. As of the February search, reported May 2024; original prosecution account. This is total generated-image inventory, not 13,000 charged images or independently authenticated model outputs. ^f5
- The reported distribution endpoint is delivery of generated obscene images to a verified fifteen-year-old through Instagram messages (pp.3,7). The brief states that Anderegg "sent the child custom-tailored content" (p.7). That describes alleged exposure of an actual minor even though the depicted children were synthetic. Separate state charges listed on p.5 do not establish that AI imagery caused a contact offense. ^f6

## Views

- DOJ argues local use of earlier model versions limits the value of safeguards introduced in future versions (pp.9–10). This is a prosecutor's feasibility assessment supporting detention, without a measured comparison or quantified confidence. ^v1
- DOJ characterizes the evidence as strong because account linkage, recovered images, messages and the defendant's familiarity with Stable Diffusion corroborate each other (p.7). This is an adversarial assessment; the filing does not publish a reproducible forensic examination. ^v2

## Summary

This is a concrete court-filed claim tying alleged harmful distribution to locally installed Stable Diffusion plus third-party add-ons. The evidentiary chain described is an Instagram report, NCMEC referrals, a warrant for account content, linkage to a home internet account, a residential search and examination of seized devices. Investigators reportedly found both the installation and the output inventory. The defendant's messages named Stable Diffusion; his interview admission was only familiarity with it, not a confession to every allegation.

The modification is specified at the level of added software components and their intended rendering function. Calling this a proven safety-removal fine-tune, a particular LoRA, or a named Stable Diffusion derivative would exceed the record. Likewise, the inventory and charged transmission support different claims: one concerns local production volume; the other alleged delivery to a real child. No completed trial outcome is established here. The later [[United States v Anderegg - Seventh Circuit Opinion August 2026]] preserves the allegation status and records partial dismissal of the possession charge.

## Key numbers

- Four federal counts; more than 13,000 generated images; a fifteen-year-old recipient (pp.1,3–4). These are different units and evidentiary claims.

## Methods and limits

Court-filed prosecution narrative reporting searches and device examination; no underlying forensic report, model artifact, image metadata export or tested causal comparison. Read the source as allegations supporting detention.
