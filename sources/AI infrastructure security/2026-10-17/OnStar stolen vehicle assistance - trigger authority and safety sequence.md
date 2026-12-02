---
type: source
kind: webpage
title: "Stolen Vehicle Assistance: How OnStar helps keep your ride safe"
author: ["OnStar"]
issued: 2023-03-17
publisher: "OnStar / General Motors"
link: "https://www.onstar.com/tips/stolen-vehicle-assistance-helps-stop-thieves"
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

# Stolen Vehicle Assistance: How OnStar helps keep your ride safe

**Provenance.** Manufacturer's operational explainer, read in full body text from fetch-source; found through an OnStar trigger-authority search.

**Who is behind it.** GM's OnStar service describing its own product. Marketing account with favorable examples and no independent performance audit, command logs or published error counts.

## Facts

- The stated initiation is theft reporting followed by subscriber contact: "After reporting the vehicle stolen to law enforcement, contact an OnStar Advisor" (“Locating your vehicle”). As of 2023-03-17; original vendor-described procedure. ^f1
- For a parked vehicle, the advisor uses Remote Ignition Block "to prevent the engine from being restarted" (“Recovery”). As of publication; vendor capability claim, not a count of invocations. ^f2
- For a moving vehicle, police first confirm it is in sight; then the advisor can flash lights for identification. Slowdown follows "When authorities confirm conditions are appropriate" (“Recovery”). As of publication; vendor procedure assigns on-scene safety judgment to authorities and command execution to the advisor. ^f3
- Slowdown "gradually slows the vehicle to an idle speed" (“Recovery”). As of publication; original vendor description, not an instant engine cutoff or proof every GM model supports it. ^f4

## Views

- OnStar promotes the combination of trained advisors, technology and police partnerships as improving recovery. No causal theft-reduction estimate or complete recovery denominator accompanies this claim. ^v1

## Summary

OnStar describes two distinct means of limiting a stolen vehicle's use. Remote Ignition Block prevents an engine from being restarted after it is parked and turned off. Stolen Vehicle Slowdown reduces a moving vehicle to idle speed through a controlled recovery sequence. Treating both as a generic “kill switch” loses the difference between a no-start command and intervention during driving.

The published allocation of authority is layered. The owner reports the theft to police and then contacts OnStar. An advisor can use GPS to locate the vehicle and pass information to authorities. For a moving vehicle, police must confirm visual contact, and the advisor can flash its lights for verification before authorities confirm suitable conditions for slowdown. The advisor executes the service command; law enforcement supplies the safety decision in the stated procedure. These steps are a manufacturer's description of operating policy, not evidence that the backend cryptographically requires each approval.

The page includes favorable customer stories but no complete count of no-start commands, slowdown commands, unsuccessful commands, false theft reports, compromised accounts, unsafe activations or successful bypasses. Its national vehicle-theft statistic concerns all US vehicles and is not an OnStar effectiveness measure. The source is therefore useful for designed capability and intended trigger rules; an independently reported invocation is recorded separately in [[OnStar disabled stolen Malibu - Nashville report March 2024]]. Public guidance alone cannot establish whether the same controls survive lost connectivity, tampering or prolonged custody by a technically capable thief.

## Key numbers

- No service-specific trigger or bypass count is supplied.

## Methods and limits

- Vendor procedure and marketing examples. No backend authorization audit, fleet denominator or physical-circumvention study.
