---
type: deal
address: "3425 Longleaf Dr, Decatur, GA 30032"
zip: "30032"
market: Atlanta
strategy: flip
status: analyzing
list_price: 119900
arv: 247271
rehab: 38800
rent: 1650
source: "https://www.realtor.com/realestateandhomes-detail/3425-Longleaf-Dr_Decatur_GA_30032_M59894-89653"
created: 2026-11-12
updated: 2026-12-10
tags: [deal]
---

# 3425 Longleaf Dr, Decatur, GA 30032

Market: [[Atlanta]] · Zip: [[30032]] · Project: [[Deal Pipeline]]

Property: 3 bd, 1 ba, 950 sf, 1954

## Numbers (verified only — each with source)
| Item | Value | Source |
|---|---|---|
| List / ask price | $119,900 | payload 2026-11-12 (`3425-longleaf-dr-decatur-ga-30032.payload.json`) |
| Listing status in analysis | for_sale (MLS Active on GAMLS+FMLS, no pending flag) | payload 2026-11-12 (`3425-longleaf-dr-decatur-ga-30032.payload.json`) |
| ARV | $247,271 | payload 2026-11-12 (`3425-longleaf-dr-decatur-ga-30032.payload.json`) |
| Rehab estimate | $38,800 | payload 2026-11-12 (`3425-longleaf-dr-decatur-ga-30032.payload.json`) |
| Rent (monthly) | $1,650 | payload 2026-11-12 (`3425-longleaf-dr-decatur-ga-30032.payload.json`) |
| Max flip offer | $138,100 | payload 2026-11-12 (`3425-longleaf-dr-decatur-ga-30032.payload.json`) |
| BRRRR cash flow (modeled) | $-244 / mo | payload 2026-11-12 (`3425-longleaf-dr-decatur-ga-30032.payload.json`) |
| School average | 1.7 — below 4, red flag | payload 2026-11-12 (`3425-longleaf-dr-decatur-ga-30032.payload.json`) |
| Owner of record | company: STAR 2021 SFR1 BORROWER LP (Invitation Homes securitization entity, company) - DeKalb assessor 2026-11-12 | payload 2026-11-12 (`3425-longleaf-dr-decatur-ga-30032.payload.json`) |

## Criteria check
- BRRRR target on standard terms: **no** (from analysis payload).
- Grade: B

## Verdict
**passed**

Flip passes with a large margin: at -15% ($101,915) profit $69,879, ROI 50%; max flip offer $138,100. Pass holds down to ARV ~$203,924. Not a BRRRR target (cash flow).

PASSED (flip), conditional on inspection. Active (GAMLS ASGA #10788071 + FMLS), no pending flag; listed 6/18/2026 at $218,460, cuts to $179.9k then -33% to $119.9k on 11/6; true DOM 147. Invitation Homes disposition (rented 2020-2023 at $1,195-$1,595). Already rent-ready: LVP, white shaker cabinets, granite, SS appliances, retiled tub surround; 4-sided brick, carport, deck; unfinished basement/crawl area with old paneling (moisture to verify). Pinehill Estates. ARV $247,271 LOW confidence (spread 36.8%): <=0.5 mi 3576 Orchard $240k 3/1 w3, 3566 Orchard $275k 3/2 w3, 3592 Barrington $240k w1; 0.5-1 mi 3449 Glen $300k, 3645 Larkspur $260k, 3289 Beech $190k (w1). The screen's 47% spread came from mixing $190k Beech with $300k Glen; the weighted median sits on the two Orchard Cir sales. Street signal: 3430 Longleaf (across the street, 1,298 sf) bought $150k 9/2025, sold renovated $354k 6/2026 (not used, GLA +37%). Rehab $38,800 (cosmetic $13,000 + 10% + roof full $11k + HVAC half $5.5k + sewer lateral scope/replacement $8k per 30032 zip note). Flip at negotiated $101,915 (-15%, true DOM >120): profit $69,879 / ROI 49.7% - PASSES (also passes at asking: $50,095 / 31.6%). Max flip offer $138,100. Break-even ARV for a pass at the negotiated price ~$203,924. BRRRR (7.5% placeholder, conditional): cash left $5,878, equity $81,136 (57.7%), cash flow $-244/mo (range -326 to -121) - not a…

## Listing status (checked 2026-11-17, no RapidAPI)
- Status: **for sale**
- Place on the site after PR 367: Relevant / Market
- Ask $119.9k, ARV $247k. For sale, price reduced. Site had said pending.

## Open tasks
- [ ] 

## Links
- Project: [[Deal Pipeline]]
- Market: [[Atlanta]]
- Zip: [[30032]]
- Listing: https://www.realtor.com/realestateandhomes-detail/3425-Longleaf-Dr_Decatur_GA_30032_M59894-89653

## Log
Analyses and source files (latest used for the numbers above):
- 2026-11-12 (analysis): `/home/box/shared/deal-outcomes/analyses/2026-11-12/3425-longleaf-dr-decatur-ga-30032.md`
- 2026-11-12 (payload): `/home/box/shared/deal-outcomes/analyses/2026-11-12/3425-longleaf-dr-decatur-ga-30032.payload.json`
- [verified] 2026-11-27 12:25 Israel (live Supabase, via Grok Bot chat): after PR #398 (15% rule) this deal is one of 7 **relevant** on the site: pass at ask $119.9K (flip), ARV $254K. Analyzed before the 24 Nov engine change. Optional re-analysis offered to Eran, not requested (OI-REANALYZE-2711).
- [verified GitHub] 2026-12-10 19:42 PR #423 (15c796a) merged: pending/rejected deals now leave Almost pass, so Longleaf (marked PENDING 19:05) is off the page.
