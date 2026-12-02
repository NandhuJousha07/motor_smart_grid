# Release Notes — EG Smart GRID

## December 2026 · Version 1, build 51 — 02 Dec 2026 (Insurer "Clear selection" on top)

Page update (data unchanged from build 48).

- In the insurer dropdown, "Clear selection" now sits at the top, just under the search box, and stays visible while scrolling the list. It is greyed out when no insurer is ticked.

## December 2026 · Version 1, build 50 — 02 Dec 2026 (Guide follows state & "All segments")

Page update (data unchanged from build 48).

- Choosing "All segments" after a segment brings back the guide page (no full list).
- The guide heading, the "Showing" line, the rate count and the segment tiles follow the selected state (e.g. "Maharashtra — choose a segment to see the GRID").
- "Clear filters" keeps the selected state and returns to its guide.

## December 2026 · Version 1, build 49 — 02 Dec 2026 (Landing guide & segment selection)

Page update (replace the page / app files; data unchanged from build 48).

- The page now opens with a short "how to use" guide instead of the full list: choose the state, then a segment (from the dropdown or the segment tiles showing insurers and rates for that state).
- Selecting a segment shows only that segment. The segment dropdown starts at "Select segment"; "All segments" lists everything for the state. Choosing an insurer or typing a search also shows results directly.
- "Clear filters" returns to the guide.

## December 2026 · Version 1, build 48 — 02 Dec 2026 (Royal Sundaram RTO mapping)

Data-only update (replace `data/grid-data.json`, or the single-file page).

- Royal Sundaram Pan-India lines re-mapped to RSA's own RTO master (RSA RTO DB – Jan 2025): Private Car clusters from "TPULR for Private Car", GCV / Misc-D from "TPULR for VGC", PCV 3W Auto (and the PCV SATP city split) from "TPULR for 3W VPCV", Taxi by state ("TPULR for Taxi"), Two-Wheeler from "2W". Old-series RTOs (e.g. UA, legacy BR / MP / UP codes) follow RSA's mapping.
- Clusters in the November / October grids that RSA's master does not list (WB Darjeeling, Bardhaman, Medinapur; Assam Jorhat-Dibrugarh-Tinsukia; Punjab Amritsar, Jalandhar, Ludhiana for GCV; Durg; Kolhapur MH-09; Varanasi UP65; Srinagar; Ghaziabad / Noida) use the district RTOs.
- South Royal Sundaram lines unchanged.
- December V1: 28,712 rates across 34 states.

## December 2026 · Version 1, build 47 — 02 Dec 2026 (Royal Sundaram Private Car Pan-India)

Data-only update (replace `data/grid-data.json`, or the single-file page).

- **Royal Sundaram Private Car** added for all states & UTs outside the South from its Private Car grid (Agency RB Oct-26 V1), same rules as the South lines: Bundle (New car: Maruti, Tata, Mahindra, Hyundai, Toyota, Kia, MG & Skoda by CC; other makes flat), Package and SAOD (Rollover/Renewal, with / without NCB, by CC) shown on OD premium "(OD)", and SATP by fuel and CC from the PC STP grid.
- Clusters as named by RSA (priority cities such as Mumbai, Delhi NCR, Lucknow, Kolkata; Rest of State; North-East groups); RTO codes listed in every line.
- South Royal Sundaram lines unchanged.
- December V1: 28,431 rates across 34 states.

## December 2026 · Version 1, build 46 — 02 Dec 2026 (Royal Sundaram Pan-India)

Data-only update (replace `data/grid-data.json`, or the single-file page).

- **Royal Sundaram** added for all states & UTs outside the South from its November grid (continued for December), every product in the files: GCV 4W Comprehensive (Old = Rollover/Renewal with TP from the GCV STP grid, New vehicle), TATA & Ashok Leyland / Eicher / Other makes, with and without Nil Dep (2% lower), RSA discount limits by region; GCV 3W (non-EV & EV), GCV 4W EV (up to 3500 kg), PCV Auto (Comprehensive & SATP, EV E-Rickshaw), Taxi (Comprehensive old vehicle & SATP by seating / Maruti), Maxi Cab 11–18, Staff Bus above 18 (institution / corporate), School Bus, Agricultural Tractor (GJ, MH, JH, BR, WB, OD), Two-Wheeler Scooter Package & SATP, and EV SATP (Garbage vehicle, Taxi, Two-Wheeler).
- RTO clusters follow RSA's own cluster names (e.g. Konkan, Mumbai, East UP divisions, Rest of State); RTO codes are listed in every line.
- New-vehicle GCV above 7,500 kg in UP, Haryana, Chandigarh, Himachal Pradesh, J&K, Ladakh and Uttarakhand is marked "IRDA" by RSA (no grid payout) and is not shown.
- South Royal Sundaram lines unchanged.
- December V1: 27,941 rates across 34 states.

## December 2026 · Version 1, build 45 — 02 Dec 2026

Data-only update (replace `data/grid-data.json`, or the single-file page).

- Chola MS and Shriram Private Car Package payouts now show "(OD)" in every state (commission is on OD premium). Values unchanged.

## December 2026 · Version 1, build 44 — 02 Dec 2026 (Universal Sompo Pan-India)

Data-only update (replace `data/grid-data.json`, or the single-file page).

- **Universal Sompo** added for all states from its November grid (continued for December): GCV from CV AG Grid Nov'26 (up to 5 years / more than 5 years, Eicher 2% lower); Agri-Tractor, Private Car and Misc-D (Crane/Excavator, Backhoe loader) from the June-26 grids that continue unchanged. Same rules as the South lines. Insurer RTO groups used: Mumbai / ROM-1 / ROM-2, UP-1 / UP-2 / UP-3, Delhi NCR, Chandigarh Tricity, RJ-1 / RJ-2 / RJ-3 (tractor); declined RTOs shown in the remarks.
- South Universal Sompo lines unchanged.
- December V1: 24,180 rates across 34 states.

## December 2026 · Version 1, build 43 — 02 Dec 2026 (IFFCO Pan-India)

Data-only update (replace `data/grid-data.json`, or the single-file page).

- **IFFCO** added for all states from the IFFCO Commission Structure (Sep 2026) heat maps, with the same rules as the South: GREEN (preferred) segments in the Comprehensive CV heat map give the Package payout, Green segments in the SATP heat map give the TP payout; RED (non-preferred, base commission) segments are not shown. GVW bands, Taxi (up to 6; 7–10 / 11–18 seats) and Excavators / E-Rickshaw, as in the South. Mumbai RTOs (IFFCO list) shown separately from the rest of Maharashtra; North-East states (excluding Assam) have TP only (no Comprehensive heat map column); Rajasthan GVW 12000–20000 restricted as per IFFCO.
- South IFFCO lines unchanged (TN special approval continues).
- December V1: 23,358 rates across 34 states.

## December 2026 · Version 1, build 42 — 02 Dec 2026 (New India & Oriental Pan-India)

Data-only update (replace `data/grid-data.json`, or the single-file page).

- **New India and Oriental** commission now applies Pan-India: the same lines as the South are shown in every state & UT. New India TN School Bus stays a TN-only special approval (continued for December); other states show the general School Bus line.
- **Liberty Private Car approval grid for TN and KA** continues from November (Package & SAOD As per System, SATP lines).
- December V1: 23,127 rates across 34 states.

## December 2026 · Version 1, build 41 — 02 Dec 2026 (Pan-India: 7 more insurers)

Data-only update (replace `data/grid-data.json`, or the single-file page).

- **Added for all states & UTs** from the December EG GRID files: TATA AIG (Pan-India V4; West Bengal from South & WB V4.1), National (Q3 FY26-27), United India (Nov-26 circular), SBI, Liberty, Chola MS and IndusInd (Reliance) (V2).
- **South changes (December):**
  - IndusInd (Reliance): December GRID applied — GCV up to 3500, Flat Bed, Misc-D, PCV Auto & Taxi, Private Car and Two-Wheeler payout decreased. School Bus kept at the 01-12-2026 revised payout in all four states.
  - SBI: December GRID applied (LCV up to 3500, PCV Auto, Private Car SATP, Two-Wheeler revised; Tata 3.0T–3.5T added). Misc-D stays removed in TN and AP-TS.
  - Liberty: South unchanged (TN/KA Private Car approval grid continues — see build 42).
  - TATA AIG, National, United India and Chola MS: South unchanged (same payouts; TATA AIG TN School Bus and Private Car approvals continue).
- Pay checked against each file's Rec with the EG margin; 10 Pay cells corrected to the margin rule (TATA AIG Assam/J&K TW, IndusInd MP scooter bundle).
- Taxi lines placed by seating: "Above 6 seats / Maxi / Big taxi" only under Taxi & Stage Bus (More than 6-seats).
- "What's changed" banner updated. December V1: 20,543 rates across 34 states.

## December 2026 · Version 1, build 40 — 01 Dec 2026 (ICICI Pan-India)

Data-only update (replace `data/grid-data.json`, or the single-file page).

- **ICICI commercial vehicles — all states & UTs** from ICICI's November CV GRID (CV_Comp, CV_AOTP, CC sheets) with the December changes applied (Guwahati, Patna, NCR, Mumbai, Pune, Bhubaneswar, Cuttack, Kolkata, Haryana, UP-West and the three new council calls for Delhi NCR, Haryana and UP). 795 lines across 30 states & UTs.
- Same method as the South ICICI lines: EG margin (commercial Rec − 4), TP only where ICICI gives an AOTP payout, council calls as their own lines, Bharat Benz declined, garbage van (CV Note 9) in every state except Delhi NCR.
- South ICICI lines unchanged (TN, KL, KA, AP-TS special approvals continue).
- "What's changed" banner: Pan-India entry now lists ICICI.
- December V1: 8,579 rates across 34 states.

## December 2026 · Version 1, build 39 — 01 Dec 2026 (Pan-India GRID)

Replace the whole kit this time: `assets/app.js` (Option B) and the page template changed as well as the data.

- **GRID now covers all 34 states & UTs** (state dropdown keeps Tamil Nadu, Kerala, Karnataka, AP & Telangana first, then A–Z). November and October versions still show their original 4 states.
- **Magma — all states & UTs** from the December Comprehensive (>3 to ≤5 lakh) and SATP (≤2 lakh) grids, same rules as the South (blocked RTOs MP49, MP20, MP21, MP22 removed; clusters split by state). 2,093 lines.
- **Shriram — all states** from the December broker grid and 2W grid (New Business, Rollover 1+1, TW SAOD): Shriram's declined/excluded RTO lists shown in each line, hazardous MCV/HCV lines at PO 5% less, PAN INDIA School Bus and Corporate Bus slabs, Private Car SAOD 15% where no SAOD grid is given. North-East states declined by Shriram (AR, MN, ML, MZ, NL, SK) have no Shriram lines. 1,527 lines.
- The four South states are unchanged.
- RTO search (`rto:MH01`) now works for every state.
- "What's changed" banner: Pan-India entry added.
- December V1: 7,784 rates across 34 states.

## December 2026 · Version 1, build 38 — 01 Dec 2026 (ICICI December GRID)

Option B: replace `data/grid-data.json` only. Option A: replace the single HTML file.

- **ICICI December GRID received** (Dec'26_Gird_changes.xlsx). All 30 changed lines are outside the GRID states (Haryana, UP, Assam, Bihar, Delhi NCR, Mumbai, Pune, Odisha, Kolkata) — no change for TN, KL, KA or AP-TS. ICICI commercial lines continue as November.
- ICICI Private Car, Two-Wheeler and PCV Tamil Nadu RTO special approval continued as per November GRID.
- Version note now reads "Magma, TATA AIG, Shriram, SBI and ICICI updated".

## December 2026 · Version 1, build 37 — 01 Dec 2026 (IndusInd School Bus)

Option B: replace `data/grid-data.json` only. Option A: replace the single HTML file.

- **IndusInd (Reliance) School Bus revised to 61.00 (Package & TP) in all four states** (TN was 68.50; KL, KA, AP-TS were 70.00). Labelled ▼ Decreased against November V2.
- **POSP Special Offer on IndusInd School Bus withdrawn.**
- Added to the December Version 1 "What's changed" banner. Capivision and POSP pages updated the same way.

## December 2026 · Version 1, build 36 — 30 Nov 2026 (December GRID)

Option B: replace `data/grid-data.json` only (page files unchanged except the masthead fallback date in `index.html`). Option A: replace the single HTML file.

- **New month: Smart Grid December 2026 – Version 1, 01-12-2026 to 31-12-2026.** The page opens it automatically from 01 December; November Versions 1–2 move under the "GRID month" selector (November V2 keeps its dates, 15–30 Nov).
- **Magma** — December Comprehensive GRID (>3 to ≤5 lakh slab) and SATP GRID (≤2 lakh slab). Changes against November V2: AP-TS TL5 LCV up to 2500 54.00 → 51.00; AP-TS TL3 MCV 7501–12000 22.50 → 17.00; Karnataka KA1 MCV 12001–20000 (5 years and above) 22.00 → 20.00; Karnataka Taxi KA2 & KA7 12.00 → 10.00; Karnataka Private Car Package KA3 lowered 1.00–2.00 (e.g. Diesel with NCB 17.50 → 15.50); Private Car SATP lowered (KA3 Diesel above 1500CC 37.00 → 35.00; AP-TS TL1 Petrol above 1500CC 36.00 → 31.00; AP-TS AP Diesel above 1500CC 24.00 → 19.00). Everything else unchanged.
- **TATA AIG** — December South EG GRID (V3); commercial and Two-Wheeler rates are the same as November. Tamil Nadu School Bus: the approved 61.00 (all TN RTOs, above 12 seats) continues (TATA AIG approval). Private Car lines continue from November.
- **Shriram** — December broker grid (w.e.f. 1st Dec): Tamil Nadu LCV up to 2805 Metro 47.00 → 48.00; Tamil Nadu PCV 3W other than diesel Renewal 45.00 → 46.00 and New 44.00 → 45.00 (TP unchanged); Kerala LCV up to 2500 48.50 → 51.00 and 2501–2805 46.00 → 48.00; Karnataka PCV 3W other than diesel, other than Bangalore 45.00 → 47.00. Kerala MCV 12001–20000 and HCV 20001–42500 now P & L: TP 21.00 added (was NA), and the 12001–20000 age band is "Upto 15 years & Upto 25 Years for STP". Tamil Nadu PCV 3W other than diesel: Chennai RTO codes allow discount up to 80% (rest of TN 70%). Private Car SATP age bands: AP and TS petrol 4–20 years, Kerala petrol 4–25 years (rates unchanged). Two-Wheeler grid unchanged.
- **SBI** — November grid continues; **Misc-D Agricultural Tractor and Harvester declined in Tamil Nadu (Comprehensive and TP)** and **removed for AP-TS until SBI confirms** — 10 lines removed.
- All other insurers continue from November Version 2.
- **"What's changed" running banner** for December Version 1 lists the Magma, Shriram and SBI changes by state (also on the Capivision and POSP pages).
- Change labels compare December V1 with November V2: Increased 11 · Decreased 12.
- December V1: 4,439 rates (TN 1,108 · KL 659 · KA 1,011 · AP-TS 1,661).

## November 2026 · Version 2, build 35 — 16 Nov 2026 (5+5 Two-Wheeler removed)

Option B: replace `data/grid-data.json` only. Option A: replace the single HTML file.

- **Two-Wheeler 5+5 (long-term) lines removed from November Version 2**, all states: National "Bike / Scooter – Long Term Package (5+5)" and IndusInd (Reliance) Bundle lines with Policy Type 5+5. Where an IndusInd line covered both 1+5 and 5+5, only the 1+5 condition is kept. Rankings in the Two-Wheeler Bundle sections are recalculated. November Version 1 and October are unchanged.
- Same removal on the Capivision GRID and POSP GRID pages.
- November V2: 4,453 rates (TN 1,112 · KL 659 · KA 1,014 · AP-TS 1,668).

## November 2026 · Version 2, build 34 — 16 Nov 2026 (POSP Special Offer, all states)

Option B: replace `data/grid-data.json` only. Option A: replace the single HTML file.

- **POSP Special Offer badge restored from November Version 2** on IndusInd (Reliance) School Bus in Tamil Nadu, Kerala, Karnataka and AP-TS (same terms as October): "Hit ₹5L volume to unlock an additional 3.0% payout. No seating capacity restrictions." — TN 68.5% → 71.5%; KL, KA, AP-TS 70% → 73%.
- Same offer added on the Capivision GRID (TN 64.5% → 67.5%; other states 66% → 69%) and POSP GRID (TN 66.5% → 69.5%; other states 68% → 71%) pages.
- Rates unchanged (November V2: 4,482).

## November 2026 · Version 2, build 33 — 16 Nov 2026 (Version 3 folded into Version 2)

Option B: replace `data/grid-data.json` only. Option A: replace the single HTML file.

- **Version 3 removed; its SBI changes are now part of Smart Grid November 2026 – Version 2, 15-11-2026 to 30-11-2026** (Version 2 keeps its original dates). The November versions are now Version 1 (03–14 Nov) and Version 2 (15–30 Nov).
- Version 2 now carries both the Kshema Rest of Karnataka Two-Wheeler revision and the SBI Tamil Nadu & Kerala revision (Two-Wheeler SAOD, Scooter Package & SATP, PCV Auto Renewal, Private Car SATP 1–10 years — values as in build 31). Labels still compare against November Version 1.
- "What's changed" flash for Version 2 lists the Kshema and SBI changes.
- Hourly auto refresh (build 32) unchanged. November V2: 4,482 rates (TN 1,120 · KL 665 · KA 1,022 · AP-TS 1,675).

## November 2026 · Version 3, build 32 — 16 Nov 2026 (hourly auto refresh)

Replace the page files: Option B `index.html` and `assets/app.js` (`data/grid-data.json` and `assets/styles.css` are unchanged from build 31); Option A the single HTML file.

- **Auto refresh every hour:** an open GRID page now reloads itself once it has been open for an hour, so users no longer keep working from an old GRID. To avoid cutting off someone mid-search it waits until there has been no click, typing or scrolling for 2 minutes (or the tab is in the background); after 90 minutes it reloads regardless. Coming back to a tab that has been open for an hour or more (switching tabs, unlocking the PC, reopening the phone browser) reloads it straight away. As before, a reload starts with cleared filters and opens the version that applies today.
- Footer line added: "The page refreshes itself every hour so you always see the latest GRID."
- One-time step: pages already open before this deployment don't have the timer yet — they pick it up at their next manual refresh.
- Rates unchanged from build 31 (November V3: 4,482).

## November 2026 · Version 3, build 31 — 16 Nov 2026 (SBI revision for Tamil Nadu & Kerala, w.e.f. 17 Nov)

Option B: replace `data/grid-data.json` only. Option A: replace the single HTML file.

- **New version: Smart Grid November 2026 – Version 3, 17-11-2026 to 30-11-2026** (effective date of SBI's revised Agency / C & D / Broker grid, 17 Nov 2026). Version 2 now ends 16-11-2026; Versions 1 and 2 stay in the version selector.
- **SBI – Tamil Nadu & Kerala** (labels compare against November Version 1):
  - Two-Wheeler SAOD, all TN clusters (Chennai, Coimbatore, NTS, Rest of TN) and Kerala: Scooter **20.00** (−25.00), Bike **15.00** (−10.00).
  - Two-Wheeler Scooter Package and Scooter SATP, Chennai: **20.00** (−25.00).
  - PCV Auto, Renewal/Rollover (non-diesel), Chennai: **45.00 / 46.00** (−2.00 / TP −2.00). New vehicle unchanged.
  - Private Car SATP, 1 to 10 years (Chennai, petrol/hybrid/EV above 1500CC): **15.00** (−2.00) — SBI now applies 5% less for 1–10-year-old vehicles (was 3%). More than 10 years unchanged.
- "What's changed" flash for Version 3 lists the SBI changes for Tamil Nadu and Kerala.
- SBI's Maharashtra tractor declined-RTO list and the Haryana GCV note in the same revision are outside the GRID's states.
- November V3: 4,482 rates (TN 1,120 · KL 665 · KA 1,022 · AP-TS 1,675). Change labels: Increased 218 · Decreased 447 · Mixed 24 · Newly added GRID 407.

## November 2026 · Version 2, build 30 — 13 Nov 2026 (Chola MS Private Car Package on OD)

Option B: replace `data/grid-data.json` only. Option A: replace the single HTML file.

- **Chola MS – Private Car – Package (all states, November Versions 1 and 2):** payout values now show "(OD)" (commission is on OD premium), e.g. 30.00(OD). Values unchanged.

## November 2026 · Version 2, build 29 — 13 Nov 2026 (IFFCO KL, KA, AP-TS aligned to IFFCO heat maps)

Option B: replace `data/grid-data.json` only. Option A: replace the single HTML file.

- **IFFCO – Kerala, Karnataka, AP-TS (November Versions 1 and 2), 15.50 (above-6-lakh slab):** segments now follow IFFCO's heat maps — comprehensive (Package) and Act-only/SATP (TP). Red segments are not shown; a Red policy type shows "NA".
  - Kerala: goods up to 20,000 GVW 15.50/15.50; 20,000–40,000 TP only (NA/15.50); Taxi up to 6 and 7–18 seats 15.50/15.50; Misc-D Excavators & E-Rickshaw 15.50/NA. Above 40,000 not applicable.
  - Karnataka: goods up to 7,500 15.50/15.50; 12,000–40,000 15.50/NA; Taxi 7–10 seats 15.50/15.50; Misc-D Excavators & E-Rickshaw 15.50/NA. 7,500–12,000, above 40,000 and Taxi up to 6 not applicable.
  - AP-TS: goods up to 7,500 and above 40,000 Telangana RTOs only; 7,500–40,000 AP & TS; Taxi up to 6 and 7–18 seats AP & TS; Misc-D Excavators AP only and E-Rickshaw AP & TS (15.50/NA).
- November V2: 4,482 rates (TN 1,120 · KL 665 · KA 1,022 · AP-TS 1,675).

## November 2026 · Version 2, build 28 — 13 Nov 2026 (IFFCO added for KL, KA and AP-TS)

Option B: replace `data/grid-data.json` only. Option A: replace the single HTML file.

- **IFFCO – Kerala, Karnataka, AP-TS (November Versions 1 and 2), all at 15.50 / 15.50** (IFFCO commission structure, above-6-lakh premium slab), labelled "Newly added GRID":
  - Kerala: goods carrying up to 40,000 GVW (LCV to HCV 20000–40000), Taxi (up to 6 and 7–18 seats), Misc-D Excavators & E-Rickshaw.
  - Karnataka: goods carrying up to 7,500 GVW, Taxi (up to 6 and 7–10 seats).
  - AP-TS: goods carrying all GVW (incl. above 40,000), Taxi (up to 6 and 7–10 seats), Misc-D Excavators & E-Rickshaw.
  - Goods carrying: BharatBenz declined.
- November V2: 4,479 rates (TN 1,120 · KL 665 · KA 1,020 · AP-TS 1,674).

## November 2026 · Version 2, build 27 — 13 Nov 2026 (IFFCO TN above 40000 GVW payout corrected)

Option B: replace `data/grid-data.json` only. Option A: replace the single HTML file.

- **IFFCO – Tamil Nadu – HCV Above 40000:** payout corrected to **15.50 / 15.50** (IFFCO commission structure, above-6-lakh premium slab). The November special approval (18.50 / 18.00) applies only up to 40,000 GVW. Remark: Goods Carrying only; BharatBenz declined. November Versions 1 and 2.

## November 2026 · Version 2, build 26 — 13 Nov 2026 (IFFCO TN above 40000 GVW)

Option B: replace `data/grid-data.json` only. Option A: replace the single HTML file.

- **IFFCO – Tamil Nadu – HCV Above 40000:** added at 18.50 / 18.00 (Goods Carrying only; BharatBenz declined; all TN RTOs), November Versions 1 and 2, labelled "Newly added GRID". IFFCO's heat map shows A1 Goods Carrying GT 40000 as Green for Tamil Nadu. It now ranks first in TN HCV Above 40000.
- November V2: 4,455 rates (TN 1,120 · KL 656 · KA 1,015 · AP-TS 1,664).

## November 2026 · Version 2, build 25 — 11 Nov 2026 (TATA AIG Taxi removed)

Option B: replace `data/grid-data.json` only. Option A: replace the single HTML file.

- **TATA AIG – PCV Taxi (Upto 6-Seater) and PCV Taxi & Stage Bus (More than 6-seats):** all lines removed in KA (4) and AP-TS (8), November Versions 1 and 2.
- November V2: 4,454 rates (TN 1,119 · KL 656 · KA 1,015 · AP-TS 1,664).

## November 2026 · Version 2, build 24 — 11 Nov 2026 (Zuno November GRID)

Option B: replace `data/grid-data.json` only. Option A: replace the single HTML file.

- **Zuno – Karnataka and AP-TS (November Versions 1 and 2), from Zuno's November GRID (08-11-2026):**
  - LCV up to 3.5 ton (Upto 2000 and 2001 to 3500): 43.50 / 43.50 (−2.50); Tata, Maruti, Mahindra & Ashok Leyland only, other makes declined.
  - AP-TS 3W Auto (LCV Auto GCV & E-Kart) line removed.
  - Agricultural Tractor (one engine with one registered trailer): New 41.00 / 41.00 (+2.00), Renewal/Rollover 37.00 / 37.00.
  - Private Car: New (Bundle) 20.00 (OD); Package and SAOD With NCB 20.00 (OD), Without NCB 14.50 (OD); SATP 22.50.
- November V2: 4,466 rates (TN 1,119 · KL 656 · KA 1,019 · AP-TS 1,672).

## November 2026 · Version 2, build 23 — 10 Nov 2026 (Raheja PCV Auto segment name)

Option B: replace `data/grid-data.json` only. Option A: replace the single HTML file.

- **Raheja – PCV Auto (TN, KA, AP-TS):** segment name changed from "AUTO RIKSHAW" to **"Auto (3+1) Only*"** (November Versions 1 and 2). Payout and remarks unchanged.

## November 2026 · Version 2, build 22 — 10 Nov 2026 (United India Auto segment name)

Option B: replace `data/grid-data.json` only. Option A: replace the single HTML file.

- **United India – PCV Auto (TN, KL, KA, AP-TS):** segment name changed from "3W AUTO(3+1)" to **"3W Auto"** (November Versions 1 and 2). Payout and remarks unchanged.

## November 2026 · Version 2, build 21 — 10 Nov 2026 (ICICI Private Car new vehicle)

Option B: replace `data/grid-data.json` only. Option A: replace the single HTML file.

- **ICICI – Private Car – New vehicle (Bundle):** the "Without NCB" line (14.50 OD) is removed in TN, KL, KA and AP-TS (November Versions 1 and 2); the new-vehicle line now shows 22.50 (OD) only. Package and SAOD lines are unchanged.
- November V2: 4,465 rates (TN 1,119 · KL 656 · KA 1,018 · AP-TS 1,672).

## November 2026 · Version 2, build 20 — 10 Nov 2026 ("What's changed" flash message)

Replace the page files: Option B `index.html`, `assets/app.js`, `assets/styles.css` and `data/grid-data.json`; Option A the single HTML file.

- **"What's changed" flash:** when a version that has changes is opened (clicking it in the version bar, or when it opens by default on its start date), a running message under the version heading lists each change — insurer, state, segments and package types. It pauses on mouse-over, can be closed with ×, and is hidden for versions without a change list (e.g. November Version 1). With reduced-motion turned on it shows as still text.
- **November Version 2 message:** "Kshema – Karnataka · Two-Wheeler: Bike & Scooter – Bundle (New 1+5), Package & SAOD payout revised for Rest of Karnataka (excluding Bangalore)". Rates unchanged from build 19.
- For a new version, add `"flash": [{"insurer": "...", "state": "...", "text": "..."}]` to that version in the GRID data.

## November 2026 · Version 2, build 19 — 10 Nov 2026 (Royal Sundaram Private Car labels removed)

Option B: replace `data/grid-data.json` only. Option A: replace the single HTML file.

- **Royal Sundaram – Private Car Package, SAOD and New Car (Bundle):** the "Decreased −5.00" labels from build 17 are removed (November Versions 1 and 2). Payouts are unchanged.
- November V2: 4,469 rates. Change labels: Increased 213 · Decreased 433 · Mixed 22 · Newly added GRID 388.

## November 2026 · Version 2, build 18 — 10 Nov 2026 (Kshema revised Two-Wheeler terms, Rest of Karnataka)

Option B: replace `data/grid-data.json` only. Option A: replace the single HTML file.

- **New version: Smart Grid November 2026 – Version 2, 15-11-2026 to 30-11-2026** (effective date of Kshema's mail "Revised 2W Terms For ROKA & UP East", 07 Nov 2026). Version 1 now ends 14-11-2026; both stay in the version selector.
- **Kshema – Karnataka – Two-Wheeler, Rest of Karnataka (excluding Bangalore):** New (1+5 Bundle), Package and SAOD payouts replaced with the revised terms. Most are **+5.00** (e.g. Honda/TVS/Suzuki, Bajaj, Hero & Yamaha scooters: Bundle 55, Package 30, SAOD 25; bikes up to 350cc: Bundle 30, Package 20, SAOD 15; Bajaj bike Bundle 22.50); Others-EV Bundle 55 (+20.00); EV scooter (TVS, Chetak, Ather, Vida, Ampere, River) Package 35 (−10.00) and SAOD 25 (−20.00). Labels compare against November Version 1. Bangalore lines are unchanged. Remarks: CPA/TPPD deductions (Bundle), Royal Enfield considered under Others, declined makes KTM, Triumph, Ultraviolette, BMW, Harley-Davidson. UP East is not in the GRID.
- November V2: 4,469 rates (TN 1,120 · KL 657 · KA 1,019 · AP-TS 1,673). Change labels: Increased 213 · Decreased 479 · Mixed 22 · Newly added GRID 388.

## November 2026 · Version 1, build 17 — 10 Nov 2026 (Royal Sundaram Private Car margin)

Option B: replace `data/grid-data.json` only. Option A: replace the single HTML file.

- **Royal Sundaram – Private Car Package, SAOD and New Car (Bundle), all states:** payout corrected to the standard 5% margin (they had been shown at Royal Sundaram's base rate). Each is **5.00 lower** (▼ Decreased −5.00 against October), e.g. Chennai Package 21 / 16 (with / without NCB), SAOD 17 / 12, New Car 25 / 27 / 30 (other makes 23). 46 rates. Private Car TP-only was already at the 5% margin and is unchanged.
- Change labels: Increased 203 · Decreased 479 · Mixed 20 · Newly added GRID 388. Total rates unchanged (4,468).

## November 2026 · Version 1, build 16 — 04 Nov 2026 (ICICI TN Auto remark)

Option B: replace `data/grid-data.json` only. Option A: replace the single HTML file.

- **ICICI – Tamil Nadu – PCV Auto, Diesel 11.00 (Tamil Nadu RTOs):** remark added **"For other than ICICI Chennai code"**, so it is not read against the 56.00 line, which applies only to policies issued from the ICICI Chennai code. No rates changed.

## November 2026 · Version 1, build 15 — 04 Nov 2026 (Tamil Nadu: TN & PY RTOs only)

Option B: replace `data/grid-data.json` only. Option A: replace the single HTML file.

- **Tamil Nadu now shows only TN and Puducherry (PY) RTOs.** Removed: Andaman & Nicobar lines (Chola MS 176 conditions, 70 lines; IndusInd (Reliance) 15 conditions), Andaman codes AN01/AN02 from SBI TN lists (23 lines) and Lakshadweep codes LD01–LD09 from TATA AIG TN "ROTN" lists (7 lines). Rates of the remaining lines are unchanged.
- November V1: 4,468 rates (TN 1,120 · KL 657 · KA 1,018 · AP-TS 1,673). Change labels: Increased 203 · Decreased 433 · Mixed 20 · Newly added GRID 388.

## November 2026 · Version 1, build 14 — 03 Nov 2026 (Vercel: whole-kit deployment)

Add the new files at the **kit root**: **`vercel.json`** and **`api/visitor-counter.js`**. Page and data are unchanged.

- Fixes "page doesn't exist" (404) when the whole kit folder is the Vercel project: the kit root had no `index.html`, and the counter function was not at the root. Now the site address opens the GRID from `option-B-split`, `/api/visitor-counter` works from the root, and the kit's scripts, notes, sources and server configs answer 404 (not public).
- Vercel settings: Root Directory empty, Framework Preset "Other", no Build Command / Output Directory. Then connect Upstash for Redis and redeploy (`DEPLOYMENT_GUIDE.md` section 9).

## November 2026 · Version 1, build 13 — 03 Nov 2026 (visitor counter for Vercel)

Deploy the new files: **`api/visitor-counter.js`** and **`visitor-counter.php`** (in both option folders). Page and data are unchanged.

- **Visitor counter now works on Vercel:** the earlier kits had no counter function, so `/api/visitor-counter` answered 404 and the footer line stayed hidden. Added the Vercel serverless function `api/visitor-counter.js` (counts stored in Upstash Redis, connected from the Vercel Storage tab) and `visitor-counter.php` for PHP hosting. Setup and checks: `DEPLOYMENT_GUIDE.md` section 9 and `UAT_CHECKLIST.md`.
- A visit = one browser per day (India time), by an anonymous cookie; nothing else is stored.

## November 2026 · Version 1, build 12 — 03 Nov 2026 (FG renamed)

Option B: replace `data/grid-data.json` only. Option A: replace the single HTML file.

- **FG is now shown as "Generali Central (FG)"** — the insurer's name has officially changed. October versions keep "FG" as published. No rates changed.

## November 2026 · Version 1, build 11 — 03 Nov 2026 (POSP Special Offer removed)

Option B: replace `data/grid-data.json` only. Option A: replace the single HTML file.

- **"POSP Special Offer!"** (IndusInd (Reliance) TN School Bus: extra 3% on ₹5L volume) is removed from November. October versions keep it as published. No rates changed.

## November 2026 · Version 1, build 10 — 03 Nov 2026 (page renamed)

Option B: replace `index.html`, `assets/app.js` and `assets/styles.css` (the data file is unchanged). Option A: replace the single HTML file.

- The page is now called **EG Smart GRID** (browser tab title, page heading and on-screen messages). No rates changed.
- A separate page, **Capivision GRID**, is prepared for the 8% margin business (not part of this kit).

## November 2026 · Version 1, build 9 — 03 Nov 2026 (Raheja November proposal grid)

Option B: replace `data/grid-data.json` only. Option A: replace the single HTML file.

- **Raheja (South: TN, KA, AP-TS; Kerala excluded)** — November proposal grid applied:
  - GCV 2501 – 3500: **45.00 / 45.00** (was 41 / 41) ▲ Increased +4.00
  - HCV Flat Bed: **22.00 / 23.00** (was 23 / 23) ▼ Decreased −1.00 (TP unchanged)
  - PCV Auto Rickshaw: **46.00 / 46.00** (was 44 / 44) ▲ Increased +2.00
  - Unchanged: GCV upto 2500 (46), GCV 3501 – 7500 (23, KA & AP-TS), Agri Tractor (36), Private Car (Bundle 27, Package 25 / 17, SAOD 14.50 / 10, TP-only 20).
- November V1: 4,538 rates (TN 1,190 · KL 657 · KA 1,018 · AP-TS 1,673). Change labels: Increased 203 · Decreased 432 · Mixed 21 · Newly added GRID 468.

## November 2026 · Version 1, build 8 — 03 Nov 2026 (IndusInd (Reliance) School Bus, corrected)

Option B: replace `data/grid-data.json` only. Option A: replace the single HTML file.

- **IndusInd (Reliance) – PCV School Bus** (corrects build 7): **TN stays at the October payout 68.50 / 68.50** (approval; All TN RTOs except TN28, TN88, TN34, TN27, TN30, TN52, TN54, TN77, TN90, TN93, TN47, TN33, TN56, TN86). **KL, KA and AP-TS use the November rate 70.00 / 70.00** (▼ Decreased −1.00 against October's 71). The KL line includes Lakshadweep (newly added); Andaman & Nicobar and Puducherry School Bus stay out.
- November V1: 4,538 rates (TN 1,190 · KL 657 · KA 1,018 · AP-TS 1,673). Change labels: Increased 197 · Decreased 429 · Mixed 21 · Newly added GRID 468.

## November 2026 · Version 1, build 7 — 03 Nov 2026 (IndusInd (Reliance) School Bus)

Option B: replace `data/grid-data.json` only. Option A: replace the single HTML file.

- **IndusInd (Reliance) – PCV School Bus:** approval received to keep the existing (October) School Bus payout. The November file's School Bus rates are not used. Restored: **TN 68.50 / 68.50** (All TN RTOs except TN28, TN88, TN34, TN27, TN30, TN52, TN54, TN77, TN90, TN93, TN47, TN33, TN56, TN86), **KL, KA and AP-TS 71.00 / 71.00**, with no change label. The Andaman & Nicobar, Puducherry and Lakshadweep School Bus lines from the November file are no longer shown.
- November V1: 4,538 rates (TN 1,190 · KL 657 · KA 1,018 · AP-TS 1,673). Change labels: Increased 197 · Decreased 427 · Mixed 20 · Newly added GRID 468.

## November 2026 · Version 1, build 6 — 03 Nov 2026 (IndusInd (Reliance) November grid)

Option B: replace `data/grid-data.json` only. Option A: replace the single HTML file.

- **Reliance is now shown as "IndusInd (Reliance)"** — the insurer's name has officially changed. October versions keep the name "Reliance" as published.
- **IndusInd (Reliance) November rates** replace all Reliance lines (67 → 101 rates) in TN (incl. Puducherry and Andaman & Nicobar), KL (incl. Lakshadweep), KA and AP-TS: LCV, School Bus, Taxi, Flat Bed, Auto, Tractor, Construction Equipment, Private Car (Bundle, Package, SAOD) and Two-Wheeler (Bundle 1+5 and 5+5, Package, SAOD, TP-only).
- Main changes against October (School Bus: see build 7): Two-Wheeler Bundle 1+5 lower by 2.50–3.00 (Mysore & Mangalore 2.50); Mysore & Mangalore Two-Wheeler Package / SAOD 10 (was 32.50 / 40); TN Two-Wheeler SAOD 45 (was 40); Maruti without NCB now a separate, lower Private Car rate. Newly added: Mahindra (other than Jeeto & Supro) up to 2000, Private Car Bundle, Two-Wheeler 5+5 Bundle, Tractor (KA, AP), Auto (Bangalore), Construction Equipment (Hyderabad), Andaman & Nicobar and Lakshadweep.
- Two-Wheeler Bundle remark: "2nd year: same payout % applicable (paid on 1st LT posting)". Private Car Bundle: "3+3: payout on 1st year OD premium only".
- November V1 now has 4,538 rates (TN 1,190 · KL 657 · KA 1,018 · AP-TS 1,673). Change labels: Increased 197 · Decreased 429 · Mixed 22 · Newly added GRID 468.

## November 2026 · Version 1, build 5 — 03 Nov 2026 (Shriram goods carrying: BharatBenz declined)

Option B: replace `data/grid-data.json` only. Option A: replace the single HTML file.

- **Shriram – goods carrying (LCV, MCV, HCV) – all states:** remarks now include **"Declined Make: BharatBenz"** (shown in red). Added to 93 conditions on 89 rates. Not added where the rate is already limited to one make or model ("Only TATA Make", "Only Bolero Model"), or to Auto GCV / E-Kart.
- No rates or rankings changed (4,504 rates).

## November 2026 · Version 1, build 4 — 03 Nov 2026 (TATA AIG TN School Bus)

Option B: replace `data/grid-data.json` only. Option A: replace the single HTML file.

- **TATA AIG – Tamil Nadu – PCV School Bus:** TATA AIG approved continuing **October's payout for November**. The three November lines (58 / 56 / 53 by RTO zone and seating) are replaced by the October line: **61.00 / 61.00, Above 12 seats, All TN RTOs**, with no change label. It ranks 7th in TN School Bus (tied at 61).
- November V1 now has 4,504 rates (TN 1,184 · KL 654 · KA 1,003 · AP-TS 1,663). Change labels: Increased 196 · Decreased 414 · Mixed 12 · Newly added GRID 428.

## November 2026 · Version 1, build 3 — 03 Nov 2026 (Liberty Private Car TN & KA)

Option B: replace `data/grid-data.json` only. Option A: replace the single HTML file.

- **Liberty – Private Car Package and SAOD – Tamil Nadu and Karnataka:** Liberty approved continuing the **October grid for November**, so the November file's rates for these are not used. The October lines are back: **22.00 (OD)** Package and SAOD, TN (all TN & PY RTOs, declined TN16, TN23, TN25, TN31, TN32, TN73, TN83, TN91, TN97) and KA (all KA RTOs), with no change label.
- Liberty Private Car SATP (TN, KA) and Liberty in other states stay as per the November file.
- November V1 now has 4,506 rates (TN 1,186 · KA 1,003). Change labels: Increased 196 · Decreased 417 · Mixed 12 · Newly added GRID 428.

## November 2026 · Version 1, build 2 — 03 Nov 2026 (IFFCO special approval)

Option B: replace `data/grid-data.json` only. Option A: replace the single HTML file.

- **IFFCO – Tamil Nadu – Goods Carrying CV up to 40 ton** (special approval for November 2026, TN RTO vehicles only, BharatBenz declined): now **18.50 Package / 18.00 TP** (was 19.00 / 19.00), shown in LCV Upto 2000, LCV 2001–3500, LCV 3501–7500, MCV 7501–12000, MCV 12001–20000 and HCV 20000–40000, each with a **▼ Decreased** label.
- No other rates changed. Change labels now: Increased 196 · Decreased 428 · Mixed 12 · Newly added GRID 428.

## November 2026 · Version 1 — 03 – 30 November 2026 (built 03 Nov 2026)

Deploy **all files** this time — the page itself changed since the October kit (build 4).
Option B: replace `index.html`, `assets/styles.css`, `assets/app.js` and `data/grid-data.json`. Option A: replace the single HTML file.

### Versions in this file
| Version | Dates | Rates |
|---|---|---|
| October 2026 – Version 1 | 06-10-2026 to 21-10-2026 | 3,675 |
| October 2026 – Version 2 | 22-10-2026 to 25-10-2026 | 3,734 |
| October 2026 – Version 3 | 26-10-2026 to **02-11-2026** (was 31-10) | 3,720 |
| **November 2026 – Version 1** | **03-11-2026 to 30-11-2026** | **4,513** |

The page opens the version that applies today; earlier versions sit under the "GRID month" selector.

### November rates updated (payables only)
| Insurer | What was updated |
|---|---|
| Magma | All segments |
| TATA AIG | Commercial and Two-Wheeler (Private Car unchanged from October) |
| SBI | All segments |
| Shriram | All segments |
| ICICI | Commercial — TP shown only where ICICI's AOTP sheet gives a payout; Chennai-code PCV Auto line ("Valid only if policy issued from ICICI Chennai code") |
| Royal Sundaram | GCV — one line per make (TATA & AL / Eicher / Others), New and Rollover, with / without Nil Dep |
| Universal Sompo | GCV |
| Liberty | All segments |
| Chola MS | All segments; Two-Wheeler, Andaman & Nicobar and Lakshadweep newly added |
| Go Digit | Tamil Nadu Private Car and Two-Wheeler (SAOD now make-wise) |
| Kotak | November grid same as October; Two-Wheeler lines removed (declined by Kotak) |

IFFCO: see build 2 above. All other insurers (National, Oriental, United India, Kshema, New India, HDFC ERGO, Bajaj, FG, Zuno) are carried from October unchanged.

### Change labels
Every November rate is compared with October Version 3: **Increased** 196 · **Decreased** 422 (428 after build 2) · **Mixed** 12 · **Newly added GRID** 428. Hover a label to see the earlier rate.

### Page changes since the October kit
- Month-wise versions (Version 1, 2, …) under one page, with "Applies today" / "Earlier" badges.
- Multi-keyword search: separate phrases with ";" — e.g. `Royal Sundaram; with nil dep`, `SBI; without ncb`. "with nil dep" never matches "without nil dep"; Nil Dep / Nil Dip / Zero Dep are treated alike.
- Doable makes are listed first in remarks and declined makes last (only the declined part is red).
- "Total visitors" count at the bottom.
- GRID data is stored protected (not readable JSON).

### Clean-up in November V1
- Zero-payout lines removed (Reliance Private Car Package Diesel/EV without NCB, ICICI AP-TS TVS Bike Bundle).
- RTO codes normalised so code search works (Kotak KA codes typed in Greek letters; "TN-01" style codes).

### Server config
- CSP `font-src` now allows `data:` (the page embeds its body font).
