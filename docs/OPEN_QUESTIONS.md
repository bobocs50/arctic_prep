# Open questions

## Q-001 — What is still open about the security agent (price, CVE, buyer)?
Known: Helsinki is an on-call security agent hired per incident (D-005, D-006), triggered by an advisory (D-007), paid with prepaid CREEM credits (D-008), with a human approving the fix (D-009). Event: Arctic Express main track, CREEM × Keenable (notes/HACKATHON.md). Research: notes/tracks/security-idea-*.md.
Still open:
- the price per credit (no market price is in the notes);
- which real CVE, dependency and stack the demo uses. Pick it only after checking that Keenable returns the advisory pages;
- the buyer is assumed to be small SaaS teams with no security person, not confirmed;
- whether the challenge reveal at 09:00 changes the brief.
Settles it: the team picks the CVE after the Keenable coverage check and names a price
Who: team · Opened: 2026-12-02 · Blocks: the demo app, PLANS P1 steps

## Q-002 — Which stack (Python, TS, both)?
Known: nothing yet; the gate runs only the boundary check
Settles it: first code lands; add its test/lint/build to scripts/gate.sh
Who: team · Opened: 2026-12-02 · Blocks: nothing

## Q-003 — Remote repository?
Known: settled 2026-12-02: origin is github.com/bobocs50/arctic_prep, public so it can be shared
Settles it: user creates a GitHub repo and adds it as origin
Who: user · Opened: 2026-12-02 · Blocks: push (D-002)

## Q-004 — Which glendonC palette: light lavender glass (seorak) or saturated violet (equipped)?
Known: notes/inspo/DESIGN.md section A.1 describes both; body-explained switched to violet for its demo
Settles it: user picks one, looking at notes/inspo/body-explained-frontend 12-16
Who: user · Opened: 2026-12-02 · Blocks: colour tokens only

## Q-005 — Is the security agent new enough to place top 2 in the room?
Known: on 2026-12-03 the user said fixing security issues is not impressive because review and security companies already do it. The YC pages back this: Corgea, ZeroPath and Tolmo sell find, verify and fix-by-PR (notes/tracks/security-idea-yc.md). What is ours alone is the billing: per fix that worked, credit returned on failure (D-008).
Settles it: the user either keeps D-006 with a sharper angle or names a replacement idea
Who: user · Opened: 2026-12-03 · Blocks: the build
