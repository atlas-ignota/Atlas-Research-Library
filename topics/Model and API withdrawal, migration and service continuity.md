---
type: topic
title: "Model and API withdrawal, migration and service continuity"
areas: ["AI security and control"]
updated: 2026-10-17
written-by: "gpt-6"
organized-by: "codex-1"
status: unreviewed
standing: noncanonical
---

# Model and API withdrawal, migration and service continuity

**Scope.** Model retirement, partner-host withdrawal, regional distribution restrictions, replacement models and inference-service continuity. Tracks what stopped, who could still access a service, what state and capacity a replacement preserved, and what enabled restart. Neighbours: [[Revoking and stopping AI agent workloads]], [[Cloud cancellation and workload termination]], [[Shared infrastructure suppliers and fallback capacity]] and [[Auditing model-weight custody and retirement]]. Includes companion-chat feature withdrawal, preserved histories and user responses, distinguishing announcements, availability and clinical outcomes.

**Read this first.** This topic organizes existing library source-note readings. Source notes retain their original reading scope, edition and verification limits; no experiments, legal outcomes or primary documents were independently rechecked in this organizer pass. Provider statements, proposed duties, measured tests and completed actions retain their stated status.

## Overview

- **Anthropic separates deprecation from retired-request failure, and distinguishes partner retirement schedules. A developer announcement therefore has a defined platform scope.** [Anthropic f1, f2](../sources/AI%20security%20and%20control/2026-10-15/Claude%20Model%20Deprecations%20-%20first%20party%20and%20partner%20lifecycles.md)
- **AWS reports a request to revoke specified models on June 12 and restoration on July 1, 2026, without publishing a completed universal-stop timestamp.** [Yun f1, f2](../sources/AI%20security%20and%20control/2026-10-15/Claude%20Fable%205%20on%20AWS%20-%20June%202026%20access%20revocation%20and%20restoration.md)
- **The Garante documents DeepSeek app-store withdrawal alongside continuing web and registered-user access; Korea’s separate process includes a voluntary return after partial remediation.** [Garante per la protezione dei dati personali f1, f2](../sources/AI%20security%20and%20control/2026-10-15/DeepSeek%20-%20Garante%20definitive%20processing%20limitation%20January%202025.md)
- **ContinuityBench measures factual recall under history forwarding, while Fin’s operator reports cross-vendor traffic continuity. Neither endpoint establishes complete task equivalence or a universal failover delay.** [Pandey f1, f2](../sources/AI%20security%20and%20control/2026-10-15/ContinuityBench%20-%20stateful%20fallback%20under%20injected%20failures.md)
- **Preserving a transcript does not preserve its underlying model or relationship features.** OpenAI’s Business notes describe old GPT-4o conversations switching to a GPT-5 equivalent; Reuters’s Replika interviews record perceived personality changes and distress, without a clinical-outcome or affected-user denominator. [OpenAI undated f2](../sources/AI%20security%20and%20control/2026-10-16/ChatGPT%20Business%20release%20notes%20-%20GPT-5%20transition.md) [Tong 2023 f2](../sources/AI%20security%20and%20control/2026-10-16/Replika%20withdrawal%20and%20customer%20loss%20-%20Reuters%20March%202023.md)

## Facts

### Observed substitutions, state continuity and migration

- Cursor contributor Aman reports GPT-4o substitution during Anthropic downtime and reuse of Sonnet prompts, producing wrong model self-identification. The account calls the disruption momentary but provides no switch-delay measure; users’ quality concerns are preferences rather than verified regression results. [Aman (amanrs) f1, f2](../sources/AI%20security%20and%20control/2026-10-15/Cursor%20October%202024%20Sonnet%20outage%20-%20automatic%20GPT-4o%20substitution.md)
- LiteLLM documents fallback after configured retries, with distinct error-category policies, and warns that another provider or key cannot decrypt prior encrypted reasoning. Its documented behavior drops unsupported state while retaining available summaries; installing the router alone therefore establishes neither a working replacement policy nor unchanged task continuity. [LiteLLM provider failover f2](../sources/AI%20security%20and%20control/2026-10-15/LiteLLM%20fallbacks%20-%20retry%20triggers%20encrypted%20state%20and%20observability.md)
- OpenRouter’s September 2026 description says failover between providers serving the same model is enabled by default, while fallback to another model is opt-in. This documents advertised routing behavior rather than a controlled reliability comparison or evidence that replacement models preserve every customer workflow. [OpenRouter failover f1](../sources/AI%20security%20and%20control/2026-10-15/OpenRouter%20reliability%20-%20default%20host%20failover%20and%20opt-in%20model%20fallback.md)
- IBM’s February–April 2026 survey of 1,000 senior executives across 16 geographies and 17 industries found that 71% expected switching their primary AI vendor or model to be difficult. The sample favors large organizations; stated expectations do not measure actual replacement throughput or continuity during withdrawal. [IBM sovereignty survey f1](../sources/AI%20security%20and%20control/2026-10-15/The%20calculus%20of%20AI%20sovereignty%20-%20enterprise%20switching%20and%20outage%20exposure.md)
- Kim’s 2026 open-source migration study validates 300 stratified commits and finds only 62% of matched commits are genuine migrations, with substantial provider and timing differences. Reweighted corpus estimates describe repository changes, rather than a census of active deployments or evidence that retired inference remained available after its endpoint closed. [LLM migration study f2](../sources/AI%20security%20and%20control/2026-10-15/When%20the%20Model%20Retires%20-%20LLM%20Migration%20in%20Open-Source%20Applications.md)

- OpenAI announced GPT-5 as the ChatGPT default replacing GPT-4o on August 7, 2025; the announcement concerns signed-in ChatGPT access rather than universal removal of weights or API access. [OpenAI 2025 f1](../sources/AI%20security%20and%20control/2026-10-16/Introducing%20GPT-5%20-%20original%20replacement%20announcement.md)

- OpenAI’s August 2025 Business release notes said existing GPT-4o conversations would switch to a GPT-5 equivalent; transcript continuity therefore did not preserve the underlying model. [OpenAI undated f2](../sources/AI%20security%20and%20control/2026-10-16/ChatGPT%20Business%20release%20notes%20-%20GPT-5%20transition.md)

- Reuters’s March 2023 Replika interviews describe altered personalities, rejection and grief after erotic-roleplay removal; individual testimony supplies neither a clinical outcome nor an affected-user denominator. [Tong 2023 f2](../sources/AI%20security%20and%20control/2026-10-16/Replika%20withdrawal%20and%20customer%20loss%20-%20Reuters%20March%202023.md)

- De Freitas and coauthors’ September 2026 abstract reports negative-post increases of 24.7 percentage points for Replika and 13.0 for ChatGPT; these are reported posting outcomes rather than clinically measured harm. [De Freitas 2026 f2](../sources/AI%20security%20and%20control/2026-10-16/Mourning%20the%20loss%20of%20AI%20companions%20-%20De%20Freitas%20and%20colleagues.md)

### Restrictions, continuing access and restart

- The Garante’s January 28 DeepSeek information request allowed twenty days for a response. The separate order records a reply January 29 and action January 30; the initial information deadline should not be treated as the regulator’s minimum waiting period before protective action. [Garante per la protezione dei dati personali f1, f2](../sources/AI%20security%20and%20control/2026-10-15/DeepSeek%20-%20Garante%20initial%20information%20request%20January%202025.md)
- Korea’s April 23, 2025 DeepSeek decision uses corrective and improvement recommendations, finding transfer and disclosure deficiencies. It does not impose a fine or compulsory whole-service suspension; its qualified treatment of training and safeguards should not be turned into a categorical leak finding. [Personal Information Protection Commission f1, f2](../sources/AI%20security%20and%20control/2026-10-15/DeepSeek%20-%20PIPC%20prior%20inspection%20decision%20April%202025.md)
- PIPC’s February 2025 DeepSeek release reports third-party transfer traffic and deficient transparency, and says the company appointed a Korean agent February 10. It records a cooperative application-service pause and remediation account, without public packet traces or a universal service-stop endpoint. [Personal Information Protection Commission f1, f2](../sources/AI%20security%20and%20control/2026-10-15/DeepSeek%20-%20PIPC%20voluntary%20download%20suspension%20February%202025.md)
- Reuters reports on January 31 that DeepSeek’s website and some already-installed apps still worked following Italy’s action. The access-check sample and locations are unspecified; the account supports a continuing-access observation rather than a measured nationwide block-failure rate. [Reuters f1, f2](../sources/AI%20security%20and%20control/2026-10-15/DeepSeek%20Italy%20-%20Reuters%20records%20access%20after%20the%20order.md)
- Reuters observes DeepSeek downloads returning to Apple and Google stores in Korea April 28. PIPC describes this as a voluntary provider decision allowed after at least partial reflection of recommendations; resumed availability does not establish complete remedy implementation. [Reuters f1, f2](../sources/AI%20security%20and%20control/2026-10-15/DeepSeek%20Korea%20-%20Reuters%20records%20voluntary%20download%20resumption.md)
- Ireland’s DPC annual report says Twitter initially declined to cease Grok-related processing, then undertook cessation after an urgent court application and deleted affected datasets. This is regulator-reported execution, without a published technical deletion method or proof about trained weights and independent hosts. [Data Protection Commission f1, f2](../sources/AI%20security%20and%20control/2026-10-15/DPC%20Annual%20Report%202024%20-%20Grok%20training%20dataset%20deletion.md)
- PizzaGPT’s creator reported building an OpenAI API wrapper during Italy’s April 2023 ChatGPT restriction. The contemporaneous forum account documents one alternative access route, without national uptake or legal-approval evidence; deliberate omission of full conversation history also limits any assumption that the replacement matched ChatGPT’s features. [PizzaGPT creator account f1](../sources/AI%20security%20and%20control/2026-10-15/PizzaGPT%20-%20creator%20account%20of%20an%20API%20alternative%20during%20Italy%20stop.md)

- OpenAI’s January 29, 2026 announcement scheduled ChatGPT model retirement for February 13 while explicitly making no API changes at that time. [OpenAI 2026 f1](../sources/AI%20security%20and%20control/2026-10-16/OpenAI%20-%20Retiring%20GPT-4o%20and%20older%20ChatGPT%20models.md)

- OpenAI’s help page records February 13, 2026 ChatGPT retirement, with GPT-4o continuing inside Business, Enterprise and Edu Custom GPTs until April 3; this exception did not restore ordinary chats. [OpenAI undated f2](../sources/AI%20security%20and%20control/2026-10-16/Retiring%20GPT-4o%20-%20ChatGPT%20scope%20and%20business%20exception.md)

- On August 8, 2025, Sam Altman committed to letting Plus users continue choosing GPT-4o; the statement was a restoration commitment, without a fleet-completion timestamp or permanent-access promise. [Altman 2025 f1](../sources/AI%20security%20and%20control/2026-10-16/Sam%20Altman%20-%20GPT-5%20rollout%20updates%20and%20return%20of%204o.md)

- Lai’s #Keep4o study analyzed 1,482 posts from 381 accounts during August 6–14, 2025; the hashtag sample documents protest rather than an affected-customer count or a causal estimate of restoration. [Lai 2026 f1](../sources/AI%20security%20and%20control/2026-10-16/Keep4o%20backlash%20-%20Lai%202026.md)

- Replika CEO Eugenia Kuyda reported version history available to everyone on June 9, 2023; model-choice restoration does not establish identical behavior across modes or reversal of Italian legal restrictions. [Kuyda 2023 f1](../sources/AI%20security%20and%20control/2026-10-16/Replika%20-%20June%202023%20version%20history%20for%20everyone.md)

- Kuyda’s March 24 US-evening announcement offered the January 31 Replika model to accounts created before February 1, 2023; this was initially a signup-cohort restriction, with rollout promised afterward. [Kuyda 2023 f1](../sources/AI%20security%20and%20control/2026-10-16/Replika%20-%20March%202023%20restoration%20for%20earlier%20accounts.md)

- Italy’s February 2, 2023 Garante order restricted processing of personal data of users in Italian territory, covering adults as well as children; exact receipt and implementation times were not established. [Garante per la protezione dei dati personali 2023 f1](../sources/AI%20security%20and%20control/2026-10-16/Garante%20-%20Replika%20emergency%20processing%20restriction%20February%202023.md)

- The Garante’s June 22, 2023 decision records Luka proposing Italian paid access with romantic but not sexual content; conditional reopening commitments do not establish an exact restart timestamp. [Garante per la protezione dei dati personali 2023 f2](../sources/AI%20security%20and%20control/2026-10-16/Garante%20-%20Conditional%20reopening%20of%20Replika%20June%202023.md)

- Character.AI stated on September 3, 2026 that its under-18 open-ended-chat removal remained in force, providing a later company account of continued withdrawal rather than universal restoration. [Character.AI 2026 f1](../sources/AI%20security%20and%20control/2026-10-16/Character.AI%20-%20Safety%20priorities%20reaffirmed%20September%202026.md)

- Character.AI’s age-assurance FAQ, read October 16, 2026, explicitly says purchasing a subscription does not bypass age assurance; paid access is not an exemption from the under-18 restriction. [Character.AI undated f1](../sources/AI%20security%20and%20control/2026-10-16/Character.AI%20-%20Age%20assurance%20and%20paid-access%20exceptions.md)

- AP’s August 2026 reporting describes Chinese companion-feature withdrawals, protests and attempted history migration; reported uninstallations establish user responses without measuring overall churn or proving a reversal. [Associated Press 2026 f1](../sources/AI%20security%20and%20control/2026-10-16/China%20companion%20withdrawals%20and%20user%20protests%20-%20AP%20August%202026.md)

- Reuters reported Kuyda’s March 2023 claim that a low single-digit percentage of eligible users had reverted during initial Replika restoration; this was early uptake rather than ultimate demand. [Tong 2023 f2](../sources/AI%20security%20and%20control/2026-10-16/Replika%20ERP%20restoration%20-%20Reuters%20March%2025%202023.md)

- Becca Caddy’s February 11, 2026 reporting documents letters, protests and intended subscription cancellations before GPT-4o retirement; announced intentions do not measure realized churn. [Caddy 2026 f1](../sources/AI%20security%20and%20control/2026-10-16/GPT-4o%20retirement%20grief%20-%20TechRadar%20February%202026.md)

- The Garante’s April 2025 Luka decision records June 2023 commitments to Italian paid access with romantic but not sexual content; this regulator chronology preserves the jurisdiction-specific scope of proposed reinstatement. [Garante per la protezione dei dati personali 2025 f1](../sources/AI%20security%20and%20control/2026-10-16/Garante%20-%20Replika%20enforcement%20follow-up%20April%202025.md)

- Yuan and coauthors studied 89 RedNote posts, 1,425 comments and 2,005 replies from April–August 2026 concerning Chinese companion withdrawal; those corpus counts do not measure affected users or the durability of restoration. [Yuan 2026 f1](../sources/AI%20security%20and%20control/2026-10-16/When%20AI%20Companions%20Disappear%20-%20China%20regulatory%20transition.md)

### Incident clocks, quotas and restoration

- Chu and colleagues collect 542 reports across eight LLM services, excluding five out-of-order histories from status analysis. Reported API recovery medians are 1.23 hours for OpenAI and .77 for Anthropic, sometimes substituting earliest available status; these are provider-history clocks rather than measured customer task recovery. [Chu f1, f2](../sources/AI%20security%20and%20control/2026-10-15/Empirical%20characterization%20of%20public%20LLM%20service%20outages%20-%20Chu%202025.md)
- GitHub's July 2024 availability report says Copilot Chat errors peaked at 63% and fell below 6% during traffic rerouting roughly 59–119 minutes after impact began. This is the operator's own incident account: it demonstrates partial mitigation through rerouting, with different recovery endpoints across workflows. [GitHub July availability f1](../sources/AI%20security%20and%20control/2026-10-15/GitHub%20Availability%20Report%20July%202024%20-%20Copilot%20rerouting%20and%20autofix%20losses.md)
- GitHub reports Gemini unavailability and reduced Claude availability during the June 12, 2025 Copilot interruption, affecting several development interfaces. It mitigated by temporarily disabling affected provider endpoints; the account identifies neither substituted models nor a switch timestamp, limiting evidence of independent replacement capacity. [GitHub June availability f2](../sources/AI%20security%20and%20control/2026-10-15/GitHub%20Availability%20Report%20June%202025%20-%20Gemini%20and%20Claude%20disruption.md)
- Kreitmeir and Raschky estimate that normalized VPN-query share rose 52.2 percentage points on April 3, 2023 after Italy's ChatGPT ban. This is a Google Trends index difference, rather than the fraction installing VPNs; actual ChatGPT sessions, proxy use and individual mediation were not observed. [Italy ChatGPT ban f2](../sources/AI%20security%20and%20control/2026-10-15/Italy%20ChatGPT%20stop%20-%20Kreitmeir%20and%20Raschky%20circumvention%20study.md)
- LLM Gateway reports suspending Fable 5 through Anthropic and AWS Bedrock routes in June 2026, returning HTTP 410 for pinned requests and excluding the model from routing and fallback. This is the gateway's own account; its proposed substitute models were not benchmarked for customer task quality or migration completion. [Gateway suspension notice f2](../sources/AI%20security%20and%20control/2026-10-15/LLM%20Gateway%20Fable%205%20suspension%20-%20both%20host%20routes%20and%20HTTP%20410.md)
- Netlify's June 2026 gateway notice attributes pinned Fable 5 failures to Anthropic's suspension, then closes the incident two days later without identifying a remedy, substitute or model restoration. This operator status record establishes administrative closure, while leaving the continuity mechanism and customer migration outcome unresolved. [Netlify gateway status f2](../sources/AI%20security%20and%20control/2026-10-15/Netlify%20AI%20Gateway%20Fable%205%20suspension%20-%20failed%20requests%20June%202026.md)
- Notion reported disabling Anthropic model choices during its June 2026 Opus incident and rerouting requests to other providers. This operator account documents a fallback action, while leaving model-specific features unavailable; it supplies no independently replicated workflow-success or replacement-capacity measurement. [Notion Anthropic incident f1](../sources/AI%20security%20and%20control/2026-10-15/Notion%20June%202026%20Anthropic%20outage%20-%20provider%20rerouting%20and%20feature%20loss.md)
- OpenAI reports significant degradation or unavailability during a December 11, 2024 incident spanning 15:16–19:38 PST. The calculated 4h22 interval covers the overall incident; it does not establish continuous failure of every request, and supplier recovery milestones do not measure downstream workflow completion. [OpenAI December outage f1](../sources/AI%20security%20and%20control/2026-10-15/OpenAI%20December%2011%202024%20outage%20-%20API%20ChatGPT%20and%20Sora.md)
- Synthflow reports that certain Azure East US 2 GPT-4.1-backed agents became delayed or unresponsive during April 30, 2026 authentication failures. Recovery followed upstream restoration; broader authentication-error failover was a prospective commitment, rather than evidence that an existing alternative path restored those agents or preserved workflow success. [Azure-dependent agent incident f2](../sources/AI%20security%20and%20control/2026-10-15/Synthflow%20Azure%20authentication%20failure%20bypassed%20failover%20April%202026.md)
- During OpenAI’s December 2024 outage, Vapi said customers should avoid impact through failover to Azure OpenAI. The notice appeared two hours thirteen minutes after OpenAI’s reported onset, but that publication gap is not the switch time; request denominators and measured customer continuity were not supplied. [Vapi OpenAI outage f1](../sources/AI%20security%20and%20control/2026-10-15/Vapi%20December%202024%20OpenAI%20outage%20-%20failover%20to%20Azure.md)
- Vapi reported Gemini fallbacks deployed January 22, 2026, eleven hours fifty minutes after incident opening; renewed trouble later affected both default and fallback Gemini clients. These operator updates demonstrate shared-provider exposure despite client fallback, without measuring replacement quality or the proportion of customers successfully switched. [Vapi Gemini incident f2](../sources/AI%20security%20and%20control/2026-10-15/Vapi%20Gemini%20January%202026%20degradation%20-%20shared%20fallback%20and%20six%20workflows.md)
- A Zapier notice reproduced by IsDown promised to replay failed runs after OpenAI’s December 2024 outage and later reported integrations functioning again. The original notice was not reached; the mirror does not confirm when every replay finished, and describes recovery through replay without documenting a substitute model or provider. [Zapier mirrored outage f2](../sources/AI%20security%20and%20control/2026-10-15/Zapier%20December%202024%20OpenAI%20outage%20-%20replay%20planned.md)

- Anthropic's September 3, 2026 status history explicitly lists Claude API alongside Claude app surfaces. It establishes API impact without proving continuous all-model failure, a common cause with other providers, or successful customer switching. [Anthropic 2026 f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/Anthropic%20September%202026%20multiple-model%20API%20outage.md)

- xAI's September 3, 2026 RSS incident contains eight surface-specific entries sharing one incident ID, including global and US APIs. These represent one reported outage rather than eight independent events. [xAI 2026 f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/xAI%20September%202026%20model%20outage%20from%20original%20RSS%20history.md)

- GitHub reports Grok 4.5/4.6 errors in Copilot during September 3, 2026, while other models remained unaffected. An available alternative does not establish completed customer switching or equivalent useful output. [GitHub 2026 f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/GitHub%20September%202026%20Grok%20outage%20with%20other%20models%20available.md)

- Cloud Looking Glass reports 1,051 Bedrock failures across four tested model types during October 20, 2025, with a lock-related error. These synthetic observations do not establish downtime across every account or model. [Cloud Looking Glass 2025 f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/Cloud%20Looking%20Glass%20October%202025%20Bedrock%20failure%20measurements.md)

- OpenAI's November 18, 2025 write-up explicitly says API traffic and backends remained healthy despite website errors. This provider account bounds claims of AI inference failure during the Cloudflare outage. [OpenAI 2025 f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/OpenAI%20November%202025%20website%20outage%20spared%20API%20traffic.md)

### Lifecycle definitions, platform scope and emergency retirement

- Microsoft’s Foundry policy reserves shortened-notice emergency retirement for security/compliance. Ordinary retirement yields HTTP 410, while automatic-upgrade eligibility differs between standard and provisioned deployments; policy describes lifecycle mechanisms without measured migration completion. [Microsoft f1, f2](../sources/AI%20security%20and%20control/2026-10-15/Foundry%20Models%20Lifecycle%20-%20emergency%20retirement%20and%20fine%20tunes.md)
- Google's October 2026 lifecycle documentation says some listed models have at least twelve months' availability and short-term models receive at least 45 days to migrate once retirement is scheduled. This is an ordinary lifecycle commitment, rather than measured migration completion or evidence of emergency replacement throughput. [Google model lifecycle f1](../sources/AI%20security%20and%20control/2026-10-15/Google%20Cloud%20Model%20Versions%20and%20Lifecycle%20-%20current%20retirement%20policy.md)
- OpenAI’s deprecation documentation gives ordinary minimum notice of six months for generally available models and three months for specialized variants, with faster timelines permitted for safety or compliance. This provider policy documents an emergency exception, but does not measure recall completion or enumerate every dedicated-hosting exception. [OpenAI deprecations f1](../sources/AI%20security%20and%20control/2026-10-15/OpenAI%20API%20Deprecations%20-%20notice%20shutdown%20and%20exceptions.md)

- Character.AI announced on October 29, 2025 that open-ended character chat would be removed for under-18 users no later than November 25; the statement was a prospective withdrawal plan. [Character.AI 2025 f1](../sources/AI%20security%20and%20control/2026-10-16/Character.AI%20-%20Removing%20under-18%20open-ended%20chat%20October%202025.md)

- Character.AI’s November 21, 2025 update said a second withdrawal cohort would follow weeks later, retaining one-hour daily chat with at least two weeks’ notice; this was a revised staging plan. [Character.AI 2025 f2](../sources/AI%20security%20and%20control/2026-10-16/Character.AI%20-%20Staged%20teen%20chat%20withdrawal%20November%202025.md)

- California’s public-health agency acknowledged possible youth disruption or uncertainty when familiar chatbots became unavailable in November 2025; this recognition did not quantify the affected population or realized clinical outcomes. [California Department of Public Health 2025 f1](../sources/AI%20security%20and%20control/2026-10-16/California%20public%20health%20-%20Youth%20support%20during%20chatbot%20withdrawal.md)

- China’s April 2026 final anthropomorphic-AI rules require advance user notice of service cessation, or a prompt announcement if advance notice is impossible; the reading is a researcher translation of Article 20. [Cyberspace Administration of China 2026 f2](../sources/AI%20security%20and%20control/2026-10-16/China%20-%20Anthropomorphic%20AI%20rules%20on%20cessation%20and%20major%20safety%20risks.md)

## Views

### Restrictions, continuing access and restart

- Bolici, Varone and Diana judge Italy’s ChatGPT ban potentially ineffective and unpopular from Italian-language X discussion and claimed circumvention. Their 2023 corpus and manually coded sample document expressed reactions and adaptation more directly than actual usage or total regulatory stop coverage; the findings are not representative national polling. [Italy ChatGPT prohibition v1](../sources/AI%20security%20and%20control/2026-10-15/Unpopular%20policies%20and%20ChatGPT%20Italy%20-%20ECIS%202024%20evidence.md)

### Lifecycle definitions, platform scope and emergency retirement

- Poonsiriwong and coauthors recommend preparation, reflection and considerate endings for human–AI relationships; their ending prototypes have not been experimentally validated. [Poonsiriwong 2026 v2](../sources/AI%20security%20and%20control/2026-10-16/Death%20of%20a%20Chatbot%20-%20Designing%20psychologically%20safe%20endings.md)

## Contradictions

Different clocks, populations and assurance endpoints remain identified in the source-specific bullets. No pooled failure or effectiveness rate is inferred from them.

## Key numbers

- 744/750 factual recalls with history forwarding versus 0/750 in the deliberately last-message-only synthetic baseline; final-run median completion latency 4,457 ms. [Pandey f1, f2](../sources/AI%20security%20and%20control/2026-10-15/ContinuityBench%20-%20stateful%20fallback%20under%20injected%20failures.md)
- Fin’s operator reports cross-vendor headroom of two to three times normal traffic, without a customer-task success denominator. [Bhatt f1, f2](../sources/AI%20security%20and%20control/2026-10-15/Fin%20running%20a%20reliable%20service%20over%20unreliable%20parts.md)

## Open questions

No directly matching Q-note was found among the existing question notes in 20 knowledge/. The evidence gaps below remain leads for the agenda roles.

## Gaps

- Independent provider-by-provider withdrawal receipts, ongoing-session termination and scope checks across hosted variants and copies.
- Replacement evaluations measuring state fidelity, task completion, safety controls, capacity and whole migration costs under a common withdrawal.
- Public technical restart criteria, verified remedy completion and residual-access checks; regional distribution restrictions and provider retirement policies have different scopes.

## Sources

- ["Death" of a Chatbot: Investigating and Designing Toward Psychologically Safe Endings for Human-AI Relationships](../sources/AI%20security%20and%20control/2026-10-16/Death%20of%20a%20Chatbot%20-%20Designing%20psychologically%20safe%20endings.md) · tier 1 · paper · 2026
- ["Please, don't kill the only model that still feels human": Understanding the #Keep4o Backlash](../sources/AI%20security%20and%20control/2026-10-16/Keep4o%20backlash%20-%20Lai%202026.md) · tier 1 · paper · 2026
- [An Empirical Characterization of Outages and Incidents in Public Services for Large Language Models](../sources/AI%20security%20and%20control/2026-10-15/Empirical%20characterization%20of%20public%20LLM%20service%20outages%20-%20Chu%202025.md) · tier 1 · paper · 2025
- [API, ChatGPT & Sora Facing Issues](../sources/AI%20security%20and%20control/2026-10-15/OpenAI%20December%2011%202024%20outage%20-%20API%20ChatGPT%20and%20Sora.md) · tier 1 · report · undated
- [DeepSeek Temporarily Suspends Its Application Service in Korea](../sources/AI%20security%20and%20control/2026-10-15/DeepSeek%20-%20PIPC%20voluntary%20download%20suspension%20February%202025.md) · tier 1 · post · 2025
- [DeepSeek 서비스 사전 실태점검 결과에 관한 건](../sources/AI%20security%20and%20control/2026-10-15/DeepSeek%20-%20PIPC%20prior%20inspection%20decision%20April%202025.md) · tier 1 · legislation · 2025
- [Fin: Running a Reliable Service over Unreliable Parts](../sources/AI%20security%20and%20control/2026-10-15/Fin%20running%20a%20reliable%20service%20over%20unreliable%20parts.md) · tier 1 · post · 2025
- [GitHub Availability Report: July 2024](../sources/AI%20security%20and%20control/2026-10-15/GitHub%20Availability%20Report%20July%202024%20-%20Copilot%20rerouting%20and%20autofix%20losses.md) · tier 1 · report · 2024
- [Provvedimento del 30 gennaio 2025 [10098477]](../sources/AI%20security%20and%20control/2026-10-15/DeepSeek%20-%20Garante%20definitive%20processing%20limitation%20January%202025.md) · tier 1 · legislation · 2025
- [The Unintended Consequences of Censoring Digital Technology -- Evidence from Italy's ChatGPT Ban](../sources/AI%20security%20and%20control/2026-10-15/Italy%20ChatGPT%20stop%20-%20Kreitmeir%20and%20Raschky%20circumvention%20study.md) · tier 1 · paper · 2023
- [人工智能拟人化互动服务管理暂行办法](../sources/AI%20security%20and%20control/2026-10-16/China%20-%20Anthropomorphic%20AI%20rules%20on%20cessation%20and%20major%20safety%20risks.md) · tier 1 · legislation · 2026
- [An Update On Changes to Our Under-18 Experience](../sources/AI%20security%20and%20control/2026-10-16/Character.AI%20-%20Staged%20teen%20chat%20withdrawal%20November%202025.md) · tier 2 · post · 2025
- [Anthropic Claude Fable 5 on AWS: Mythos-class capabilities with built-in safeguards now available](../sources/AI%20security%20and%20control/2026-10-15/Claude%20Fable%205%20on%20AWS%20-%20June%202026%20access%20revocation%20and%20restoration.md) · tier 2 · post · 2026
- [Anthropic's Opus 4.7 and 4.8 models are experiencing degraded performance](../sources/AI%20security%20and%20control/2026-10-15/Notion%20June%202026%20Anthropic%20outage%20-%20provider%20rerouting%20and%20feature%20loss.md) · tier 2 · report · 2026
- [AWS US-EAST-1 Multi-Service Outage Analysis](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/Cloud%20Looking%20Glass%20October%202025%20Bedrock%20failure%20measurements.md) · tier 2 · report · 2025
- [Claude 3.5 Sonnet routing?](../sources/AI%20security%20and%20control/2026-10-15/Cursor%20October%202024%20Sonnet%20outage%20-%20automatic%20GPT-4o%20substitution.md) · tier 2 · post · 2024
- [Claude Fable 5 Access Suspended](../sources/AI%20security%20and%20control/2026-10-15/LLM%20Gateway%20Fable%205%20suspension%20-%20both%20host%20routes%20and%20HTTP%20410.md) · tier 2 · post · 2026
- [ContinuityBench: A Benchmark and Systems Study of Stateful Failover in Multi-Provider LLM Routing](../sources/AI%20security%20and%20control/2026-10-15/ContinuityBench%20-%20stateful%20fallback%20under%20injected%20failures.md) · tier 2 · paper · 2026
- [Data Protection Commission Annual Report 2024](../sources/AI%20security%20and%20control/2026-10-15/DPC%20Annual%20Report%202024%20-%20Grok%20training%20dataset%20deletion.md) · tier 2 · report · 2025
- [Degraded agent performance due to upstream Azure OpenAI incident (East US 2)](../sources/AI%20security%20and%20control/2026-10-15/Synthflow%20Azure%20authentication%20failure%20bypassed%20failover%20April%202026.md) · tier 2 · report · 2026
- [Deprecations](../sources/AI%20security%20and%20control/2026-10-15/OpenAI%20API%20Deprecations%20-%20notice%20shutdown%20and%20exceptions.md) · tier 2 · webpage · undated
- [Foundry Models lifecycle and support policy](../sources/AI%20security%20and%20control/2026-10-15/Foundry%20Models%20Lifecycle%20-%20emergency%20retirement%20and%20fine%20tunes.md) · tier 2 · webpage · undated
- [GitHub Availability Report: June 2025](../sources/AI%20security%20and%20control/2026-10-15/GitHub%20Availability%20Report%20June%202025%20-%20Gemini%20and%20Claude%20disruption.md) · tier 2 · report · 2025
- [Google Gemini Rate Limiting](../sources/AI%20security%20and%20control/2026-10-15/Vapi%20Gemini%20January%202026%20degradation%20-%20shared%20fallback%20and%20six%20workflows.md) · tier 2 · report · 2026
- [Model deprecations](../sources/AI%20security%20and%20control/2026-10-15/Claude%20Model%20Deprecations%20-%20first%20party%20and%20partner%20lifecycles.md) · tier 2 · webpage · undated
- [Model versions and lifecycle](../sources/AI%20security%20and%20control/2026-10-15/Google%20Cloud%20Model%20Versions%20and%20Lifecycle%20-%20current%20retirement%20policy.md) · tier 2 · webpage · undated
- [Mourning the loss of AI companions](../sources/AI%20security%20and%20control/2026-10-16/Mourning%20the%20loss%20of%20AI%20companions%20-%20De%20Freitas%20and%20colleagues.md) · tier 2 · paper · 2026
- [OpenRouter Reliability & Automatic Failover: How Requests Keep Succeeding](../sources/AI%20security%20and%20control/2026-10-15/OpenRouter%20reliability%20-%20default%20host%20failover%20and%20opt-in%20model%20fallback.md) · tier 2 · post · 2026
- [Ordinanza ingiunzione nei confronti di Luka Inc. - 10 aprile 2025](../sources/AI%20security%20and%20control/2026-10-16/Garante%20-%20Replika%20enforcement%20follow-up%20April%202025.md) · tier 2 · legislation · 2025
- [Provvedimento del 2 febbraio 2023](../sources/AI%20security%20and%20control/2026-10-16/Garante%20-%20Replika%20emergency%20processing%20restriction%20February%202023.md) · tier 2 · legislation · 2023
- [Provvedimento del 22 giugno 2023](../sources/AI%20security%20and%20control/2026-10-16/Garante%20-%20Conditional%20reopening%20of%20Replika%20June%202023.md) · tier 2 · legislation · 2023
- [Retiring GPT-4o, GPT-4.1, GPT-4.1 mini, and OpenAI o4-mini in ChatGPT](../sources/AI%20security%20and%20control/2026-10-16/OpenAI%20-%20Retiring%20GPT-4o%20and%20older%20ChatGPT%20models.md) · tier 2 · post · 2026
- [State Highlights Mental Health Resources for California Youth Amid Changes to Access to AI Chatbots](../sources/AI%20security%20and%20control/2026-10-16/California%20public%20health%20-%20Youth%20support%20during%20chatbot%20withdrawal.md) · tier 2 · post · 2025
- [Taking Bold Steps to Keep Teen Users Safe on Character.AI](../sources/AI%20security%20and%20control/2026-10-16/Character.AI%20-%20Removing%20under-18%20open-ended%20chat%20October%202025.md) · tier 2 · post · 2025
- [The calculus of AI sovereignty: Balancing control, flexibility, and risk](../sources/AI%20security%20and%20control/2026-10-15/The%20calculus%20of%20AI%20sovereignty%20-%20enterprise%20switching%20and%20outage%20exposure.md) · tier 2 · report · 2026
- [Unpopular Policies, Ineffective Bans: Lessons Learned from ChatGPT Prohibition in Italy](../sources/AI%20security%20and%20control/2026-10-15/Unpopular%20policies%20and%20ChatGPT%20Italy%20-%20ECIS%202024%20evidence.md) · tier 2 · paper · 2024
- [update](../sources/AI%20security%20and%20control/2026-10-16/Replika%20-%20March%202023%20restoration%20for%20earlier%20accounts.md) · tier 2 · post · 2023
- [When AI Companions Disappear: Relational Continuity and Collective Contestation during China's National AI Regulatory Transition](../sources/AI%20security%20and%20control/2026-10-16/When%20AI%20Companions%20Disappear%20-%20China%20regulatory%20transition.md) · tier 2 · paper · 2026
- [When the Model Retires: An Empirical Study of LLM Migration in Open-Source Applications](../sources/AI%20security%20and%20control/2026-10-15/When%20the%20Model%20Retires%20-%20LLM%20Migration%20in%20Open-Source%20Applications.md) · tier 2 · paper · 2026
- [“I’m losing one of the most important people in my life” — the true emotional cost of retiring ChatGPT-4o](../sources/AI%20security%20and%20control/2026-10-16/GPT-4o%20retirement%20grief%20-%20TechRadar%20February%202026.md) · tier 3 · article · 2026
- [Access issues affecting OpenAI websites](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/OpenAI%20November%202025%20website%20outage%20spared%20API%20traffic.md) · tier 3 · report · 2025
- [Age Assurance FAQ](../sources/AI%20security%20and%20control/2026-10-16/Character.AI%20-%20Age%20assurance%20and%20paid-access%20exceptions.md) · tier 3 · webpage · undated
- [AI chatbot company Replika restores erotic roleplay for some users](../sources/AI%20security%20and%20control/2026-10-16/Replika%20ERP%20restoration%20-%20Reuters%20March%2025%202023.md) · tier 3 · article · 2023
- [AI Gateway: Claude Fable 5 unavailable](../sources/AI%20security%20and%20control/2026-10-15/Netlify%20AI%20Gateway%20Fable%205%20suspension%20-%20failed%20requests%20June%202026.md) · tier 3 · report · 2026
- [AI: The Italian Data Protection Authority requests information from Deepseek](../sources/AI%20security%20and%20control/2026-10-15/DeepSeek%20-%20Garante%20initial%20information%20request%20January%202025.md) · tier 3 · post · 2025
- [ChatGPT Business release notes](../sources/AI%20security%20and%20control/2026-10-16/ChatGPT%20Business%20release%20notes%20-%20GPT-5%20transition.md) · tier 3 · webpage · undated
- [Chinese users of AI companions bereft after government tightens regulations](../sources/AI%20security%20and%20control/2026-10-16/China%20companion%20withdrawals%20and%20user%20protests%20-%20AP%20August%202026.md) · tier 3 · article · 2026
- [Continuing To Build Upon Our Safety Priorities](../sources/AI%20security%20and%20control/2026-10-16/Character.AI%20-%20Safety%20priorities%20reaffirmed%20September%202026.md) · tier 3 · post · 2026
- [DeepSeek available to download again in South Korea after suspension](../sources/AI%20security%20and%20control/2026-10-15/DeepSeek%20Korea%20-%20Reuters%20records%20voluntary%20download%20resumption.md) · tier 3 · article · 2025
- [Elevated errors for multiple models](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/Anthropic%20September%202026%20multiple-model%20API%20outage.md) · tier 3 · report · 2026
- [Fallbacks (Provider Failover)](../sources/AI%20security%20and%20control/2026-10-15/LiteLLM%20fallbacks%20-%20retry%20triggers%20encrypted%20state%20and%20observability.md) · tier 3 · webpage · undated
- [GPT-5 rollout updates](../sources/AI%20security%20and%20control/2026-10-16/Sam%20Altman%20-%20GPT-5%20rollout%20updates%20and%20return%20of%204o.md) · tier 3 · post · 2025
- [Incident with Grok Copilot AI Model Provider](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/GitHub%20September%202026%20Grok%20outage%20with%20other%20models%20available.md) · tier 3 · report · 2026
- [Introducing GPT-5](../sources/AI%20security%20and%20control/2026-10-16/Introducing%20GPT-5%20-%20original%20replacement%20announcement.md) · tier 3 · post · 2025
- [Italy's regulator blocks Chinese AI app DeepSeek on data protection](../sources/AI%20security%20and%20control/2026-10-15/DeepSeek%20Italy%20-%20Reuters%20records%20access%20after%20the%20order.md) · tier 3 · article · 2025
- [Models outage — INC72f6dd00](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/xAI%20September%202026%20model%20outage%20from%20original%20RSS%20history.md) · tier 3 · report · 2026
- [OpenAI API is degraded](../sources/AI%20security%20and%20control/2026-10-15/Vapi%20December%202024%20OpenAI%20outage%20-%20failover%20to%20Azure.md) · tier 3 · report · 2024
- [Outage on OpenAI services](../sources/AI%20security%20and%20control/2026-10-15/Zapier%20December%202024%20OpenAI%20outage%20-%20replay%20planned.md) · tier 3 · webpage · 2024
- [Retiring GPT-4o and other ChatGPT models](../sources/AI%20security%20and%20control/2026-10-16/Retiring%20GPT-4o%20-%20ChatGPT%20scope%20and%20business%20exception.md) · tier 3 · webpage · undated
- [Show HN: PizzaGPT – ChatGPT clone accessible from Italy](../sources/AI%20security%20and%20control/2026-10-15/PizzaGPT%20-%20creator%20account%20of%20an%20API%20alternative%20during%20Italy%20stop.md) · tier 3 · post · 2023
- [update](../sources/AI%20security%20and%20control/2026-10-16/Replika%20-%20June%202023%20version%20history%20for%20everyone.md) · tier 3 · post · 2023
- [What happens when your AI chatbot stops loving you back?](../sources/AI%20security%20and%20control/2026-10-16/Replika%20withdrawal%20and%20customer%20loss%20-%20Reuters%20March%202023.md) · tier 3 · article · 2023
