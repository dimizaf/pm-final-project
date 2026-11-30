# Strategic Discovery Map

> **Module 1 · Lab 1.** Repo file `01-product-thinking/strategic-map.md` — part of your submission.
> Do the lab in the **Module 1 · Exercise 1 Guide** (linked from the Module 1 deck), then click **⬇ Download .md** — it saves as this exact file. Commit it here.
> It's the discovery groundwork behind your `problem-hook.md`.

## Responses

- **Feature with no strategic answer (why is this a 12-week priority?):** Cross-device My List sync (BUG-1058, Critical, 340+ tickets). It is the loudest signal in the data, but nothing in the Spotlight goal (move from volume to curation and win back quality-focused viewers) explains why it belongs in the same 12 weeks. It needs its own owner and its own case, for example satisfaction and support cost.
- **Feature that looks "correct" but has zero strategic weight:** Fixing subtitle timing drift on titles over 90 minutes (BUG-1099, Low, intermittent). It is a sensible fix, but it does nothing for the problem hook: quality-focused viewers losing trust in a 15,000-title catalog. It also does not move engagement, so it belongs in Minor Technical Debt.
- **V3 vs your Step 1 baseline — what changed, and was it your PM knowledge that forced usefulness?:** The first draft of the problem hook was generic and partly invented: it assumed users Google "best shows" and ask friends in group texts, with nothing in the scenario to support that. My PM knowledge forced three changes. (1) I made the AI use only facts from the scenario, which removed the invented workarounds. (2) I corrected the hook to include the risk of losing customers, not only flat engagement. (3) I supplied the business impact myself: losing clients to competitors, lower satisfaction, and difficulty attracting new enterprises. The final version states the risk, the user pain and the evidence gaps, and labels what is still unknown. Yes, it was my judgment, not the AI's, that made it useful.

## Strategic map

| Level | StreamLine Spotlight |
|---|---|
| **Business risk** | Engagement has plateaued, the catalog is seen as a warehouse of mid-tier content, and clients may be lost to competitors. |
| **User pain** | Viewers who value quality over volume cannot find anything worth watching in 15,000 titles (UXR-01, 04, 12). |
| **Strategic bet** | Pivot from volume to curation to win back quality-focused segments. |
| **Evidence in scope** | Choice overload; recommendations that repeat one franchise (BUG-1091); no search or browsing by mood (BUG-1080, UXR-09); no human curation (UXR-02, 10). |
| **Evidence out of scope** | Cross-device sync, resume and playback stability, autoplay, and the Low-severity bugs. These are real but need a separate owner. |

## AI synthesis findings mapped to strategy

Source: `02-discovery/ai-synthesis.md` (12 research notes, 10 bug reports). Severity applies to bug reports only; research items are signals.

| Theme | Key evidence | Strategic fit | Priority for Spotlight |
|---|---|---|---|
| **Discovery / UX** | Choice overload (UXR-01, 03, 12); search fails on descriptive queries (BUG-1080, Medium); no mood browsing (UXR-09) | Direct: this is the "can't find quality" pain in the problem hook | In scope |
| **Algorithmic curation** | Same-franchise recommendations (BUG-1091, High); preference for friends and human curators (UXR-02, 10) | Direct: the gap between algorithmic volume and curated quality | In scope |
| **Churn evidence** | Lapsed subscriber cancelled over the "warehouse", while a competitor's hand-picked films get watched (UXR-04) | Direct: the link from weak curation to lost customers. One data point, so it needs validating. | In scope (evidence) |
| **Platform sync** | My List sync (BUG-1058, Critical, 340+ tickets); resume position (BUG-1061, High) | Indirect: hurts satisfaction, not the curation pivot | Out of scope, needs its own owner |
| **Technical stability** | Playback drop (BUG-1042, High); slow cold start (BUG-1110, Medium) | Indirect: a baseline hygiene issue | Out of scope |
| **Minor technical debt** | Subtitle drift, grey thumbnails, stale Continue Watching (all Low) | None | Out of scope |

**Key takeaway.** The AI's severity ranking put the Critical sync bug first. The strategic priority is the curation gap, because only that theme answers the problem hook. Severity alone would have sent the team in the wrong direction.

**Where the AI needed human judgment:** it flattened Tom's churn into a generic line, assigned severities to research items that had none, and called the product "technically functional" despite Critical and High bugs. All three are corrected in the synthesis.
