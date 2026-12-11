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

**Feature:** 2-tap close-out on one screen (B1a One-Click Compliance Checklist, M4 PRD).
**Persona (M2):** Frontline Delivery Drivers.

**Goal: Engagement.** Drivers already have the app but work around it with paper manifests and texts to dispatch. The goal isn't new users. It's getting existing drivers to trust the app enough to close out every stop in it, so they stop running backup processes outside the system.

**Audience:** Frontline drivers at accounts already using the app, starting with drivers who keep paper manifests or text dispatch to confirm deliveries. Fleet and ops managers at those accounts are a secondary audience, because they decide whether drivers are told to drop the paper backup.

**Launch size: M (targeted). This is a release with light GTM, not a full launch.** The change lives inside a workflow drivers already use every day and should be intuitive enough not to need selling. It still gets owned-channel support because the business stakes are high: making everyday close-out easier and more reliable is how we cut churn. Saying nothing would risk drivers seeing a "moved" screen, assuming something broke, and going back to paper.

**Top three channels (all owned, because the audience is existing users):**
1. **Email** to account admins and fleet managers, with a forwardable driver version. It explains what changed, why, and what "Recorded" means.
2. **In-app notification** when the release goes live for a driver, sent at shift start rather than mid-route so it doesn't distract while driving.
3. **In-app guided tour** (3–4 steps) on first open of the new stop card. It shows where Mark delivered, Confirm and Report exception now live.

**Enablement & assets:**
- A short, accessible quick-start guide (one page, mobile-friendly, large text).
- 30–60 second how-to videos covering close-out, required items, and reporting an exception.
- A Support and CS FAQ covering "Recorded" vs "Not recorded yet", where exception reporting moved, and the known Android crash (BUG-2031).
- A CS talk track for fleet managers on retiring paper manifests.

**Ownership:**
| Activity | Owner |
|---|---|
| Overall GTM plan, go/no-go, metrics | Me (PM) |
| Emails, quick-start guide, videos | Product Marketing |
| In-app notification and guided tour build | Engineering lead |
| Support FAQ and CS talk track | CS / Support lead |

**Budget & gaps:** No extra spend expected. Everything runs on owned channels and existing tools. The one gap to check is video production capacity. If marketing can't produce videos in time, ship screen-recorded walkthroughs instead.

**Timeline:**
- **Phase 1, Beta (weeks 1–4):** the M5 pilot across 3 accounts. Emails go only to the selected pilot users and their managers. Go/no-go at the end of week 4 using the pre-registered rule.
- **Phase 2, Launch moment:** staged rollout to all accounts once the pilot ships. Emails, in-app notification, guided tour, guides and videos all go live together.
- **Phase 3, Post-launch (30 / 60 / 90 days):** track the dashboard below, collect driver feedback through Support and CS, and make the post-launch decision at day 90.

## Success dashboard

| KPI | Baseline | Target | Measurement window |
|---|---|---|---|
| % of stops confirmed in-app on the first attempt (primary) | ~65% (estimated ceiling, BUG-2061) | ~81% (+25% relative) | 4-week pilot, then 30 days after full rollout |
| Failed-delivery and exception report rate (guardrail) | Pre-pilot baseline (from event logs) | At or above baseline every week | Weekly, pilot through day 90 |
| Drivers keeping paper manifests or texting dispatch | 5 of 7 drivers (UXR-12, small sample) | Majority stop using backups | Driver pulse survey at day 30 and 90 |
| Guided tour completion among active drivers | 0 (new) | ≥ 60% within 2 weeks of rollout | First 2 weeks after rollout |

**Release quality check (not a KPI):** close-out takes 2 taps on one screen, under the 3-tap ceiling. This is a design acceptance criterion we verify before launch, not an outcome we measure after.

**Bad signals to watch:**
- High tour completion but a flat first-attempt confirmation rate means drivers see the new flow but still don't trust it.
- A drop in exception reports means reporting got harder to find, which would leave gaps in the enterprise reporting customers rely on.
- Falling usage or satisfaction (driver SAT, support tickets about close-out) after rollout.

**Most likely post-launch decision: Iterate.**
- **Double down** if the primary metric hits ≥ 25% relative lift and the guardrail holds.
- **Iterate** (add or remove checklist items, adjust required-item rules) if the lift is positive but below target, or if one account lags the others.
- **Pivot** if confirmation is flat while exception reports drop, meaning the one-screen design is hiding things drivers need.
