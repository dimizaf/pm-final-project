# GTM Strategy & Success Dashboard

> **Module 6 · ★ Deliverable 6.** Repo file `06-launch/gtm-and-dashboard.md` — part of your submission.
> Do the lab in the **Module 6 · Exercise Guide** (linked from the Module 6 deck), then click **⬇ Download .md** — it saves as this exact file. Commit it here.
> It becomes the **GTM Strategy & Success Dashboard** slide of your Module 6 final deck.

## Go-to-market summary

_A concise overview of your launch plan: channels, launch size, and overall strategy._

**Strategy:** Launch the Spotlight Curated Rail (A1) with Hidden Gem badges (A3) as a staged in-app rollout, not a marketing campaign. The feature is a homepage change, so the audience is existing viewers who open StreamLine to pick something for tonight (UXR-01) and scroll without playing.

- **Evidence behind the launch:** only 29% of homepage visitors start playing a title, and only 41% of browsers play (29/71). A heavy viewer scrolls ~20 minutes and gives up (UXR-01), and 3 of 6 focus-group participants report choice anxiety (UXR-09, 10, 12). Mobile DAU is down 21% (1.89M to 1.49M), so the rail ships on mobile too.
- **Launch size:** Staged exposure through an A/B test, with a holdout group keeping the current homepage. Exposure (estimate): internal team, then 5%, 25% and a 50/50 split; a 10% holdout stays after full rollout. ~3,700 homepage visitors per arm are needed to detect 29% to 32%.
  1. Internal and employee test
  2. Small share of users, with the guardrails monitored
  3. A/B at a larger share, until one full cohort reaches Month 1
  4. Full rollout if the decision rule is met
- **Channels:** In-app homepage as the primary channel. Secondary: the app release notes. No email or paid marketing (the Spotlight Digest Email, A6, is on the LATER backlog).
- **Not in this launch:** AI "Why You'll Love This" labels (A2, NEXT), mood entry (A4), personalised queue (A5), and the Cut items (A8, A9, A10).
- **Dependencies and risks:** The editorial lead owns the picks and refreshes them weekly (estimate; reference: a competitor's two hand-picked films a week, UXR-04, n = 1). A stale rail is handled by keeping the last picks and alerting editors; the rail is hidden when it has fewer than 3 titles (design rule). Sync bugs (BUG-1058, 1061) and search relevance (BUG-1080) are out of scope and owned elsewhere.
- **Caveat:** The research sample is small and the metrics are correlational, so the A/B test is what proves causation.

## Success dashboard

_Every target is anchored to a measured baseline or the holdout. Numbers the data cannot give yet are estimates and marked "(estimate)"._

| KPI | Baseline | Target | Measurement window |
|---|---|---|---|
| Homepage-to-play conversion (primary) | 29% | 32% (+3 points vs the holdout, estimate) | One full cohort reaching Month 1, A/B vs holdout |
| Spotlight rail vs other rows: share of plays (split by source) | 0% (new rail) | Rail plays per impression at least equal to the best existing row (estimate) | First 2 weeks after exposure, then at Month 1 |
| Hidden Gem plays reaching 30+ minutes (trust check) | Only 38% of all starters reach 30+ min | Not below the 38% baseline | Month 1 |
| Guardrail: Power User sessions per week | 4.8 | No decline vs holdout | Month 1 |
| Guardrail: LTV | $14.20 | No decline vs holdout | Month 1 and beyond |
| Guardrail: Mobile DAU | 1.49M | No further decline (it is down 21%, from 1.89M) | Weekly during rollout |
| Month 1 retention (watch metric) | Spotlight cohorts 74-79%, Full-Library 63-68% | No drop vs holdout | Month 1 |
