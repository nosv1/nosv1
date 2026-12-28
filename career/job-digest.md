# Job digest: what each weekly curated run sent (newest last)

## 2026-11-17 (first run, fired by hand; log rebuilt by the interactive session, the run's own push was refused)

- **Sent:** "No new verified fits this week." Not a real result: the run couldn't verify anything.
- **Why:** the routine's environment (Default) blocks careers.garmin.com and garmin.wd1.myworkdayjobs.com
  (proxy 403, confirmed from the interactive session too), and its push to nosv1/nosv1 was refused (repo not
  attached to the routine). Used 3 of 12 searches, 2 of 15 fetches.
- **Leads found but unverified (all from job-board copies, dropped by the live-only rule):** Garmin Global
  Transportation Analyst 1/2, Allocation and Lead Time Analyst, Operations Analyst 2, Planner 1 (Olathe);
  Penske Motor Group Material Control Analyst (KC); Harcros Chemicals Supply Chain Analyst.
- **Fix (his, at claude.ai/code/routines, from a computer):** add nosv1/nosv1 to the "Weekly job list" routine;
  allow job hosts on its environment: careers.garmin.com, *.myworkdayjobs.com, *.icims.com,
  job-boards.greenhouse.io, boards.greenhouse.io, jobs.lever.co. Wildcards are a Settings decision.

## 2026-11-17 21:23 UTC (scheduled run)

- **Sent:** "Job list couldn't check postings: hosts blocked." No postings sent.
- **Budget used:** 8 of 12 searches, 6 of 15 fetches.
- **Network:** this run has the repo now (push worked). Blocked: www.garmin.com (proxy 403; careers.garmin.com
  redirects there), careers.rbglobal.com, jobs.gxo.com, builtin.com, coxautoinc.com (DNS/proxy refusal).
  garmin.wd1.myworkdayjobs.com connects but returns HTTP 500 to plain fetches, and the JSON job-search API call
  was refused by the session's permission classifier, so Garmin is still unverifiable. careers-model1.icims.com
  loads, but req 2122 (Inventory Operations Analyst) now shows only the site menu: likely closed.
- **Leads found, unverified (dropped by the live-only rule):**
  - IAA (RB Global), Analyst, Remarketing Enhancement & Make-Ready, req 11414, $56.2–70.3k, asks 3+ yrs analyst
    or ops; remote status unclear. https://careers.rbglobal.com/analyst-remarketing-enhancement-make-ready-rq5sna
  - Louis Dreyfus Company, Junior Logistics Analyst (KC MO, in office, entry level): rail logistics data, shipment
    tracking and metrics; Excel. Aggregator copies only (builtin.com/job/junior-logistics-analyst/9041951).
  - GXO, Logistics Analyst 1st Shift, req 392312, Botts Rd KC MO 64147, posted 2026-10-14 per search snippet.
    Check whether the site serves the NNSA campus next door (clearance = exclude).
  - Garmin (Olathe) leads from the first run, still unverifiable.
- **Dropped:** 4 (3 unverifiable hosts, 1 likely closed).
- **Fix:** allow www.garmin.com, careers.rbglobal.com, jobs.gxo.com in the routine's environment; allow the
  Workday JSON endpoint (POST /wday/cxs/...) for *.myworkdayjobs.com, since Workday pages need it to list jobs.

## 2026-11-17 21:38 UTC (scheduled run)

- **Sent:** 1 verified fit (Garmin Planner 2), 1 unverified lead.
- **Budget used:** 1 of 12 searches, 15 of 15 fetches.
- **Network:** www.garmin.com, jobs.gxo.com, careers.rbglobal.com all load now (200). garmin.wd1.myworkdayjobs.com
  still returns 500 / 422, but Garmin's real job system is careers.garmin.com (`/api/jobs` JSON, applications on
  careers-garmin.icims.com), which works. Next run: query that directly.
- **Verified (Garmin careers API, 2026-11-17):**
  - **Garmin, Planner 2 (demand planner), Olathe KS, req 20280**, posted 2026-11-11, full time, pay and shift not
    listed (HQ office role; ESD shoes required on the floor). Demand forecasting vs channel inventory and
    sell-through; "owns accountability for department KPIs". Asks bachelor's + 2 yrs relevant experience; desired
    manufacturing/distribution experience, CPIM, 5+ yrs (desired, not required).
    https://careers.garmin.com/jobs/20280 (apply: https://careers-garmin.icims.com/jobs/20280/login)
- **Unverified (fetch budget ran out):** Louis Dreyfus Company, Junior Logistics Analyst (KC MO, entry level, rail
  logistics and shipment tracking). Only aggregator copy: https://builtin.com/job/junior-logistics-analyst/9041951
- **Closed or gone since last run:** Garmin Global Transportation Analyst 1, Allocation and Lead Time Analyst,
  Operations Analyst 2, Planner 1 (none in Garmin's Olathe listings today); GXO Logistics Analyst 1st Shift req
  392312 (not in GXO's Kansas City analyst search).
- **Dropped:** 4. Garmin ERP Application Analyst – Supply Chain (Oracle EBS configuration, IT role, not owning an
  operation); GXO Implementation Analyst (2nd shift); GXO Trade Compliance Senior Analyst (senior); Garmin
  interns. IAA/RB Global remarketing analyst not rechecked (vehicle remarketing, borderline excluded).
- **Blocked hosts:** none.

## 2026-11-23 00:05 UTC (scheduled run)

- **Sent:** "No new verified fits this week." 3 unverified leads.
- **Budget used:** 10 of 12 searches, 13 of 15 fetches.
- **Searches:** KC logistics analyst (ATS hosts); LDC Junior Logistics Analyst careers; inventory control analyst KC/Lenexa/Olathe/OP;
  transportation/operations analyst entry level KC rail/freight/warehouse; LDC careers site; CPKC Local Operations &
  Inventory Management Coordinator (x2); LDC on Workday. Garmin via its careers API (keywords analyst, logistics, supply,
  inventory, transportation; Olathe).
- **Verified:** none fit.
- **Unverified (employer job system blocked or not found):**
  - **Louis Dreyfus Company, Junior Logistics Analyst** (KC MO, entry level, 0-3 yrs): rail logistics data, shipment
    tracking, billing, metrics; Excel. LDC's job system is SmartRecruiters (blocked). Aggregator copy dated 4/14/2026,
    "reposted recently" on Built In. https://builtin.com/job/junior-logistics-analyst/9041951
  - **CPKC, Local Operations & Inventory Management Coordinator** (KC MO or Winnipeg, entry level): local rail operations
    planning, inventory audits, waybilling. No employer page surfaced.
    https://tealhq.com/job/coordinator-local-operations-planning_18ede942-ab28-4ee9-83f2-5b33d1a5985f
  - **University of Kansas Health System, Inventory Analyst (M-F 7am-3:30pm)**, Kansas City KS (also a Shawnee
    distribution-center Inventory Analyst). Employer site blocked.
    https://jobs.kansashealthsystem.com/job/kansas-city/inventory-analyst-m-f-7am-3-30pm/38901/81061204912
- **Dropped:** 6. Garmin Business Analyst OM Support, req 19240 (posted 11-18; requirements-gathering and training role,
  15%+ travel, international-hours flex); Garmin IT Asset Analyst 2, req 20495 (5 yrs); Garmin Inventory Planning,
  Transportation Analyst, Supply Planner interns (internships); GXO Procurement Analyst 1st Shift (buyer role, 1 yr
  commodity buyer, 25% travel); GXO Implementation Analyst (2nd shift, carried over); Children's Mercy Inventory Control
  Analyst req 2025-35506 (HTTP 410, closed). Garmin Planner 2 (req 20280) still open, already sent.
- **Blocked hosts:** jobs.kansashealthsystem.com, careers.cargill.com, jobs.smartrecruiters.com, api.smartrecruiters.com
  (DNS/proxy 403). Cargill Rail Execution Specialist (KC KS, 2 yrs, $64-80k) unchecked as a result.

## 2026-11-30 00:05 UTC (scheduled run)

- **Sent:** 1 verified fit (Garmin Aviation Data Analyst), 1 unverified lead.
- **Budget used:** 10 of 12 searches, 11 of 15 fetches.
- **Searches:** KC logistics analyst (ATS hosts); inventory control analyst KC/Lenexa/Olathe 1st shift; transportation /
  supply chain data analyst KC entry level; Penske Material Control Analyst KC; remote entry-level ops/logistics analyst;
  Honeywell KCNSC supply chain analyst; CPKC/BNSF/UP KC rail data roles; Overland Park/Lenexa/Olathe analyst on Workday;
  Sysco Operations Systems Analyst Olathe. Garmin via its careers API (keywords analyst, logistics, inventory; Olathe).
- **Verified (Garmin careers API + careers.garmin.com/jobs/20183 returns 200, `applyable: true`, 2026-11-30):**
  - **Garmin, Aviation Data Analyst (Aeronautical Data Analyst), Olathe KS, req 20183**, posted 2026-09-17, updated
    11-04, full time, on-site, "Core Business Hours"; pay not listed. Edits, validates and QA's aeronautical
    navigation data in a DO-200A database using in-house tools; reads SQL Server queries. Rolling ("active and ongoing")
    posting. Basic quals: aviation bachelor's OR private pilot rating OR 1 yr in a substantially similar role; GPA 3.0+;
    aeronautical charting basics. Desired: TERPS/AIS experience, instrument rating, SQL, GIS. Periodic overtime,
    holiday and weekend work. Not sent before (search-terms.md 10-10 named an "Aeronautical Data Analyst" only in passing).
    https://careers.garmin.com/jobs/20183 (apply: https://careers-garmin.icims.com/jobs/20183/login)
- **Unverified (employer site blocked):**
  - **Sysco Kansas City, Operations Systems Analyst, Olathe KS**: per a board copy, entry-level, in-office, data analysis
    and reporting for warehouse and transportation ops (SWMS, SOS, STS systems), $69k+, local candidates only, 1-3 yrs
    ops-with-systems experience, forklift cert within 3 months. Official page dated 07/09/2026 in search results:
    https://careers.sysco.com/en/job/olathe/operations-systems-analyst/1105/97584555872
- **Dropped:** 7. GXO Inventory Specialist 1st shift (warehouse floor role, 500 lb carts, not analyst); GXO Procurement
  Analyst and Implementation Analyst (carried over: buyer / 2nd shift); Standard Beverage Supply Chain Analyst
  (iCIMS 410, closed); Penske Material Control Analyst (only 2025 copies); Honeywell KCNSC Supply Chain Project
  Analyst II (project role, DOE clearance, June copies only); Garmin Process Engineer 2 Reverse Logistics (CAD/test
  equipment engineering). Garmin Planner 2 (20280) still open, already sent. LDC, CPKC, KU Health leads not rechecked.
- **Blocked hosts:** careers.sysco.com, sysco-31.betterteam.com, labconco.com (Labconco Materials Analyst, KCMO,
  unchecked), https-www-boulevard-com-about-join-the-team.careerplug.com (Boulevard Brewing Logistics Analyst, unchecked).
- **Correction (11-30, in session):** the Garmin Aviation Data Analyst should have been labeled a stretch, not a fit. He
  meets none of its basic quals on paper (aviation degree OR pilot rating OR 1 yr similar role). New rule added to
  job-list-prompt.md: postings whose required quals include a credential he lacks go under "Stretch:", max 2.
- **Action (11-30, his):** he sent req 20183 to his Garmin contact, who will send a referral apply link the next
  morning. Apply through that link, not the LinkedIn/board link, so the referral is credited.

## 2026-12-07 00:05 UTC (scheduled run)

- **Sent:** "No new verified fits this week." 0 unverified, 0 stretch.
- **Budget used:** 2 of 12 searches, 4 of 15 fetches (2 more failed DNS).
- **Searches:** KC logistics/inventory/operations analyst 1st shift; remote entry-level supply chain data analyst. Garmin via careers API (keywords analyst, Olathe).
- **Verified:** none.
- **Garmin API (2026-12-07):** nothing new that fits. New since last run: Senior Data Analyst (Quantitative Research), req 23005 (senior, posted 12-03). Order Management Account Representative 1 (customer-facing). Planner 2 20280 and Aviation Data Analyst 20183 already sent.
- **Dropped:** 6. GXO Inventory Control Analyst 1st Shift (filled), GXO Warehouse New Site Launch 1st Shift (filled), Blueprint Data Analyst - Supply Chain (greenhouse board bpcs shows no such role; Built In copy stale), Garmin Senior Data Analyst, Garmin Order Management Rep, Garmin QA/ERP/IT analysts (not fit).
- **Not rechecked (no employer page opened):** Penske Material Control Analyst KC KS, Boulevard Brewing Logistics Analyst, Kuehne+Nagel Inventory Analyst 1st Shift (location unknown), LDC/CPKC/KU Health/Sysco leads from earlier runs.
- **Blocked hosts:** careers.kuehne-nagel.com, www.tealhq.com (DNS, not allowed).

## 2026-12-14 00:05 UTC (scheduled run)

- **Sent:** 1 verified fit (GXO Operations Support Analyst), 2 unverified leads, 0 stretch.
- **Budget used:** 8 of 12 searches, 8 of 15 fetches (4 failed: DNS/proxy).
- **Searches:** KC logistics/inventory control analyst 1st shift (ATS hosts); transportation/ops analyst entry level KC/Lenexa/
  Olathe/OP; remote entry-level supply chain data analyst; Penske Material Control Analyst KC; inventory/logistics/supply chain
  analyst Lenexa/OP/KC; QTS Logistics Data Analyst (x2); operations research / inventory control analyst KC or remote.
  Garmin via careers API (keywords analyst, logistics; Olathe).
- **Verified (jobs.gxo.com, opened 2026-12-14, Apply button live):**
  - **GXO, Operations Support Analyst - 1st Shift, Kansas City MO 64147** (Botts Rd site), posted 2026-12-07. Mon-Fri
    7:00am-4:00pm. Pay not listed. Consolidate, track, trend and report operational data; build reporting tools so ops managers
    spot problems in real time; process enhancements. Required: bachelor's or equivalent; 1 yr supply chain / distribution
    systems; MS Office, Access, Project. No travel or clearance mentioned.
    https://jobs.gxo.com/job/Kansas-City-Operations-Support-Analyst-1st-Shift-MO-64147-1306/1456407300/
- **Unverified (employer site blocked):**
  - **QTS Data Centers, Logistics Data Analyst, Overland Park KS (or remote per some copies):** reports and dashboards for supply
    chain/logistics, SQL across source systems; Snowflake, data modeling, Oracle ERP preferred; board estimate $70-95k.
    https://builtin.com/job/logistics-data-analyst/9708527
  - **Penske Logistics, Material Control Analyst, Kansas City KS (Teal: "posted 3 days ago", entry level):** shipment tracking,
    daily parts control, 1-3 yrs inventory/transportation preferred; shift unknown.
    https://www.tealhq.com/job/material-control-analyst_7ea1a05980597389e3c260dc88334ed738f0c
- **Garmin API (2026-12-14):** nothing new that fits. ERP Application Analyst - Supply Chain (req 21090) reposted 12-08, same IT
  config role dropped 11-17. Material Handler 1st Shift 22611 (floor role).
- **Dropped:** 5. Standard Beverage Supply Chain Analyst Lenexa req 1457 (iCIMS 410, still closed); GXO Yard and Dock Coordinator
  1st Shift and Transportation/Supply Chain Supervisors (coordinator/supervisor, not analyst); Garmin ERP Application Analyst;
  Watco Purchasing Analyst (buyer). LDC, CPKC, KU Health, Sysco leads not rechecked.
- **Blocked hosts:** www.penskelogistics.com, www.pensketruckleasing.com, www.kansasworks.com (DNS), qtsdatacenters.com (proxy 403).

## 2026-12-21 00:05 UTC (scheduled run)

- **Sent:** "No new verified fits this week." 3 unverified leads, 0 stretch.
- **Budget used:** 11 of 12 searches, 11 of 15 fetches (7 refused by the proxy; Garmin returned an error page).
- **Searches:** KC logistics/inventory control analyst 1st shift (ATS hosts); transportation/supply chain/ops analyst entry level
  KC/Lenexa/Olathe/OP; KC rail logistics / shipment tracking (BNSF, CPKC, UP, Cargill, ADM, Bunge); inventory/logistics analyst
  Olathe/Lenexa/Belton/KCK M-F; A&K Railroad Materials Rail Logistics Specialist; remote entry-level supply chain data analyst;
  Honeywell KCNSC analyst roles; AWG/Hill's/DFA/Hallmark logistics analyst; Honeywell Project Analyst I; AWG Regulated Analyst;
  KC logistics analyst on Greenhouse/Lever/Workday/Ashby.
- **Garmin:** careers.garmin.com/api/jobs answered HTTP 200 with a "Temporarily Unavailable" page (3 tries, incl. browser UA).
  Not blocked by the proxy; site-side outage. Garmin unchecked this week.
- **GXO KC analyst search (jobs.gxo.com, 2026-12-21):** nothing new. Operations Support Analyst 1st Shift (sent 12-14) still
  listed; Implementation Analyst 2nd Shift (dropped before); Operations Analyst 1st Shift is Oklahoma City (out of area).
- **Verified:** none.
- **Unverified (employer sites blocked):**
  - **A&K Railroad Materials, Rail Logistics Specialist, Kansas City KS (2131 S 74th St):** rating and routing rail car shipments
    across North America, tracking cars to on-time delivery; asks supply chain/transportation/logistics experience; shift, pay and
    date unknown. Job system is Paylocity (blocked). Board copy:
    https://www.ziprecruiter.com/k/tl/AAL3O2wIMMwnv-A3YXH04d2Hiq_oMzTKFAhBOirRBu7b9fNCivPEgJZs7oNl3UeWX7utJYYe9JR0KFhdjbpT4PfPi9xEeHqhHBzRcu4YkRkz2bpaRdEzrt45fpPcuU2CUtwSyWwDvik2Jq0QDrwOtfLWHmk32z1_UvCeU4hhnzC4uRjZyhIKgYAqPJfLMHi9cz6g2s-I_tMxDJKF
  - **Honeywell KCNSC, Project Analyst I (Supply Chain Analyst):** materials planning, inventory, production flow; entry level;
    **must be able to obtain a DOE Q clearance** (US citizenship). Posted 2026-08-18 per board copy; location shown as KC MO /
    Overland Park. careers.honeywell.com blocked. https://www.kansasworks.com/jobs/13643145
  - **AWG Enterprises (Associated Wholesale Grocers), Regulated Analyst, Kansas City KS, onsite:** assigns inbound orders to
    third-party carriers, tracks daily load arrivals; some carrier coordination and occasional outside-hours support (borderline
    on the no-contact / day-shift filters). Date unknown. https://www.tealhq.com/job/regulated-analyst_7ea1a270c9cd62e9cbd1fe2ebf34ebc97cc4a
- **Dropped:** 6. Cargill Rail Execution Specialist (posted 08-06, 2 yrs, site blocked; carried from 11-23); LDC Junior Logistics
  Analyst (SmartRecruiters still blocked; April posting); AWG Senior Manager Inventory (senior); DFA Co-Pack Inventory Analyst
  (Joplin); Honeywell Senior Project Analyst (5 yrs); Boulevard/Duvel Logistics Analyst (careerplug still blocked).
- **Blocked hosts:** careers.cargill.com, jobs.smartrecruiters.com, recruiting.paylocity.com, careers.honeywell.com,
  www.awginc.com, https-www-boulevard-com-about-join-the-team.careerplug.com (proxy 403).

## 2026-12-28 00:06 UTC (scheduled run)

- **Sent:** "No new verified fits this week." 2 unverified leads, 0 stretch.
- **Budget used:** 12 of 12 searches, 14 of 15 fetches (10 of them failed: 9 refused by the proxy, 1 host unreachable).
- **Searches:** KC/Olathe/Lenexa/OP logistics and inventory analyst; KC supply chain/transportation/ops analyst (ATS hosts); remote
  entry-level supply chain/logistics analyst (x2); CSCS Strategic Supply Inventory Analyst (x2); SPX Inventory Analyst Olathe; CEVA
  Inventory Analyst Olathe; KC railcar tracking/rail logistics; Garmin Olathe analyst roles; KC inventory control/logistics/fleet
  analyst day shift; Mechanix Wear + Ford inventory analyst.
- **Garmin:** careers.garmin.com/api/jobs still answers HTTP 200 with a "Temporarily Unavailable" page (2 tries), second week in a row;
  careers-garmin.icims.com unreachable (502). Site-side, not our allowlist. Garmin unchecked since 12-14.
- **Changed since sent:** GXO Operations Support Analyst 1st Shift (sent 12-14) now says "this position has been filled" (opened 2026-12-28).
- **Verified:** none.
- **Unverified (read only as search-result summaries; no posting page opened, dates unknown):**
  - **Centralized Supply Chain Services (Applebee's/IHOP purchasing co-op), Strategic Supply Inventory Analyst, Lenexa KS, hybrid:**
    tracks inventory across suppliers and distributors, reports transfer timing and disruptions. $55-70k on one copy (others differ);
    shift not stated.
    You have: MS in CS, Python, SQL, Apps Script automation of vehicle inventory. Missing: freight/logistics management experience
    (copies ask 1-3 yrs inventory with freight, or 1 yr preferred); supplier-side inventory.
    https://www.simplyhired.com/job/u4DYFNpnYTOnvp_EI5NEDybN7yDkeH74Lrl9x5GdsWX_sMlexMz_ww
  - **Mechanix Wear, Inventory Analyst, Kansas City MO 64153:** ERP product setup, inventory reporting. $50-65k (Indeed) or $50-70k
    (Glassdoor); shift not stated. You have: same as above. Missing: ERP experience; 3-5 yrs supply planning (preferred, not required).
    https://www.indeed.com/q-mechanix-wear-l-kansas-city,-mo-jobs.html (board search page; no direct link found)
- **Dropped:** 8. GXO Manager Trade Compliance (manager), Implementation Analyst (2nd shift), Operations Analyst (Oklahoma City); Black &
  Veatch Sr Logistics Operations Analyst (senior); Ford Regional Inventory Analyst KC (maintenance-parts inventory, asks leadership,
  $84-141k band, site blocked); A&K Railroad Logistics Coordinator (customer updates, dispatch experience); CEVA Inventory Analyst
  Olathe (Jan 2025 copies) and Inventory Control Analyst Liberty (night/rotating). KU Health, QTS, Penske, AWG, Honeywell, Sysco leads
  not rechecked (KU Health site still blocked).
- **Blocked hosts:** www.cscscoop.com (guessed address), jobs.kansashealthsystem.com, careers.spx.com, jobs.cmacgm-group.com (CEVA),
  www.simplyhired.com, freehire.me, jobmesh.io, www.mechanix.com, www.careers.ford.com (proxy 403).
