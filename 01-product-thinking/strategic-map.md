# Strategic Discovery Map

> **Module 1 · Lab 1.** Repo file `01-product-thinking/strategic-map.md` — part of your submission.
> Do the lab in the **Module 1 · Exercise 1 Guide** (linked from the Module 1 deck), then click **⬇ Download .md** — it saves as this exact file. Commit it here.
> It's the discovery groundwork behind your `problem-hook.md`.

## Responses

- **Feature with no strategic answer (why is this a 12-week priority?):** Cross-device sync (BUG-1058 Critical, 340+ tickets; BUG-1061 High) is the loudest signal and it does cause real drop-off (UXR-06, UXR-11), but the hook is about users who cannot tell what is worth watching, and a working My List or resume position does not help them choose. It is a platform-reliability problem that deserves its own owner and case, so it is not a Spotlight priority, and I would not let ticket volume decide this 12-week bet.
- **Feature that looks "correct" but has zero strategic weight:** Clearing the Low-severity items (subtitle timing drift, grey cover-art placeholders, finished titles lingering in Continue Watching for up to 48h) looks like sensible hygiene, but none of it changes whether a viewer finds something worth watching tonight. It stays Minor Technical Debt, because shipping it would feel productive without moving the hook.
- **V3 vs your Step 1 baseline — what changed, and was it your PM knowledge that forced usefulness?:** The first AI draft ranked by bug severity, so sync led the story, it flattened Tom's cancellation (UXR-04, n = 1, the only churn evidence) into a one-line "Business signal", and it assigned severities to research signals that carry none. In the final hook I made choice overload without curation the lead problem, kept sync out of scope, and described the evidence as a small sample ("some", "risks") rather than prevalence. Yes, PM judgment overrode the AI: it optimised for what is loudest and most severe, and I optimised for what the business risk and the user's moment of misery point to.
