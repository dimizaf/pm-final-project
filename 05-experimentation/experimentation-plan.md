# Experimentation Plan

> **Module 5 · ★ Deliverable 5.** Repo file `05-experimentation/experimentation-plan.md` — part of your submission.
> Do the lab in the **Module 5 · Exercise Guide** (linked from the Module 5 deck), then click **⬇ Download .md** — it saves as this exact file. Commit it here.
> It becomes the **Experimentation Plan** slide of your Module 6 final deck.

## Overview

_A high-level validation strategy to test your hypothesis before full-scale development._

Before building anything beyond the MVP, run a staged A/B test of the Spotlight Curated Rail (A1) with Hidden Gem badges (A3) against the current homepage. The test uses a holdout group, and the guardrails are watched throughout. Because the research sample was small and the metrics are correlational, the experiment is what shows whether the rail causes more homepage visitors to start playing. Every threshold below is anchored to a measured baseline; numbers the data cannot give are filled with estimates and marked "(estimate)".

## What you're testing

| Element | Detail |
|---|---|
| Hypothesis under test | If we show an editor-curated rail at the top of the homepage on web and mobile, more homepage visitors will start playing a title, because it removes the choice overload that makes them scroll for ~20 minutes and give up (UXR-01, 09, 10, 12). |
| Experiment design (A/B, etc.) | A/B test with a holdout. Treatment: the Spotlight rail with 3 or more editor-picked titles (hidden if fewer than 3), plus Hidden Gem badges. Control: the current homepage, unchanged. Users are randomly assigned and exposure grows in stages (internal, small share, larger share). Exposure (estimate): internal team, then 5%, 25% and a 50/50 split; a 10% holdout stays after full rollout. Sample size: ~3,700 homepage visitors per arm to detect 29% to 32% (95% confidence, 80% power). Rail of 6 titles, refreshed weekly by the editorial lead (estimate). The prototype supports this through `?variant=holdout`. |
| Primary metric | Homepage-to-play conversion (% of homepage visitors who start playing a title). Baseline 29%. Target: 32% (+3 points, estimate). |
| Guardrail metric | Power User sessions per week (4.8), LTV ($14.20) and mobile DAU (1.49M). None may decline vs the holdout. Month 1 retention is a watch metric (Spotlight cohorts 74-79% vs Full-Library 63-68%). Trust check: share of Hidden Gem plays reaching 30+ minutes, which must not fall below the 38% baseline for all starters. |
| Decision rule (ship / kill / pivot) | **Ship** if homepage-to-play beats the holdout by at least 3 points (29% to 32%, estimate) with statistical significance and no guardrail declines. **Pivot** if conversion rises but the 30+ minute trust check or a guardrail drops (the rail may be getting clicks but not good picks); revisit the picks, the Hidden Gem rule, or A2 labels. **Kill** if there is no lift after one full cohort reaches Month 1. |

## Findings & decision _(after running it)_

Not run yet. To be filled in after the experiment, with the result per metric, whether the decision rule was met, and the ship, kill or pivot decision.
