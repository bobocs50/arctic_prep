# Arctic Express Hackathon (NS27)

Owner topic: the event itself: format, schedule, tracks, rules, judging, partners, judge names.
Judge and sponsor deep-dives (LinkedIn, past judging, taste) go in their own notes when written.

Source: https://iterate.inc/arctic-express-hackathon (HOME, JUDGES & MENTORS, RESOURCES tabs),
read in Chrome on 2026-12-02. Everything below is VERIFIED from that page unless marked.
Organised by NS27 x Iterate x Aaltoes. Discord: https://discord.com/invite/t96yNjetu

## Shape

- 200 hackers, teams of 3–4 (minimum 3), 18+, in person for the whole event.
- Day 1, Thu 3 Dec: Ground Hack at Startup Sauna (Puumiehenkuja 5, Espoo). Top 40 announced at 21:00.
- Day 2, Fri 4 Dec: top 40 build for 8 h on the train Helsinki → Rovaniemi, pitch that evening at Kaamos Lodge
  to the challenge companies and investors. Everyone else: optional sauna tour, afterparty at Antler.
- Day 3, Sat 5 Dec: Lapland with partners and investors; all-day photo challenge.
- Day 4, Sun 6 Dec: back to Helsinki Central 17:39.
- Top 40 get a hotel night in Helsinki (Omena, Lönnrotinkatu 13), train both ways, two nights with meals.

## Day 1 schedule (EET)

| Time | What |
|---|---|
| 07:30 | Doors, check-in |
| 08:30 | Ground Hack starts (The Stage) |
| 09:00 | Challenge reveal, sponsor briefs |
| 09:30 | Dev starts |
| 10:30 | CREEM workshop |
| 11:00–13:00 | Lunch, Food & Co (A Bloc, Otaniementie 12) |
| 11:30 | Keenable workshop |
| 13:00 | AWS workshop (Design Factory main stage) |
| 14:00 | Boat (YC F26) workshop |
| 15:00 | Verda workshop |
| 16:30–17:30 | Dinner |
| **18:00** | **Submission deadline** |
| 19:30 | Round 1 pitches, ~7 rooms × 8 teams |
| 20:00 | 14 finalists on stage |
| 21:00 | Top 40 announced |

Day 2: 07:30 breakfast at Bär bar (Fredrikinkatu 30); **08:20 train leaves Helsinki Central**.

## Main track: Keenable × CREEM (only this decides the top 40)

Open idea; every team must build with **both** CREEM and Keenable.
CREEM's example ideas (inspiration only): Pricing Lab (Keenable Search + SELECT + Time Machine
to price from competitor data, tiers created in a CREEM sandbox); an "add payments to my repo" agent
that opens a PR with working checkout and webhooks; an agent that sells to agents, paid per request
in CREEM credits. Keenable's ideas: "coming soon" on the page.

**Scoring, 100 points, 20 each:** technical execution · CREEM + Keenable integration (both central) ·
business logic (would someone pay, pricing sane) · creativity · demo (does it run).
Sales and traction score nothing at the Ground Hack.

**Submission:** 2-minute demo video on YouTube (mandatory), short description, public GitHub repo.
Repo must have no commits before the event. Credit open-source libs, APIs and models.
**Round 1:** 1:30 pitch+demo, 1:30 Q&A; top 2 per room to the final. **Final:** 3 min + 1 min Q&A.

## Side challenges (do not count toward the top 40)

**Challenge 1, Boat: "Anti-SaaS, build something absurdly technical".** Judged only on technical novelty.
Boat must be the compute (one VM pushed hard, or hundreds forked), not just the demo host. Every
"faster/smaller/more" claim needs a baseline and a rerunnable script. Judging: technical depth 50%,
explanation + live demonstration 50%. Kirill (CTO, boat) judges every entry before 19:30.
Boat VMs: full Ubuntu, up to 16 vCPU / 32 GB / 251 GB, no GPU, fork + snapshots, public IPv6,
CLI/REST/Python/TS SDKs. Ask Kirill for credits. Prizes: $10K / $5K / $2.5K credits + 1 yr plan + item.
Their ideas: sync for agent swarms, VM-per-actor simulation, stack-free inference/db/server beating
the standard tool (llama.cpp on CPU named as a fair target).

**Challenge 2, Verda:** Ground Hack only; top 3 share €10,000. No further rules on the page yet.

Tick the challenges you're going for when submitting.

## Overall prizes

1st $2,000 · 2nd $1,500 · 3rd $1,000, all Anthropic API credits. Main winner picked by the main sponsor.

## Credits and setup to do before Thursday

- Anthropic: $50 Claude API credits per participant, active 3 Dec 08:00 – 6 Dec 23:59 Helsinki time,
  claimed through a form linked in the Resources tab (sign into the Console account first).
- Lovable: credits via their hackathon playbook page (linked in Resources).
- Framer: Pro free for a year, new users, sign up at framer.com/startups with partner "NS27".
- AWS workshop prereqs: install Kiro CLI and Kiro Crew, sign in with `kiro-cli` (commands in Resources tab).
- Boat: credits from Kirill.

## Partners (page's own one-liners, paraphrased)

| Partner | Role here | What it is |
|---|---|---|
| CREEM | Main track (required) | Payments, tax, compliance for SaaS/AI startups |
| Keenable | Main track (required) | Web search infra for AI agents; claims #1 on Artificial Analysis |
| Boat | Challenge 1 | Persistent EU cloud VMs for agents, YC-backed (YC F26) |
| Verda | Challenge 2 | European GPU cloud, clusters, serverless inference |
| AWS | Tool partner, workshop | Bedrock, Kiro |
| Anthropic | Overall prizes, credits | Claude |
| Lovable | Credits | Prompt-to-app builder |
| Framer | Credits | No-code site builder |
| Project A | Investor | Berlin early-stage VC |
| Transition VC | Investor | European climate/energy-transition VC |
| Startup Foundation, Explore The North | Logos only | No description on the page |

## Judges (names only; the page gives no titles or links)

Natalie Chan · Vyacheslav Koliyanov · Louis Rosenthal · George Trushevskij · Kirill Makarov ·
Alexander Fedchin · Klaus Julin · Martins Jurkans · Samuel Pitko · Inès Masson · Miha Pavlovič.

Kirill Makarov is presumably the "Kirill (CTO, boat)" in the Boat rules (ASSERTED: first name matches only).
Who represents which partner, and each judge's taste, is open until the judge research is done.
