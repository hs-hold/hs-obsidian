---
type: project
status: active
owner: H.S HOLDINGS
created: 2026-11-22
updated: 2026-12-06
tags: [project, metrics]
---
# Metrics

Weekly business snapshot for H.S HOLDINGS. Each row is Sunday–Saturday, Asia/Jerusalem. Sources are existing data only (vault notes, routine results, teammate transcripts, and read-only Supabase). No RapidAPI calls are made for this snapshot. Offers submitted are whatever the partners told a bot; if nobody said a number, the cell is `unknown` and the owner is asked.

## Weekly snapshots

| Week (Sun–Sat, IL) | Zips pulled | Listings screened | Analyzed | Pass trial (at ask) | Pass old BRRRR (at ask) | Pass flip (at ask) | Motivated seller | Offers submitted | New contacts | RapidAPI calls | Weekly usage % |
|---|---:|---:|---:|---:|---:|---:|---|---|---|---:|---|
| 2026-11-15 – 2026-11-21 | 14 attempted / 12 with listings | 1,800 | 34 | 0 | 0 | 1 | 0 of this week's 34 analyses; 381/2,037 deals flagged in the DB (site badge PR 370 not merged yet) | unknown | 52 new, plus a 190-row trip list compiled this week | 397 quota drop (4,287 → 3,890 left of 6,000); 369 logged | 90.2% just before the Sat 21 Nov 14:29 IL reset (limit shared with other apps on the plan) |
| 2026-11-22 – 2026-11-28 | 19 attempted / 18 with listings (24 Nov daily search not recorded) | 3,272 (excl. any 24 Nov pull) | 33 | 1 | 0 | 2 | 0 of this week's 33 analyses noted as flagged; PR 370 merged 23 Nov; DB-wide count not re-queried | unknown | 8 new, plus a 50-row Indy brokers list compiled this week | ~542 official counters (531 before the 27 Nov 17:52 IL reset + 11 after as of Sat morning); true total likely higher (mid-week reset, post-reset counter mismatch) | 92% just before the Sat 28 Nov 14:29 IL reset (limit shared with other apps on the plan) |
| 2026-11-29 – 2026-12-05 | 21 attempted / 17 with listings (46229 screen stalled 24/36 batches; 4 timeouts or 0-row) | 1,258 recorded (excl. 29 Nov daily and 3–5 Dec pulls without listing_count) | 31 first / 38 incl. re-analyses | 1 | 1 | 2 | 0 of this week's analyses noted as flagged; screen signals empty where recorded; DB-wide count not re-queried | unknown | 14 new, plus a 20-row brokers list compiled this week | 188 official through 2 Dec 09:04 (199 used − 11 at 28 Nov morning); 134 were zillow-search on 29 Nov; later days not in watch notes | 70.6% as of Thu 3 Dec 08:08, the last stated reading before the Sat 5 Dec 14:29 IL reset (limit shared; true week-end likely higher) |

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

## Notes for 2026-11-29 – 2026-12-05

Week-over-week versus 22–28 Nov: recorded listings screened 1,258 vs 3,272 (this week's true total is higher — several daily pulls have no listing_count in the logs); first full analyses 31 vs about 32 unique last week (38 reviews including re-analyses, vs 33); trial pass at ask 1 vs 1; first old-method BRRRR pass at ask (was 0); flip at ask 2 vs 2; new named contacts 14 vs 8; RapidAPI official counters 188 through Thursday 2 Dec morning vs ~542 last week, with later days not in the watch notes; weekly usage 70.6% as of Thursday 3 Dec morning vs 92% just before last Saturday's reset.

This row was built from daily notes, deal-batch notes, deal-outcomes write-ups, daily-search logs and handoffs, RapidAPI watch readings, and the Sunday usage check. A live `funnel_runs` / `rapidapi_usage` query was not run in this snapshot, so listing counts come from logs and daily notes rather than `funnel_runs.listing_count`. Health-check polling is excluded.

### Zips and listings
Real funnel pulls only, including the owner-requested evening search on 29 Nov. Unique zips attempted: 21. Seventeen had a pull with listings or a partial screen. Four had no listings: 46237, 46112, and 46140 timed out (`retry_later`); 46220 was marked continued after a timeout but finished with 0 batches and 0 rows.

- 29 Nov daily: 46224 (9 batches, 1 queued), 46231 (6 batches, 0 q). listing_count was not recorded in the run log.
- 29 Nov evening (owner-requested broad search): 46241 (92, 3 q after drops), 46221 (126, 0 q), 46222 (125, 0 q), 46219 (178, 2 q), 46203 (306, 8 q). 827 listings.
- 30 Nov: 46234 (86, 0 q), 46226 (138, 2 q after dropping 3 already analyzed). 46237 timed out; 46107 was not pulled.
- 1 Dec: 46107 (50, 0 q), 46113 (112, 5 q). 46112 timed out.
- 2 Dec: 46123 (30, 2 q), 46142 (15, 0 q). 46140 timed out.
- 3 Dec: 46214 (6 batches scanned, 0 q; listing_count not recorded), 46220 (0 batches / 0 rows after a timeout).
- 4 Dec: 46227 (3 queued; listing_count not recorded) and 46228 (0 q; listing_count not recorded).
- 5 Dec: 46229 pulled; official screen stalled at 24/36 batches at 06:00 Asia/Jerusalem (database timeout) and was not marked failed, so 12 batches were still open into Sunday. listing_count not recorded. 46235 was not pulled.

Recorded listings screened: 92+126+125+178+306+86+138+50+112+30+15 = 1,258, excluding the 29 Nov daily pulls and the 3–5 Dec pulls that have no listing_count.

### Analyses and passes
31 first full Deal Analysis reviews this week, plus 7 later-day formal re-analyses, for 38 reviews. Counted from daily notes and deal-outcomes write-ups. Not counted in either figure: the 1 Dec Eve campaign screen of 19 broker-reply properties (a screen, like last week's filter audit; none passed, and only 2706 Burton Rd NW was flagged as needing a full analysis, which was not done this week); same-day Iowa scenario memos on 1 Dec; dropped queue rows (already analyzed or sold).

- 29 Nov daily: 3285 Macarthur Ln — reject at ask (flip MAO $68k vs $169.9k ask).
- 29 Nov evening: 2821 S Fleming St — reject, goodPotential; 7752 Wysong Dr and 1953 Bridgton Ct — reject; 8 in 46203 — trial and old BRRRR reject at ask. Flip-only passes at ask: 1527 Lexington Ave and 1412 Lawton Ave. 1606 Ringgold Ave was first written up as a flip-only pass, then failed flip at ask on the 2 Dec re-analysis and the 3 Dec refine (latest verdict used in the pass columns). goodPotential: 1713 Nelson Ave (and Fleming).
- 30 Nov daily: 4452 N Campbell Ave and 3642 Tiffany Dr — both reject (both VineBrook / Trelora).
- 30 Nov urgent set: 1536 N Chester Ave, 5694 N College Ave, and 402 E Southport Rd — first analyses, all fail at ask; 4726 Stratford Ave — re-analysis, still fail at ask, trial pass at 12.3% off, goodPotential. All four went on the site.
- 1 Dec: 1618 Iowa St and 716 Edgemont Ave — both לא עוברות. Five Camby 46113 listings (6210 E Ayrshire Cir, 7414 Trotter Rd, 7648 Firecrest Ln, 9103 Bainbridge Dr, 8439 Trotter Rd) — all לא עוברים; goodPotential on Ayrshire (trial CF $351 / old $235 at ask) and conditional on estimated rent for Trotter, Firecrest, and Bainbridge.
- 2 Dec: 708 Caesar Ct and 372 Foxboro Dr — both לא עוברים, no goodPotential. Re-analyses: 3457 N Hartman Dr and 2116 N Arlington Ave (both first analyzed 28 Nov) still לא עוברות at ask, both goodPotential; 1606 Ringgold Ave full re-analysis — לא עוברת at ask or 15% off. Evening: 1618 Iowa St re-analysis with the three new skills — still לא עוברת at ask.
- 3 Dec: 1606 Ringgold Ave 5/3 and 4/3 conversions and the pocket ARV refine (point $319,800) — still לא עוברת as a flip at ask; BRRRR far below the ask. Counted as one later-day follow-on review.
- 4 Dec: 5976 S Randolph St — trial and BRRRR לא עוברים; flip passes at the ask only on a 1-comp ARV of $272,000 (profit $30,502, $500 cushion; conservative ARV $244,800). Not counted in the flip-at-ask column. 1618 Iowa ZBZ-bid rerun — still לא עוברת at $90k or at $65k on the bid. 1462 Standish and 3618 Ferncliff Ave were dropped, not analyzed.
- 5 Dec: 3477 Birchwood Ave, 3601 N Kenwood Ave, and 252 Hendricks Pl — all לא עוברות, no goodPotential. 131 Pear St SE (Atlanta, off-market) — trial PASS at ask (CF $310) and old BRRRR PASS at ask (CF $250, cash left $51,565); flip לא עוברת (MAO $96,800 vs $104,450). goodPotential true (fragile, 1 comp). Not uploaded.

Pass at ask in the first analyses and later verdicts: trial 1 (Pear), old BRRRR 1 (Pear), flip 2 (Lexington, Lawton). Additional 15%-off trial pass, not in the at-ask columns: Stratford. Fragile flip-at-ask, not in the column: Randolph.

### Motivated seller
The matcher and site badge remain in place (merged 23 Nov). Funnel handoffs that mentioned the flag (29 Nov evening 46241; 30 Nov 46226 passes) said official motivated-seller signals were empty. None of this week's Deal Analysis write-ups were noted as motivated-seller flagged. A DB-wide flagged count was not re-queried in this run.

### Offers submitted
Unknown. No partner told any bot a count for 29 Nov–5 Dec. The prior two weeks are still unknown. Observed activity, not used as the official count: on 2 Dec Jessica Bischoff asked Tal for an update on a $65k offer for 1618 Iowa St (OI-1618-OFFER-0212; no confirmation that a written offer was sent); a $50,000 "Our Offer" field on the site deal is an internal number, not a submitted offer.

### New contacts
14 named people added in the vault this week: Brian Pachciarz (29 Nov), Zac Canull, Bob Williams (BGW Construction), and Gulliver Lache (Grace Renovations) (30 Nov), Elia Santiago, Keon Biven, DeVonte Harris, Jessica Bischoff, Frank Pyle, Josh Martin, and George (Bro Investors LLC) (1 Dec), Chris Shephard (3 Dec), Levi Jacobs (4 Dec), and Matthew Gioia (5 Dec). Steele Kruzel, Paul Scherrer, and other earlier contacts are not counted as new. Separately, Indianapolis Market Research compiled a 20-row new brokers list on 29 Nov; that list is not double-counted in the 14. Outreach on 1 Dec also sent intro emails to 31 and then 28 new-contact addresses from trip lists; those lists are not double-counted in the 14.

### RapidAPI
The 6,000-call quota period is the one that started 27 Nov 17:52 IL (next reset 27 Dec 17:52 IL). Official remaining/used readings: 11 used / 5,989 left on 28 Nov morning (already includes that morning's last-week daily search) and 187 used / 5,813 left on 1 Dec 09:01, then 199 used on 2 Dec 09:04. Official counters for this week through 2 Dec morning therefore sum to 188 (199 − 11). The 1 Dec watch also recorded 134 zillow-search calls on 29 Nov, the main driver, consistent with the evening five-zip search. The 29 Nov 09:00 watch failed (tokens were missing that morning). No official used/left reading after 2 Dec 09:04 was found in the daily notes or routine reports, so searches on 2 Dec after the watch and on 3–5 Dec (including the 46229 pull) are not in the 188. The 6 Dec morning daily search used no RapidAPI (46229 still stalled). No `rapidapi_usage` table count was available this run.

### Weekly usage
The last stated reading before the Saturday 5 Dec 14:29 IL reset was 70.6% of the weekly limit at 08:08 on Thursday 3 Dec, after that morning's daily search (70.4% → 70.6%). That limit is shared with the other apps on the plan. No later official reading was found before the reset; Deal Analysis work and site cloud-agent work continued on 3–5 Dec, so week-end usage is likely higher than 70.6%. After the reset, usage on the morning of 6 Dec was 10.1% of the new week (not used as this row's metric). The week opened at 2.3% on the morning of 29 Nov. Last week's comparable figure was 92% just before the Saturday reset.
