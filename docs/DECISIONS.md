# Decisions

Settled choices. A decision without a recorded reason says so; never invent one.

## D-001 — Repo uses the glendonize harness, modelled on the bigberlin repo
Rationale: user asked for "a /glendonize harness like bigberlinhack, the one i forked"
Source: user, 2026-12-02 · Decided: 2026-12-02 · Supersedes: —

## D-002 — Yolo mode: no approval gates; commit and push to main after every green change
Rationale: user said "yolo mode!" on 2026-12-02
Source: user, 2026-12-02 · Decided: 2026-12-02 · Supersedes: —

## D-003 — Docs live in docs/ (register, plans, owned docs) and notes/ (research)
Rationale: same split as bigberlin; user asked for "/notes files or doc files"
Source: user, 2026-12-02 · Decided: 2026-12-02 · Supersedes: —

## D-004 — Helsinki's look follows glendonC's design: liquid glass, particle visuals, Figtree + IBM Plex Mono, hand-written plain CSS (no Tailwind, no UI kit)
Rationale: user said "i want to have a design like glendon basically" on 2026-12-02. Recipes and sources: notes/inspo/DESIGN.md (glass buttons and nav pill from glendonC/1321, seorak, glendonchin.com)
Rejected: not recorded
Source: user, 2026-12-02 · Decided: 2026-12-02 · Supersedes: —

## D-005 — The on-call security agent is hired per incident: no subscription, you pay only when you are attacked
Rationale: on 2026-12-03 the user said "you can hire the oncall security agent when you use them. so its not a subscription you only use it when it gets attacked". This also fits the swarm's advice that CREEM must meter the core action (notes/tracks/security-idea-swarm.md)
Rejected: monthly subscription; monthly plan with included credits
Open: the price; see Q-001. How the payment happens is settled in D-008
Source: user, 2026-12-03 · Decided: 2026-12-03 · Supersedes: —

## D-006 — Helsinki is the on-call security agent; it replaces the game factory
Rationale: on 2026-12-03 the user said "the game factory had no usescase" and answered "yes" when asked whether the security agent replaces it. The security agent has a named buyer and a fix that a test can check (notes/tracks/security-idea-swarm.md)
Rejected: the game factory (nobody to pay for it, quality cannot be judged); scanning companies that did not hire us and selling them the fix (unauthorized testing)
Source: user, 2026-12-03 · Decided: 2026-12-03 · Supersedes: —

## D-007 — The trigger is a published advisory on a dependency, not a live attack
Rationale: nothing in the sponsor stack detects attacks, so a detection claim would be an overclaim (notes/tracks/security-idea-swarm.md, decision D1 there). The demo replays one real past CVE on our own demo app and says so
Rejected: a runtime attack on our own app with a stubbed detector
Source: Claude's recommendation, accepted by the user on 2026-12-03 ("yes you can note things down you want") · Decided: 2026-12-03 · Supersedes: —

## D-008 — Payment is prepaid CREEM credits: one debit per incident, reversed if the fix fails
Rationale: the CREEM fee is 3.9% + $0.40 per checkout (notes/sponsors/creem.md), which hurts small per-incident checkouts. Credits also put more of CREEM on screen: the top-up checkout and webhook, a zero balance that blocks the agent, a debit keyed on the incident id so a repeated alert charges once, and the reversal
Rejected: one checkout per incident
Open: the price per credit (Q-001)
Source: Claude's recommendation, accepted by the user on 2026-12-03 · Decided: 2026-12-03 · Supersedes: the open point in D-005

## D-009 — The agent proposes and a human approves; the swarm stays backstage
Rationale: an agent patching production on its own is unsafe and the judges would say so (notes/tracks/security-idea-swarm.md). The agent patches in a sandbox, the exploit replay goes red then green, a PR opens, a human approves. If no fixed version can be found with a source, the agent refuses and charges nothing. At most four roles show: watcher, researcher, fixer, verifier
Rejected: "no human in the loop"; a visible swarm
Source: Claude's recommendation, accepted by the user on 2026-12-03 · Decided: 2026-12-03 · Supersedes: —
