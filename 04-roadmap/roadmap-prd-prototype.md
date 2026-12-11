# Roadmap, PRD & Prototype

> **Module 4 · ★ Deliverable 4.** Repo file `04-roadmap/roadmap-prd-prototype.md` — part of your submission.
> Do the lab in the **Module 4 · Exercise 1 Guide** (linked from the Module 4 deck), then click **⬇ Download .md** — it saves as this exact file. Commit it here.
> It becomes the **Roadmap, PRD & Prototype** slide of your Module 6 final deck. (Your Module 4 · Exercise 2 PRD sprint lands in `prd-and-prototype.md`.)

## Roadmap

**RouteLogic Velocity** · Persona: Frontline Delivery Driver · Team: 2 eng + 1 designer + 1 CS lead · 4-week pilot, 3 accounts · Goal: cut compliance friction.

- **Primary metric (M3):** % of stops confirmed in-app on the first attempt
- **Moment of misery:** "Mark delivered" takes 3 taps across 3 screens and core actions are buried, so 5 of 7 drivers carry a paper manifest.
- **Guardrail:** failed-delivery and exception report rate must not drop while we streamline close-out.

Quadrant rule: Value 4–5 = high value; Effort 1–2 = low effort. High/Low = Quick Win · High/High = Major Project · Low/Low = Fill-In · Low/High = Time Sinker.

### Scoring

| ID | Feature | Value | Effort | Quadrant | Bucket | Lane | Rationale |
|---|---|---|---|---|---|---|---|
| B1a | One-Click Compliance Checklist (v1: pre-filled checklist in the stop close-out) | 5 | 3 | Major Project | 70 Core | Now | Folds the compliance step into "Mark delivered" so confirming a stop takes 2 taps on one screen, which goes straight at the moment of misery and the primary metric. |
| B1 | One-Click Compliance Checklist (full rollout) | 5 | 4 | Major Project | 70 Core | Next | Rolls out B1a to all accounts and compliance templates once the pilot shows a first-attempt confirmation lift with the guardrail holding. |
| B2 | Smart Daily Report Auto-Fill | 3 | 4 | Time Sinker | 10 Explore | Cut | End-of-day, not per-stop, so it doesn't move first-attempt confirmation, and AI pre-fill could hide exceptions (guardrail risk). |
| B3 | Shift Handoff Wizard | 2 | 2 | Fill-In | 70 Core | Later | Saves about 6.8 min/day for shift leads, but most drivers never use it and handoff happens once per shift, not at the stop, so it doesn't move the primary metric. _(PM override: Value 3 → 2.)_ |
| B4 | Mobile-First Coordinator Dashboard | 4 | 4 | Major Project | 70 Core | Next | Applies the 2-tap pattern proven in B1a to coordinator dispatch, compliance, and handoff. Worth doing, but too big to fit next to B1a this cycle. |
| B5 | Step Progress Indicator | 3 | 1 | Fill-In | 70 Core | Later | Cheap polish that helps drivers get their bearings, but it adds no shortcut to confirmation and would pull the designer off B1a. |
| B6 | Driver Alert Notifications | 4 | 2 | Quick Win | 20 Adjacent | Now | Pushes route changes and compliance flags to the driver before they arrive, so stops aren't attempted against stale info and more confirm on the first try. |
| B7 | Contextual AI ETA Display | 3 | 2 | Fill-In | 10 Explore | Later | Unproven bet (11% adoption today). ETA is a planning aid and doesn't confirm stops, so it waits until there's evidence drivers use it. |
| B8 | Fleet Analytics Manager View | 2 | 4 | Time Sinker | 20 Adjacent | Cut | Built for execs, not drivers. It's heavy work and does nothing for the primary metric or compliance friction. |
| B9 | Compliance Audit Trail Export | 4 | 2 | Quick Win | 70 Core | Next | Protects the guardrail: shows enterprise customers that exception and compliance data is still captured and exportable after close-out is streamlined. |
| B10 | In-App Coordinator Training | 2 | 2 | Fill-In | 20 Adjacent | Later | Built for coordinators, not drivers. The CS lead can cover pilot onboarding by hand. |

### Now

_Sized to one 4-week pilot cycle with 2 eng + 1 designer + 1 CS lead: one major project v1 plus one quick win that moves the primary metric._

| ID | Feature | What ships | Done when |
|---|---|---|---|
| B1a | One-Click Compliance Checklist (v1) | A compliance checklist on the stop card, pre-filled from route, scan and GPS data, plus a 2-tap "Mark delivered" on one screen. "Report exception / failed delivery" stays one tap away and is never hidden behind "More". Live for the 3 pilot accounts. | Built in weeks 1–3, live to every pilot driver by end of week 3. Done when the first-attempt in-app confirmation rate beats the pilot baseline in week 4 and the exception and failed-delivery report rate is at or above baseline. |
| B6 | Driver Alert Notifications | Push alerts for route changes and compliance flags on upcoming stops, with a tap that opens the affected stop card. | Ships in week 2 to pilot drivers. Done when alerts are delivered for 95%+ of route changes and stops flagged by an alert confirm on the first attempt at or above the pilot average. |

### Next

_The next 1–2 cycles._

| ID | Feature | Scope |
|---|---|---|
| B1 | One-Click Compliance Checklist (full rollout) | Expand B1a templates to every account and region, and add offline support and admin-configurable checklist fields. |
| B4 | Mobile-First Coordinator Dashboard | Bring dispatch, compliance review and handoff into a 2-tap mobile view for coordinators, using the B1a interaction patterns. |
| B9 | Compliance Audit Trail Export | Scoping started: a one-click PDF of each stop's compliance and exception records so enterprise customers can see reporting hasn't lost anything. |

### Later

_The 10% explore bets and the rest of the backlog. Fill-Ins are distractions this quarter._

| ID | Feature | Outcome | Request came from |
|---|---|---|---|
| B3 | Shift Handoff Wizard | Shift leads hand off routes in under 2 minutes, with no missed open stops. | Coordinators and ops leads (time study showing ~6.8 min/day) |
| B5 | Step Progress Indicator | Drivers always know where they are in the dispatch workflow, with fewer "where am I" support tickets. | Design review / driver usability sessions |
| B7 | Contextual AI ETA Display | Drivers trust and use the predictive ETA (adoption up from 11%), which cuts down on rushed or abandoned attempts. | Data science / AI platform team (10% explore bet) |
| B10 | In-App Coordinator Training | New coordinators get up to speed in-app without CS-led sessions. | CS lead / customer onboarding team |

### Cut List

| ID | Feature | Reason |
|---|---|---|
| B2 | Smart Daily Report Auto-Fill | Time Sinker (V3/E4). It works at the daily-report level, not the stop level, so it can't move first-attempt confirmation, and AI-filled reports risk under-counting exceptions, which breaks the guardrail. Revisit after B9 proves the reporting data is reliable. |
| B8 | Fleet Analytics Manager View | Time Sinker (V2/E4). It's an exec persona outside this initiative, and building it would use most of the 2-engineer capacity without helping drivers or compliance friction. |

### Now lane mix (70 / 20 / 10)

- **Now lane (by item):** 50% Core (B1a) / 50% Adjacent (B6) / 0% Explore
- **Now lane (by effort points, B1a = 3, B6 = 2):** 60 / 40 / 0
- **Now + Next (5 items):** 80% Core / 20% Adjacent / 0% Explore

The Now lane leans Adjacent because the only quick win that moves first-attempt confirmation (B6) uses a new channel, push. No 10% Explore bet scored Value 4–5 (B7 is Value 3), so the second slot goes to B6 and Explore stays in Later. Across Now and Next the mix is 80/20/0, close to the 70/20/10 target with Explore held back until there's evidence for it.

_____

## Lab reflection: human baseline vs. Claude

### Human baseline (picked before Claude)

- **B1:** makes it more likely that a delivery gets confirmed on the first attempt.
- **B6:** keeps the driver up to date so they make the right deliveries in the right order.
- **B7:** could help drivers know and stay on top of what they'll be able to get done.

### Override with my evidence

- **Where I overrode Claude:** B3 Shift Handoff Wizard, Value 3 → 2. It isn't for most of our users, who are frontline drivers. It stays a Fill-In in Later.
- **Did Claude over-value a Sales/Eng request my M2 interviews don't support?** No, it's well aligned.
- **Did it underweight something my M3 cohort/funnel data strongly supports?** No. It picked the same top two items I would have (B1, B6).

### Check before shipping

- **Now lane:** B1a One-Click Compliance Checklist (v1) adds a pre-filled checklist on the stop card and a 2-tap "Mark delivered" on one screen, with "Report exception / failed delivery" one tap away and never behind "More". It goes live for the 3 pilot accounts. B6 Driver Alert Notifications sends push alerts for route changes and compliance flags, and tapping one opens the affected stop card.
- **70 / 20 / 10 check:** the mix reported above matches what I intend to ship.
- **What I cut:** B2 Smart Daily Report Auto-Fill and B8 Fleet Analytics Manager View.
- **Later backlog:** B3 Shift Handoff Wizard, B5 Step Progress Indicator, B7 Contextual AI ETA Display (10% explore bet), and B10 In-App Coordinator Training. Where each request came from is listed in the Later table.

_____

## PRD snippets

**Title:** B1a One-Click Compliance Checklist (v1): 2-Tap Close-Out · **Author:** Me · **Status:** Draft · **Target:** High-Fidelity Prototype

### 1. The big picture

**Vision:** A frontline driver closes out a compliant stop at the doorstep in 2 taps, on one screen, and sees proof it was recorded, so the paper manifest can stay in the truck.

**Press release**

> **RouteLogic Velocity pilot: drivers close out a stop in two taps and see it recorded.** Today, marking a stop delivered takes 3 taps across 3 screens, "in the rain, at a doorstep, with a package in one hand." Then the app gives no sign the delivery was recorded, so drivers retake the photo three times (UXR-07), text their dispatcher instead (UXR-01), and 5 of 7 carry a paper manifest "just in case the app dies" (UXR-12). Velocity's new close-out puts a pre-filled compliance checklist directly on the stop card. Address, package scan and time window are ticked from GPS and scan data, and "Mark delivered → Confirm" finishes the stop without leaving the screen.
>
> The moment the stop is saved, the driver sees a large "Recorded" confirmation with a timestamp. If the save hasn't gone through, the driver sees "Not recorded yet" with a Retry button, never a false success. "Report exception / failed delivery" stays one tap away on every stop card, so streamlining the happy path never hides the exception data enterprise customers report on. The pilot runs for 4 weeks with 3 accounts.

**Success metrics**

| Type | Metric | Baseline | Target |
|---|---|---|---|
| Primary | % of stops confirmed in-app on the first attempt | **~65% (estimated)** | **~81%**, a +25% relative lift (65% × 1.25), by end of the 4-week pilot (go/no-go) |
| Guardrail | Failed-delivery and exception report rate | Pre-pilot rate per account (measured in week 0) | At or above baseline every pilot week. Any weekly drop triggers review before go/no-go. |

**How the ~65% baseline was derived:** the raw M3 funnel numbers weren't saved, so the baseline is estimated from the strongest available data point. About 35% of proof-of-delivery photo uploads fail silently with no retry (BUG-2061), so at most about 65% of stops confirm in-app on the first try. Other evidence suggests the real rate is lower, so treat 65% as a ceiling: 5 of 7 drivers keep a paper manifest (UXR-12), some text dispatch instead of confirming (UXR-01), and Android 12/13 crashes at about 40+ stops and loses the rest of the route (BUG-2031). One caveat: the 35% applies on weak signal, so it may overstate failures on good-signal routes. **Validation:** confirm the real baseline from the 3 pilot accounts' event logs over the 2 weeks before launch, then keep the target at a +25% relative lift on that measured number.

### 2. The details

**User stories**

1. **As a** frontline driver at the doorstep with a package in one hand, **I want** to mark a stop delivered in 2 taps without leaving the stop card, **so that** I can keep moving through 30–60+ stops without the paper manifest.
   - *Acceptance:* When every checklist item is pre-filled, "Mark delivered" → "Confirm" completes the stop in exactly 2 taps with 0 screen changes. Each flagged item adds at most 1 tap.
2. **As a** frontline driver who has retaken photos because "I don't know if it worked," **I want** an unmistakable recorded / not-recorded state after I confirm, **so that** I trust the app as my system of record and stop texting dispatch.
   - *Acceptance:* "Recorded · HH:MM" appears only after the save succeeds, within 2 s of Confirm. A failed save shows "Not recorded yet · Retry", and Recorded is never shown for an unsaved stop.
3. **As a** frontline driver who can't complete a delivery, **I want** "Report exception / failed delivery" on the stop card itself, **so that** I log what happened in 2 taps instead of skipping it, and my customer's exception reporting stays complete.
   - *Acceptance:* The exception button is visible on the stop card and the close-out checklist and is never inside "More". Picking a reason logs the exception in 2 taps total.

**Screens to build (exactly 3)**

| # | Screen | UI elements |
|---|---|---|
| 1 | **Entry point: Today's route / current stop card** | Route progress ("Stop 13 of 48"), current stop card (address, customer, time window, package count), primary **Mark delivered** button (thumb zone, ≥ 56 px tall), **Report exception** button beside it, upcoming stops list. "More" opens a menu of non-core actions only: full route manifest (replaces the paper copy), call customer, message dispatch, route map, help. |
| 2 | **Feature core: inline close-out checklist** (expands on the stop card, no navigation) | Checklist rows, each with a tick state and its data source (✓ Address matched · GPS 12 m; ✓ Package scanned · 1 of 1; ✓ Within window · 2–4 pm; ⚠ Photo required · *Take photo*). **Confirm delivery** button, disabled with a plain-language reason while any required item is open. Report exception stays visible. Cancel. |
| 3 | **Success / confirmation: Recorded** | Large ✓ **Recorded** with timestamp and stop number, "First-attempt confirm" tag, **Undo** with a 10-second countdown, **Next stop** button (auto-advances after the countdown). Failure variant: ⚠ **Not recorded yet** with **Retry**, and Report exception still available. |

**Functional requirements** (from Must Have)

- **FR1 (M1):** From Screen 1, a fully pre-filled stop closes in exactly 2 taps ("Mark delivered", then "Confirm") with 0 page navigations. Target: ≥ 80% of pilot stops close in ≤ 2 taps.
- **FR2 (M2):** Address match (GPS ≤ 50 m), package scan match and time-window items are pre-ticked only when a source signal confirms them. Each ticked row shows its source value.
- **FR3 (M3):** Any required item that can't be pre-filled (photo or signature, per pilot account config) is flagged inline on Screen 2. Confirm stays disabled and shows the reason (e.g., "Take photo to confirm"). Resolving an item takes 1 tap and never leaves the card.
- **FR4 (M4):** "Report exception / failed delivery" is visible on Screens 1, 2 and the failure variant of 3. It is reachable in 1 tap, logs with 1 more tap (reason picker) and is never placed behind "More".
- **FR5 (M5):** "Recorded" appears within 2 s of Confirm, and only after a save acknowledgement. Without an acknowledgement the UI shows "Not recorded yet · Retry" and the stop stays open.
- **FR6 (M5):** Each confirm writes `first_attempt = true` when the stop has no prior failed save, exception or undo-and-retry, so the primary metric is measured from the event log, not self-reported.

**Smart behaviors**

| Situation (If…) | Outcome (Then…) |
|---|---|
| GPS is > 50 m from the stop address | Address row is unticked: "⚠ Check this · you're 120 m away". The driver taps to confirm the location or reports an exception. |
| Scanned package ID doesn't match the stop | Scan row is unticked: "⚠ Wrong package?" Confirm is disabled and Report exception is highlighted. |
| Account requires a proof-of-delivery photo | Photo row is flagged and Confirm reads "Take photo to confirm". After the photo, the row ticks and Confirm is enabled. |
| Save fails (weak or no signal) | "Not recorded yet · Retry". The stop stays open and is never shown as Recorded. A successful Retry is still counted as the first attempt. |
| Driver double-taps Confirm | The action is idempotent: one record, one Recorded screen. |
| Driver taps Undo within 10 s | The stop reopens with the checklist intact and the record is withdrawn. A re-confirm is logged as `first_attempt = false`. |
| 10 s pass with no Undo | Auto-advance to the next stop card (Should S3). |
| Exception reason isn't in the list | "Other (describe what happened)" opens a note (3–140 characters, required) so dispatch never gets a blank exception. *(Added after prototype testing.)* |
| Account doesn't require a photo | The checklist shows an optional "Add photo" row. It never blocks Confirm, so the 2-tap close-out still holds. *(Added after prototype testing.)* |
| Driver taps "More" | A menu of non-core actions opens, including the full route manifest with each stop's status. Mark delivered and Report exception never move into it. *(Added after prototype testing.)* |

**Technical constraints (what not to build)**

- Single self-contained HTML file with inline CSS and JS. No external APIs, libraries, fonts or CDNs.
- No login, accounts or roles. The prototype opens straight to the driver's route.
- In-memory UI state only (the equivalent of `useState` in vanilla JS). No backend, database, localStorage or real GPS or network calls. Signals come from hard-coded mock stops and a "simulate weak signal" toggle. The delivery photo uses the browser's own file/camera picker and stays in memory on the device; it's never uploaded.

### 3. The logistics

**Features out** (Won't Have now)

- **W1:** Offline queue and background sync. This is deferred to the B1 full rollout (Next). v1 shows an honest "Not recorded yet · Retry" instead.
- **W2:** Admin-configurable checklist fields or templates beyond the 3 pilot accounts.
- **W3:** AI auto-fill of the daily report (B2, cut for guardrail risk).
- **W4:** Coordinator and manager views (B4 in Next, B8 cut).
- **W5:** Removing or replacing the printed paper manifest. In-app confirmation has to win on trust first.

**Edge cases**

- **Weak or no signal at the doorstep:** the save fails, "Not recorded yet · Retry" appears and the stop stays open. We never queue silently and then claim success.
- **Customer not home, refused, damaged or access issue:** Report exception → reason → logged in 2 taps. The exception rate feeds the guardrail.
- **Wrong package scanned:** Confirm is blocked and exception is offered. We never auto-confirm a mismatched scan.
- **Undo after auto-advance:** not available. The driver reports an exception on the closed stop through Support (out of scope for v1).
- **Required photo not taken:** Confirm stays disabled with the reason shown, so there's no dead-end error after tapping.
- **Photo upload:** the driver attaches a photo from the camera or gallery. A non-image file is rejected with a message, and Retake replaces the photo.
- **Exception doesn't fit a listed reason:** "Other" requires a short note before it can be logged. The note is shown as plain text, never interpreted as markup.
- **Safety / hallucination guard:** the checklist never ticks an item without a source signal. Every ticked row shows its evidence (GPS distance, scan ID, clock time), and missing or ambiguous data leaves the row unticked as "Check this". The UI never shows "Recorded" without a save acknowledgement. This is the exact failure that drives drivers to retake photos three times (UXR-07).

**Decision log**

1. **Kept Report exception at the top level, next to Mark delivered**, even though a single dominant button would be faster to scan. Burying exceptions behind "More" is exactly how the streamlined close-out could break the guardrail and the enterprise reporting customers depend on.
2. **No offline queue in v1. We show an honest "Not recorded yet" instead.** With 2 engineers and a 4-week pilot, building sync would eat the cycle. A visible failure plus Retry fixes the trust problem ("they retake three times") without the sync engine, which moves to the B1 full rollout.

**Evals**

| Eval | Type | Target |
|---|---|---|
| Pre-fill accuracy | % accuracy | ≥ 95% of auto-ticked checklist rows match ground truth in a weekly pilot audit sample, and 0 rows ticked without a source signal |
| Close-out time and taps | Time-on-task | Median ≤ 10 s from opening the stop card to "Recorded", and ≥ 80% of stops closed in ≤ 2 taps (baseline: 3 taps across 3 screens) |
| False success and guardrail | Safety triggers | 0 instances of "Recorded" shown for an unsaved stop, 100% of failed saves surface "Not recorded yet", and the weekly exception report rate stays at or above the pre-pilot baseline |

_____

## Wireframes / prototype

_A visual or interactive model of your proposed solution._

**Prototype:** [`04-roadmap/prototype.html`](prototype.html)

It shows the B1a doorstep close-out: a pre-filled compliance checklist on the stop card, "Mark delivered → Confirm" in 2 taps with an honest Recorded / Not recorded yet state, and "Report exception" one tap away. Four demo stops cover the happy path, a required photo, GPS drift and a wrong scan, plus a weak-signal toggle. After testing it also has photo upload, an "Other" exception note and a working "More" menu with the full route manifest.

_____

## PRD & prototype sprint reflection (Module 4)

### Confirm Claude's read, then audit MoSCoW

- **My finalized Must-Haves (after overriding the AI):**
  - **M1. 2-tap close-out on one screen.** Tap "Mark delivered" on the stop card, then tap "Confirm". No screen changes and nothing behind "More".
  - **M2. Pre-filled compliance checklist inline on the stop card.** Items we can fill from route, scan and GPS data (address match, package scan, time window) are already ticked, so the driver confirms instead of typing.
  - **M3. Required items flagged inline.** If an item can't be pre-filled (for example, a photo or signature the account requires), it's flagged on the same card. "Confirm" stays disabled until it's done, with no detour to another screen.
  - **M4. "Report exception / failed delivery" one tap from the stop card.** It sits next to "Mark delivered", never behind "More". This protects the guardrail.
  - **M5. Clear confirmed state, logged as a first-attempt confirm.** The stop visibly flips to Delivered with a timestamp and is recorded as a first-attempt in-app confirm. Without this the driver doesn't trust it (and keeps the paper), and we can't measure the metric.
- **What I demoted from Must → Should/Won't, and why:** None. I believe all five Musts are necessary.
- **One thing my PRD makes explicit that a vague brief would have missed:** exactly what is *not* in this Now work, and what is planned for Next or later, such as further enhancements to the stop card workflow.

### Check the prototype before you ship

- **Where the prototype revealed a gap in my PRD logic (and what I updated):**
  - **No "Other" exception reason.** Added "Other (describe what happened)" with a required note, plus a smart behavior and an edge case in the PRD.
  - **No way to upload a delivery photo.** Added a real photo upload that's required where the account needs it and optional elsewhere, and updated the technical constraints and edge cases.
  - **"More" didn't open.** Made it a working menu of non-core actions, including a full route manifest, and spelled out what lives there in Screen 1 and the smart behaviors.
- **My prototype check:** [04-roadmap/prototype.html](https://github.com/acooper-medallia/pm-final-project/blob/main/04-roadmap/prototype.html)
