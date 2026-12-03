# Feature Roadmap, Module 4 · StreamLine Spotlight

**Team:** 2 engineers + 1 designer

## Strategic anchors
- **Persona:** A heavy viewer who opens StreamLine to pick something for tonight (UXR-01), who wants something genuinely worth their evening quickly.
- **Primary metric:** Homepage-to-play conversion (% of homepage visitors who start playing a title), baseline 29%, target 32% (+3 points, estimate).
- **Moment of misery:** Thousands of titles with nothing signalling what is worth their time, so they scroll for ~20 minutes, watch nothing and give up (UXR-01); 3 of 6 focus-group participants report anxiety about choice (UXR-09, 10, 12).
- **Guardrail:** Power User sessions (4.8/week) and $14.20 LTV; mobile DAU (1.49M).

## Scoring
| Feature | Value | Effort | Quadrant | Decision | Rationale |
|---|---|---|---|---|---|
| A1 Spotlight Curated Rail | 5 | 1 | Quick Win | NOW | A hand-picked rail puts a good pick in front of the viewer who scrolls for 20 minutes, so it moves homepage-to-play directly. |
| A2 'Why You'll Love This' Label | 4 | 2 | Quick Win | NEXT | It relieves choice anxiety (UXR-09, 10, 12), but it needs AI copy, which is a risk for a 3-week sprint with 2 engineers. |
| A3 Hidden Gem Badge | 3 | 1 | Quick Win | NOW | A cheap quality signal, but low viewcount is not proof of taste fit. |
| A4 Mood-Based Entry Point | 3 | 3 | Fill-In | LATER | It adds a step before playback, which risks the conversion metric. |
| A5 Personalized Spotlight Queue | 4 | 4 | Major Project | LATER | High value, but too heavy for this team, and recommendations are already weak (BUG-1091). |
| A6 Spotlight Digest Email | 2 | 2 | Fill-In | LATER | It works outside the homepage, so it barely moves homepage-to-play. |
| A7 Curator Profiles | 2 | 3 | Fill-In | LATER | Only one interview supports it, and the persona wants a pick, not another thing to follow. |
| A8 Watch Party (Spotlight) | 1 | 5 | Time Sinker | CUT | A Sales ask with no link to choosing what to watch. |
| A9 Advanced Filter Engine | 2 | 4 | Time Sinker | CUT | Filtering adds effort for the viewer instead of removing it. |
| A10 Offline Download (Spotlight) | 1 | 4 | Time Sinker | CUT | A Sales ask, unrelated to the friction. |

## Roadmap
### NOW, 3-week sprint
- A1 Spotlight Curated Rail
- A3 Hidden Gem Badge

### NEXT, following 1-2 sprints
- A2 'Why You'll Love This' Label

### LATER, backlog
- A5 Personalized Spotlight Queue
- A4 Mood-Based Entry Point
- A6 Spotlight Digest Email
- A7 Curator Profiles

### ✂ Cut List
- A8 Watch Party (Spotlight): Sales ask, no link to choice overload.
- A9 Advanced Filter Engine: Engineering preference; filtering is not curation.
- A10 Offline Download (Spotlight): Sales ask, unrelated to the friction.
