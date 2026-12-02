# Kirill Makarov (judge, Arctic Express Hackathon)

Owner topic: judge Kirill Makarov. Researched 2026-12-02 with web search/fetch only.

## Identity
- Same person as "Kirill (CTO, boat)", the judge of the Boat side challenge. VERIFIED by chaining sources:
  YC founder page lists "Kirill, Founder/CTO" of Boat with X/LinkedIn handle `luaroncrew`
  (https://www.ycombinator.com/founders/4016415-kirill); GitHub `luaroncrew` gives the name
  "Kirill Makarov", bio "cofounder ascii.dev", location France (https://github.com/luaroncrew).
  EveryDev also lists Kirill Makarov as co-founder/CTO of ASCII (ascii.dev) next to Anicet Nougaret, the CEO
  (https://www.everydev.ai/developers/ascii-dev, seen as a search snippet).

## Current role
- Co-founder and CTO of Boat (boat.dev): YC Fall 2026, Paris, team of 3, founded 2024. It sells clusters of cloud Ubuntu VMs
  for AI agents: browsers, desktops, persistent files, Docker. VERIFIED: https://www.ycombinator.com/companies/boat
- Boat looks like the rebrand of ASCII / ascii.dev (earlier name Dedale AI, product "box", a persistent Linux
  sandbox for agents). ASSERTED: from the EveryDev snippet plus the GitHub bio, not confirmed by Boat.

## Career history
- Past companies: Volvo, farswap, Ubikap, Yandex. VERIFIED (as listed on his YC profile): https://www.ycombinator.com/founders/4016415-kirill
- Education: University of Jyväskylä (Finland), INSA Lyon, IUT Lumière Lyon 2. VERIFIED (same YC page).
  A Finnish study stint may explain the link to Helsinki. ASSERTED.
- Dates and titles at each company: not found.

## Links
- LinkedIn: https://www.linkedin.com/in/luaroncrew/ (VERIFIED via YC page; not loaded)
- X: https://x.com/luaroncrew (VERIFIED via YC page; returned HTTP 402, posts not read)
- GitHub: https://github.com/luaroncrew (VERIFIED)
- Company: https://boat.dev, https://docs.boat.dev, https://x.com/boatdotdev (VERIFIED via YC page)

## What he has built
- **vibetrader** (pinned, Python, ~53 stars): fine-tunes InstructPix2Pix (SD 1.5) on rendered candlestick
  charts so it "draws" the next 4 candles, then reads a BUY/SELL/HOLD signal off the image, with Pixtral as an option.
  The README states its own limits up front: only 2 assets, one bearish window, no fees or Sharpe,
  27.5% directional accuracy despite a +108% backtest. VERIFIED: https://github.com/luaroncrew/vibetrader
- **0xCollateral-protocol** (pinned, TypeScript): no description. VERIFIED that it exists.
- Boat/ASCII: VM infrastructure for agents (see above).

## Hackathons
- Won the Mistral AI worldwide hackathon in Paris. ASSERTED: only a third-party directory snippet says so
  (everydev.ai). I found no Mistral or winner-list confirmation. Which project won is unknown.
- Judging history before this event: none found.
- At this event he judges every Boat-challenge entry before 19:30. The rubric: technical depth 50%, explanation plus live
  demo 50%. Boat must be the compute. Every speed/size claim needs a baseline and a rerunnable script.
  VERIFIED: notes/HACKATHON.md (from the iterate.inc page).

## Taste (inferred)
- Rewards unusual, technically weird ideas ("Anti-SaaS, build something absurdly technical"). VERIFIED (challenge text).
- Shows a hacker-researcher streak: the image-diffusion-for-trading idea is novel, and its README is candid about the evidence.
  He would likely respect honest limits and dislike inflated numbers. ASSERTED (inferred from one README).
- As a founder of agent-VM infrastructure he will look for real use of fork/snapshot, parallel VMs and pushing one VM hard.
  A Boat VM used only as a web host will probably lose. ASSERTED (inferred from the rubric).

## How to pitch to him
- Make Boat the engine: fork hundreds of VMs, or snapshot and restore agent state. Show the CLI/SDK calls live.
- Bring a baseline and a script he can rerun, e.g. `make bench`, with before/after numbers. The rubric requires it.
- State the limits the way his own README does: what you measured, what you did not, the sample size.
- Spend half the time on the live demo. Depth counts only if he can see it run.
- Ask him for credits early and mention any agent-infra pain you hit. That is product feedback he can use.
