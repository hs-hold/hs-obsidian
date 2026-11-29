---
type: project
status: active
owner: H.S HOLDINGS
created: 2026-11-22
updated: 2026-11-29
tags: [project, metrics]
---
# Metrics

Weekly business snapshot for H.S HOLDINGS. Each row is Sunday–Saturday, Asia/Jerusalem. Sources are existing data only (vault notes, routine results, teammate transcripts, and read-only Supabase). No RapidAPI calls are made for this snapshot. Offers submitted are whatever the partners told a bot; if nobody said a number, the cell is `unknown` and the owner is asked.

## Weekly snapshots

| Week (Sun–Sat, IL) | Zips pulled | Listings screened | Analyzed | Pass trial (at ask) | Pass old BRRRR (at ask) | Pass flip (at ask) | Motivated seller | Offers submitted | New contacts | RapidAPI calls | Weekly usage % |
|---|---:|---:|---:|---:|---:|---:|---|---|---|---:|---|
| 2026-11-15 – 2026-11-21 | 14 attempted / 12 with listings | 1,800 | 34 | 0 | 0 | 1 | 0 of this week's 34 analyses; 381/2,037 deals flagged in the DB (site badge PR 370 not merged yet) | unknown | 52 new, plus a 190-row trip list compiled this week | 397 quota drop (4,287 → 3,890 left of 6,000); 369 logged | 90.2% just before the Sat 21 Nov 14:29 IL reset (limit shared with other apps on the plan) |
| 2026-11-22 – 2026-11-28 | 19 attempted / 18 with listings (24 Nov daily search not recorded) | 3,272 (excl. any 24 Nov pull) | 33 | 1 | 0 | 2 | 0 of this week's 33 analyses noted as flagged; PR 370 merged 23 Nov; DB-wide count not re-queried | unknown | 8 new, plus a 50-row Indy brokers list compiled this week | ~542 official counters (531 before the 27 Nov 17:52 IL reset + 11 after as of Sat morning); true total likely higher (mid-week reset, post-reset counter mismatch) | 92% just before the Sat 28 Nov 14:29 IL reset (limit shared with other apps on the plan) |

## Notes for 2026-11-15 – 2026-11-21

This is the first weekly row, so week-over-week for most columns has no prior Metrics row. Funnel_runs for the previous Sunday–Saturday (8–14 Nov) show 4 distinct zips, 403 listings, and 19 queued, versus 14 zips, 1,800 listings, and 22 queued this week.

### Zips and listings
Real funnel pulls only (health-check rows excluded). Listing counts come from `funnel_runs.listing_count`.

- 15 Nov: 30035 (121, 5 queued), 30088 (155, 1 q), 30080 (116, 4 q), 30032 (331, 0 q)
- 16 Nov: 30294 (183, 5 q)
- 17 Nov: 30273 — run row stored listing_count 0; the daily note said 55 properties and none passed screening
- 18 Nov: 46107 (43, 0 q), 46112 (184, 3 q)
- 19 Nov: 46113 (first attempt error, then 108, 0 q), 46123 (227, 3 q)
- 20 Nov: 46140 (223, 1 q), 46142 (109, 0 q)
- 21 Nov: 46143 and 46168 timed out (`retry_later`), 0 listings; the run advanced the zip pointer (open fix)

`screen_total` was recorded for 1,524 of the 1,800 listings (the 15 Nov pulls of 30035 and 30088 predate that field). 22 listings entered `deal_queue` this week (2 analyzed, 7 sent, 13 expired).

### Analyses and passes
34 full Deal Analysis reviews, counted from daily notes and vault deal notes (not the 15 Nov ingest write-back of earlier email/Grok deals, and not legacy FindMeDeals rows).

- 15 Nov (pre-trial): 5301 Essex Farms Pl, 5811 Shadow Rock Dr, 4799 Oak Ct, 2195 Trailwood Dr SE — all reject at ask
- 17 Nov: 4213 River Rd, 1733 Olive St (re-analysis) — both reject
- 18 Nov (trial started): 1621 E 46th St, 902 Hearthside Ct, 1735 N Oxford St, plus the 13-listing Indy batch — all reject under trial, old BRRRR, and flip
- 19 Nov: 4 Indy ARV-diagnostic listings and 4 Atlanta held wholesale leads — all reject under all three tests
- 20 Nov: 4244 Canby Ln, 1019 N Broadway St, 714 Cather Ct — all reject under all three tests
- 21 Nov: 1375 Kipling St SE — reject at $99k ask on the trial (MAO $90.9k, 8.2% off); flip passes at ask

Trial criteria apply from 18 Nov. The 17 Nov listing-status pass of 24 on-market "Relevant" deals also found none that hit $250/mo BRRRR at asking (that check is not included in the 34).

### Motivated seller
The matcher and DB columns exist. A backfill has 381 of 2,037 deals flagged. PR 370 (the site badge) is not merged yet. None of this week's 34 Deal Analysis reviews were flagged.

### Offers submitted
Unknown. No partner told any bot a count for this week.

### New contacts
52 people added after the Nov 16 trip workbook, from the daily notes: 9 brokers (17 Nov batch), 1 drip (18 Nov, Pat McNeill), 10 brokers + 2 drip (19 Nov), 10 drip + wholesalers Annabelle Furr and Adam (20 Nov), 18 investor-agent addresses emailed (21 Nov). Separately, the Nov 16 Indianapolis trip research compiled a 190-row contacts workbook, backfilled into the vault on 17 Nov. That backfill is not double-counted in the 52.

### RapidAPI
Quota remaining was 4,287 just before the week (14 Nov 19:21 IL) and 3,890 at 21 Nov 12:41 IL, a drop of 397 (plan 6,000, reset around 27 Nov 17:52 IL). The `rapidapi_usage` log has 369 rows in the week (the logger does not cover the whole billing period). Daily logged calls: 15 Nov 19, 16 Nov 175, 17 Nov 2, 18–20 Nov 7 each, 21 Nov 152. The 16 Nov and 21 Nov spikes were mostly zillow-search.

### Weekly usage
Grok Bot weekly usage was 90.2% on the morning of 21 Nov, just before the Saturday 14:29 IL reset. That weekly limit is shared with the other apps on the plan. The report cannot show the exact percent of the prior week's limit as a single official figure; 90.2% is the last stated reading before the reset. After the reset, usage on the morning of 22 Nov was 6.7% of the new week (not used as this row's metric).

## Notes for 2026-11-22 – 2026-11-28

Week-over-week versus 15–21 Nov: listings screened about 3,272 vs 1,800 (Nov 24 daily search not in the logs, so the true total may be a little higher); analyses 33 vs 34; first trial pass at ask (Gladstone); old BRRRR at ask still 0; flip at ask 2 vs 1; new named contacts 8 vs 52; RapidAPI official counters ~542 vs 397, with a mid-week quota reset; weekly usage 92% vs 90.2% just before the Saturday reset.

This row was built from daily notes, deal-batch notes, deal-outcomes write-ups, daily-search logs, screening-quality reports, RapidAPI watch readings, and the Sunday usage check. A live `funnel_runs` / `rapidapi_usage` query was not available in this run (no Supabase table read), so listing counts come from logs and daily notes rather than `funnel_runs.listing_count`. Health-check polling is excluded.

### Zips and listings
Real funnel pulls only. Unique zips attempted: 19 recorded, 18 with listings. The 24 Nov daily search is missing from notes and from `/workspace/daily-deal-search` logs; after the 23 Nov extra search the pointer was at 46254, and the 25 Nov run started at 46268, so 46254 (and possibly one more zip) may have been pulled that day without a recorded listing count.

- 22 Nov: 46214 (42, 0 queued), 46220 (148, 0 q)
- 23 Nov daily: 46227 (158, 0 q), 46228 (61, 0 q)
- 23 Nov extra search (owner-requested): 46229, 46235, 46236, 46239 — 552 listings, 0 passed the code screen. 46236 timed out on the first try (0 listings); 46239 timed out once, then succeeded.
- 23 Nov afternoon re-pull (after PRs 370/376/377): 46168 (189, 2 q), 46143 (316, 0 q), 46236 (5 rows unscreened, HTTP 546). The 5 rows are counted in addition to the 552.
- 24 Nov: daily search not recorded (see above)
- 25 Nov: 46268 (58, 0 q), 46205 (181, 5 q). 9 passed the initial screen; the 5-per-run cap left 4 out of the queue.
- 26 Nov: 46201 (261, 5 q), 46203 (303, 5 q) — 556 screened, 19 passed, 10 queued (cap left 9 out in 46203)
- 27 Nov: 46208 (141, 5 q), 46218 (190, 2 q) — 331 screened, 15 passed, 7 queued; 8 screen-passes never entered `deal_queue` (7 in 46208 cut by the cap, plus 3423 N Sherman Dr)
- 28 Nov: 46219 timed out and was skipped (0 listings; not pulled since 9 Nov); 46217 (~450, 0 q), 46225 (~225, 0 q)

Recorded listings screened: 42+148+158+61+552+189+316+5+58+181+261+303+141+190+450+225 = 3,272, excluding any 24 Nov pull.

### Analyses and passes
33 full Deal Analysis reviews, counted from daily notes and vault deal-batch notes (including the 25 Nov re-analysis of 3667 Cedar Pine Pl). Not counted in the 33: the 23 Nov 20-property filter audit and 5-property blind check, the engine rerun of 67 saved analyses, or the v3 research rerun. From the filter audit, 1318 Bacon St, 3667 Cedar Pine Pl and 10160 Park Stream Dr were posted to the site that evening; Bacon was posted as a trial pass at ask, then the v3 rerun failed it at ask and at 15% off — those audit posts are not in the table's pass columns.

- 23 Nov: 5 extra-search near-misses — all reject at ask under trial, old BRRRR, and flip
- 24 Nov: 303 N Franklin Rd — reject (flip MAO 18.4% off); 5 Atlanta Deal Inbox deals — 3 reject, 2 incomplete (address TBD). Not posted (Indy-only trial focus)
- 25 Nov: 1827 N Rochester Ave — reject at ask and 15% off; 5 from 46205 — all fail at ask and 15% off, posted rejected (607 E 50th St flip MAO 3.1% off, not at ask); 3667 Cedar Pine Pl re-run — still reject (17.7% off), good-potential true
- 26 Nov: 2170 Lilac Ln and 7080 Stone St — both reject; 4 from 46201/46203 — trial/old BRRRR fail; 1446 Spann Ave and 2202 Woodlawn Ave pass flip at ask (not auto-posted; flip-only, owner decision)
- 27 Nov: 3350 N Gladstone Ave — trial PASS at the $54,900 ask (CF +$337/mo); old-method BRRRR only at ≤ $48,200 (12.2% off). Auto-posted as passed. A later site/engine label said "works with 12% discount"; the table uses the Deal Analysis trial verdict (pass at ask). 1043 W 36th St, 1315 W 34th St, 632 W 29th St — fail, posted rejected
- 28 Nov: IWB weekly 4 — 4726 Stratford Ave fail at ask / trial PASS at 15% off, posted as passed; 3457 N Hartman Dr and 2116 N Arlington Ave fail; 332 N Fleming St incomplete (no ARV). 3144 Norwich Ln — fail at ask and 15% off, not posted

Pass at ask in the 33: trial 1 (Gladstone), old BRRRR 0, flip 2 (Spann, Woodlawn). Additional 15%-off trial pass, not in the at-ask columns: Stratford.

Good-potential flags this week (cash flow > $100/mo in some scenario at ask or up to 15% off), separate from pass/fail: 3910 Hillside Ave, 3667 Cedar Pine Pl, 2170 Lilac Ln (mechanical), 2856 S State Ave, 321 S Hamilton Ave, 3350 N Gladstone Ave, 1043 W 36th St, 1315 W 34th St, 4726 Stratford Ave, 3457 N Hartman Dr, 2116 N Arlington Ave.

### Motivated seller
The matcher and site badge from PR 370 were merged and deployed on 23 Nov (they were still unmerged in last week's note). None of this week's 33 Deal Analysis write-ups were noted as motivated-seller flagged. A DB-wide flagged count was not re-queried in this run.

### Offers submitted
Unknown. No partner told any bot a count for 22–28 Nov. The previous week's count is still unknown. Observed activity, not used as the official count: a ~$60k number was sent to Invest With Ben on 303 N Franklin Rd (26 Nov); a send-offers campaign offer of $144,600 on 3144 Norwich Ln is in mail (the campaign itself is not a weekly count from the owner).

### New contacts
8 named people added in the vault this week: Paul Scherrer, Keenan Mulherin, Ben Bennett (Prophet Homes), Joseph Ramos (Greenwood Fixers), Terrance Shelton, Joel Armstrong (Armstrong Capital Group), John Shauberger (Rooted Property Group), and Josiah Reed. Steele Kruzel already had an active outreach thread and is not counted as new. Separately, Indianapolis Market Research compiled a 50-row Indy brokers list for the Dec meetings (23 Nov); that list is not double-counted in the 8.

### RapidAPI
The 6,000-call quota reset mid-week, on 27 Nov at 17:52 IL. Official remaining/used readings: 2,117 used / 3,883 left on 22 Nov 08:56 IL (already includes that morning's daily search) and 2,648 used / 3,352 left on 27 Nov morning, a drop of 531 before the reset. After the reset, the 28 Nov morning watch read 11 used / 5,989 left (new period resets 27 Dec 17:52 IL). Official counters for the week therefore sum to about 542 (531 + 11), but that likely undercounts: there is no reading between the 27 Nov morning watch and the 17:52 reset, and the 28 Nov watch also saw ~90 calls in the prior 24 hours against a counter of 11 (OI-RAPIDAPI-COUNT-2811). Calendar-day figures from the watches include 194 on 23 Nov and 107 on 24 Nov. No `rapidapi_usage` table count was available this run.

### Weekly usage
The last stated reading before the Saturday 28 Nov 14:29 IL reset was 92% of the weekly limit (shared with the other apps on the plan). Grok Bot alone was 64.6% of that limit. After the reset, usage on the morning of 29 Nov was 2.3% of the new week (not used as this row's metric). Last week's comparable figure was 90.2%.
