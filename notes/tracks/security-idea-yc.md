# Reference startups for the agent-security idea (2026-12-03)

Idea: an attack happens → Keenable traces the sources (CVE, advisory, exploit write-up) → an agent patches in real time → sold via CREEM.
Source: WebSearch on 2026-12-03 (Chrome was not connected). Each line is the company's own claim or a third-party summary. ASSERTED unless a YC page is linked.

| Company | Batch | What it does (as claimed) | Gap relative to us |
|---|---|---|---|
| MindFort | P2025 | Autonomous agents that find, exploit **and patch** web-app vulnerabilities | Nearest match. Pre-emptive, not responding to a live attack |
| 0.security ([YC](https://www.ycombinator.com/companies/0security)) | F26 | "Sovereign AI security agents", open-source and self-hosted. Fixes come as PRs. Claims 30+ Linux 0-days and 500+ CVEs | Fixes go through a PR with a human in the loop. Its sovereignty angle suits Miha |
| Hex Security | W26 | Continuous AI pentesting; the report includes remediation guidance | Finds only, does not fix |
| Gecko Security | F24 | AI attack simulation that verifies findings by exploiting them | Finds and verifies |
| Palisade | S26 | AI that detects and fixes OS vulnerabilities across device fleets | OS and fleet level, not apps |
| Corgea | YC (2024 seed) | AI pentests at $4k / $8k each, plus a scanner that drafts fixes | Sets the price anchor |
| XBOW | not YC | Web-app pentesting with "Attack Credits". A 12-month package is $50k on AWS Marketplace | Sets the credit-billing anchor |

## What this means for the pitch (first read, 2026-12-03 morning; superseded below)
This section assumed the trigger was a live attack. The trigger is now a published advisory (D-007), so read the second round below instead.
- "Agents find vulnerabilities" is crowded: XBOW, Hex, Gecko, Corgea and MindFort all do it. **Do not pitch finding.**
- The open space (ASSERTED, from the gaps above): **responding to a live attack in real time**. That is the loop detect → trace the source → patch → verify the same attack now fails, done in minutes, not a PR that waits for review.
- Keenable's role is concrete: when a live attack happens, the agent needs fresh advisories and exploit write-ups the model has never seen. That is fresh web research, which Keenable sells.
- CREEM billing has a precedent: XBOW already sells "attack credits". Selling "incident credits" through CREEM, debited per resolved incident, fits the market. Corgea's $4k–8k per pentest is the price anchor.
- Expect the question "how is this different from MindFort / 0.security?" Our answer: they work before an attack, we respond during one, and we verify the fix by replaying the attack.

## Second round, after D-006 to D-009 (2026-12-03)

Idea as decided: an advisory on a dependency opens an incident → Keenable builds a cited trace → the agent writes a fix, proven by replay, as a PR a human approves → one prepaid CREEM credit is debited, and returned if the fix fails.
Source: four WebSearch queries on 2026-12-03. Everything is ASSERTED: taken from search summaries of the linked pages, the pages themselves were not opened. Batches are as the summaries gave them.

### Companies that fix, not only find
| Company | Batch | What it does (as claimed) | What we can use |
|---|---|---|---|
| Corgea ([YC](https://ycombinator.com/companies/corgea)) | S23 | Finds and fixes insecure code and packages. Writes the patch; an engineer approves it and opens the PR with one click | Precedent for "the agent proposes, a human approves" (D-009). A funded company chose the approval step, so it is not a weakness |
| ZeroPath ([YC](https://www.ycombinator.com/companies/zeropath)) | S24 | GitHub app that detects, verifies and opens PRs for vulnerabilities in your code | Same shape: verify first, then a PR. It works on your own code, not on dependency advisories |
| Tolmo ([YC](https://ycombinator.com/companies/tolmo)) | not given | Agents triage, verify impact and remediate across code, CI and cloud, escalating to a human only when needed. Launch line: "secure your software shipped at Claude Code pace" | The "why now": code is written faster than it can be secured |
| EdgeBit ([YC](https://www.ycombinator.com/companies/edgebit)) | not given | "Autofix your software dependencies": inventories dependencies and monitors vulnerabilities | Nearest to our dependency focus. Whether it opens PRs is not confirmed |
| OpenHack ([YC](https://www.ycombinator.com/companies/openhack)) | F26 | "Always-on AI Security Engineer": code scanning, pentesting, supply chain | The phrase "AI security engineer". Ours is on call, not always on |
| Winfunc ([YC](https://ycombinator.com/companies/winfunc)) | not given | "AI Hacker" that finds, verifies and patches vulnerabilities in codebases | Another find-first product |
| DeepSource | W20 | Agents that open PRs with security fixes in the code ([article](https://startupbeat.com/?p=38233)) | Code-focused incumbent |

Not YC: Cursor publishes a workflow that upgrades vulnerable dependencies, runs the tests and opens a PR ([page](https://cursor.com/workflows/autonomous-agents/remediate-dependency-vulnerabilities)). Expect "can't Cursor do this?" in Q&A.

### Pricing references
| Company | Batch | Pricing (as claimed) | What we can use |
|---|---|---|---|
| Intercom Fin | not YC | $0.99 per resolution, charged only when the customer confirms the answer solved the issue ([Stripe](https://stripe.com/customers/intercom-pricing)) | The best-known "pay only when it worked" model. Our version: one credit per fix that passes the replay, returned if it fails (D-008) |
| Sonarly ([article](https://yespress.io/sonarly-yc-w26)) | W26 | Autonomous on-call engineer, free to $150 a month | A price anchor for an on-call agent sold to startups |
| Rootly ([pricing](https://rootly.com/pricing)) | S21 | $20 per user a month for incident response, another $20 for on-call | The seat-based model we are not using |

### What this means for the pitch
- **Nobody in these results sells security fixes per outcome.** The search for outcome-priced security or on-call agents returned only customer-support examples. That is one search, so say "we did not find one", not "nobody does it".
- **The differentiator is the billing and the proof, not the fixing.** Corgea, ZeroPath, Tolmo and EdgeBit already fix things. Ours: no subscription (D-005), a fix proven by replaying the exploit, and the credit back if it fails.
- **"Resolved" must have a definition both sides can measure**, which is the known hard part of outcome pricing ([glossary](https://echai.ventures/glossary/outcome-based-pricing)). We have one: the replay fails before the fix and passes after.
- **Outcome pricing makes bills hard to predict** ([Metronome](https://metronome.com/blog/what-is-outcome-based-pricing-and-how-can-you-use-it)). Prepaid credits answer that, because spend is capped at what was bought.
- **Q&A to prepare:** "how is this different from Corgea / ZeroPath / Cursor's workflow?" Answer: a cited trace across sources, proof by replay, and you pay per fix that worked.
- Not found: any of these companies saying it is for teams with no security person. The buyer is still unconfirmed (Q-001).

### Checked in Chrome on the YC pages (2026-12-03, VERIFIED as each company's own claim)
- **Corgea**, Summer 2023 ([YC](https://www.ycombinator.com/companies/corgea)): "finds and validates vulnerabilities, then generates safe code fixes developers can apply in their existing workflow". Names Zapier and Yageo as customers. Its latest launch is agentic pentesting with many sub-agents.
- **ZeroPath**, Summer 2024 ([YC](https://www.ycombinator.com/companies/zeropath)): "a GitHub app that detects, verifies, and issues pull requests for security vulnerabilities in your code". Launch price $40 per contributing developer a month ($20 with the launch code). Team size 10.
- **Tolmo**, Spring 2026 ([YC](https://www.ycombinator.com/companies/tolmo)): agents "triage, verify impact, and remediate security issues autonomously, escalating to humans only when truly necessary". Founders built Sqreen (YC W18) and Datadog's security products. Team size 12. Waitlist only.
- EdgeBit's page did not load; still ASSERTED.
- What this confirms: finding, verifying and fixing by PR is a product several funded teams already sell, at about $40 a developer a month. The user raised the same objection on 2026-12-03 ("that's not impressive"); see Q-005.

## The "24-hour clock" angle (user's screenshot, 2026-12-03) and what a check found
Angle: sell "we get you through the Cyber Resilience Act's 24 hours, with proof", not "we fix bugs". Keenable keeps a dated copy of the page saying a component is exploited; the agent replays the attack; a failed replay gives a dated "not affected" record; a working one leads to a fix and three drafted reports; a person files; payment per incident through CREEM.
Checked with two WebSearch queries; pages not opened, so ASSERTED unless a primary page is linked.
- Reporting under Article 14 applies since 11 September 2026, also to products already on the market; the rest of the act applies from 11 December 2027 ([Commission](https://digital-strategy.ec.europa.eu/en/policies/cra-reporting), [Crowell](https://www.crowell.com/en/insights/client-alerts/its-live-the-cyber-resilience-act-reporting-is-mandatory-as-of-today-11-september-2026)).
- Fines up to €15M or 2.5% of worldwide turnover for Articles 13 and 14, per one law-firm analysis. The 24 h / 72 h / 14 days stages were not confirmed by the search itself; they match Claude's memory of the act. Read Article 14 before putting them on a slide.
- **Catch 1:** one source says micro and small enterprises may not be fined for missing the 24-hour deadline. If so, "small firms face a €15M fine at hour 24" is wrong. Check Article 64.
- **Catch 2 (Claude's memory of the act, not checked):** it covers makers of products with digital elements (software or hardware placed on the EU market). A pure SaaS company is mostly outside it. The buyer changes from "small SaaS team" to "small company that ships software or devices".
- **Catch 3 (Claude's reading):** the clock starts when the maker becomes aware, not when a web page was published. A Keenable timestamp proves when we told them and what they did after; it does not define the clock.
- ENISA SME survey ([report](https://www.enisa.europa.eu/publications/sme-cra-survey-report)): 66% had heard of the act; 13% had a good understanding of the **documentation** requirements (not of incident response). 194 responses, Feb to Mar 2026, and ENISA says it is not representative. "Incident response was the weakest area" appeared only in a secondary blog. "Over 70% lack budget, staff and time" was not found.

## Angle: "people buy compliance, not security" (2026-12-03, about 11:30)
The user's bar: a no-brainer that fixes a real problem and that people would buy, with YC proof.
YC directory search "security questionnaire", read in Chrome 2026-12-03 (VERIFIED as the directory shows them; company pages not read):
| Company | Batch | Directory tagline |
|---|---|---|
| Vanta | Winter 2018 | "the proven leader in automated compliance helping startups…" |
| SafeBase | Summer 2020 | "Trust Center platform that scales customer security reviews" |
| Wolfia | Summer 2022 | "We help security, legal and sales teams answer customer questions" |
| Skypher | Winter 2020 | "AI agent for Compliance Questionnaires Automation" |
| Stacksi | Winter 2021 | "Automated Answers to Security Questionnaires" |
Reading (Claude's): these sell because a rule or a customer forces the purchase, not because the buyer wants security. The 24-hour-clock angle above has the same shape with a newer rule, so the pitch line is "Vanta for the EU Cyber Resilience Act".
Not checked: directory searches for "cyber resilience act" and "compliance automation SOC 2" never finished loading, so whether a YC company already does this for the act is unknown.
