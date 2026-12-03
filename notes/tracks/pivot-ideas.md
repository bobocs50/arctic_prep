# Pivot list: non-GTM ideas backed by YC companies (2026-12-03)

Why: the "find customers and charge them" idea kept collapsing into generic GTM software (Philipp, 2026-12-03).
YC names, taglines and batches are from the YC directory or the earlier yc-*.md notes (VERIFIED as listed there).
The idea versions and verdicts are our own. Screened with the no-brainer test in HACKATHON.md. Nothing decided (Q-001).

| # | Idea | YC backing | Everybody's problem | Fully autonomous | Keenable | CREEM |
|---|---|---|---|---|---|---|
| 1 | Watch anything: say what to watch in plain words, get told when it changes | Bystreet/Gowatch (W25) | yes: flats, prices, appointment slots, tickets | yes | Monitors (core), SELECT for the first snapshot | credits or meter per alert |
| 2 | Compare anything: ask a question, get a sourced comparison table | Riveter (F24), Orthogonal (W26), Firecrawl (S22) | yes: every purchase or choice | yes | SELECT (core) | credits per table |
| 3 | Job agent: finds matching jobs across company career pages, prepares the application | Tsenta (S26), Simplify (W21) | yes | finding yes; applying is limited by platforms | SELECT + Monitors | credits per prepared application |
| 4 | Money watchdog: watches the prices of what you pay for and tells you when you overpay | Maxi (W23) | yes | yes | Monitors + Time Machine | fee from the saving |
| 5 | Rule changes that affect me (tenants, freelancers, visa holders) | Parsagon (W21) | partly | yes | Monitors + Time Machine diffs | subscription |
| 6 | 1,000 AI customers react to your price | Studio (S26), Expected Parrot (F25), Artificial Societies (W25) | no: sellers only | yes | personas from reviews | checkout is the experiment |
| 7 | Shopping agent that buys within a limit | Agentcard (S26), Allowance (Spring 2026), Goodshelf (W25) | yes | yes in test mode | SELECT compares offers | agent buys with a spending limit |

Directory searches with no useful YC result (2026-12-03): "negotiate bills refunds", "fact checking misinformation", "price tracking shopping agent", "grants funding finder".

## Round 2 (2026-12-03): problems where being wrong hurts, checked against the YC directory

Philipp's addition to the no-brainer test: the problem must matter (a fake discount does not).
Company name, tagline and batch are as the YC directory search shows them (VERIFIED); company pages not read.

| Problem | YC companies found | Our version |
|---|---|---|
| "Did the AI make this up?" | Energent AI (S23, "AI that audits AI — catching hallucinations before you ship them"), Axiomat (F26, "The formal verification layer for enterprise AI"), CTGT (F24, "The deterministic layer for frontier intelligence") | Paste any AI answer; each claim is checked against the web and marked true, false or unproven with a source (Keenable); credits per check (CREEM) |
| "Is this a scam?" | Alterya (S22, "Protecting Humans from Scams"), Smyte (W15, stops bad actors on marketplaces) | Paste a shop or seller link; verdict with evidence, including what the site said in the past (Time Machine) |
| "Is this flat a fair deal?" | FlatX (S22), RentHop (S09), Rezi (W17) | Comparable rents with sources and the listing's history |
| "Is this used car a trap?" | Carsabi (W12, "search engine for used cars"), Jerry (S17, "AI agent to manage all your physical assets") | Known faults, recalls and fair price for the model and year, with sources |
| "Should I take this job?" | Tsenta (S26), Simplify (W21) (job search, not company checks) | Company claims vs what the web shows |
| "What did I agree to?" | none found (queries: "terms of service contracts consumers", "consumer legal rights") | no YC backing found |

## Round 3 (2026-12-03, about 10:50): after the user said the security agent is "no idea"

Why: the user said the room is full of very strong builders, so execution is a given and the idea decides (Q-005).
These three are Claude's proposals, screened with the no-brainer test. Nothing here is checked against the YC directory, and no numbers are measured. Nothing decided.

| # | Everyday problem | Idea | Keenable | CREEM | Weak point |
|---|---|---|---|---|---|
| 1 | Companies owe you money and you never claim it | "Owed": list what you bought, flew and subscribe to; the agent finds what you are owed (delayed flights, faulty goods still under legal guarantee, recalls, settlements), shows the rule and the source, and writes the claim | SELECT builds the cited table of entitlements; Monitors watch for new ones | Fee only when a claim is ready, or a share of the money recovered | Single-purpose rivals exist (AirHelp for flights, ASSERTED); needs the user's purchases as input |
| 2 | AI answers sound right but may be out of date | Paste any AI answer; each claim is marked true, false or **outdated** (was true, changed since), with a source and the date it changed | Search and Fetch for the check; Time Machine for "was true then" | Credits per check; an API so other agents check before they answer | Keenable scored 23 of 39 on questions about now (judges/george-trushevskij.md), so the demo leans on its weak side; Time Machine is early access |
| 3 | You cannot tell whether an AI's advice is any good | A forecaster with a track record: it answers "buy now or wait?" style questions, and its hit rate is measured by replaying past questions with only the web as it was then | Time Machine is the whole product | Forecasts sold per question | Highest risk: depends on early access, heavy to build in a day, the model may already know past outcomes |

Claude's pick: 1. It is the only one of the three where the problem, the payer and the demo result (an amount in euros) are all obvious in one sentence.

## Round 4 (2026-12-03, about 11:10): "use the whole of both products, and make it crazy"

The user's brief: use all of CREEM and all of Keenable, the hard part is CREEM, it must be crazy, and in the end we sell software. Claude's proposal; nothing decided (Q-005).

**The patch shop with no owner.** An agent opens its own CREEM store, stocks it with security patches it wrote and proved, and other companies' agents buy them.
- Problem: a hole is announced in an old version of an open-source library. The maintainers only fix the newest version. Companies stuck on the old one have no fix.
- Loop: Keenable Monitor sees the advisory → SELECT builds the cited trace and shows no fix exists for the old line → the agent ports the fix back and proves it by replay (red, then green) → the agent creates its own CREEM store with the no-key sandbox call, creates the product and sets the price from what Keenable finds comparable support costs → a buyer's agent that runs that version buys it within its spending limit and gets a license key and the file → its own replay goes green → the same patch sells again to the next buyer at no extra cost.
- CREEM surface used: agent sandbox (store with no human account, claimed later), products created by API, checkout, signed webhooks, license keys and file delivery, Agentic Marketplace or a plain checkout for the buying agent, credits for the buyer's spending limit, refund if the buyer's replay fails. Source: notes/sponsors/creem.md, notes/tracks/creem.md.
- Keenable surface used: Monitors, SELECT, Fetch, Time Machine for how long the hole was public.
- Buyers exist (ASSERTED, vendor pages via search summary, not opened): [HeroDevs](https://www.herodevs.com/support/services) sells drop-in patched releases of end-of-life libraries from a private registry, price on quote. [Seal Security](https://techcrunch.com/2024/02/13/seal-security-wants-to-make-open-source-vulnerability-remediation-easy) sells drop-in replacements with the fix ported back, and raised a $7.4M seed. Both use human engineers and sales quotes; ours is an agent with a public price.
- Why it differs from the fix-bots (Corgea, ZeroPath, Tolmo): they fix one customer's code under a subscription. This makes one fix and sells it many times.
- Unknown: selling on the Marketplace is invite-only and "agent pays" is still rolling out (notes/tracks/creem.md); ask CREEM today. Fallback: the buying agent uses a normal test checkout. A store must pass CREEM's category check when claimed; whether security patches pass is not checked. Whether a port can be done live in a demo is untested; pick one small known case.

## Round 5 (2026-12-03, about 11:55): the user asked for new ideas, not more security

Bar set by the user: a no-brainer, a real problem, something people would buy, YC proof. All three come from the Round 2 table above (YC names VERIFIED there). Nothing decided (Q-005).

| # | Problem | Idea | YC proof | Keenable | CREEM | Unknown |
|---|---|---|---|---|---|---|
| 1 | You are about to spend thousands on a used car and cannot tell if it is a trap | Paste the listing link; get a report: known faults for that model and year, recalls, fair price against comparable listings, and how this listing changed over time | Carsabi (W12), Jerry (S17) | SELECT for comparable listings and faults with sources; Time Machine for the listing's history; Monitors for a price drop | One paid report per car; packs for dealers | Whether Keenable indexes car listing sites; Time Machine access |
| 2 | You cannot tell if a flat's rent is fair | Paste the listing; comparable rents with sources and the listing's history | FlatX (S22), RentHop (S09), Rezi (W17) | same pattern | One paid report | Same index question; weaker reason to pay |
| 3 | You cannot tell if a shop or seller is a scam | Paste the link; verdict with evidence, including what the site said before | Alterya (S22), Smyte (W15) | Search, Fetch, Time Machine | Per check | Consumers rarely pay for this |

Claude's pick: 1. People already pay for car history reports (Carfax, carVertical; from Claude's memory, not checked, not YC). Those use registry data and need the VIN; ours works from the listing link and the open web.

## Round 6 (2026-12-03, about 12:05): a wider list, all with YC names already VERIFIED in notes/tracks/yc-*.md

Claude's list for the user to pick from; nothing decided (Q-005). New here (not in the rounds above):
- **Grant finder** (Candor, W25): describe your company or project; Monitors watch funding calls (EU, Business Finland); a cited table says which you qualify for and why; the agent drafts the application. Paid per drafted application.
- **Parts watch** (Waybill, S26): paste a hardware parts list; get told when a part is discontinued or its price jumps, with sourced alternatives. Paid per alert. Suits Natalie Chan (hardware).
- **Toll booth for AI bots** (Orthogonal, W26; Firecrawl, S22 as the crawler that gets charged): one line on your site makes AI crawlers pay per page from CREEM credits; Keenable prices each page by what comparable content sells for. Earlier work: notes/tracks/sproutpass.md, yc-devtools.md.
- **Tender radar** (Usul, S24; GovDash, W22): public contracts a small firm could win, pushed as they appear. Subscription.

## Round 7 (2026-12-03, about 12:20): back to the software factory, with its two faults fixed

Why: the user said none of rounds 3 to 6 is impressive and that the idea must be built on Keenable and CREEM. Claude's proposal; nothing decided (Q-005).

**The factory that builds what people are asking for.** The user's first idea (2026-12-02: Keenable researches, a layer builds the software, CREEM sells it, no human in the loop) failed on two points: nobody wanted the games, and nobody could judge their quality. Fix both by changing what gets built.
- Demand: Keenable SELECT finds people on the open web asking "is there a tool that…", grouped by request, with a link to every post. The count of posts is the proof of demand.
- Build: the agent builds that one small tool from a fixed template (one web tool, or one browser extension) and tests it against the request's own words.
- Sell: the agent opens its own CREEM store with the no-key sandbox call, creates the product, sets the price from what Keenable finds similar tools cost, and delivers a license key on the checkout webhook. A human claims the store with a token.
- Watch: a Keenable Monitor keeps looking for new people asking; each one is a lead for a human to answer.
- Quality is judged twice: the tests, then the market (it sells or it does not).
- Judge fit: George's pinned repo "genie" sends ideas to autonomous agents that deploy products (noted in an earlier session, not re-read today), so he knows the genre; the new parts are the cited demand and the store with no owner.
- YC proof: not checked. Replit (W18, Claude's memory) for agents that build software; Flowglad and Sponge (notes/tracks/yc-payments.md, VERIFIED there) for agents that set up payments with no human.
- Unknown: whether Keenable returns forum and issue posts (the idea candidate note planned the same test); whether a tool built live works every time; whether CREEM's category check accepts stores an agent opened.
