# Competitive Analysis & Journey Map

> **Module 2 · Lab 2 — ★ Deliverable 2.** Repo file `02-discovery/competitive-and-journey.md` — part of your submission.
> Do the lab in the **Module 2 · Exercise 2 Guide** (linked from the Module 2 deck), then click **⬇ Download .md** — it saves as this exact file. Commit it here.
> It becomes the **Competitive Analysis & Journey Map** slide of your Module 6 final deck. Builds on your `ai-synthesis.md` and your Module 1 `problem-hook.md`.

## Responses

- **Role, who are you solving for?:** A heavy viewer who opens StreamLine to pick something for tonight (UXR-01).
- **Goal, what is this user ultimately trying to achieve?:** Find something genuinely worth their evening quickly, without a long search.
- **Friction, the main barrier (moment of misery) stopping them:** Thousands of titles with nothing signalling what is worth their time, so they scroll for ~20 minutes, watch nothing and give up (UXR-01; some others and 3 of 6 focus-group participants report anxiety about choice, UXR-09, 10, 12).
- **External tools the user is forced to use:** A DVD (observed, UXR-01); some other users report a friend's tip or a competitor's curated picks (UXR-04, n = 1), but the research does not show this persona using them.
- **The process, the 3–5 manual steps they take:**
  1. Open StreamLine to pick something for tonight (UXR-01).
  2. Scroll the catalog for ~20 minutes, with nothing signalling what is worth watching; search (UXR-07 / BUG-1080) and recommendations (UXR-02 / BUG-1091) do not help.
  3. Watch nothing and give up choosing (UXR-01).
  4. Leave the app for a DVD, the workaround (UXR-01); this is inefficient because it costs ~20 minutes, takes the evening off-platform and does not fix the next choice.
- **Core frustration, where the process feels most "broken":** Step 2, the ~20 minutes of scrolling, where thousands of titles offer no signal of what is worth the evening and neither search nor recommendations help.
- **The evidence, a quote or behavior from the research:** Behavior: one heavy viewer scrolls ~20 minutes, watches nothing and goes back to a DVD (UXR-01). Quote: "volume went up, quality of my evenings went down" (UXR-04, lapsed subscriber, n = 1); this is a small sample, not prevalence, and it risks the same drift to alternatives that the hook describes.
- **Journey map, a shareable link or the map file you committed:** Future-state journey (hypothesis, small sample, not validated); the map is written below and no external link exists.

  ```mermaid
  flowchart LR
    A["1. Arrive<br/>Open app for tonight"] --> B["2. Spot<br/>See curated picks"] --> C["3. Choose<br/>Trust one pick"] --> D["4. Watch<br/>Evening saved"]
  ```

  1. **Arrive**
     - User Action: Opens StreamLine for tonight -> sees curated picks first, not a wall of titles.
     - Internal State: Expects effort -> feels relief, because the choice looks small.
     - Pain Point Addressed: Thousands of titles, no signal -> a clear signal of what is worth time (UXR-01).
  2. **Spot**
     - User Action: Scans a few human-curated picks -> understands why each is worth watching.
     - Internal State: Anxious about choosing -> feels guided by someone with taste (UXR-09, 10, 12).
     - Pain Point Addressed: No human curation, repeated franchises -> varied, hand-picked options (UXR-02, BUG-1091).
  3. **Choose**
     - User Action: Picks one title within seconds -> avoids the ~20 minutes of scrolling.
     - Internal State: Doubts the algorithm -> feels confident the pick is good.
     - Pain Point Addressed: Giving up after scrolling -> a decision made in seconds (UXR-01).
  4. **Watch**
     - User Action: Presses play and finishes -> the evening is spent on StreamLine, not a DVD.
     - Internal State: Satisfied -> sees StreamLine as a place for quality, not a "warehouse".
     - Pain Point Addressed: Leaving for a DVD or a competitor -> staying on-platform (UXR-04, n = 1).

  **Competitive advantages over the manual workaround (DVD):**
  1. Speed: A pick in seconds, not ~20 minutes of scrolling followed by giving up.
  2. Freshness: New, hand-picked choices each time, not a fixed stack of owned discs.
  3. Trust without effort: Curators' taste replaces a friend's tip or personal guesswork.
