# Leading idea candidate (2026-12-03, not yet decided by the team; Q-001 stays open)

**One line:** Find the people already asking for your product, anywhere on the web, and get paid.

**Problem:** Everyone who sells software has built something nobody is buying yet. (Natalie Chan: "Stop building. Start selling.")

**Flow**
1. Paste your product's URL.
2. Keenable searches the open web (forums, GitHub issues, review sites, "alternatives to X" pages) for people asking for it. SELECT returns one sourced table; Monitors keep watching.
3. The agent drafts a reply per person. A human approves and sends it.
4. Each lead gets their own CREEM checkout link, carrying metadata (which post, which lead) and an optional discount.
5. CREEM's webhook returns that metadata on payment (docs/creem/checkout.md: "Metadata is included in webhook events"), so the dashboard shows "this post → €49".

**Why both tools are central:** without Keenable there are no leads; without CREEM there is no per-lead link and no proof of which lead paid.

**No-brainer test:** 1) everybody's problem: partly (everyone who sells). 2) simple solution, clean demo: yes. 3) fits the judges: yes (CREEM's own customers, Natalie's advice).

**Known weak points**
- Creativity: similar Reddit lead tools exist (Replyt, ReplyRadar, Leaddit; vendor listings, untested). Our claim: whole web, per-lead checkout, payment reported back.
- Demo runs in CREEM test mode and says so. Sales earn no points at the Ground Hack; never present a test payment as a real sale.
- Agent drafts, human sends (forum rules).

**Test at 09:30 before committing:** does Keenable return recent posts from several sites, including Reddit, for one real product?

**Backup:** "Fix what you own": snap a photo of a broken device, get the fix with sources; passes all three no-brainer points; existing tools not yet checked.
