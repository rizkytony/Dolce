# Mateline X field-engineer app redesign: full handoff

_Last updated: 17 Dec 2026. This file holds all the context, findings, recommendations and open questions from the work so far. It goes with the prototype file `mateline-x-ui-reconstruction.html`._

**What's in this export**

| File | What it is |
| --- | --- |
| `mateline-x-ui-reconstruction.html` | The clickable prototype: one HTML file with no external links. It has 4 tabs: 1 Current app, 2 Site-first, 3 Compare, 4 Extreme simple. Open it in any browser. |
| `HANDOFF.md` (this file) | Context, decisions, every recommendation, open questions, how the HTML is built, and sources. |
| `APPENDIX-design-notes.md` | All 224 hover notes from the prototype as tables: the issue and fix for every element of the current app, and the reason for every element of the proposals. |

---

## 0. How to continue in another AI

1. Upload all three files to the new AI chat (or paste `HANDOFF.md` and attach the HTML).
2. Paste the prompt below as your first message.

```text
You are a senior UI/UX designer with workforce-management (WFM) and field-service
experience, and good system-design skills. You are helping me, a digital
transformation manager. Think systematically, keep things simple and doable, and
ask me to clarify when something is unclear.

Context: we are redesigning the field engineer (FME) experience of Huawei's
Mateline X app (the OWS/AUTIN mobile app used for telecom site maintenance).
I've attached:
- HANDOFF.md: full context, findings, decisions, recommendations, open questions
- APPENDIX-design-notes.md: every hover note (issue + fix) from the prototype
- mateline-x-ui-reconstruction.html: the clickable prototype (4 tabs)

Read HANDOFF.md fully before answering. Keep these rules:
1. All personal and business data stays masked or fictional (names, emails,
   employee IDs, phones, vendor/tower-company names, site IDs, coordinates,
   addresses, serial numbers). Never put real ones into the prototype.
2. Keep the prototype a single self-contained HTML file. Make small, exact edits;
   don't rewrite working parts. Test in a browser after each change.
3. Mark anything inferred or guessed as such.
4. Explain recommendations with the reason and the evidence or benchmark behind them.

First, confirm in 5 bullets what you understood, then wait for my next request.
```

---

## 1. Who and why

- **User:** a digital transformation manager working on the WFM / field-maintenance stream for a telecom operator. They want an assistant that thinks like a **UI/UX designer with WFM experience**, works systematically, keeps every action simple and doable, and asks when unclear.
- **Goal:** make the field engineer's daily tool easier and more useful, so they can **fix faults on site first time with help from tools**, and cut admin and wasted trips.
- **App in scope:** **Huawei Mateline X**, the mobile app of Huawei **OWS** (Operation Web Services), which sits under **AUTIN** (Huawei's managed-services suite). The real job steps are **Download → Accept → Depart → Arrive → Execute → Complete**. Task types are **CM** (corrective), **PM** (preventive), **PLM** and **NRO**.

## 2. Status at a glance

| Item | Status |
| --- | --- |
| Research on Mateline X and benchmark apps | Done (section 4) |
| Tab 1: current app rebuilt from 30 real screenshots (21 screens, 113 notes) | Done; Task detail screen is still **inferred** |
| Tab 2: site-first proposal (9 screens, 46 notes) | Done, clickable |
| Tab 3: current vs proposed comparison (13-row table, 8 KPIs, 11 side-by-side sections) | Done |
| Tab 4: extreme-simple engineer app (9 screens, 3 sheets, 65 notes, EN/ID) | Done, clickable |
| Full-screen phone mode (`#app1`, `#app2`, `#app4`) | Done; tested on an emulated iPhone 13 |
| **WFM prioritization score** | **Missing.** Tab 4 uses placeholder scores. A Notion page "Work Order Priority Engine" exists, but its sections (Scoring model, Override rules, Change log) were empty on 12 Dec 2026. |
| Code location | GitHub repo `Dolce`, branch `claude/hopeful-bohr-eg0jcg`. No pull request. |

## 3. How we got here (timeline)

1. **Research:** what Mateline X does, how it compares to other field-service apps, and what is missing for the engineer.
2. **First prototype:** inferred from store listings and reviews. No screenshots yet.
3. **Rebuilt from 16 + 2 real screenshots** (home, tools, tasks, route, alarms, outage, FME management, RNA, FSO Tools, TLP ticket, battery claim, BOT ticket, PG Backup, EHS). This corrected the first report: the app is stronger than public info suggested.
4. **User's idea:** stop using the ticket/WO as the starting point; make the **site** the main object, with tasks inside it. Built as tab 2, with tab 3 comparing. **Verdict: yes, site-first for the engineer and ticket-backed in the system.**
5. **12 more screenshots** (Siprus site lookup and its tabs, Location Tagging, SPHS spare-part query and detail, ticket detail, main menu, FM Engineer funnel) plus a **full-screen mode** for phones.
6. **User confirmed: "Rejected" means the engineer declined.** The engineer must report properly when they can't go, not just reject. The WFM prioritization score should be used later.
7. **User felt tab 2 is too heavy.** Built **tab 4, extreme simple**, after research on field-app best practice, thinking as the engineer.
8. **This export.**

---

## 4. Research findings (Mateline X and benchmarks)

### 4.1 What Mateline X has (confirmed by screenshots)
- Route planning, alarm query (active and history), offline mode with a manual **Download** step.
- "Intelligent filling" from history; tickets prefilled with site and engineer info.
- Spare-part request, site-permit request, JSA/EHS safety, escalation to TLP, an "AI Detection" filter.
- Site power data (mains, rectifier, battery), permit validity, a location-correction workflow (Location Tagging), spare-part tracking with evidence, a per-engineer WO funnel (FM Engineer).
- **Siprus** shows one site's NAV (availability), site info, alarms, WO, TT, punch list, PG, JSA, SAP (site access permit) and RMA. In effect it is already a site-first view.
- The app is a **super-app of separate plugins**: at least 7 visual styles, serif and sans fonts, English and Indonesian mixed.

### 4.2 What users report (public reviews, mostly 2022–2024)
Crashes and freezes; login loops that block clock-in; work orders not loading or steps stuck; inaccurate GPS; barcode scanner failing; heavy battery use. The older Android app had about 3.2★ from about 1,400 ratings. AppBrain listed Mateline X as **removed from the iOS App Store on 2 Sep 2026**. **Confirm with Huawei.**

### 4.3 Benchmark apps
| App | What to borrow |
| --- | --- |
| Salesforce Field Service (Agentforce) | Pre-Work Brief you can listen to; AI post-work summary; voice-to-form; Visual Remote Assistant |
| Microsoft Dynamics 365 Field Service | Copilot work-order recap; functional locations (site hierarchy); offline; reason codes |
| ServiceNow FSM | Full offline mode; Now Assist form auto-fill and voice; separate manager app |
| IFS Field Service | Offline job packs (procedures, schematics, parts); guided workflows |
| Zinier (common with telcos in Asia) | No-code forms that change by work or asset type |
| ServiceTitan | Barcode/OCR scanning, equipment history, one-tap status, van stock, follow-up SOP |
| Sitetracker (built for telecom sites) | Site-centred work, geofencing |
| IBM Maximo Mobile | Work list plus map, asset/location-centred work |
| SafetyCulture | Credentials with expiry, checklists |
| Uber / Gojek driver apps | One main action, glanceable, offline trip end, simplified menus |

### 4.4 Main conclusion of the research
> **Mateline X is a strong control tool for the dispatcher/NOC, but a weak helper for the engineer.** It tracks where engineers are and whether SLAs are met. It does less to help them fix the fault first time and finish the admin fast.

Gaps from the engineer's view, by moment of the day:
- **Before the job:** no AI job brief; no day plan with SLA risk; no parts check before leaving; no site access info (keys, permits, landlord, hours).
- **On site:** static SOP instead of guided troubleshooting; no live alarm-clear check in the app; no video help from an expert; documents not stored offline; history only at site level, not per board/RRU.
- **Close-out:** no voice-to-text or AI report; basic photo upload without a checklist.
- **All day:** stability and sync trust; visible sync status; safety tools (pre-climb checklist, lone-worker check-in); battery drain; no "wrong info" feedback to dispatch.

Priority order suggested: **1** fix trust (stability, login, sync) → **2** cut admin (voice, auto-fill, photo checklist) → **3** know before you go (brief, parts check) → **4** fix first time (live alarm check, guided steps, video help) → **5** safety.

---

## 5. Tab 1: the current app (rebuilt from screenshots)

**Screens (21):** Onboarding, Home, Tools, My tasks, Route planning, Query alarms, Outage stats, FME Mgmt, RNA, FSO Tools, TLP ticket, Battery claim, BOT ticket, PG Backup, EHS Commitment, Siprus (site lookup), Location tagging, Spare-part query, Spare-part detail, FM Engineer, Task detail (**inferred**).

Each element has a hover note: what it is, the UX issue and a suggested improvement. All of them are in the appendix.

### Top findings from the real screens

1. **Siprus already shows everything about one site** (availability, power, engineers, alarms, WO, TT, punch list, PG, JSA, permits, RMA). The site-first idea mostly **reuses data that already exists**.
2. **A super-app made of separate plugins.** At least 7 visual styles (navy core, red FSO Tools, cyan claim/BOT/Siprus, black ticket, white serif PG Backup, blue-gradient EHS, orange-card spare-part query), serif and sans fonts, and mixed English and Indonesian text.
3. **Home is built for managers, not engineers.** It shows network KPIs, and an engineer's tasks are hidden in Tools → “wfmtask”.
4. **Too many entry points:** 28 tools plus 13 FSO menu items, with duplicates (Request Sparepart, FME Exam), developer names (c_checklist_custom, checklist_unrefactor_…) and grey placeholder icons.
5. **Empty states don't explain anything:** “--%”, “NA”, “No data”, “Data Not Available”. Is it no work, no permission, or a sync failure?
6. **Data quality:** alarms dated 2163, empty Site/BTS fields, emails used as engineer names, raw database fields (current_phase, wo_status, cl_approver), “FME Name: undefined”, and CMDB site pins 200+ m off (about 2,200 manual location tags).
7. **Dispatch funnel (FM Engineer):** in the sample about 70% of dispatched WOs are declined by the engineer (no reason recorded) and under 20% are completed.
8. **Layout bugs:** truncated labels (“Site discon…”, “Current M…”) and Quick Entry text overlapping its icons.
9. **Forms don't reuse data the app already has:** EHS asks for name, office and supervisor; PG Backup requires a Task ID with no picker; the genset ID must be typed.

### Already strong (correcting my earlier report)

- Route planning, alarm query (active and history), offline mode with a Download step
- Intelligent filling from history, prefilled site and engineer info in tickets
- Spare-part request, site-permit request, JSA/EHS safety, escalate to TLP, AI Detection filter
- Site power data (mains, rectifier, battery), permit validity, a location-correction workflow, spare-part tracking with evidence, and a per-engineer WO funnel

**Extra findings from PG Backup and EHS (screens 14–15):**
- PG Backup: Task ID is required but has no picker; the title is cut off; read-only fields look editable; the genset ID must be typed (should be scanned); START has no photo, hour-meter or GPS check. Suggested flow: START with photo, GPS and hour meter → running timer → STOP prompted when the power alarm clears.
- EHS Commitment: no back button; name, office and supervisor must be retyped; certificates (WAH, First Aid, Electrical, Driver, WAH License) show no status. Suggested: a certificate wallet with Valid / Expiring / Missing badges, a WAH check before climbing tasks, and a 3-point summary of the legal letter.

---

## 6. Tab 2: the site-first proposal

### Your idea: the site as the main object. Is it good?

> **Yes, with one rule: site-first for the engineer, ticket-backed in the system.** Engineers travel to places, not to ticket numbers. Keep tickets/WOs underneath, because SLA, KPI, vendor payment and NOC reporting are all counted per ticket.

#### Why it works

- **Matches how FMEs plan:** by location and drive time.
- **Bundles work:** one CM visit can also close the PM, battery claim and punch list at the same site, so fewer repeat trips.
- **One check-in per visit:** Depart, Arrive and Leave are recorded once, not per ticket.
- **Full context in one place:** alarms, assets, history, access and permit lead to better first-time fixes.
- **Mateline already has the data:** Site ID is on every form, and alarms, site list and permits already exist as tools.

#### New evidence from your latest screenshots

- **The data is already joined by site.** Siprus shows availability, power, engineers, alarms, WO, TT, punch list, PG, JSA, permits and RMA for one Site ID. Step 1 of the roll-out is mostly front-end work.
- **Pushing tickets one by one is noisy.** In the FM Engineer sample, engineers decline about 70% of dispatched WOs, with no reason recorded, and under 20% are completed. Assigning work by site/cluster should help, and Reject should become “Can't go” plus a reason (see tab 4).
- **Site pins are often wrong.** About 2,200 location tags, many 200+ m off the CMDB. Clean pilot-site pins first, and add the pin check at arrival.
- **Part requests leave the app.** Evidence is PC and chat screenshots, and the requester shows as “undefined”. Request parts from the task instead.

#### Watch-outs

- **Priority must follow the most urgent task (SLA)**, not alphabetical or route order.
- **Work that isn't at one site** (fibre cut between sites, hub outage hitting end sites, office work, exams) needs an “Area / link” object or a “No site” list.
- **Several FMEs at one site:** assign per task and show who else is there.
- **Dispatchers, NOC and vendor billing** still need ticket views. Keep them.
- **Backend:** OWS eventually needs a “Visit” record. Start by grouping by Site ID in the app only.

#### How it fits together

`Site (assets · access · alarms · history)  →  Visit (depart · arrive · leave once (GPS))  →  Tasks (CM · PM · PG · claim · steps · photos)  →  Ticket / WO (SLA · KPI · billing (unchanged in OWS))`

#### Roll-out in 3 steps

1. **Group by site in the app:** site page built from existing data (alarms, history, permits). No backend change.
2. **Add the Visit:** one depart/arrive/leave with geofence, plus a leave-site alarm check.
3. **Add smart help:** nearby overdue work, AI job brief, certificate gate. Pilot in one cluster first.

**Screens:** Today, Sites map, Site page, Task: CM fault, Task: PG backup, Leave site, Report issue, Tools, Me.

**Demo flow:** Navigate & depart → I've arrived → pin check (GPS is 231 m from the saved pin, update it?) → open the CM task (steps, photos, parts request with scanned serial and alarm evidence attached) → PG backup (scan genset, start timer) → Leave site (live alarm check, pending tasks, uploads, AI report closes the whole visit). Offline toggle queues actions and syncs later.

**Data model:** Site → Visit (geofenced depart / arrive / leave once) → Tasks → Ticket/WO (unchanged in OWS for SLA, KPI, billing).

---

## 7. Tab 3: current vs proposed (tab 1 vs tab 2)

Left: the real screen (tab 1). Right: the site-first proposal (tab 2), shown live in its current demo state. Each row explains what changes, why, which app it's inspired by and what to measure. For a much simpler engineer app, see tab 4.

| Area | Current Mateline X | Proposed | Inspired by |
| --- | --- | --- | --- |
| First screen | Network KPI dashboard (built for managers) | “Today”: next site, why it's urgent, one button to depart | Salesforce Pre-Work Brief; Maximo work list + map |
| Unit of work | Ticket / WO number, one at a time | Site → visit → tasks (tickets kept in the backend) | Sitetracker (telecom sites), Dynamics 365 functional locations, Fieldwire |
| Check-in | Download → Accept → Depart → Arrive per WO | Auto-download; depart/arrive/leave once per site visit, with geofence | Sitetracker geofencing; IFS / ServiceNow offline-first |
| Doing the job | Static SOP; separate checklist, JSA and EHS tools | AI brief, safety gate, guided steps, photo checklist, voice notes | Zinier, IFS guided workflows, ServiceNow Now Assist |
| Closing | Complete button per WO | Leave-site check: live alarm clear, pending tasks, uploads, AI report | Salesforce post-work summary + Mateline's own alarm data |
| Tools | 28 + 13 icons, developer names, duplicates | ~22 tools grouped by job stage; manager tools by role | Maximo, ServiceTitan |
| Safety & certificates | EHS form, retype name, accordions without status | Certificate wallet with expiry, auto check before work at height | SafetyCulture Credentials |
| Site information | Siprus: exact Site ID, 10 abbreviated tabs, raw field names, numbers without units | Site page: open work first, power and permit in plain words, team nearby | Mateline's own Siprus data; Sitetracker; Maximo |
| Spare parts | Separate query of all orders; requester “undefined”; evidence as PC and chat screenshots | Request inside the task: suggested part, scanned SN, alarm evidence attached | ServiceTitan, Maximo |
| Site location | Separate tagging tool; CMDB pins often 200+ m off | Pin check at arrival, sent to CMDB approval | Sitetracker geofencing, ArcGIS Field Maps |
| Dispatch | WOs pushed one by one; sample: ≈70% declined with no reason, under 20% completed | Work follows site/cluster ownership; “Can't go” needs a reason that starts the fix (tab 4) | Sitetracker, Dynamics 365 scheduling (confirm in the pilot) |
| Look & language | 6 header styles, 2 fonts, English/Indonesian mixed | One design system, one language setting, outdoor contrast | — |
| Taps to start the most urgent job | ≈6: Home → Tools → wfmtask → WO → Download/Accept → Depart (estimate) | 1: “Navigate & depart” | Measure in the pilot |

**KPIs to measure in a pilot**

- **Visits per closed task:** Should fall as work is bundled per site
- **Repeat visits within 7 days:** Leave-site alarm check should cut these
- **First-time fix rate:** Brief + parts check + history
- **Assignment → depart time:** One-tap start from “Today”
- **Admin minutes per visit:** Prefill, voice, photo checklist
- **PM compliance:** “Nearby overdue” suggestions
- **WO decline rate:** Should fall with site ownership; every decline has a reason
- **Sites with pin offset > 100 m:** Pin check at arrival fixes them over time

### Item-by-item comparison (11 sections)

#### 1 · First screen: what the engineer sees on opening the app
- **Today:** Network KPIs (Live network status, site charts, availability) built for managers. Many “--%” and “NA” values. Tasks are not on Home.
- **Proposed:** “Today”: the most urgent site, why it matters, the tasks waiting there and one button to navigate. Below it, the day's route and a nearby suggestion.
- **Inspired by:** Salesforce Pre-Work Brief; IBM Maximo work list and map
- **Measure:** Time from assignment to Depart

#### 2 · Starting work: ticket list → site page
- **Today:** “My tasks” (Tools → wfmtask): CM/PM/PLM/NRO counts and a list of separate WOs. Shows “No data” when empty. Depart/Arrive repeat per WO.
- **Proposed:** The site page: live status, one visit (depart/arrive/leave once), all tasks at the site with SLA, plus access and permit. The ticket number is a small reference.
- **Inspired by:** Sitetracker (geofenced site visits); Dynamics 365 functional locations; Fieldwire
- **Measure:** Visits per closed task; on-site time accuracy

#### 3 · Doing the job
- **Today:** Work-order detail was not in your screenshots (left is my inferred version). Today SOP, checklists (3 plugins), JSA and EHS are separate tools.
- **Proposed:** One task screen: AI brief (listen while driving), safety gate with automatic certificate check, guided steps, photo checklist, voice notes. Complete shows what's missing.
- **Inspired by:** Salesforce / Dynamics AI summaries; Zinier adaptive forms; IFS guided workflows; ServiceNow Now Assist voice
- **Measure:** First-time fix rate; admin minutes per task

#### 4 · Alarms
- **Today:** A separate “Query alarms” tool. BTS ID, site name and network type are empty; dates show 2163; Cleared alarms appear under Active.
- **Proposed:** Alarms live inside the site, with relative time and standard colours, and each alarm links to the task that fixes it. Before leaving, a live check confirms it cleared.
- **Inspired by:** Standard NOC severity colours; Mateline's own NMS data, used in context
- **Measure:** Repeat visits within 7 days

#### 5 · PG backup
- **Today:** A form plugin: required Task ID is empty with no picker, title cut off, PG ID typed by hand, START with no evidence or GPS check.
- **Proposed:** PG backup is a task created from the mains-power alarm. Scan the genset, one photo (hour meter read automatically), then a running timer, with an alert when mains returns.
- **Inspired by:** Maximo barcode scanning; ServiceTitan OCR
- **Measure:** Backup-hour disputes; fuel per backup hour

#### 6 · Tools
- **Today:** 28 tools plus 13 in FSO Tools. Developer names (c_checklist_custom, checklist_unrefactor_…), grey placeholder icons, duplicates.
- **Proposed:** About 22 tools grouped by job stage (Before you go · On site · Escalate · Me), plain names, one icon style. Manager tools only for supervisors.
- **Inspired by:** IBM Maximo, ServiceTitan (role-based mobile menus)
- **Measure:** Time to find a tool (usability test)

#### 7 · Safety: EHS and certificates
- **Today:** EHS Commitment form with no back button. Name, office and supervisor retyped. Certificates in accordions with no status. A long legal letter.
- **Proposed:** A certificate wallet with status and expiry (renew, upload by photo), checked automatically before work at height. EHS signed once a year, summary first.
- **Inspired by:** SafetyCulture Credentials
- **Measure:** Expired certificates found on site (target 0)

#### 8 · Escalating a site problem
- **Today:** “Membuat Tiket”: long prefilled blocks, typed title, a flat list of 9 case types with only a Clear button, Indonesian in an English app.
- **Proposed:** Report issue from the site: prefilled and collapsed, grouped categories with icons, automatic title, one-tap site status, photo or voice evidence.
- **Inspired by:** Zinier mobile forms; general mobile form best practice
- **Measure:** Time to raise a ticket; tickets returned for missing info

#### 9 · Site information: Siprus → site page
- **Today:** Siprus: type the exact Site ID, then 10 abbreviated tabs (NAV, TT, Punc…, JSA, SAP, RMA). Raw field names (current_phase, wo_status), numbers without units, an empty GENSET heading.
- **Proposed:** The same data on the site page, written for the engineer: open work first, power in plain words (backup ≈ 2 h, no genset), permit validity, team nearby with a call button, 7-day availability in one card.
- **Inspired by:** Mateline's own Siprus data; Sitetracker site record; Maximo asset hierarchy
- **Measure:** Time to answer “what do I need for this site?” before departure

#### 10 · Spare parts: SPHS query → request inside the task
- **Today:** A separate SPHS query lists all 18,400 orders. The detail page shows “FME Name: undefined”, an empty consignee phone, and evidence as screenshots from a PC and a chat app.
- **Proposed:** Request the part from the task: part suggested from the fault history, faulty SN scanned, NMS alarm record attached automatically, delivery point and contact prefilled. The status stays visible in the task.
- **Inspired by:** ServiceTitan and IBM Maximo (parts from the work order); barcode / OCR scanning
- **Measure:** Part requests returned for missing info; time from request to delivery

#### 11 · Site location: Location Tagging → pin check at arrival
- **Today:** A separate tool with about 2,200 manual tags. CMDB offsets of 200+ m are common, and free-text notes contradict the numbers (“Ok” with 253 m).
- **Proposed:** At arrival the app compares GPS with the saved pin and asks once: “Update pin here?” The correction goes to CMDB approval, so automatic (geofence) arrival gets more reliable over time.
- **Inspired by:** Sitetracker geofencing; ArcGIS Field Maps
- **Measure:** Sites with pin offset over 100 m; share of arrivals detected automatically

---

## 8. Tab 4: extreme simple (the engineer's app)

An engineer on site only asks five things: **What now? Can I go? How do I fix it? Who can help? Am I done?** Each one gets one screen and one big button. Tickets, KPIs and the 41 tools stay in the system (or in tab 2 for seniors). Try it: **Go → I've arrived → Start fix → 5 steps → Finish.** Then try **Can't go**: it asks for a reason and starts the fix, instead of a plain Reject. Tap **EN** to switch to Bahasa Indonesia. All data is fictional.

### 5 questions, 5 screens

`What now? (one job, one button)  →  Can I go? (Go, or Can't go + reason)  →  How do I fix it? (1 step per screen)  →  Who can help? (ask · call · video)  →  Am I done? (the network checks)`

> **Yes, tab 2 is too heavy for the engineer.** It shows everything about a site. On site, the engineer needs the next action, not the whole site. Tab 4 keeps the same data and backend, and shows only the next action.

#### 10 rules behind tab 4

1. **One job on screen, one big button.** No menu, no tab bar, no KPI. _(Based on: GOV.UK “one thing per page”; Gojek driver app clean-up (“Project Konmari”))_
2. **The app decides the order, and says why.** The priority score picks the job; “Why?” shows the factors. _(Based on: Your WFM prioritization score; Salesforce pre-work brief)_
3. **Glove and sunlight proof.** Buttons 56–64 px, no swipes, black on white, no thin grey text. _(Based on: Field-app touch-target guidance; UTS technician study; Apple accessibility)_
4. **Never blocked by signal.** Everything saves on the phone and syncs later; the screen says so. _(Based on: Dynamics 365 Field Service, Skedulo, Uber driver app offline trip end)_
5. **Undo instead of “Are you sure?”** Go and Finish happen at once, with 5 seconds to undo. _(Based on: Baymard (accidental taps); Uber driver app)_
6. **Camera and voice, not typing.** Serials are read from the photo; notes are spoken. _(Based on: Salesforce voice-to-form; Deloitte on voice inspections)_
7. **Help on every screen.** Ask, call a senior, or let them see your camera. _(Based on: IBM, Aberdeen / Librestream remote assistance; TSIA first-time fix data)_
8. **“Can't go” needs a reason, and the reason starts the fix.** _(Based on: Decline reason codes in OctopusPro, Dynamics 365, Oracle; ServiceTitan follow-up SOP)_
9. **The network says when you're done.** A live alarm check, not a form. The report writes itself. _(Based on: Mateline's own NMS alarm data; Salesforce post-work summary)_
10. **Talk like a colleague, in Bahasa.** Short words, chat that looks like WhatsApp. _(Based on: Gojek UX writing; ~9 in 10 Indonesians use WhatsApp monthly (We Are Social 2026))_

#### “Can't go” replaces “Reject”

Today about 70% of dispatched WOs are declined, with no reason recorded. In tab 4 the engineer can't just say no. They pick a reason in one tap, and the reason starts the fix:

- **Vehicle / still busy:** dispatcher sees it at once, with the time you can go.
- **No access / permit:** permit team is asked; the SLA gets an “access” flag, not the engineer's name.
- **Missing part:** a part request starts; the job waits for the part.
- **Unsafe:** supervisor is told. Refusing unsafe work is always right.
- **Sick:** all of today's jobs are handed over in one tap.

How hard it is to say no depends on the priority score:

- **80–100 · urgent:** Reason required. The job goes to the nearest engineer at once and the supervisor is told.
- **50–79 · normal:** Reason and “when can you go” required. The dispatcher decides: wait or reassign.
- **0–49 · low:** Reason required. The job moves to a later slot automatically.

Every reason is counted each week, by site and by engineer. The 70% then becomes a list of problems you can fix: vehicles, permits, parts, workload.

#### Your WFM prioritization score plugs in here

> The score in this demo (92, 64, 41) and its factors are **placeholders**. I couldn't find the model we built in another chat. Share its factors and weights and I'll wire it in.

- **Orders the “Now” card:** the highest score is always the next job.
- **Explains itself:** “Why?” shows the top factors in plain words.
- **Sets how hard it is to say no:** the 3 tiers above.
- **Checks declines later:** compare decline reasons with the score each week. Many declines on high-score jobs is a red flag.

#### Tab 2 or tab 4?

> **Both, for different people.** Tab 4 is the engineer's daily app. Tab 2 becomes “More about this site” for seniors, supervisors and complex jobs, one tap away. Same data, same backend. Pilot tab 4 with one cluster first.

### Current vs site-first vs extreme simple

| Area | 1 · Current | 2 · Site-first | 4 · Extreme simple |
| --- | --- | --- | --- |
| First screen | Network KPI dashboard | “Today”: next site, quick actions, nearby work | One job card and one “Go” button |
| Navigation | 2 tabs, 41 tool icons | 4 tabs, ~22 tools | No menu. Back, Help and Me only |
| Order of work | Engineer picks from a WO list | Sites sorted by SLA and drive time | Priority score picks; “Why?” explains |
| Saying no | Reject, no reason (≈70% declined) | Accept the visit, not each ticket | “Can't go” + 1-tap reason that starts the fix |
| Doing the job | Static SOP, separate forms | Guided steps inside a rich task page | One step per screen, big answers |
| Getting help | Outside the app (calls, chat groups) | Report issue, team on site page | Help on every screen: ask, call, video |
| Site information | Siprus: 10 abbreviated tabs | Full site page | Only what this job needs; full page one tap away |
| Finishing | Complete button per WO | Leave-site check and AI report | Live alarm check, report written for you, Undo |
| Language | English/Indonesian mixed | One language setting | Bahasa or English in 1 tap, plain words |
| Taps to start | ≈6 (estimate) | 1 | 1 |
| Typing on site | Names, serials, times retyped | Prefilled, scan for serials | Almost none: camera and voice |
| Best for | — | Seniors, supervisors, complex jobs | Every engineer, every day |

### How tab 4 behaves (for whoever builds it)
- **Now screen:** greeting with jobs done today, one job card (site, problem, time left to fix, drive time, work-at-height warning), a priority score chip with **Why?**, and a small "Later today" list. Footer: **Go** and **Can't go**. While on a job, only **Continue**.
- **Go:** marks Depart, tells the dispatcher, shows a 5-second **Undo**. On the way: drive time and km, **Open in Maps** (hand off to Google Maps/Waze), **Listen to the brief**, a 3-line brief (what's wrong, what to bring, access). GPS checks in within 100 m (an "I've arrived" button stands in for it in the demo).
- **At the site:** a pin check only if the saved pin is far off ("The map puts this site 230 m away. Are you at the tower?" Yes moves the pin and sends it for approval). A one-tap **Start genset** if mains are off (run time is recorded). The main task with steps and minutes. **While you're here** extras (PM due soon, battery photo for a claim) become extra steps.
- **Steps:** one per screen with progress bars. Types: safety confirm (with automatic certificate check), yes/no ("No" opens help), photo (serial read by OCR), **live network check** (with no signal: "we'll confirm when you're back online", confirmed automatically when signal returns), quick checklist (All OK, or "Something's wrong" → report a problem).
- **Done:** big tick, the proof collected (network confirms the fix, photos, genset time, pin fixed, extras), a report written for the engineer (edit or add a voice note), **Finish → next job** with Undo.
- **Can't go:** priority tier box at the top; 7 reasons (vehicle, still busy, no access/permit, missing part/tool, not safe, sick/emergency, something else). Picking one shows what it starts. "When can you go?" (30 min / 1 h / after 13:00 / not today) is required for "still busy", and for vehicle/access/part when the job is normal priority (50–79). "Something else" needs a voice note. "Not safe" takes an optional photo. **Sick** hands over all of the day's jobs. The Send button stays grey and says what's missing.
- **Help (on every working screen):** ask the assistant (WhatsApp-style chat, answers cite site history or the manuals), call a senior, video "show me", I need a part (photo of the old part → nearest stock from a colleague's car or the warehouse → evidence attached automatically, so the requester is never "undefined"), report a problem (6 big tiles + photo/voice).
- **Me:** certificates with expiry and Renew, language, "I can't work today".
- **Language:** every string in English and Bahasa Indonesia (1-tap EN/ID).
- **Demo data:** 3 jobs. JKT-0388 Margonda Hub, site down, score 92 (urgent). JKT-0412 Beji, genset fuel low, score 64 (normal). JKT-0290 Cimanggis, quarterly PM, score 41 (low). All fictional.

### Placeholder priority factors used in the demo (replace with the real WFM model)
| Job | Factors (points) | Score |
| --- | --- | --- |
| Margonda Hub | SLA 1 h 35 m left (+30), ~4,200 customers without 4G (+25), whole site down (+20), hospital in coverage (+10), 12 min away (+7) | 92 |
| Beji | Genset fuel 15% (+25), SLA 4 h (+20), site goes down if mains fail (+12), 9 min away (+7) | 64 |
| Cimanggis | PM due in 3 days (+22), no customer impact today (+10), 14 min away (+9) | 41 |

---

## 9. Decisions and recommendations (summary)

1. **Site-first for the engineer, ticket-backed in the system.** Keep tickets/WOs in OWS for SLA, KPI, billing and NOC; the engineer starts from a site and a visit.
2. **Tab 4 is the engineer's daily app; tab 2 becomes "More about this site"** for seniors, supervisors and complex jobs. Same data and backend.
3. **Replace Reject with "Can't go" + reason.** The reason starts a fix (reassign, permit, part, supervisor). Count reasons weekly by site and engineer.
4. **How hard it is to decline follows the priority score:** 80–100 urgent (reason, immediate handover, supervisor told); 50–79 normal (reason + time, dispatcher decides); 0–49 low (reason, moves to a later slot).
5. **The WFM prioritization score drives four things:** the order of the Now card, the "Why?" explanation, the decline tier, and a weekly check of declines vs score (many declines on high-score jobs = red flag).
6. **Roll-out:** pilot one cluster (about 6 weeks, 10–15 engineers) → group by site in the app (no backend change) → add the Visit record in OWS → add smart help. Clean the pilot sites' pins first (geofence needs ~100 m accuracy).
7. **Fix trust first:** stability, login and sync, before new features.

## 10. Open questions and missing inputs

| # | Needed | Why |
| --- | --- | --- |
| 1 | **WFM prioritization score:** factors, weights, score range, tier cut-offs, override rules (Notion page "Work Order Priority Engine" is still empty) | To replace the placeholders in tab 4 and set the decline tiers |
| 2 | Screenshots of a **work order in progress** (task list with items, task detail, Execute/feedback) | Tab 1 Task detail is still inferred |
| 3 | Home screen from an **FME-only account** | The screenshots came from an account with ADMIN, DISP and FME roles |
| 4 | Which Tools icon opens which plugin; whether Spare-part query opens from "Request Sparepart" | Some links in tab 1 are guessed |
| 5 | What happens after START on PG Backup; the end of the EHS form | Not in the screenshots |
| 6 | Is Mateline X still on the iOS App Store / distributed privately? | AppBrain reported removal on 2 Sep 2026 |
| 7 | Can OWS add a **Visit** record (one visit → many tickets) and **decline reason codes**? | Main backend changes for tabs 2 and 4 |
| 8 | Is there an API for a **live alarm check** from the NMS, and OCR for labels? | Needed for "the network says when you're done" and no-typing steps |

## 11. Suggested next steps (simple and doable)
1. Fill in the WFM score model (item 1 above) and wire it into tab 4.
2. Test tab 4 in full-screen mode with **5–8 engineers** from mixed regions and job types. Give them 4 tasks: start the urgent job, decline one with a reason, finish a fix, ask for a part. Note where they hesitate.
3. Pull a **baseline** from OWS: decline rate and reasons, assignment → depart time, first-time fix, repeat visits within 7 days, admin minutes per visit, crash-free sessions, sync success.
4. Take the backend questions (items 7–8) to Huawei early.
5. Pilot one cluster, then decide: improve Mateline X, add a companion app, or replace.

---

## 12. Data and privacy rules
- The real screenshots contain personal data (names, emails, employee IDs, phones, vendor and tower-company names, site IDs and names, coordinates, addresses, serials). **Never commit or share raw screenshots.**
- Everything in the prototype is masked or fictional. Engineers are "Engineer A/B/C"; emails use `example` domains; site IDs and serials are made up or masked (e.g. `RM48-••••7731`).
- Keep the client and organisation names out of the prototype and shared documents.
- The prototype is for internal UX discussion only. It uses no Huawei logo or branding.

## 13. How the HTML is built (for whoever edits it next)
- **One file, about 300 KB and 2,900 lines,** with inline CSS and JS and no external libraries, fonts or images. Works offline.
- **Tabs:** `#tabs` buttons with `data-p="pane1…pane4"`; panes `#pane1…#pane4`. The URL hash opens a tab (`#pane2`) or full screen (`#app1`, `#app2`, `#app4`).
- **Tab 1:** phone `#phone`, screens `section.screen#s-<id>`, navigation `go('<id>')`, jump menu `#nav [data-s]`. Hover notes come from the `N` object keyed by `data-n`: `[source "seen"|"inf", title, what, issue|null, improvement]`. Red "!" issue markers come from the `data-x` attribute (shown when "Mark UX issues" is on).
- **Tab 2:** phone `#phone2`, screens `#n-<id>`, state object `S`, notes `N2` keyed by `data-m`: `[principle or "insp:<app>", title, what, replaces, benefit]`.
- **Tab 3:** static summary table and KPI cards, plus `CMP` (11 items) rendered by `buildCompare()` with live mini-phones copied from tabs 1 and 2.
- **Tab 4:** phone `#phone4`, screens `section.x-scr#x-<id>`, all rendered from state `X` by `render4()`; navigation `go4(id)`; one click handler on `[data-a]` actions (values in `data-v`). Strings in `L4` as `[English, Indonesian]` with `t4(key, vars)`. Jobs in `JOBS4` (score, factors, steps), reasons `R4`, problem types `PC4`, notes `N4` keyed by `data-k`: `[title, what, removes, based on]`. CSS classes are prefixed `x-`.
- **Full screen:** `enterFS(n)` / `exitFS()`; the ⋮ menu (`#fsmenu`) switches between tabs 1, 2 and 4, restarts the demo, or exits.
- **Pitfalls already hit:** tab 1 uses `data-x` for issue badges and `.me` for the map dot, so don't reuse those names; `.fsmenu button{display:block}` overrides `hidden` (fixed with a `[hidden]` rule); hover notes need `overflow-anchor:none` to avoid scroll jumps.
- **Testing:** open in Chromium with Playwright, click through each flow, check for console errors, and check an iPhone 13 emulation for horizontal overflow and full-screen size.

## 14. Sources
**Mateline X / Huawei:** [Mateline X – App Store](https://apps.apple.com/us/app/mateline-x/id1630865976) · [Mateline X – AppBrain](https://www.appbrain.com/appstore/mateline-x/ios-1630865976) · [Mateline (Android) – AppBrain](https://www.appbrain.com/app/mateline/com.huawei.mateline.mobile) · [Huawei AUTIN](https://carrier.huawei.com/en/products/service-and-software/AUTIN) · [AUTIN: Helping you go digital](https://www.huawei.com/en/huaweitech/publication/85/autin-helping-you-go-digital) · [RCR Wireless on Huawei OWS](https://www.rcrwireless.com/20180314/network-infrastructure/huawei-looks-to-cut-service-provider-opex-with-automation-solution)

**Benchmarks:** [Salesforce Agentforce for Field Service](https://www.salesforce.com/news/stories/agentforce-for-field-service-announcement/) · [Salesforce AI copilot for field service](https://www.salesforce.com/blog/ai-copilot-for-field-service/) · [Dynamics 365 Field Service Copilot](https://learn.microsoft.com/en-us/dynamics365/field-service/copilot-overview) · [Dynamics functional locations](https://learn.microsoft.com/en-us/dynamics365/field-service/functional-locations) · [ServiceNow FSM mobile](https://www.servicenow.com/docs/r/field-service-management/mobile-experience-fsm.html) · [IFS – top FSM platforms 2026](https://blog.ifs.com/top-6-field-service-management-platforms-for-2026/) · [Zinier – G2](https://www.g2.com/products/zinier) · [ServiceTitan – best field service apps](https://www.servicetitan.com/blog/best-field-service-mobile-apps) · [Sitetracker Mobile](https://www.sitetracker.com/sitetracker-mobile/) · [IBM Maximo Mobile](https://www.ibm.com/docs/en/maximo-manage/continuous-delivery?topic=mobile-whats-new-in-maximo) · [Fieldwire – field task management](https://www.fieldwire.com/blog/field-task-management/) · [SafetyCulture Credentials](https://help.safetyculture.com/en-US/003826/)

**Tab 4 design rules:** [GOV.UK – One thing per page](https://designnotes.blog.gov.uk/2015/07/03/one-thing-per-page/) · [Gojek driver app journey](https://gojek.com/blog/gohr/inside-a-green-jacket-the-go-jek-driver-app-journey) · [Glance – apps for construction workers](https://thisisglance.com/learning-centre/how-should-i-design-apps-for-construction-workers) · [UTS technician study (PDF)](https://opus.lib.uts.edu.au/bitstream/10453/106060/4/ozchi2016-short-library-version.pdf) · [SAP – environment and UX](https://blogs.sap.com/2017/03/01/inside-a-fridge-or-out-on-a-tennis-court-how-the-environment-affects-user-experience/) · [Skedulo – frontline tech best practices](https://www.skedulo.com/blog/building-technology-for-frontline-workers-best-practices-and-where-tech-is-headed/) · [Uber – new driver app](https://www.uber.com/blog/introducing-the-new-driver-app) · [Baymard – accidental taps](https://baymard.com/blog/handling-accidental-taps-on-touch-devices) · [OctopusPro job requests](https://help.octopuspro.com/job-requests-app) · [Oracle – fieldwork cancellation reasons](https://docs.oracle.com/en/industries/utilities/ccb/264/ccb-user-guides/Topics/C1_05Field_Setting_Up_Fieldwork_Cancellation.html) · [ServiceTitan – follow-up SOP](https://help.servicetitan.com/commercial/docs/unbooked-job-follow-up-sop.md) · [Salesforce voice-to-form](https://www.salesforce.com/blog/voice-to-form/) · [ServicePower – hands-free technician](https://www.servicepower.com/blog/from-typing-to-talking-the-rise-of-the-hands-free-field-technician) · [Aberdeen video-enabled service (PDF)](https://librestream.com/media/Aberdeen-Video-Enabled-Service-Report.pdf) · [Salesforce Visual Remote Assistant](https://www.salesforce.com/products/service-cloud/features/visual-remote-assistant/) · [LogMeIn – first-time fix](https://www.logmein.com/blog/increase-first-time-fixes-interactive-video-support) · [We Are Social Indonesia](https://wearesocial.com/id/?p=8823)
