---
type: agent-log
agent: "Skill Hunter"
agent_id: 049c9c21-f57d-4a55-b304-1c944ab7494f
created: 2026-11-29
updated: 2026-12-10
tags: [agent]
---
# Skill Hunter — work log

Append-only. Each session-close adds a dated "###" entry (learned / decisions / tasks).

## What it does
- Standalone agent (owner decision 2026-11-29 21:20) that finds, drafts and reviews skills (one recipe per recurring task) for every agent, and proposes them to Eran for approval. Took over the role and drafts from [[Content Insights]].
- Id: `049c9c21-f57d-4a55-b304-1c944ab7494f`. Drafts folder: `/home/box/shared/skills-proposed/`. Drive: creates its own subfolder under the shared root ([[Drive Library]]).

## Key rules
- [decision 21:29] Whenever a new agent is created, Grok Bot notifies Skill Hunter at once; it starts searching skills for that agent and proposes them to Eran.
- 21:21: loads the official skill-authoring guide before building or reviewing any skill.
- Drafts only; nothing is installed without Eran's approval.
- [decision 21:31] No weekly automated skill-usage audit (a one-time message to each agent was sent instead).

## Status
### 2026-11-29 (evening sync 23:17; from Grok Bot chat, teammate transcript not readable)
- 13:21 first recommendations (still under Content Insights): `/home/box/shared/content-insights/skill-recommendations-2026-11-29.md` ([[Skill recommendations 2026-11-29]]).
- 21:27 Eran approved all recommendations incl. deleting 4 superseded drafts [verified: gone from skills-proposed]. Installed ~21:31: market-zip-screening, local-rehab-cost-research, zip-intel-research, eve-campaign-reply-processing; 21:38 Accountant's 3 skills. Library now 11 skills [reported].
- Mapping: weekly-offers-and-pipeline-metrics → [[Grok Bot]]; offer-and-mao-calculation → [[Deal Analysis]]; purchase-contract-protections-review → [[Contract Desk]]; zip-intel-research → [[Zip Intel]]; market-zip-screening + local-rehab-cost-research → [[Indianapolis Market Research]] and [[Atlanta Market Research]]; eve-campaign-reply-processing → [[Eve Offer Replies]]; 3 bookkeeping/tax skills → [[Accountant]].
- Parked for a future dedicated bot (still drafts): contractor-vetting-and-rehab-scope, off-market-lead-generation, seller-and-wholesaler-call-scripts; property-manager-vetting-and-oversight is in the library with no current owner.

- 2026-12-02 22:08: proposed 3 skills for Deal Analysis (sqft reconciliation, appraiser-style ARV reconciliation, kill test and sensitivity). Eran approved them 22:10. Drafts are in /home/box/shared/skills-proposed/, and they are installed.

## 2026-12-10 (from sync 22:53)
- [decision] Eran 16:32: every calculation-method question is routed to Skill Hunter (it holds Eran's instructions), not to Eran. 16:48: review the Indy half-bath values ($3K/$4.5K). 18:44: new appraiser skills install directly without Eran's approval; 5 installed ~18:46 (backups `/home/box/shared/skills-backup/2026-12-10/`).
