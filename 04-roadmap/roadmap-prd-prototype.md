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

_The key elements of your simplified PRD._

_____

## Wireframes / prototype

_A visual or interactive model of your proposed solution._

_[screenshot or link to your prototype]_
