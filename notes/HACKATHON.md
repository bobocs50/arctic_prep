# Arctic Express Hackathon (NS27)

Owner topic: the event itself: format, schedule, tracks, rules, judging, partners, judge names.
Judge and sponsor deep-dives (LinkedIn, past judging, taste) go in their own notes when written.

Source: https://iterate.inc/arctic-express-hackathon (HOME, JUDGES & MENTORS, RESOURCES tabs),
read in Chrome on 2026-12-02. Everything below is VERIFIED from that page unless marked.
Organised by NS27 x Iterate x Aaltoes. Discord: https://discord.com/invite/t96yNjetu

## Our goal: top 40 (team First Light)

40 seats ≈ 10–13 teams of ~50, about the top 20%. Path: top 2 of our ~8-team room at 19:30 → one of 14
stage finalists at 20:00 → top 40 announced 21:00. Only the main track (CREEM + Keenable, 5×20 points) counts.
Side challenges (Boat, Verda) do not help qualification.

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
| **18:15** | Round 1 pitches, ~7 rooms × 8 teams (schedule moved from 19:30 on 2026-12-02; rules text still says 19:30) |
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

- Anthropic: **$100** (raised from $50 on 2026-12-02) Claude API credits per participant, active 3 Dec 08:00 – 6 Dec 23:59 Helsinki time,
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

## Judges: who they are (VERIFIED in logged-in LinkedIn, Chrome, 2026-12-02)

The event page links only Natalie Chan's LinkedIn; the others were matched by name + sponsor in LinkedIn people search.

| Judge | Side | LinkedIn headline / role | Judges what (inferred) |
|---|---|---|---|
| Vyacheslav Koliyanov | CREEM | CTO @ Creem, "the MoR for Indie Hackers & SaaS", Tallinn | Main track: CREEM integration depth |
| Samuel Pitko | CREEM | Senior Product Engineer, Tallinn (creem.io/about) | Main track: working payments code |
| Martins Jurkans | CREEM | "more with less, and faster", Riga; Customer Success at CREEM per creem.io/about | Main track: does it actually work for a merchant |
| Kirill Makarov | Boat | co-founder @ boat (YC F26), Paris | Boat challenge, alone; main-track rooms likely |
| Klaus Julin | Verda | "Building AI Cloud @ Verda", Helsinki | Verda challenge |
| Alexander Fedchin | Verda | Software Engineer at Verda, Helsinki | Verda challenge |
| Natalie Chan | Project A | Investor @ Project A, "13x hackathon winner", London ([in/nataliefwc](https://linkedin.com/in/nataliefwc), nataliechan.me) | Rooms + top 40 |
| Miha Pavlovič | Project A | "Project A, DeepTech and DefenceTech", Munich | Rooms + top 40 |
| Inès(-Rose) Masson | Transition | Investing @ Transition Ventures, France | Rooms + top 40 |
| Louis Rosenthal | Iterate | Event production / Ops @ Iterate, Paris | Organiser side |
| George Trushevskij | ? | LinkedIn "Georgy Trushevskiy": Founder at TRU Synth, applied AI, persistent agents & dev tools, SF Bay Area | Builder judge |

Keenable has no judge on the list, though Keenable is half of the main-track requirement.

**Natalie Chan, the one with the clearest taste on record (her own posts):** 13 hackathon wins; builds
hardware/CAD tools (Bevell: photo to DXF/SVG; CADabra, 2nd of 47 at a Unicorn Mafia hack). Her post
"what 13 wins taught me" says flashy demos are not a business, judges are "window shoppers", and the
hard part is making it reliable, not the 6-hour demo; "Stop building. Start selling." At Project A she
wants data centres, robots, biotech/techbio, software meeting the physical world. Gives a "How to win a
hackathon" workshop. Expect her to probe: real users, does it work every time, is it more than a wrapper.

## Other tabs (Chrome, 2026-12-02)

- **Teams:** 45 teams registered, ours is **First Light** (3 members; join code is on the Teams tab, not copied here).
  Others include SPAM², Pride of the UK v3, Snowpiercer, We Have Mythos Access, Santa Claude, The London Mafia,
  Spanish Mafia, Berkeley Baris Boys, Cold Start, Proof by Demo, Polar Knights, Git Happens… (several UK/Spain/Italy groups).
- **Buzz:** ~26.6k impressions; NS27 LinkedIn post "1,500+ applicants"; Henri Bonamy (Iterate) post, 429 reactions.
- **Pictures / Projects:** empty until the event.

## Discord (read in Chrome, 2026-12-02)

The invite (discord.com/invite/t96yNjetu, from Louis of Iterate) leads to Iterate's shared server, with one category per
hackathon. The "🇫🇮 Arctic Express Hackathon" category has only #📣announcements, and it is still empty.
#rules is locked for us. Expect the event channels to open at check-in.

## Re-check 2026-12-02 evening

Tracks unchanged: main track CREEM × Keenable, Boat, Verda. Keenable ideas still "Coming soon".
Changed: Anthropic credits $50 → $100; first-round pitches 19:30 → 18:15 in the schedule (rules section still says 19:30).
