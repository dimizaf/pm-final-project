# PRD & Prototype Sprint

> **Module 4 · Lab 2.** Repo file `04-roadmap/prd-and-prototype.md` — part of your submission.
> Do the lab in the **Module 4 · Exercise 2 Guide** (linked from the Module 4 deck), then click **⬇ Download .md** — it saves as this exact file. Commit it here.
> It deepens the top feature from your `roadmap-prd-prototype.md` and feeds the **Roadmap, PRD & Prototype** slide of your Module 6 deck.

## Responses

- **The "Now" feature I'm scoping (name + one-line core description):** A1 Spotlight Curated Rail: a hand-picked homepage rail that bypasses the algorithm, so a heavy viewer sees a good pick for tonight without scrolling (scored Value 5 / Effort 1, Quick Win; aims to raise homepage-to-play conversion from a 29% baseline).
- **My finalized Must-Haves (after overriding the AI):** (1) A Spotlight rail in a top position on the homepage, including mobile (mobile DAU is down 21%). (2) Titles hand-picked by editors, with no algorithmic ranking. [Number of titles and curation owner: to be set.] (3) One tap from a rail tile to play. (4) Tracking of homepage-to-play conversion for rail and non-rail plays, against the 29% baseline. (5) The existing homepage rows stay in place, so Power User sessions (4.8/week), $14.20 LTV and mobile DAU (1.49M) are protected.
- **What I demoted from Must → Should/Won't, and why:** A2 "Why You'll Love This" label → Should: it needs AI copy (Effort 2) and the rail works without it. A3 Hidden Gem Badge → Should: low viewcount does not prove taste fit. A4 Mood-Based Entry → Won't (this release): it adds a step before playback and risks the conversion metric. A5 Personalized Queue → Won't (this release): too heavy for a 6-week pilot, and recommendations are already weak (BUG-1091). A6-A10 → Won't: they don't address choice overload.
- **One thing my PRD makes explicit that a vague brief would have missed:** The success metric and the guardrail. Success is homepage-to-play conversion from a 29% baseline, and the rail must be additive so Power Users and mobile DAU don't drop. It also keeps out of scope the cross-device sync bugs (BUG-1058, BUG-1061) and search relevance (BUG-1080), which are real friction but have other owners.
- **Where the prototype revealed a gap in my PRD logic (what I updated):** Building the prototype (not user testing) showed the PRD never said what a rail tile contains or what happens when the rail has too few, stale or already-watched titles. I added those to the PRD as open items and edge cases (`prd-spotlight-rail.md`). It also showed that the A2 "why" line, which the roadmap puts in NEXT, can't be drawn in the rail without being treated as in scope, so the prototype labels it as A2 (NEXT). Not yet tested with real users.
- **My shareable prototype URL:** _(not filled in)_
