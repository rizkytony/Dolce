# Appendix: every design note in the prototype

_Goes with `HANDOFF.md` and `mateline-x-ui-reconstruction.html`. These are the hover notes shown in the prototype, exported as tables: 113 for tab 1, 46 for tab 2 and 65 for tab 4. All data in them is masked or fictional._

## Tab 1: current app — what each element is, its UX issue and the suggested fix

"Seen" means it was in the real screenshots. "Inferred" means it is a guess (no screenshot).

### Onboarding

| Element | Source | What it is | UX issue | Suggested improvement |
| --- | --- | --- | --- | --- |
| Skip onboarding | Seen | Outlined pill button, top right. Standard and clear. | — | Fine. Show onboarding only once, then go straight to the engineer's next task. |
| Slide 1: One-touch navigation | Seen | Promises fast navigation to sites. | — | Make the promise true in the flow: one tap from a work order to turn-by-turn navigation that also sets the status to Depart. |
| Slide 2: Intelligent filling | Seen | Typing suggests earlier entries (“History Record”). This is the app's main way to save typing. | — | Extend it with voice-to-text, OCR of serial and battery labels, and photo-based auto-fill so engineers type less on site. |
| Slide 3: Offline function | Seen | Shows the real job flow: Download → Accept → Depart → Arrive → Execute → Complete. | “Download” is a manual step. If the engineer forgets it before reaching a site with no signal, the job is stuck. | Download assigned jobs automatically when a job is assigned or at clock-in, and show “Ready offline ✓” on each work order. |
| Start button | Seen | Red, square-cornered button. | Red usually means danger or delete, and it doesn't match the blue used everywhere else in the app. | Use the primary blue in the same rounded shape as other buttons. |

### Home

| Element | Source | What it is | UX issue | Suggested improvement |
| --- | --- | --- | --- | --- |
| App header | Seen | Dark navy bar with avatar, product name and bell. | — | Use this space for context, such as the engineer's status (On shift / Busy) and a sync indicator. |
| Home overall | Seen | Home contains Live network status, regional site charts, availability and Quick Entry: all network KPIs. | An engineer opening the app does not see “my next job”. This account has ADMIN, DISP and FME roles, so an engineer-only account may see something else. Please verify. | Role-based home. FME: next job, SLA countdown, Navigate and today's route. Dispatcher or manager: the current KPI dashboard. |
| Live network status | Seen | Four cards (2G/3G/4G/5G) with “0 / 0 Site disconnected” and “--% 3h RNA”. | Labels are cut off (“Site discon…”). The “0 / 0” and “--%” values don't say whether there is no outage, no data or no permission. | Short labels (“Down sites”), and explicit empty text such as “No sites in your area” or “Data unavailable, last updated 18:00”. |
| Region selector | Seen | Shows the current region with a “More regions” dropdown. | — | Default to the engineer's own cluster and remember the last choice. |
| Site information chart | Seen | Bars for VIP and Common sites per technology. All values are NA. | A large chart with no data uses most of the first screen. | Hide empty charts or collapse them into one line: “No site data for this region”. |
| Availability chart | Seen | 3h vs 7-day availability per technology, all “--”. | Empty bars look like 0%, which reads as a total outage. | Show a skeleton with a “no data” message instead of grey bars. |
| Quick Entry | Seen | Outage Statistics, RNA Report, FME Management. | The labels overlap their icons (a layout bug). All three are manager tools. | Fix the spacing. For engineers, Quick Entry should be My tasks, Scan, Request Sparepart and Escalate. |
| Bottom tabs: Home, Tools only | Seen | Only 2 tabs. | Tasks, the engineer's core job, has no tab. It sits in Tools as an icon named “wfmtask”. | 4 tabs: Home, Tasks, Alarms, Tools. Put a badge with the open-task count on Tasks. |

### Tools

| Element | Source | What it is | UX issue | Suggested improvement |
| --- | --- | --- | --- | --- |
| Tools search | Seen | Search across tools. | — | Good. Add synonyms (search “battery” finds BCG / Lithium claim). |
| Recently used | Seen | A shortcut row for recent tools. | — | Good pattern. Show it expanded with 4 icons instead of a collapsed link. |
| My tools grid: 28 tools | Seen | Mixes Huawei core tools and local plugins. | More than half use the same grey placeholder icon. Naming is inconsistent (lowercase “alarm”, “wfmtask”). Labels are truncated. Nothing is grouped. | Group by job stage: Before job (tasks, route, permit, spare part), On site (scan, checklist, JSA, health check), After (tickets, claims), Admin (attendance, exam). Use real icons and plain names. |
| alarm | Seen | Opens Query alarms. | — | Rename to “Alarms” and give it a tab. |
| wfmtask = My tasks | Seen | The engineer's task list. | The most important feature is hidden behind a developer name. | Rename to “My tasks” and move it to the tab bar. |
| Entry point assumed | Inferred | I linked this icon to a plugin screen from your screenshots. The real icon behind each plugin was not visible. | — | Tell me the correct mapping and I'll update it. |
| Developer names visible | Seen | “c_checklist_custom”, “c_mobiletask_custom”, “checklist_unrefactor_…”. | Internal or test plugin names are shown to field users. Three different checklists confuse people. | Hide test plugins in production and merge them into one “Checklist”. |
| Duplicate tools | Seen | Request Sparepart and FME Exam appear in both My tools and FSO Tools (also PG Backup and JSA). | Two paths to the same function, possibly with different behaviour. | Keep one entry point per function. |

### My tasks

| Element | Source | What it is | UX issue | Suggested improvement |
| --- | --- | --- | --- | --- |
| Header icons: route, history, search, notifications | Seen | Four icons with no labels. | Icon-only actions are hard to guess (🕒 = history?). The route icon repeats the floating map button. | Keep search and notifications. Move history into a “Done” tab. Remove the duplicate map icon. |
| Filters | Seen | All tasks · All Priorities · AI Detection · Filter. | — | Good. Add quick chips such as “SLA < 1h” and “Near me”. |
| AI Detection filter | Seen | An AI-based filter already exists. | It isn't clear what it does: likely root cause, AI-detected faults, or something else. | Show the AI result on each task card (“Likely: transmission”) instead of hiding it in a filter. |
| Task type dropdown | Seen | All / PM / CM / PLM / NRO with counts. | Acronyms only. New or vendor engineers may not know PLM or NRO. | Use the full name the first time (“PLM: Planned maintenance”). |
| Empty state: “No data” | Seen | Shown when no tasks are assigned. | “No data” sounds like an error. It doesn't say whether there are no tasks or loading failed. | “No tasks assigned 🎉 · Last synced 20:28 · Pull to refresh”. |
| Floating map button | Seen | Opens route planning. | — | Fine. Keep either this or the header map icon, not both. |

### Route planning

| Element | Source | What it is | UX issue | Suggested improvement |
| --- | --- | --- | --- | --- |
| Route planning | Seen | A map of today's planned route. | Your screenshot showed only a toast, “No tasks planned today”, on an empty map. | When there are jobs, show the order, ETA vs SLA per job and one-tap navigation. When there are none, show a proper empty card. |
| Toast message | Seen | A temporary dark toast. | Toasts disappear. After that the engineer sees an empty map with no explanation. | Use a persistent empty-state card on the map. |

### Query alarms

| Element | Source | What it is | UX issue | Suggested improvement |
| --- | --- | --- | --- | --- |
| Active / History tabs | Seen | Clear two-tab split. | — | Add a filter for “my sites / my open WO's sites”. |
| Alarm card | Seen | Alarm name, severity badge, Base station ID, Site name, Network type, First Occurred. | Base station ID, Site name and Network type are empty on every card, so the engineer can't tell where the alarm is. | Hide empty fields or show “Unknown”. Make the card tappable: site → navigate → create or link a WO. |
| Severity colours | Seen | Minor = blue, Major = orange, Critical = red, Cleared = green. | Minor in blue reads as informational. Most NOC tools use yellow for Minor. | Align with the NOC/U2020 severity colours so engineers recognise them instantly. |
| Timestamp shows year 2163 | Seen | Every “First Occurred” value is in the year 2163. | A data or time-zone bug. It undermines trust in all alarm data. | Fix the source mapping and show relative time (“2 h ago”). |
| “Cleared” alarm in the Active tab | Seen | A cleared alarm appears under Active Alarm. | Mixing states makes the engineer double-check every alarm. | Move cleared alarms to History, or put them under “Recently cleared”. |

### Outage stats

| Element | Source | What it is | UX issue | Suggested improvement |
| --- | --- | --- | --- | --- |
| Profile + maintenance count | Seen | Name, employee ID, “Number of mainten…” (truncated) and an FME button. | Truncated label. It's unclear what the FME button does. | Use “Jobs: 0” and a labelled button such as “My team”. |
| Disconnected NEs | Seen | A ring with the total, plus tiles per technology. | — | Make each tile tappable to list the affected sites. |
| Filters: Site, Region, Disconnection | Seen | Three dropdowns. | “Disconnection…” is truncated. | Use short labels such as “Status”. |
| Outage map | Seen | Map with your location, site button and FME button. | — | Show down sites as red pins with the nearest available FME, for dispatcher use. |
| FME location toggle | Seen | Shows engineer locations on the map. | Engineers may feel watched if they don't know when they are tracked. | Show engineers their own tracking status (“Location shared while on shift”). |

### FME Mgmt

| Element | Source | What it is | UX issue | Suggested improvement |
| --- | --- | --- | --- | --- |
| Busy / Online / Offline | Seen | Engineer status counts (placeholder numbers). | Most engineers show as Offline. Does that mean off shift or app not reporting? The meaning is unclear. | Define the statuses and split “Off shift” from “Not reporting”. |
| FME table | Seen | FME, Total WOs, Completed WOs, UR. | Engineer email addresses are used as names and wrap letter by letter. A 4-column table is hard to read on a phone. Many “– –” values. | Use cards: name + vendor, a completion progress bar, tap for detail. Sortable by lowest completion. |
| “UR” column | Seen | Unexplained acronym. Values above 1 (e.g. 1.34) appear. | Users can't interpret it. | Spell it out and show the target (“Utilisation 0.33 / target 0.6”). |

### RNA

| Element | Source | What it is | UX issue | Suggested improvement |
| --- | --- | --- | --- | --- |
| Availability cards (RNA) | Seen | Gradient cards per technology, “--% Current M…”. | Labels truncated. The colours carry no meaning (not red/green by target). | Show value vs target with a status colour, e.g. “99.2% ▲ target 99.5%”. |
| Duplicate section | Seen | “Current Monthly Avg Availability” looks identical to the section above. | Repeated content makes the page longer with no new information. | Remove or merge it into one section. |
| Yesterday Avg Availability | Seen | An empty horizontal bar chart. | An empty chart with axes looks broken. | Show a “no data yesterday” message. |

### FSO Tools

| Element | Source | What it is | UX issue | Suggested improvement |
| --- | --- | --- | --- | --- |
| FSO TOOLS plugin header | Seen | Red–orange gradient, its own logo, serif font, tagline “1 Screen, 2 WO priority, 4 Foundation”. | A completely different design language inside the same app. Serif fonts are harder to read outdoors on small screens. | One design system (colours, fonts, header) for all plugins, published as a plugin UI kit for local teams. |
| User card with roles and account expiry | Seen | Shows ADMIN, DISP and FME roles and the account expiry date. | — | Good. Warn 14 days before expiry so the engineer isn't locked out in the field. |
| “No assigned Work Orders.” | Seen | A second work-order list inside FSO Tools. | There are now two places for work orders: wfmtask and FSO Tools. Which one is the truth? | Keep a single task inbox. FSO priority rules can feed into it. |
| FSO Main Menu (13 items) | Seen | Location Tagging, Escalate to TLP, Request Sparepart, Request Site Permit, Site Down, JSA, Transfer WO and more. | Overlaps the Tools grid. Engineers must remember which menu holds what. | Fold these into the job flow (e.g. “Request permit” inside the WO before Depart). |
| SIPRUS | Seen | Opens Siprus, the site lookup (tap it). | An unexplained acronym. New engineers can't guess that it means “everything about a site”. | Name it by what it does, such as “Site info”, or better, make it the engineer's site page. |
| Request Sparepart → SPHS Query | Inferred | I linked this to the spare-part query screen from your screenshots. The real entry point was not visible. | — | Tell me if the query page is reached from somewhere else. |

### Siprus (site lookup)

| Element | Source | What it is | UX issue | Suggested improvement |
| --- | --- | --- | --- | --- |
| Siprus: everything about one site | Seen | Type one Site ID and see 10 record types joined: NAV (availability), Site (power, engineers), Alarm, WO, TT, Punch list, PG, JSA, SAP (site access permit) and RMA. **This is already a site-first view of the data.** | Built as a lookup for admins: cyan header with serif font (another style), raw field names, nothing to act on, and 2 levels deep (Tools → FSO Tools → SIPRUS). | Use the same data to build the engineer's site page (tab 2): open work first, power and permit in plain words, actions inline. Roll-out step 1 then becomes mostly front-end work. |
| Search by exact Site ID | Seen | One text field. The engineer must know and type the full ID (e.g. 01XXX0008). | No recent sites, no “near me”, no search by site name, no scan of the site label. | Search by ID or name fragment, show recent and nearby sites (GPS), scan the site QR label. |
| 10 tabs of abbreviations | Seen | NAV · Site · Alarm · WO · TT · Punc… · PG · JSA · SAP · RMA, scrolled sideways. Tap them. | Jargon and a cut-off label (“Punc…”). No counts, so you open every tab to find out if anything is open. RMA is off-screen. | 4 groups with counts, open items first: Work (WO, TT, punch list, PG) · Health (alarms, availability) · Access &amp; safety (permit, JSA) · Parts (RMA). |
| NAV: network availability, 7 days | Seen | One bar chart per technology (2G, 4G, 5G), each bar labelled 100%. | Three full-width charts to say “all 100%”. A tooltip covers the bars, and you scroll a lot to reach anything else. | One line: “Availability 7 days: 2G 100% · 4G 100% · 5G 100%”. Expand only when a day dips below target. |
| Engineers for this site | Seen | Accounts with status ([offline] / [busy] / [online]) and skills (PM, CME, TE). | Email addresses instead of names. No call or chat button, no distance, no last-seen time. | Names, status dot, distance and a call button. Useful for help or handover (tab 2: “Team nearby”). |
| GENSET (empty) | Seen | The heading is shown with nothing under it. | Empty is ambiguous: no genset at this site, or no data? | Say it: “No genset at this site. Bring a portable one.” Use it in the PG backup task. |
| Power: PLN, rectifier, battery | Seen | Mains meter, voltage and load per phase, MCB size, rectifier modules, DC voltage and load, battery banks and capacity. | Numbers without units (Load R 8.34: amps or kW?), no normal range, and “Status : 2 - 4H” is cryptic. | Units and plain words: “Batteries 2 × 150 Ah lithium · backup ≈ 2–4 h · load 90 A”. Show it on the site page and use it to estimate time left in a mains failure. |
| Tab not captured | Inferred | This tab exists in the app but was not in your screenshots. | — | Send a screenshot if you want it rebuilt. |
| WO tab: database fields | Seen | Each WO lists title, current_phase, operate_type, wo_status, fme_account, fme_name, associate_ticket, running_ticket and create_time. | Raw snake_case field names. Title cut off. “current_phase: complete” next to “wo_status: dispatched” contradict each other. Open and closed WOs are mixed. Tapping does nothing. | Human labels and one status chip, open WOs first, tap to open the WO. |
| TT tab: tickets | Seen | Each ticket shows title, associate_wo, alarm_id, alarm_name and create_time. | Repeats the WO tab (one ticket per WO here). alarm_id is empty on one; the alarm name is cut off. | Merge ticket and WO into one work item, with the ticket number as a small reference. |
| JSA tab: job safety analyses | Seen | JSA records linked to PM tasks, with creator and approver. | Empty fields still shown (current_phase_name, current_operator). Approvers appear as staff IDs (awx…) in a cut-off list. | Show approver names and hide empty fields. Better: the JSA is a step inside the task (tab 2). |
| SAP tab: site access permits | Seen | Permits from the tower provider (TLP): activity, visitor, phase, ROH status, valid from and until. Rich and useful. | Three overlapping statuses (Phase: RTS Approval · Status: running · Process: Pending for Approval). Visitor shown as an account name. Dates without “expires in 23 days”. | One chip (“Pending approval” / “Valid until 31 Dec”) on the site page before departure, with a Request button when none is valid. |

### Location tagging

| Element | Source | What it is | UX issue | Suggested improvement |
| --- | --- | --- | --- | --- |
| Location Tagging: fixing site GPS pins | Seen | Engineers record where the tower really is. The list shows site, position, description, coordinates and the offset from the CMDB position. | A separate tool, with a cyan header and an orange Create button (another style). | Ask at arrival instead: if GPS is far from the saved pin, offer “Update pin here” in one tap (tab 2). |
| Row || Total: 10 || 2180 | Seen | How many tags exist and how many are shown. | Developer-style label. More important: about 2,200 corrections means many CMDB site positions are wrong. | “Showing 10 of 2,180”. Track “sites with pin offset over 100 m” as a data-quality KPI. |
| A location tag | Seen | Site ID and name, position (“Tengah Tower/Monopole”), free-text description, lat/lon, CMDB offset, creator and time. | Free text contradicts the numbers: “Ok” with a 253 m offset, “location doesn't match the tower” with 6 m. No map, and no status (approved? applied to CMDB?). | A mini map with both pins, a reason picked from a list, and a status: Waiting approval → Applied to CMDB. |
| CMDB Offset: 231 m | Seen | Distance between the tagged position and the CMDB position. | Offsets of 200+ m are common in the sample. A 100 m geofence for automatic arrival would fail at these sites. | Fix pins for pilot sites before relying on geofence arrival, and let the engineer confirm arrival when the pin is far off. |

### Spare-part query

| Element | Source | What it is | UX issue | Suggested improvement |
| --- | --- | --- | --- | --- |
| SPHS Query: spare-part orders | Seen | Search and monitor spare-part and consumable orders. Orange gradient card, modern card layout. | A modern design, but yet another style (black header plus orange cards). | Use this card style as a starting point for one shared design system. |
| 10 / 18400 | Seen | All orders in the system, 10 shown. | An engineer doesn't need 18,000 orders. The default isn't “my requests” or “this site”. | Default filter: My requests, then This site. Group by status: Waiting · On the way · Delivered. |
| Search by Order / SPHS / TT ID | Seen | Search plus a Filters button and removable filter chips. | Search needs an ID the engineer rarely remembers. | Search by site, part name or serial number. The filter chips are good: keep them. |
| Order card (tap it) | Seen | Order ID, RUNNING chip, part name, then a 10-field grid (WO ID, TT ID, site, region, spare-part ID, RMA ID, circle, phase, status, severity). | Three statuses at once (RUNNING · Phase: Draft Handling · SPHS status: Review). WO ID is “-”, so the part isn't linked to the job. | Show the request inside the task and on the site page: “FRGU · in review · requested 10 Dec”, one status, linked to the WO. |

### Spare-part detail

| Element | Source | What it is | UX issue | Suggested improvement |
| --- | --- | --- | --- | --- |
| Basic Information / Workflow Details | Seen | Two tabs. Workflow Details was not in the screenshots. | — | Show the workflow as a short timeline at the top: Requested → Reviewed → Shipped → Delivered. |
| Basic information | Seen | Ticket, WO, site, circle, region, order ID and status. | WO ID is “-” again. | Link every part request to the WO/task it is for. |
| Spare-part ticket | Seen | SP ID, status and IDDPC. | IDDPC is an unexplained code, shown as “-”. | Hide empty codes and explain the ones engineers need. |
| FME Information: “undefined” | Seen | Name and FME Account both show the word “undefined”. | A visible bug: the requester isn't mapped, so whoever ships the part can't see who asked for it. | Fill it from the logged-in engineer, and never show “undefined” (use “Not set”). |
| Consignee (who receives the part) | Seen | Name only. Email and phone are empty. | The courier or warehouse can't reach the receiver. | Prefill from the profile and make the phone number required. |
| DOP: delivery point | Seen | Delivery address, city, state, then the address again. | The address is shown twice, and in the app words break in the middle (“K ota”). | Show it once, with a map link and opening hours. |
| Requested part | Seen | Part number, name, vendor, domain, service type, qty, unit, consumable flags and the faulty serial number. | Good, complete data. The faulty SN is probably typed by hand. | Scan the serial label (barcode or OCR) so the SN is never mistyped. |
| Evidence | Seen | Screenshots of a desktop element manager (EMS) and of a chat message. | Evidence is collected outside the app (PC and chat) and re-uploaded as pictures. It can't be searched or checked automatically. | Attach the alarm record from NMS automatically (alarm, time, board, slot), plus a photo of the faulty board with its SN read by OCR. |

### FM Engineer

| Element | Source | What it is | UX issue | Suggested improvement |
| --- | --- | --- | --- | --- |
| Last 30 Days / Today | Seen | Two time ranges. | — | Add This week, and let supervisors sort by any number. |
| Row || Total : 10 || 2150 | Seen | About 2,150 engineers in one text list. | Developer-style label. A long text list is hard to compare. | A sortable table or bars, filtered to my team or my area. |
| WO funnel per engineer | Seen | Dispatched → Rejected → Canceled → Accepted → Departed → Arrived → Completed, with %. “Rejected” means the engineer declined the WO. | In the sample about 70% of dispatched WOs are declined, with no reason recorded, and under 20% are completed. For engineer B, 51 of 180 WOs have no outcome at all. | Replace Reject with “Can't go” plus a reason that starts the fix (tab 4), and assign work by site/cluster ownership (tab 2). Later, check declines against the WFM priority score. Show the funnel as bars with flags, for supervisors only. |
| Engineer identity | Seen | Email as the title, then FMO, full name, skills and task types. | Email instead of name. “offline” without a last-seen time. No call button. | Name first, status with last seen, and a call button. |

### TLP ticket

| Element | Source | What it is | UX issue | Suggested improvement |
| --- | --- | --- | --- | --- |
| Site information (prefilled) | Seen | Site ID, name, circle, region, hub type, MC cluster, tower provider. | — | Strong: no typing needed. Keep this pattern everywhere. |
| Engineer information (prefilled) | Seen | Name, phone, email, NIK. | — | Good prefill. Collapse it by default, since the engineer already knows who they are. |
| NIK empty | Seen | The NIK field is empty in the profile. | Missing master data. It may block approval later. | Flag missing profile data once, in the profile, not inside every form. |
| Judul (title) | Seen | A free-text title. | Typing on site is slow. | Auto-generate the title from the case type and site, and let the engineer edit it. |
| Pilih Jenis Kasus TLP (required) | Seen | Required picker. | The UI language switches to Indonesian here, while the rest of the app is English. | Use one language setting for the whole app (EN / ID). |
| More pickers | Seen | Site status and TT destination. | — | Pre-select the most common value based on the case type. |
| Case type picker | Seen | Popup with 9 options (Stolen, Vandalism, Access, CME, Force Majeure, UL RSSI, Backup Genset, Governance Regulation, Hygiene IBC) and only a “Clear” button. | There is no Cancel or Done button. Mixed categories (security, power, radio, governance) sit in one flat list. | Use a bottom sheet with grouped options and icons, a Cancel button, and close on selection. |

### Battery claim

| Element | Source | What it is | UX issue | Suggested improvement |
| --- | --- | --- | --- | --- |
| Lithium Battery Claim header | Seen | Cyan header, serif title, text-only “Refresh” button. | A third header style. Pull-to-refresh is the expected pattern. | Use the standard header and pull to refresh. |
| Total Claim | Seen | A single number. | No breakdown by status. | Show chips such as Submitted · Approved · Rejected · Replaced. |
| Site ID search | Seen | Search box plus a grey “Search” text button. | The grey button looks disabled. | Search as you type, or scan a site QR. |
| Claim list item | Seen | WO-style ID, defect, rectifier brand and type, battery model. | No claim status, date or photo. Mixed language (“Merk”, “Tipe”, “Kurang dari”). | Add a status badge, submission date, photo thumbnail and next action. |

### BOT ticket

| Element | Source | What it is | UX issue | Suggested improvement |
| --- | --- | --- | --- | --- |
| My BOT Ticket: empty | Seen | “Data Not Available” with an envelope illustration. | It doesn't explain what a BOT ticket is or how to create one, and there is no create button. | Explain it in one line and add a “Create ticket” button. |

### PG Backup

| Element | Source | What it is | UX issue | Suggested improvement |
| --- | --- | --- | --- | --- |
| PG Backup header | Seen | White header, blue back arrow, serif title. | A fifth header style in one app. | Use one shared plugin header (title font, back button, colour). |
| Task ID (required), empty | Seen | Required field with no value, placeholder, picker or hint. | The engineer can't tell how to fill a required field, so it likely blocks START. | Link it automatically to the open Site Down / CM task for this site, or show a picker of “my open tasks at this site”. |
| Order ID (auto-generated) | Seen | Generated automatically as PGB-date-sequence. | — | Good: keep auto IDs. Show them smaller, since engineers rarely need them. |
| Title cut off | Seen | A long title truncated with “…”. | Key info (hub type, technology, site name) is lost and there is no way to expand it. | Wrap to 2 lines or split into chips: Small hub · 4G · site name. |
| Site ID, Region, FM Office (prefilled) | Seen | Read-only values, prefilled. | Read-only and editable fields look the same, so users tap fields they can't change. | Group read-only info into a compact grey “Site” card and keep only real inputs in the form. |
| PG ID (optional, typed) | Seen | Optional free-text field with a grey placeholder. | Which genset was used matters for fuel and asset tracking, yet it's optional and must be typed. | Scan the genset QR/barcode to fill it, or suggest the genset assigned to the engineer's van. |
| Start time (defaults to now) | Seen | Prefilled with the current date and time, with a clear (✕) button. | Good default, but ✕ makes it easy to wipe by accident, and seconds are unnecessary. | Keep the “now” default at minute precision, and edit only through a time picker (“started earlier?”). |
| START button | Seen | Full-width blue button. What happens after START was not captured. | No confirmation, no evidence (photo of the running genset, hour meter, fuel level) and no GPS check that the engineer is at the site. | START = photo + GPS + hour meter, then a running-timer card on the work order and home with a STOP flow. Prompt STOP automatically when the site power alarm clears. |

### EHS Commitment

| Element | Source | What it is | UX issue | Suggested improvement |
| --- | --- | --- | --- | --- |
| EHS Commitment header | Seen | Blue gradient header with a bold sans title. | A sixth header style, and no back or close button: the only way out is the phone's back gesture. | Standard header with a back button. |
| Name, FM Office/Unit, Supervisor | Seen | Empty fields with dashed underlines and clip-art icons. | The app already knows these (the TLP ticket form prefills name and contact), but here the engineer must type them. The icons come from 3 different illustration styles. | Prefill from the profile and show it as a read-only identity card. |
| Certificates and licences | Seen | Collapsible rows: WAH Certificate, First Aid, Electrical, Driver License, WAH License. | Collapsed rows show no status, so the engineer can't see what is valid, missing or expired without opening each one. | A certificate wallet: each row shows “Valid until …”, “Expires in 20 days” or “Missing”, with photo upload and reminders. Check WAH validity automatically before tasks that need climbing. |
| Commitment letter | Seen | A long Indonesian legal letter (citing Law No. 1/1970 on Work Safety). | A wall of serif text on a phone. The rest of the app is in English, and it's unclear how often it must be signed. | A 3-bullet summary + “Read full letter”. Sign once per period (e.g. yearly) with a clear “Signed on …” status. |

### Task detail (inferred)

| Element | Source | What it is | UX issue | Suggested improvement |
| --- | --- | --- | --- | --- |
| Job steps (real names) | Inferred | The step names come from the onboarding slide: Download → Accept → Depart → Arrive → Execute → Complete. The layout is assumed. | Older reviews report steps getting stuck. | Save each step on the phone first. Auto-suggest Arrive using the site geofence. Show a pending-sync count. |
| Fault + AI Detection | Inferred | Assumes the alarm and the AI Detection result appear in the WO. | — | Show the likely cause and needed parts at the top as a short brief. |
| Site + navigate | Inferred | Links to route planning (real feature). | — | Add access info: key holder, permit status (linked to Request Site Permit). |
| Checklist / JSA | Inferred | JSA and checklists exist as separate tools. | — | Embed the JSA as a required step before Execute for work at height. |
| Photos + remarks | Inferred | Photo and remarks upload assumed from the store description. | — | Use a guided photo checklist, auto-tag with site, GPS and time, and voice remarks. |
| Main action | Inferred | One button moves to the next step. | — | Ask for confirmation before Complete and check that the alarm has cleared before closing. |

## Tab 2: site-first proposal — why each element is there

### Today

| Element | Type / inspired by | What it does | Replaces | Benefit |
| --- | --- | --- | --- | --- |
| Offline-first | Design principle | Jobs download automatically when assigned and at clock-in. The status is always visible, with a counter of updates waiting to sync. | Manual “Download” step; “No data” with no explanation. | Engineers trust the app at no-signal sites. No forgotten downloads. |
| Next site, with the reason | Salesforce Pre-Work Brief · Maximo work list | Home shows the single most urgent site: why it's urgent (site down, SLA), the tasks waiting there, and one button that starts navigation and records Depart. | Network KPI dashboard (Live network status, RNA, availability). | No thinking needed to start the day. ≈6 taps become 1. |
| Route = list of sites | Sitetracker · Dynamics 365 functional locations | One row per site, with its tasks bundled. Order follows the most urgent task (SLA), then drive time. | A ticket list where every WO is a separate item (CM / PM / PLM / NRO). | Plan by place. Fewer repeat visits to the same site. |
| Nearby overdue work | Route optimisation in Salesforce / Dynamics scheduling | Suggests overdue PM or punch-list items close to today's route, with one tap to add. | Nothing comparable: PMs are scheduled one by one. | Higher PM compliance without extra trips. |
| 4 quick actions, not 41 icons | Design principle | Only the actions engineers use daily, prefilled with the current site. | Quick Entry with manager tools (Outage, RNA, FME Management). | Faster access, less searching. |
| 4 clear tabs | Design principle | Today, Sites, Tools, Me. Tasks live inside sites, so the engineer's work is never more than 1 tap away. | 2 tabs (Home, Tools), with tasks hidden as “wfmtask”. | Findability. Shorter training for new or vendor FMEs. |

### Sites map

| Element | Type / inspired by | What it does | Replaces | Benefit |
| --- | --- | --- | --- | --- |
| Site filters | Design principle | My route, Nearby, Down now, My cluster. | Separate Site List, Site Down and Outage Statistics tools. | One place to find any site. |
| Map of today's route | IBM Maximo Mobile (list ↔ map) · ArcGIS Field Maps | Numbered pins in visit order, plus a dashed pin for the suggested nearby site. | Route planning with “No tasks planned today”. | See the day at a glance. |

### Site page

| Element | Type / inspired by | What it does | Replaces | Benefit |
| --- | --- | --- | --- | --- |
| Live site status | Design principle | Site status from NMS at the top of the site page: what's down and since when. | Alarms in a separate tool, with empty site fields. | Context before you even open a task. |
| The visit: unit of travel | Sitetracker (geofenced site visits) | Depart, Arrive and Leave are recorded once per site. Arrival is suggested automatically when GPS is within 100 m. | Depart and Arrive repeated for every WO. | 4 tasks = 1 check-in, not 4. More accurate on-site time. |
| Tasks · Alarms · Assets · History | ServiceTitan equipment history · Maximo assets | Everything about the site in one place. | Separate tools: alarm, Site List, FME Database, BCG, history. | Better first-time fix. Less switching between tools. |
| Ticket number becomes a reference | Design principle | Each task shows what to do and its SLA. The ticket number is small (still searchable and copyable) for NOC conversations. | The WO number as the headline (e.g. PM-20260901-00013651_…). | Easier to read and scan. |
| Alarms linked to tasks | Design principle | Relative time (“54 min ago”), standard severity colours, and each alarm points to the task that fixes it. | Alarm cards with empty BTS/site fields, dates in the year 2163, Cleared alarms in the Active tab. | Engineers trust and understand alarm data. |
| Power in plain words | Mateline's own Siprus power data · Maximo asset hierarchy | Mains state, battery backup time, rectifier load and whether there is a genset on site, all with units. | Siprus → Site tab: numbers without units (Load R 8.34, “Status : 2 - 4H”) and an empty GENSET heading. | Decide before leaving: bring a genset? How long until the batteries run out? |
| Equipment at the site | ServiceMax / Maximo asset-centric service | Health per asset (e.g. battery SOH 68%) with the open claim linked. | Lithium Battery Claim as a separate list by WO ID. | Claims start from the asset, with fewer typing errors. |
| Availability in one card | Mateline's own Siprus NAV data | 7-day availability per technology as a mini bar, with only the dips highlighted. | Siprus NAV tab: three full-screen bar charts that all say 100%. | Spot a degrading site at a glance. |
| History with repeat-fault flag | Dynamics 365 asset service history | Past visits, plus an automatic warning when the same fault repeats. | Not visible to the engineer on site. | Fix the root cause, not just the symptom. |
| Access & safety before arrival | Design principle | Key holder (one tap to call), hours, the tower provider's site permit with its validity, hazards. | Asking the dispatcher by chat. Permit status in Siprus → SAP (three overlapping statuses) or in Request Site Permit. | No waiting at a locked gate, no expired permit on arrival. |
| Team nearby | Siprus engineer list · ServiceNow / Salesforce crew view | Engineers in the same cluster with status, distance and a call button. | Siprus: email addresses with [offline] / [busy] text and no way to call. | Faster help and handover, fewer duplicate visits. Covers the “several FMEs at one site” watch-out. |
| One main button that changes with the visit | Design principle | Navigate & depart → I've arrived → Leave site. The engineer always knows the next step. | Step buttons per WO, which reviews say get stuck. | Fewer errors and less confusion. |

### Task: CM fault

| Element | Type / inspired by | What it does | Replaces | Benefit |
| --- | --- | --- | --- | --- |
| SLA always visible | Design principle | Countdown and deadline in a fixed bar. | SLA only in notifications. | Clear urgency. |
| AI job brief | Salesforce Pre-Work Brief · Dynamics Copilot recap | Likely cause, past fixes and parts to bring. Can be played as audio while driving. Builds on Mateline's existing “AI Detection”. | An “AI Detection” filter with no explanation. | Arrive prepared, with the right part. |
| Safety gate inside the task | SafetyCulture Credentials | Certificate validity is checked automatically. The JSA is part of the task, not a separate tool. | Separate JSA Ticket, EHS and JSA My To Do tools. | Safety becomes part of the flow and is easier to audit. |
| Guided steps by fault type | Zinier adaptive forms · IFS guided workflows | Steps change with the fault or asset type, with a live check for “cells back on air”. | Static SOP plus three different checklist plugins. | Consistent quality and faster training. |
| Parts inside the task | ServiceTitan / IBM Maximo (parts from the work order) | What to bring, plus a part request prefilled from the job: suggested part, scanned faulty SN, alarm evidence attached, delivery point and contact from your profile. | SPHS Query (all 18,400 orders) and a detail page with “FME Name: undefined”, an empty consignee phone, and evidence as PC and chat screenshots. | Fewer returned requests, faster delivery, and the status is visible where the engineer works. |
| Photo checklist | ServiceTitan / Zinier photo capture | Named photo slots, auto-tagged with site, GPS and time. Required slots are marked. | Generic upload; past bugs with lost photos. | Complete evidence on the first try. |
| Voice notes + AI draft | ServiceNow Now Assist · Salesforce Post-Work Summary | Speak in English or Bahasa Indonesia, and the app drafts the closure note. | Free-text typing on site. | Less typing with gloves or in sun. |
| Complete shows what's missing | Design principle | The button counts the remaining required items and only unlocks on site (GPS). | A Complete button with no guidance. | Fewer rejected closures. |

### Task: PG backup

| Element | Type / inspired by | What it does | Replaces | Benefit |
| --- | --- | --- | --- | --- |
| PG backup is a task at the site | Design principle | Created from the mains-power alarm and linked to its ticket automatically. Shows battery time left. | PG Backup form with an empty required Task ID. | No more hunting for IDs. |
| Scan the genset | Maximo barcode scan | Scanning fills the genset ID and size. | Optional typed “PG ID”. | Accurate genset and fuel tracking. |
| Photo + automatic hour meter | Design principle | One photo is the evidence, and the hour meter is read from it. | No evidence captured. | Fewer disputes on backup hours. |
| Running timer + smart stop | Design principle | Timer visible on the task. The app alerts when the power alarm clears. | START with no follow-up seen. | Accurate backup duration and less fuel waste. |

### Leave site

| Element | Type / inspired by | What it does | Replaces | Benefit |
| --- | --- | --- | --- | --- |
| Decide on unfinished tasks | Design principle | Each open task is either left running (PG) or moved to the next visit, with a reason. | Nothing: open WOs stay silent. | No forgotten work. |
| Live alarm check before leaving | Design principle | Shows whether the site's alarms really cleared, using data Mateline already has. | The engineer leaves without checking. | Fewer repeat visits. |
| Upload status | Design principle | Shows what has uploaded and what will sync later. | Unclear whether photos arrived. | Trust and fewer re-sends. |
| AI visit report | Salesforce Post-Work Summary | Drafted from task steps, photos and alarms. Sent to NOC on confirm. | Manual reporting. | Saves admin minutes per visit. |

### Report issue

| Element | Type / inspired by | What it does | Replaces | Benefit |
| --- | --- | --- | --- | --- |
| Prefill everything known | Design principle | Site and reporter are filled automatically and collapsed. | Long Informasi Site / Informasi FME blocks. | A shorter form. |
| Grouped categories | Design principle | Chips grouped by Security, Power, Radio and Other, with icons. | A flat radio list with only a Clear button. | Faster and more accurate. |
| Automatic title | Design principle | The title is built from category and site. Status is one tap. | Free-text “Judul”. | Consistent tickets for TLP. |

### Tools

| Element | Type / inspired by | What it does | Replaces | Benefit |
| --- | --- | --- | --- | --- |
| Search with synonyms | Design principle | “battery” finds Battery claim and assets. | Search exists, but names are cryptic (BCG). | Find tools without knowing internal names. |
| Grouped by job stage | Design principle | Before you go · On site · Escalate · Me. Plain names, one icon style, no duplicates. | 28 tools + 13 FSO items, developer names, grey icons. | Learnable in minutes. |
| Role-based tools | Design principle | Manager tools appear only for supervisors. | Everyone sees Outage, RNA and FME Management. | A cleaner app for engineers. |

### Me

| Element | Type / inspired by | What it does | Replaces | Benefit |
| --- | --- | --- | --- | --- |
| Certificate wallet | SafetyCulture Credentials | Each certificate shows its status and expiry, with renewal and photo upload. Tasks needing work at height check it automatically. | EHS accordions without status; name retyped. | No expired certificates on site, and audit-ready. |
| Sign once per year | Design principle | EHS commitment signed once per period, with a summary first. | A long letter on a form with no back button. | Respects the engineer's time. |
| One language setting | Design principle | The whole app follows English or Bahasa Indonesia. | English core with Indonesian plugins. | Consistent and inclusive. |

### Shown after actions (pin check, parts, leave site, etc.)

| Element | Type / inspired by | What it does | Replaces | Benefit |
| --- | --- | --- | --- | --- |
| Pin check at arrival | Sitetracker geofencing · Mateline Location Tagging data | If GPS is far from the saved site pin, the app asks once: update the pin here? The correction goes to CMDB approval. | A separate Location Tagging tool (about 2,200 manual tags, offsets of 200+ m from CMDB). | Site pins get fixed as part of normal work, so automatic arrival becomes reliable. |

## Tab 4: extreme simple — why each element is there

| Element | What it does | What it removes | Based on |
| --- | --- | --- | --- |
| Offline status, always visible | A green line says the phone has everything it needs. With no signal it turns amber and says your work is saved. | Manual “Download” step; “No data” screens. | Dynamics 365 Field Service and Skedulo offline-first; Uber driver app ends trips offline and syncs later. |
| One-tap language | Switches every word between English and Bahasa Indonesia. Bahasa can be the default. | Mixed English/Indonesian labels and developer names (wfmtask, sphs). | Gojek's plain, friendly UX writing; GOV.UK plain language. |
| Me | Certificates, language and “I can't work today”. Nothing else. | Profile, settings and manager tools mixed into the main menu. | GOV.UK “one thing per page”. |
| Back, always top-left | Big (48 px) and in the same place on every screen. | 6 header styles with different back buttons. | Apple and Material touch-target guidance. |
| Greeting and progress | Says who you are and how many jobs are done. No KPIs. | Network KPI dashboard on the home screen (built for managers). | Salesforce pre-work brief; Gojek driver home clean-up. |
| One job: the next one | Only the job with the highest priority: site, problem, time left, drive time, safety warning. Large black text for sunlight. | A list of WOs and tickets; the engineer chooses. | GOV.UK “one thing per page”; outdoor contrast guidance for field apps. |
| Priority score with “Why?” | The score decides the order. “Why?” shows the factors. Your WFM prioritization score plugs in here (placeholder for now). | Engineers guessing which WO matters most. | Your WFM prioritization model; explainable ranking. |
| Go: one big button | Starts the trip, tells the dispatcher and opens the brief. 64 px tall for gloves. 5 seconds to undo instead of “Are you sure?”. | Download → Accept → Depart, one WO at a time (≈6 taps). | Uber driver app (one main action); Baymard on accidental taps and undo. |
| Can't go (not Reject) | Saying no needs a reason, and the reason starts the fix: reassign, permit, part or supervisor. | Plain Reject with no reason. About 70% of dispatched WOs are declined. | Decline reason codes in OctopusPro, Dynamics 365 and Oracle; ServiceTitan follow-up SOP. |
| Later today, small | The rest of the day at a glance: time, problem, score. Not tappable on purpose, so the engineer stays on the next job. | Long WO list with filters. | Uber and Gojek driver apps show one trip at a time. |
| Continue | While you're on a job, the home screen offers only “Continue”. | Hunting for the open WO again. | Task-based home screens for technicians. |
| Drive time, big | Minutes and km in big white-on-black text, readable at a glance in a car mount. | Separate map tool. | Uber driver navigation: glanceable while driving. |
| Open in Maps | Hands over to Google Maps or Waze with the right pin. No new map to learn. | In-app map with wrong pins. | Most driver apps hand off to the phone's own navigation. |
| Listen to the brief | The phone reads the brief aloud while you drive. Hands stay on the wheel. | Reading SOPs on the road. | Salesforce: 80% of technicians want hands-free; Deloitte on voice inspections. |
| 3-line brief | What's wrong, what to bring, how to get in. Plain words. | Siprus: 10 abbreviated tabs. | Salesforce pre-work brief. |
| Automatic check-in | GPS checks you in within 100 m. The “I've arrived” button is only for the demo. | Manual Arrive per WO. | Geofencing in Sitetracker and Salesforce Field Service. |
| Can't make it? | Plans change on the road. The same “Can't go” flow works after you've left. | Calling the dispatcher, nothing recorded. | Same reason codes as before departure. |
| Help on every working screen | Ask the assistant, call a senior, share your camera, ask for a part or report a problem. | Help happens outside the app: phone calls and chat groups. | IBM and Aberdeen / Librestream: remote help raises first-time fix. TSIA median first-time fix is 87%. |
| I've arrived (demo only) | In real use GPS does this. It's here so you can try the flow. | — | Geofencing. |
| Pin check, one question | If the site pin is far off, ask once: “Are you at the tower?” Yes moves the pin and sends it for approval. | The separate Location Tagging tool (about 2,200 tags, many 200+ m off). | Sitetracker geofencing; ArcGIS Field Maps. |
| Genset in one tap | Mains off? One button starts the genset timer. Run time is recorded for you. | PG Backup form with START/END and retyping. | Mateline's own PG data, made automatic. |
| What to do here | The main job, with the number of steps and minutes. Nothing else. | SOP text, separate checklists and forms. | Task-based home screens for technicians. |
| While you're here | Small jobs at the same site, one tap to add. They become extra steps. | Separate trips for PM and battery claims. | Route bundling in Salesforce and Dynamics scheduling. |
| Start fix | One button into the steps. | — | One main action per screen. |
| Progress bars | How many steps are left, without numbers to read. | Long scrolling forms. | Progress indicators in GOV.UK forms. |
| One question per screen | Each step is one question or one action, with a big picture. Big answers at the bottom, in thumb reach. | Long SOP pages and accordions. | GOV.UK “one thing per page”; guided workflows in IFS and Zinier. |
| Certificate check, automatic | The app already knows your certificate is valid. No retyping your name. | EHS form where you retype your name. | SafetyCulture credentials. |
| Safety confirm | One big green answer. The safety step can't be skipped. | EHS commitment form. | Safety gates in guided workflows. |
| Yes / No, big | Two big buttons. “No” opens help instead of a dead end. | Free-text fields. | Glove-friendly targets (56–64 px). |
| Photo instead of typing | Tap, take the photo, done. Tap again to retake. | Typing serials; PC screenshots as evidence. | OCR scanning in Dynamics 365 and Salesforce. |
| Serial read from the photo | The label is read for you (masked here). No typing on site. | Typing long serial numbers with gloves on. | OCR in field service apps. |
| Live check with the network | The app asks the network if the alarm cleared. With no signal it waits and confirms later. | Calling the NOC to ask, or a repeat visit days later. | Mateline's own alarm data; Salesforce post-work summary. |
| Stuck? Get help | On every step, one tap away. | — | Remote assistance research (IBM, Aberdeen). |
| Quick checklist | Look at 6 things, tap once if all are fine. | Long PM forms. | Checklists in SafetyCulture. |
| All OK, one tap | Something wrong? The link below opens “Report a problem”. | — | Report only the exceptions. |
| Done, with proof | A big green tick. Below it, the proof the system collected for you. | A Complete button per WO. | Uber trip end; Salesforce post-work summary. |
| What the system checked | Network result, photos, genset time, pin fix and extra jobs. All automatic. | The engineer fills in forms to prove the work. | Mateline's own data. |
| Report written for you | Built from the steps and photos. Edit it or add a voice note if you want. | Typing the closing report. | AI summaries in Salesforce and ServiceNow Now Assist. |
| Finish, then the next job | Closes the ticket in the system and shows the next job. 5 seconds to undo. | Complete, back to the list, pick the next WO. | Uber driver app; Baymard on undo. |
| Reasons, one tap | 7 big reasons with icons. Pick one; what happens next appears under it. | Plain Reject, no reason. | Reason codes in OctopusPro, Dynamics 365, Oracle. |
| What happens next | Each reason says right away what it starts, so saying no starts a fix. | — | ServiceTitan follow-up SOP; OctopusPro real-time alerts. |
| When can you go? | Four big time options. Needed for “still busy”, and for normal-priority jobs. | Phone calls to agree a time. | Dynamics 365 scheduling. |
| Photo of the danger (optional) | Optional, never required. Refusing unsafe work is never blamed. | — | Stop-work authority in safety programmes. |
| Voice note for “something else” | Say it instead of typing it. | Free-text box. | Salesforce voice-to-form. |
| How hard is it to say no? | Set by the priority score. Urgent jobs go to the next engineer at once; low ones just move. | The same Reject button for every job. | Your WFM prioritization score. |
| Send | Stays grey until the reason is complete. The button says what's missing. | — | Inline validation in GOV.UK forms. |
| Ask, like WhatsApp | Looks like WhatsApp. Answers come from this site's history and the manuals, and say where they come from. | Chat groups outside the app. | About 9 in 10 Indonesians use WhatsApp monthly (We Are Social 2026); ServiceNow Now Assist. |
| Suggested questions | The most common questions for this alarm, one tap each. | — | Suggested replies in chat apps. |
| Speak, don't type | Big mic button. Bahasa or English. | Typing on a small keyboard with gloves. | Salesforce voice; Deloitte voice inspections. |
| Escalate to a person | If the answer doesn't help, call a senior in one tap. | — | Remote assistance raises first-time fix. |
| Photo of the old part | One photo. Model and serial are read for you. | SPHS query: separate tool, requester “undefined”. | ServiceTitan and Maximo inventory scanning. |
| Nearest part | A colleague's car or the warehouse, with the time. Pick the fastest. | Asking around by phone. | Van stock in ServiceTitan. |
| Evidence attached for you | Alarm, photo, site and your name go with the request. | PC and chat screenshots as evidence. | Mateline's own data. |
| Request | One button. A message comes when the part is on the way. | — | One main action per screen. |
| Problem types, big tiles | 6 tiles. The type decides which team gets it. | Several separate report tools. | GOV.UK “one thing per page”. |
| Photo and voice | Optional evidence, no typing. | — | Salesforce voice-to-form. |
| Send | Goes to the right team automatically. | — | One main action per screen. |
| Why this job first | The score split into factors, in plain words. Bars show which factor matters most. | — | Explainable ranking; your WFM prioritization score. |
| Placeholder | Sample factors. Replace them with your WFM prioritization model. | — | Waiting for your model. |
| Help menu | 5 kinds of help, each a big row. Video lets a senior see your camera and draw on it. | — | IBM, Salesforce Visual Remote Assistant, LogMeIn. |
| Certificates with expiry | Shows what expires soon, with one tap to renew. | EHS form without status. | SafetyCulture credentials. |
| Language | English or Indonesia for the whole app. | — | Gojek UX writing; plain language. |
| I can't work today | Hands over all of today's jobs in one tap. The supervisor is told. | Calling around to swap jobs. | Absence flows in Dynamics 365. |
| Undo, not “Are you sure?” | Actions happen at once and can be undone for 5 seconds. Faster, and safe against wrong taps with gloves. | Confirmation pop-ups. | Baymard (accidental taps); Uber driver app. |
| Nothing left | A clear end state. New jobs appear by themselves. | — | Clear empty states. |
