---
type: agent-log
agent: "Deal Analysis"
created: 2026-11-09
updated: 2026-12-11
tags: [agent]
---
# Deal Analysis — work log

Append-only. Each session-close adds a dated "###" entry (learned / decisions / tasks).

### 2026-11-17 — one-time vault backfill (Nov 1–17)
Durable facts from this period were written into the shared vault (daily notes, deals, markets, contacts, projects, profile). Sources: teammate transcripts where readable, shared memory, and files under `/home/box/shared` and `/workspace/indy-trip`. Grok Bot's main-chat transcript was not directly searchable from the backfill run; the parent-conversation summary was used instead.


Key durable output from this period lives in `Deals/` and `/home/box/shared/deal-outcomes/analyses/`. Rules: `/home/box/shared/agent-rules/deal-analysis.md`.

### 2026-11-17 evening — Deal Analysis (from sync 23:13)
- Counted ~210 deals since Nov 9. Deep micro-location check on [[1733 Olive St]] → REJECT on site. Added the micro-location rule. Indy-only searches through Nov 24, reminder Nov 24 10:00. Received trial criteria and the MAO rule.

### 2026-11-19 — Deal Analysis (from sync 13:15)
- [[2026-11-19 Indy ARV diagnostic (4 listings)]] and [[2026-11-19 Atlanta held deals (4)]]: all REJECT.
- New rule (owner, 11:33 in its own chat), commit 5a38484 in `agent-rules/comp-adjustments.md`: Indy above-grade GLA only; finished basement as a separate line at 50% × above-grade $/sf; unfinished basement $0; every analysis states the basis of each sqft figure.
- From Nov 19 the site prescreen passes flagged outlier comps (with % deviation and `upside_arv`), so weigh them in context.

### 2026-11-20 — Deal Analysis (from sync 13:20)
- [[4244 Canby Ln]] (New Western, Atlanta 30035): REJECT, trial MAO $105.4k vs $145k MLS / $108.4k vs $139k wholesale; payload not posted.
- [[1019 N Broadway St]] (daily funnel 46140): REJECT, trial MAO $70.8k vs $149.9k; posted as deal 35161f1b. Proposed screen lesson: "ready for full renovation" text forces the heavy rehab tier.
- Found that `GET deal-analysis-ingest` marks unpulled items 'sent'; two Avon items (Nov 19, 46123) are sent-but-unanalysed pending the owner's answer.

### 2026-11-20 evening — Deal Analysis (from sync 23:25)
- [[714 Cather Ct]] (wholesaler Adam via Deal Inbox, Atlanta 30088): REJECT, trial MAO $86.1k vs $143k ask; payload posted on owner instruction (deal b74f7b63).

### 2026-11-23 — Deal Analysis (from sync 13:20)
- [[2026-11-23 Indy extra search near-misses (5)]]: all REJECT at ask; top 2426 E 57th St 4/10 (trial MAO $137.9k). Not posted; files in deal-outcomes/analyses/2026-11-23/.

### 2026-11-23 evening (from sync 23:20; its transcript not readable this run — from Grok Bot chat + files)
- Blind analyses for the 5-property check and Indy 20-property audit. Rule (owner 20:50): properties passing at ask or ≤15% off are always uploaded, including audit/test runs; written to its rules file (reported 20:56).
- Posted 1318 Bacon St (passed), 3667 Cedar Pine Pl, 10160 Park Stream Dr (deal ids d8566553…, 78c86ae2…, 8ab78e22…).
- v3 engine research re-run ~21:44–23:10 contradicts Bacon/Park Stream (OI-V3-RECHECK).

### 2026-11-24 (sync 13:20; from vault commits + /home/box/shared files)
- 08:23 [[303 N Franklin Rd]] (Indy, InvestWithBen, ask $84.9k): REJECT, flip MAO $69.3k = 18.4% off; single comp; not posted (>15% off).
- Analyzed the 5 Atlanta deals from the Deal Inbox 08:00 scan: all REJECT/INCOMPLETE, not posted (Indy-only trial; Atlanta needs owner OK) — [[2026-11-24 Atlanta Deal Inbox batch (5)]].
- New owner requirements for this bot (24 Nov call, [[Eran Decisions by Topic]]): wide discretion with recorded reasons (S4); super-comp rules (S5/S13/S28); missing data → estimate + 'needs verification' (S16); bot judges plausibility itself (S17); know every site data parameter and record them realistically (S22); raise low confidence by pulling more comps (S24); override limit 70% vs engine number (S25); photo-less comps inferred from description/price (D3); school ratings from API or 3 nearby schools (D4); add each analysis's renovated sold comps to the region's calibration list (D2). Build pending ([[Open Items]] OI-ARV-BUILD).

### 2026-11-25 (sync 13:20; from /home/box/shared files)
- New rule (owner voice ~10:56, agent-rules 703c705): CF > $100/mo in any scenario at ask or ≤15% off → flag "good potential" and report to Eran immediately, separate from pass/fail; $250/mo = full BRRRR pass.
- ~08:15 [[1827 N Rochester Ave]] REJECT (trial MAO 27.6% off); Eran passed 10:02.
- 09:02 [[2026-11-25 Indy funnel 46205 (5)]]: 5 FAIL, all POSTed rejected. [[3910 Hillside Ave]] CF +$126 self at ask (pre-rule) → OI-GOODPOT-HILLSIDE.
- 11:23–11:26 [[3667 Cedar Pine Pl]] re-run REJECT (17.7% off), re-POSTed rejected; good-potential check = true ($148/mo at 15% off).

### 2026-11-26 (sync 13:20; from /home/box/shared files)
- ~09:33 Atlanta (owner OK'd 26 Nov via Deal Inbox): [[2170 Lilac Ln]] REJECT (goodPotential mechanical TRUE, ~$133k stays in), [[7080 Stone St]] REJECTED (no official ARV, flip only). Both POSTed rejected.
- Funnel 46201+46203: [[2026-11-26 Indy funnel 46201+46203 (4)]] — 4 FAIL, all POSTed rejected; goodPotential YES on [[2856 S State Ave]] (+$497/mo) and [[321 S Hamilton Ave]] (+$199/mo).
- Note: in these subagent runs the good-potential report went to the parent instead of a priority message to Grok Bot (no-contact instruction) — whether Eran was told is tracked in OI-GOODPOT-2611.
- Local prc.py partial-story fix applied in the run's raw/ only, not committed to the shared engine.

### 2026-11-27 (sync 13:15; from /home/box/shared files)
- Funnel 46208+46218: [[2026-11-27 Indy funnel 46208+46218 (4)]] — [[3350 N Gladstone Ave]] PASS (auto-posted), 3 FAIL POSTed rejected; goodPotential YES on Gladstone, [[1043 W 36th St]], [[1315 W 34th St]] (delivery to Eran tracked in OI-GOODPOT-2711).
- prc.py partial-story fix again local only; Plans A/B/C have no written definition (analyst used an assumption); box rollback mid-run handled, no duplicate posts.

### 2026-11-28 (sync 13:30; from /home/box/shared files)
- IWB weekly funnel: [[2026-11-28 Indy IWB weekly (4)]] — [[4726 Stratford Ave]] FAIL at ask / trial PASS at 15% off (posted 10:29, passed, 7e323777; owner decisions on rehab tier, ARV>2× block, GLA), [[3457 N Hartman Dr]] FAIL, [[2116 N Arlington Ave]] FAIL, [[332 N Fleming St]] INCOMPLETE (0 comps). goodPotential TRUE on Stratford, Hartman, Arlington (OI-GOODPOT-2811).
- Applied the owner's 27 Nov comp complaints: hard zip boundaries as geometry, wider-GLA tier off (local patch only), fallback only on zero strict survivors, road-class check for subject and comps. Calibration rows added (not committed). Tax district 701 IPS vs MSD Warren conflict raised (OI-IWB-2811).
- 13:24 follow-up [reported, Grok Bot chat]: Deal Analysis told the chain the Stratford 15%-off PASS is uncertain (fails at 1,152 sqft; ARV >2× ask guard; sqft 792 / 1,152 / 1,512). After Grok Bot created the deal on the site (~10:24–10:29), Deal Analysis posted the analysis with caveats visible.

### 2026-11-29 evening (sync 23:17; from Grok Bot chat + /home/box/shared/deal-outcomes)
- Skill: **offer-and-mao-calculation** (library, assigned by [[Skill Hunter]] recs approved 21:27); 21:31 one-time skills message confirmed.
- Broad Indy search analyses: 46241 → [[2821 S Fleming St]] FAIL + goodPotential (19:36); 1035 Westbrook and 2947 S Taft dropped. 46219 → 7752 Wysong Dr, 1953 Bridgton Ct FAIL (21:04). 46203 → 8 FAIL; goodPotential [[1713 Nelson Ave]]; flip-only passes [[1606 Ringgold Ave]], [[1527 Lexington Ave]], [[1412 Lawton Ave]] uploaded 22:01 (HTTP 200, owner-approved 21:53). No ARV (0 comps): 1626 E Palmer, 1641 Iowa. Files: `/home/box/shared/deal-outcomes/analyses/2026-11-29/evening-*`.

### 2026-11-30 (midday sync 13:25; from /home/box/shared/deal-outcomes)
- Daily handoff 46226 (09:22): [[4452 N Campbell Ave]] and [[3642 Tiffany Dr]] both REJECTED, both with a weak goodPotential flag (OI-GOODPOT-3011). Verdict basis: old BRRRR method; the trial-extension status conflicts and is noted in OI-CRITERIA. Tiffany GLA corrected 1,776 → 888 sf from the PRC. Nothing posted (uploads paused). `analyses/2026-11-30/BATCH-SUMMARY.md`.
- PR #403 (merged 09:39) adds deal status `analyzed`, which the bot writes on insert/update once its migration and function deploy are run (OI-PR403-3011).

### 2026-11-30 evening (sync 23:20; from /home/box/shared/deal-outcomes)
- Owner-requested Indy analyses, all uploaded to the site with owner approval (19:41 / 22:04) and shown on "Urgent Indy Deals": [[4726 Stratford Ave]] (update; FAIL at ask, trial PASS at 12.3% off, goodPotential), [[5694 N College Ave]] (FAIL, new site row), [[1536 N Chester Ave]] (FAIL; goodPotential on CF only, $75.7k left in), [[402 E Southport Rd]] (FAIL, single comp). Ingest validation lessons: rehabPackage must be paint_only|refresh_25|kitchen_30; outcome passed|rejected|incomplete; omit null fields (arvOverAsk.flag, sameSchools, superComp.address, monthsOfSupply). Queue: `site-upload-queue-2026-11-30.md`.
- Trial-criteria status still unconfirmed in write-ups ("rules file says through Dec 8, Grok Bot says not extended") → OI-CRITERIA.

### 2026-12-01 midday (sync 13:15; from /home/box/shared/deal-outcomes)
- Deal Inbox handoff: [[1618 Iowa St]] לא עוברת (flip MAO $47.8k vs ask $90k); [[716 Edgemont Ave]] לא עוברת (flip MAO $25.2k vs $125k). Not posted.
- Daily funnel: [[2026-12-01 Indy funnel 46113 (5)]] — all 5 לא עוברים; 4 goodPotential flags (Ayrshire firm, 3 conditional) → OI-GOODPOT-0112. No upload queue (nothing qualifies; funnel uploads still need owner OK).
- Eve campaign screen (19): [[2026-12-01 Eve campaign broker replies screen (19)]] — none passes; Burton needs a full analysis.


### 2026-12-01 evening (sync 23:25; from /home/box/shared and agent-rules git)
- Rules file: 42e6531 (18:53) adds the scenario rule and the full-analysis-for-site rule (with the 18:52 ask-first correction). c285f20 (19:56) adds the comp ranking (recency, then similarity, distance as tiebreaker).
- [[1618 Iowa St]]: 6 more passes, 19:00–22:05 (scenarios, basement, $15k MAO, top-5 comps, ADU, scenario-A scope). All לא עוברת. Site updated 19:01 with the full second pass.
- Comps refreshes 16:04–16:08 for [[5694 N College Ave]], [[1536 N Chester Ave]] and [[4726 Stratford Ave]]. No verdict changed.

### 2026-12-02 (sync 13:15; from /home/box/shared and vault commits)
- [[3457 N Hartman Dr]]: full analysis, לא עוברת. Posted 08:11 (regular list) and re-posted 08:20 to Urgent Indy (one-time owner OK at 08:19). goodPotential yes.
- [[2116 N Arlington Ave]]: לא עוברת, not posted (abeac9e). [[1606 Ringgold Ave]]: full re-analysis at Eran's request, לא עוברת, site 8fe01409 updated (4baa1f5, a local commit pushed by this sync).
- Daily funnel: [[2026-12-02 Avon funnel 46123 (2)]], both לא עוברים. Calibration added 3742 Payton Ave (pending_owner).

### 2026-12-02 evening (sync 23:16; from Grok Bot chat and agent-rules git)
- Required skills on every analysis, in this order (agent-rules 565aa21, owner-approved 22:10): deal-kill-test-and-sensitivity, subject-and-comp-sqft-reconciliation, arv-sales-comparison-reconciliation, then the kill test again. Not approved: the prc.py fix, a hard 15%-spread cap, and a bath-adjustment change.
- Rent comps labeled ASKING or LEASED, leased favored (071ba39).
- 1618 Iowa re-analysis posted 22:47; JV-fee ($8,000) recompute for 1618 only.

### 2026-12-03 (sync 13:22; from /home/box/shared)
- [[1606 Ringgold Ave]] 5/3 (~12:30) and 4/3 (~13:00) conversion scenarios at Eran's request: all לא עוברים; flip MAO falls with each conversion (no ARV gain), BRRRR gain rests on asking rent only. Research only, site unchanged, engine unchanged.
- JV fee on the site: PRs #410 (482050cd) and #411 (457e8b60) merged 2 Dec 23:25/23:39 Israel.

- 2026-12-03 rule (Eran 13:37, voice): ARV precision — tune ARV to the specific pocket/streets, weigh many parameters, give one precise point number; a wide range is not an answer. First applied: 1606 Ringgold ARV refine $319,800 (13:53).

### 2026-12-04 (sync 13:25; from /home/box/shared)
- 04:13 [[1618 Iowa St]] ZBZ-bid recompute (Eran approved 04:10): לא עוברת at $90k/$65k; official MAO $55,100; site 5c2e06f6 updated. 04:16 bid review ($75,480 fair for written scope; all-in $80–120k).
- 08:54 daily-search queue (46227): [[5976 S Randolph St]] single-comp flip-only marginal pass, held for owner decision; 1462 Standish (sold) and 3618 Ferncliff (already analyzed) dropped.

### 2026-12-05 — brain sync 23:15 (from shared outputs / vault / GitHub)
- Analyzed 3 Hoosier Indy deals (3477 Birchwood, 3601 N Kenwood, 252 Hendricks): all לא עוברות, no payload.
- ~22:48 analyzed [[131 Pear St SE]] (Atlanta) on Eran's request: flip fails, trial/BRRRR pass thin, goodPotential fragile; not uploaded, owner decision (OI-PEAR-0512).
- Source: `/home/box/shared/deal-outcomes/site-upload-queue-2026-12-05.md` (transcript not readable this run).

### 2026-12-06 — rules from Eran (voice via Grok Bot, logged by the 23:00 sync)
- Privy: never connect to or use Privy; when an analysis needs Privy data, ask Eran and use the screenshot he sends (17:57–17:58).
- DealScore: not used in analyses (17:46).
- 1318 Bacon St stays on the site (17:57).
- Funnel quick screen (site, not this agent) now queues every pass and a narrow low-comps exception (PR #399), so more rows may reach Deal Analysis.

### 2026-12-07 — daily brain sync 23:00 (from shared outputs and agent-rules git)
- Work: 13 analyses (4 daily-search queue items, 1412 Lawton re-analysis + upload 16:41, 7 Eran addresses held, 4606 N Hartman at $78,115, 4619 N Richardt upload 18:32 → Almost pass); BRRRR funnel diagnosis; missed-BRRRR audit; ARV-confidence study. See [[2026-12-07 Indy daily search + Eran batch (13)]].
- Rules added (agent-rules/deal-analysis.md): Urgent Indy removed, no manualRequest (67e5772); Hot Deals passes only / Almost pass / Doesn't pass, hold 7 addresses (8f383fe); preferred $20K cash-left target, $60K ceiling (715885d); ARV-confidence manual rules and A–D rubric, no engine change (c850773); interim DOM negotiation scenario up to 30% off, scale not approved.
- Status: uploads still paused except per-deal owner approval. Open: OI-HARTMAN-0712, OI-RICHARDT-0712, OI-CAPITOL-0712, OI-DOM-SCALE-0712, OI-SCREEN-TAX-GATE-0712.

### 2026-12-08 — brain sync 23:00 (from shared outputs)
- [[9206 Blue Pine Dr]] full analysis (IWB handoff): doesn't pass. Dec 8 funnel 46239/46143: 10 items, 0 pass; [[585 Northgate Dr]] full (flip-only at company-rule ARV, payload not posted). Applied the Dec 7 manual-ARV rules (grade A–D) and $20K-target lines. Engine unchanged; uploads still paused except per-deal approval. Open: OI-BLUEPINE-0812, OI-NORTHGATE-0812, OI-ZIP-46143-0812 (plus 0712 items).

### 2026-12-09 — daily brain sync 22:50 (from shared outputs and agent-rules git)
- New rule (Eran 15:57, 7c8d222): ZBZ bid 12/2026 = primary Indy rehab reference; Levi's 1618 Iowa ballpark = cross-check (scope/totals only). Big 5+1 and 10% cosmetic contingency unchanged; engine unchanged.
- Work: [[1661 N Pasadena St]] (doesn't pass, flip MAO $83,000); [[2402 E 16th St]] v1/v2/v3 + north-side recheck + Eran's 14:35 and 15:52 questions (doesn't pass); agents-12 batch from Zac + Nolan lists (1613 Draper PASS flip; 1217 W 31st and 4026 W 141st almost pass; goodPotential 1217 W 31st, 1637 Medford, 3642 Tiffany). Nothing posted; Privy not used.
- Pending: 3899 E Bretton Woods Dr (Atlanta) max offer (OI-BRETTON-0912); asks Zip Intel for a 46074 note.

### 2026-12-10 (from sync 22:53)
- Nolan-30 (15 full runs uploaded), prior-analysis audit → price-only rule (575f9cd), Draper restore, 1217 full cosmetic, era rule commits 563a1e9/542e983/9d94bfd/9bb72c9, appraiser rule table e1a29f7, bath de4e303, Skill Hunter routing f6ba108; era recheck of 18 site deals; Almost-pass refresh; wider-era redos; 3899 Bretton Woods rev; 1152 Churchman era rebuild; 807 Acorn Woods, 646 E 51st, 6831 Caroline (all don't pass). Key rule now: comps within ±10 yrs; widened comps (age table) supporting only, never in the median, cap C/D. Engine: arv.py spread cap removed (22d1c3c).

### 2026-12-11 (from sync 23:00)
- Full analyses (research only, nothing posted): [[12163 Stacie Cir]] PASS flip only (thin), [[3319 Clearview Dr]] DOESN'T PASS (grade D, cross-township question), [[2151 S Pennsylvania St]] DOESN'T PASS. Pending: [[4378 Aldergate Dr]] (handoff 2026-12-11), [[530 Club Valley Dr]]. Status: uploads per-deal owner approval only; open OI-STACIE-1112, OI-ALDERGATE-1112, OI-CLEARVIEW-COMPS-1112, OI-WIDERERA-RECHECK-1012, OI-CLUBVALLEY-1012.

### 2026-12-11 (follow-up 2)
- [[12163 Stacie Cir]] result detail: goodPotential only on homestead tax (rental 2% tax → BRRRR MAO $92,000); walkthrough checklist; zip-intel 46236 missing. [[6831 Caroline Ave]] detail (septic, spread flag 27%). Draper site vs 9 Dec engine comparison prepared for Eran.
