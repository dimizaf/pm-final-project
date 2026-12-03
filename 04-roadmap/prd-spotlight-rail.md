# PRD: Spotlight Curated Rail, the Editor-Picked Homepage Rail

**Author:** Dimitra Zafeiropoulou · **Status:** Draft · **Target:** 3-week sprint (2 engineers + 1 designer), then a pilot readout

## 1 · The Big Picture

### Vision
Eliminate choice paralysis: replace "scroll for 20 minutes and give up" with a short, trusted set of hand-picked titles a viewer can play in one tap.

### Press release
> "StreamLine launches Spotlight: a homepage rail where our editors pick what's worth your evening."
>
> StreamLine has thousands of titles but nothing signalling which are worth watching. Spotlight puts a small, hand-picked rail at the top of the homepage that bypasses the algorithm. A heavy viewer opening the app to pick something for tonight sees a few good options and can start playing in one tap, instead of scrolling for 20 minutes and falling back to a DVD (UXR-01).

### Problem and persona
- **Persona:** A heavy viewer who opens StreamLine to pick something for tonight (UXR-01), who wants something genuinely worth their evening quickly.
- **Moment of misery:** Thousands of titles with nothing signalling what is worth their time. They scroll ~20 minutes, watch nothing and give up (UXR-01). 3 of 6 focus-group participants report anxiety about choice (UXR-09, 10, 12).
- **Evidence limits:** small research sample, and the funnel does not isolate choice overload as the cause (it only confirms that 41% of browsers play, 29/71).

### Success metrics
- **Primary:** Homepage-to-play conversion: % of homepage visitors who start playing a title. Baseline 29%; target 32% (+3 points, estimate).
- **Guardrails (must not drop):** Power User sessions (4.8/week) and monthly LTV ($14.20); mobile DAU (1.49M).
- **Supporting:** Month 1 retention (Spotlight cohorts 74-79% vs Full-Library 63-68%; correlational).
- **Decision window:** Go/no-go after one full cohort reaches Month 1. Threshold to proceed is set before launch by the owner.

## 2 · The Details

### User stories
- **Overwhelmed browser:** Given a viewer opens the homepage to choose something for tonight; when the page loads; then the Spotlight rail is visible at the top without scrolling, showing hand-picked titles.
- **One-tap play:** Given the viewer sees a Spotlight title they like; when they tap its tile; then playback starts (no intermediate screen).
- **Power User:** Given a Power User who browses their usual rows; when the homepage loads; then all existing rows are present and unchanged below the rail.

### Screens
1. **Home:** the Spotlight rail at the top (heading "Spotlight · picked for tonight", horizontally scrollable tiles), followed by the existing rows unchanged.
2. **Play:** playback starts from a tile tap, with a way back to Home.

(Prototype: `04-roadmap/prototype/index.html`. Titles are placeholders.)

### Scope for this sprint
| Priority | Item |
|---|---|
| **Must** | Rail in a top homepage position on web and mobile; editor-chosen titles with no algorithmic ranking; one tap from tile to play; homepage-to-play tracking split by rail vs non-rail plays; existing rows unchanged; holdout group to measure lift (the 41% browse-to-play funnel cannot isolate the rail's effect) |
| **Should** | "Picked for tonight" label; A3 Hidden Gem badge; a simple way for editors to refresh the picks |
| **Could (NEXT)** | A2 "Why You'll Love This" line (needs AI copy) |
| **Won't** | Personalized ordering (A5), mood filter (A4), curator profiles (A7), digest email (A6) |

### Prioritization & rationale
Scored on Value vs Effort (1-5) for a team of 2 engineers + 1 designer on a 3-week sprint. Full table: `roadmap-prd-prototype.md`.

| Feature | Value | Effort | Decision | Why |
|---|---|---|---|---|
| A1 Spotlight Curated Rail | 5 | 1 | NOW | Puts a good pick in front of the viewer who scrolls for 20 minutes, so it moves homepage-to-play directly. |
| A3 Hidden Gem Badge | 3 | 1 | NOW | Cheap quality signal; low viewcount is not proof of taste fit, so it is tracked separately. |
| A2 "Why You'll Love This" label | 4 | 2 | NEXT | Relieves choice anxiety (UXR-09, 10, 12) but needs AI copy, risky for this sprint. |
| A5 Personalized Spotlight Queue | 4 | 4 | LATER | Too heavy for this team; recommendations are already weak (BUG-1091). |
| A4 Mood-Based Entry Point | 3 | 3 | LATER | Adds a step before playback, which risks the primary metric. |
| A6 Digest Email, A7 Curator Profiles | 2 | 2-3 | LATER | Barely move homepage-to-play; A7 has only one interview behind it. |
| A8 Watch Party, A9 Filter Engine, A10 Offline Download | 1-2 | 4-5 | CUT | Sales/Engineering asks that do not remove choice overload. |

### Open items, filled with estimates (owner to confirm)
- **Rail size (estimate):** 6 titles, minimum 3 (hidden below that). Enough for a real choice in about one swipe, without recreating choice overload.
- **Curation owner and cadence (estimate):** the editorial lead, refreshed weekly; the stale-rail alert fires after 7 days. Reference: a competitor's two hand-picked films a week (UXR-04, n = 1).
- **Target lift (estimate):** 29% to 32% (+3 points, about +10% relative). Needs ~3,700 homepage visitors per arm (95% confidence, 80% power).
- **Hidden Gem rule (estimate):** an editor flags a title that passes editorial review and sits in the bottom half of the catalog by viewcount. Gem plays are tracked separately, because low viewcount alone does not prove taste fit.
- **Trust check:** rail and gem plays reaching 30+ minutes must not fall below today's 38% baseline.

### Technical constraints
- The rail's titles are an editorial list, not generated by the recommendation algorithm.
- The rail must be additive: no existing row is removed, reordered or slowed.
- Events must distinguish plays that start from the rail from plays that start elsewhere on the homepage.

## 3 · The Logistics

### Features out
- No personalization, mood or filter controls, curator profiles, email, watch party or offline download (A4-A10).
- No fixes for cross-device sync (BUG-1058, BUG-1061) or search relevance (BUG-1080). Real friction, but other owners.

### Edge cases
- **Unavailable title:** if a picked title is unavailable, it is removed from the rail rather than shown broken. If fewer than 3 titles remain, hide the whole rail so the homepage never shows a near-empty Spotlight. (Design rule, owner to confirm.)
- **Empty or stale rail:** if the editors have not refreshed the picks within the agreed cadence, keep showing the last picks and alert the editors; never show a blank section. If the picks are empty, hide the rail. (Design rule, owner to confirm.)
- **Already-watched titles:** hide titles the viewer has already finished, so the rail only offers something new for tonight. (Design rule, owner to confirm.)
- **Quality trust:** curation only works if viewers trust the picks. This is the main assumption to test.

### Decision log
- Curated by editors rather than personalized: fastest to ship, and avoids the weak recommendations (BUG-1091).
- Rail on the homepage rather than a new screen: it targets homepage-to-play directly.
- Not building A8, A9 or A10: Sales/Engineering asks that don't touch the friction.

### Evals
- **Primary:** homepage-to-play conversion vs the 29% baseline, rail vs non-rail plays; 32% vs the holdout (estimate).
- **Guardrails:** Power User sessions/week, LTV and mobile DAU show no drop during the pilot.
- **Trust check:** share of rail plays that reach 30+ minutes, since the funnel shows only 38% of starters get there today. [Target: not below the 38% baseline.]
