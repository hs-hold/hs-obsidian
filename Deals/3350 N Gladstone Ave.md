---
type: deal
address: "3350 N Gladstone Ave, Indianapolis, IN 46218"
zip: "46218"
market: Indianapolis
strategy: brrrr
status: passed
list_price: 54900
arv: 148800
rehab: 52300
rent: 1197
source: "Daily funnel 27 Nov (zips 46208+46218); site deal 8def41f6-e4b2-4c21-ac4a-2ba18ecf43e1"
created: 2026-11-27
updated: 2026-12-10
tags: [deal]
---
# 3350 N Gladstone Ave, Indianapolis, IN 46218

Market: [[Indianapolis]] · Zip: [[46218]] · Batch: [[2026-11-27 Indy funnel 46208+46218 (4)]]

- [reported] 2026-11-27 ~10:13 Israel ([[Deal Analysis]], funnel batch): ask $54,900 (new listing 24 Nov, DOM 2); 2bd/1ba, 888 sf, 1925; vacant fixer, lot 7,841 sf. ARV $148,800 (very low confidence, 2 comps — bimodal renovated market $73–75k vs $150–214k); rehab MID $52,300; rent $1,197. 1% rule 1.12%.
  - Verdict: **old method PASS as BRRRR target at a negotiated price** (BRRRR MAO $48,200 = 12.2% off; at ask equity $23k < $30k) · **trial PASS at ask** (partial refi $69.5k, $60k left in, CF +$337/mo self-managed; +$402 at 15% off $46,700). Flip MAO $40,600 (26% off).
  - **goodPotential = YES** (+$337/mo at ask).
  - POSTed with queueId: HTTP 200, outcome **passed (auto-posted to the site)**, dealId 8def41f6-e4b2-4c21-ac4a-2ba18ecf43e1.
  - Micro-location: Martindale-Brightwood east / Forest Manor west; subject and 3370 N Gladstone are on the Indy vacant/abandoned layer; IMPD 169 incidents / 14 violent in 1/4-mi box (same as comps). High school rule gives GW Community HS.
  - Plans A/B/C: not defined in rules/vault — the analyst defined them as an ASSUMPTION [hypothesis].
  - Listing agent: Scott White, Apex Realty (public MLS syndication).
  - Calibration: result_official.json added (pending owner confirmation).
  - Full analysis: `/home/box/shared/deal-outcomes/analyses/2026-11-27/funnel-46208-46218/SUMMARY.md`
- [verified] 2026-11-27 12:25 Israel (live Supabase, via Grok Bot chat): after PR #398 (15% rule) this deal is one of 7 **relevant** on the site: works at 12% off ($48.2K), CF +$337, ARV from 2 comps. Presented to Eran in the Grok Bot chat at 12:25 and 12:36.
  - **CONFLICT (unresolved, no pick):** the analysis file above (`SUMMARY.md`, Deal Analysis ~10:13) says **trial PASS at the $54,900 ask**. The site/engine summary at 12:25 says **works with 12% discount (MAO $48.2K)**, which matches the old-method BRRRR MAO. **The site's computed label is "works with 12% discount".** Both kept with their sources.
- 2026-11-29 18:40 (Grok Bot chat, owner) Eran picked this house to pursue (one of 4; [[Eran Notes - Seller Questions 2026-11-29]]). Listing agent Scott White (Apex Realty, (317) 828-1542, scottwhite3253@yahoo.com); $54,900 Active, MLS #22137786 listed 24 Nov — research 18:44: `/home/box/shared/indy-trip/listing-agents-4-deals-2026-11-29.md`.
- [verified email] 2026-11-29 deals@ emailed the listing agent (msg 1a22874f0c93d5e1), apparently by Tal. No reply seen by 23:2x. Tracked in OI-SPANN-ETC-2911.
- [verified file] 2026-12-10 Almost-pass refresh found no same-era ARV; wider-era redo posted; Eran 16:48 (card): off Almost pass → stored BRRRR/trial MAO set to 0, posted 16:55, now **Doesn't pass** (listing pending since Dec 3).
