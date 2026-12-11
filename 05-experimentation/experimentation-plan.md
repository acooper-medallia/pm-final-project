# Experimentation Plan

> **Module 5 · ★ Deliverable 5.** Repo file `05-experimentation/experimentation-plan.md`, part of the submission.
> It becomes the **Experimentation Plan** slide of the Module 6 final deck.

## Overview

_A high-level validation strategy to test the hypothesis before full-scale development._

A 4-week A/B pilot across 3 accounts, with drivers randomized 50/50 within each account. The control keeps today's 3-tap, 3-screen close-out. The variant gets the B1a One-Click Compliance Checklist from the M4 PRD. We read the results once, at the end of week 4, against the primary metric (% of stops confirmed in-app on the first attempt) and the guardrail (failed-delivery and exception report rate).

## What you're testing

| Element | Detail |
|---|---|
| Hypothesis under test | I believe that the B1a One-Click Compliance Checklist (a 2-tap close-out on the stop card with a pre-filled checklist and a clear "Recorded" confirmation) for Frontline Delivery Drivers will result in drivers trusting the app as their system of record instead of paper manifests and texts to dispatch, as measured by a +25% relative change (from an estimated ~65% to ~81%) in the % of stops confirmed in-app on the first attempt within a 4-week pilot across 3 accounts. We will protect the failed-delivery and exception report rate (at or above its pre-pilot baseline every week) throughout the test. |
| Experiment design (A/B, etc.) | A/B test, 50/50 split, drivers randomized within each of the 3 pilot accounts, 4 weeks (covers ≥ 2 weekly cycles), p < 0.05 |
| Primary metric | % of stops confirmed in-app on the first attempt. Baseline ~65% (estimated, a ceiling; confirmed from pilot accounts' event logs in the 2 weeks before launch) |
| Guardrail metric | Failed-delivery and exception report rate. Must stay at or above its pre-pilot baseline every pilot week; any weekly drop triggers a review before go/no-go |
| Decision rule (ship / kill / pivot) | **Ship** if the primary metric improves by ≥ 25% relative (~65% → ~81%) at p < 0.05 and the guardrail holds. **Iterate** if direction is positive but the lift is below the MDE. **Kill** if there's no improvement or it moves negatively. |

## Experiment parameters

| Parameter | Value |
|---|---|
| Feature under test (M4 PRD) | Pre-filled checklist on the stop card (address, package scan and time window ticked automatically from GPS and scan data). 2-tap close-out: "Mark delivered", then "Confirm", with no screen changes. Required items flagged inline (e.g. a photo the account requires), and Confirm stays locked until they're done. "Report exception / failed delivery" one tap away, never hidden in "More". An honest "Recorded" or "Not recorded yet" state after Confirm, logged as a first-attempt confirm. |
| Persona (M2) | Frontline Delivery Driver |
| Expected outcome (M3) | Drivers move through every stop quickly and trust that each delivery was recorded, without needing a backup system. |
| Primary success metric | % of stops confirmed in-app on the first attempt |
| Baseline rate | ~65% (estimated from the ~35% silent photo-upload failure rate, BUG-2061; treat it as a ceiling) |
| Guardrail metric & boundary | Failed-delivery and exception report rate must not fall below its pre-pilot baseline in any week, so moving features behind "More" doesn't create gaps in the enterprise reporting customers rely on. |
| Minimum Detectable Effect (MDE) | +25% relative (~16 percentage points, 65% → ~81%). This is the smallest lift worth shipping and matches the shipping criteria. |
| Sample size per arm | ~116 stops per arm (baseline 65%, target 81.25%, α = 0.05 two-sided, 80% power). Because drivers, not stops, are randomized, stops from the same driver are correlated, so plan for well above this. A 4-week pilot across 3 accounts will easily exceed it in stops; the real limit is the number of drivers per arm, so aim for at least 20–25 drivers per arm. |
| Traffic split & duration | 50/50 over 4 weeks |
| Significance threshold | p < 0.05 (standard, no deviation) |

## Control and variant

**Control (A):** the current 3-tap, 3-screen close-out with a separate compliance form and no save confirmation. About 35% of photo uploads fail silently, giving an estimated ~65% first-attempt in-app confirmation rate.

**Variant (B):** a pre-filled checklist on the stop card, an honest "Recorded" / "Not recorded yet" state, and exception reporting one tap away.

**Isolation check (what has NOT changed between arms):**

- **Who and when:** same 3 pilot accounts, drivers randomized within each account, same routes, volume and pilot weeks.
- **App and devices:** same app version outside the close-out, same devices, and the Android crash bug (BUG-2031) is present in both arms.
- **Network:** same save endpoint and signal conditions, with no offline sync in either arm.
- **Rules:** same compliance requirements, photo rules and exception reasons.
- **Everything else:** dispatch tools are unchanged, support is the same, and the `first_attempt` logging is the same in both arms.

## Shipping criteria

- **SHIP** if the % of stops confirmed in-app on the first attempt improves by ≥ 25% relative (from an estimated ~65% baseline to ~81%) at 95% confidence (p < 0.05), and the failed-delivery and exception report rate does not fall below its pre-pilot baseline after the 4-week pilot across 3 accounts.
- **ITERATE** if direction is positive but the lift is below the MDE.
- **KILL** if the primary metric shows no improvement or moves negatively.

The read date is fixed at the end of the 4-week pilot. No results are reviewed before this date.

## Debrief: hardest parameter

The hardest piece was metrics: working out which measurements were strong enough to use, and then how to measure improvement in a meaningful way. Pinning the MDE as a relative lift on the primary metric (rather than as a change in the number of steps) tied the experiment back to the M3 hypothesis.

## Findings & decision _(after running it)_

_____
