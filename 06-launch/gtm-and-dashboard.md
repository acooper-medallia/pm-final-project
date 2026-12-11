# GTM Strategy & Success Dashboard

> **Module 6 · ★ Deliverable 6.** Repo file `06-launch/gtm-and-dashboard.md` — part of your submission.
> Do the lab in the **Module 6 · Exercise Guide** (linked from the Module 6 deck), then click **⬇ Download .md** — it saves as this exact file. Commit it here.
> It becomes the **GTM Strategy & Success Dashboard** slide of your Module 6 final deck.

## What the M5 experiment told us

**Status: Iterating — pilot-ready, decision pre-registered**

**What we tested:** the B1a One-Click Compliance Checklist (a 2-tap close-out with a pre-filled checklist, an honest "Recorded" / "Not recorded yet" state, and exception reporting one tap away) against today's 3-tap, 3-screen close-out. It's a 50/50 A/B test with drivers randomized within 3 pilot accounts over 4 weeks.

**The evidence behind going to pilot:**
- **The problem is real and common:** 5 of 7 drivers keep paper manifests (UXR-12), drivers text dispatch instead of confirming (UXR-01), and about 35% of proof-of-delivery uploads fail silently (BUG-2061).
- **There's room to move:** the estimated baseline is about 65% of stops confirmed in-app on the first attempt, and that's a ceiling. The target is about 81% (+25% relative).
- **The test can detect the effect:** it needs about 116 stops per arm at p < 0.05 and 80% power, and the pilot covers that easily. The real limit is drivers, so aim for at least 20–25 per arm.
- **The decision is locked in before any data:** ship at a ≥ 25% relative lift with the exception-report rate at or above baseline every week. Iterate if the result is positive but below that. Kill if it's flat or negative. Nobody looks at results before week 4.

**What this means for launch:** a staged rollout gated on the pilot read, not a general launch. Go/no-go comes at the end of week 4.

**Biggest risk we're watching:** the Android crash at about 40+ stops (BUG-2031) affects both arms. It could hold down confirmation rates whichever version wins, so we track it separately.

## Go-to-market summary

_A concise overview of your launch plan: channels, launch size, and overall strategy._

_____

## Success dashboard

| KPI | Baseline | Target | Measurement window |
|---|---|---|---|
| _____ | _____ | _____ | _____ |
| _____ | _____ | _____ | _____ |
