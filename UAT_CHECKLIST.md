# UAT & Go-Live Checklist — EG Smart GRID · December 2026 Version 1 (01 – 31 Dec 2026)

Tick each item on the **portal URL** on desktop and on one Android/iOS phone.

## Page & version
- [ ] From 01-12-2026: masthead shows **01 – 31 December 2026 (Version 1)** (on 30-11-2026 it still shows November Version 2)
- [ ] Version bar: "GRID month" = **December 2026**, Version 1 **01-Dec to 31-Dec** with the **Applies today** badge
- [ ] Bottom-right badge shows **December 2026 · v1** from 01-12-2026
- [ ] No "could not be loaded" message; browser console has no red errors (a blocked Google Fonts request, and a visitor-counter request that is not set up, are acceptable)

## Data (expected counts, "All segments / All insurers", empty search)
- [ ] State list shows exactly: Tamil Nadu, Kerala, Karnataka, Andhra Pradesh & Telangana
- [ ] Tamil Nadu → **1,108** rates shown
- [ ] Kerala → **659**
- [ ] Karnataka → **1,011**
- [ ] Andhra Pradesh & Telangana → **1,661**

## Spot checks (Tamil Nadu, December V1)
- [ ] LCV (Upto 2000): top row **United India 56.00 / 56.00**, marked BEST
- [ ] PCV – Auto: top row **ICICI 61.00 / NA**
- [ ] PCV – School Bus: top row **Kshema 71.00 / 71.00**
- [ ] Two-Wheeler – Package: top row **HDFC ERGO 50.00**
- [ ] Private Car – Package: top row **United India 30.00**
- [ ] Labels visible: e.g. search "Shriram" → LCV (Upto 2000) Upto 2805 Metro 48.00 shows **▲ Increased +1.00 TP +1.00**; Karnataka, search "Magma" → MCV 12001 to 20000 KA1 20.00 shows **▼ Decreased −2.00**

## Functions
- [ ] Segment filter shows one segment; Insurer filter narrows to selected insurers; Clear filters resets
- [ ] Search "TN37" returns rates whose RTO list includes TN37
- [ ] Search `Royal Sundaram; with nil dep` (Tamil Nadu) returns only Royal Sundaram With Nil Dep rates
- [ ] Search `GVW: 9000` shows only segments whose weight band covers 9,000 kg
- [ ] GRID month → **November 2026** opens November Version 2 (15 – 30 November 2026); **October 2026** opens October Version 3; back to December works
- [ ] Mobile: cards layout, no sideways scrolling, filters usable
- [ ] Reload keeps the last chosen state

## Visitor counter
- [ ] `https://<site>/api/visitor-counter?check=1` shows `"ok": true, "store": "connected"`
- [ ] Footer shows "Today's visitors" and "Total visitors"; reopening the page the same day does not increase them; another phone/browser increases both by 1

## Go-live
- [ ] `no-cache` headers active on `.json` / `.html` (DevTools → Network → Response headers)
- [ ] Previous release kept for rollback
- [ ] Portal menu link / iframe page updated
- [ ] Signed off by: ____________________  Date: __________

## Auto refresh (build 32)
- [ ] Leave the page open and idle for just over an hour: it reloads by itself and shows the version that applies today
- [ ] Keep typing/scrolling past the hour: no reload until 2 minutes idle (or 90 minutes in total)
- [ ] Switch to another tab for over an hour, then come back: the page reloads straight away
