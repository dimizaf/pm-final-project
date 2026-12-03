# GTM Strategy & Success Dashboard

> **Module 6 · ★ Deliverable 6.** Repo file `06-launch/gtm-and-dashboard.md` — part of your submission.
> Do the lab in the **Module 6 · Exercise Guide** (linked from the Module 6 deck), then click **⬇ Download .md** — it saves as this exact file. Commit it here.
> It becomes the **GTM Strategy & Success Dashboard** slide of your Module 6 final deck.

## Go-to-market summary

_A concise overview of your launch plan: channels, launch size, and overall strategy._

**Strategy (Proposed, to be validated):** Launch the Spotlight Curated Rail (A1) with Hidden Gem badges (A3) as a staged in-app rollout, not a marketing campaign. The feature is a homepage change, so the audience is existing viewers who open StreamLine to pick something for tonight (UXR-01) and scroll without playing.

- **Hypothesis:** If we put an editor-curated rail at the top of the homepage on web and mobile, more homepage visitors will start playing a title, because it removes the choice overload that makes them scroll for ~20 minutes and give up (UXR-01, 09, 10, 12). Success means homepage-to-play rises above the 29% baseline without hurting the guardrails.
- **Launch size (Proposed):** Staged exposure through an A/B test, with a holdout group keeping the current homepage. The percentages are to be set with engineering and analytics; the sample must be large enough to detect the target lift, which is not yet defined.
  1. Internal and employee test
  2. Small share of users, with the guardrails monitored
  3. A/B at a larger share, until one full cohort reaches Month 1
  4. Full rollout if the decision rule is met
- **Channels:** In-app homepage as the primary channel. Secondary, low-effort channels: the app release notes and the Spotlight Digest Email (A6), which stays on the LATER backlog and is not part of this launch.
- **Not in this launch:** AI "Why You'll Love This" labels (A2, NEXT), mood entry (A4), personalised queue (A5), and the Cut items (A8, A9, A10).
- **Dependencies and risks:** A named editor owner and update cadence are still to be decided. A stale rail is handled by keeping the last picks and alerting editors; the rail is hidden when it has fewer than 3 titles (Proposed). Sync bugs (BUG-1058, 1061) and search relevance (BUG-1080) are out of scope and owned elsewhere.
- **Caveat:** The research sample is small and the metrics are correlational, so the A/B test is what proves causation.

## Success dashboard

_Targets are marked "to be set" where we have no evidence for a number. Items marked (Hypothesis) are directional guesses to confirm with the experiment._

| KPI | Baseline | Target | Measurement window |
|---|---|---|---|
| Homepage-to-play conversion (primary) | 29% | Above baseline, X% to be set (Hypothesis: a meaningful lift vs the holdout) | One full cohort reaching Month 1, A/B vs holdout |
| Spotlight rail vs other rows: share of plays (split by source) | 0% (new rail) | To be set; the rail should out-convert other rows per impression (Hypothesis) | First 2 weeks after exposure, then at Month 1 |
| Hidden Gem plays reaching 30+ minutes (trust check) | Only 38% of all starters reach 30+ min | At or above 38%, exact target to be set | Month 1 |
| Guardrail: Power User sessions per week | 4.8 | No decline vs holdout | Month 1 |
| Guardrail: LTV | $14.20 | No decline vs holdout | Month 1 and beyond |
| Guardrail: Mobile DAU | 1.49M | No further decline (it is down 21%, from 1.89M) | Weekly during rollout |
| Month 1 retention (watch metric) | Spotlight cohorts 74-79%, Full-Library 63-68% | No drop vs holdout | Month 1 |
