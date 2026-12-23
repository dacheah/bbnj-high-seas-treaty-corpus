# Candidate queue — borderline scope decisions

Items here await a recorded in/out decision (see design doc 05). Do not ingest before deciding.

| Candidate | Question | Provisional lean |
|---|---|---|
| UN Fish Stocks Agreement (1995) | In scope as directly cross-referenced law of the sea? | **Closed 2026-07-04 — ingested** as `un/fish-stocks-agreement-1995` (JC-2026-07-04-e); see GAPS G-3 |
| ISA Mining Code / UNCLOS Part XI | Belongs here or in the separate seabed-mining corpus? | Out — separate corpus (JC-2026-07-03-c) |
| EU BBNJ implementing measures | National/regional layer once adopted | In (Tier 3) when official text exists |
| CHM operational datasets | Governing law vs operational data | Rules In (authoritative); data Out (reference) |


## G-4 PrepCom/COP layer — queued (decide as instruments are adopted)

| Candidate | Symbol | Decision |
|---|---|---|
| RoP for the COP (Co-Chairs' aid) | A/AC.296/2026/1 | Queue — ingest the COP1-**adopted** version, not the draft |
| Financial rules (aid) | A/AC.296/2026/2 | Queue — ingest adopted version |
| Subsidiary-body ToRs / RoP (aid) | A/AC.296/2026/3 | Queue — ingest adopted version |
| Cooperation arrangements (draft COP decision) | A/AC.296/2026/4 | Queue — ingest adopted decision |
| Voluntary trust fund (aid) | A/AC.296/2026/5 | Queue — ingest adopted version |
| Special fund (draft COP decision) | A/AC.296/2026/6 | Queue — ingest adopted decision |
| GEF arrangements (aid) | A/AC.296/2026/7 | Queue — ingest adopted version |
| Secretariat seat (Secretariat note) | A/AC.296/2026/8 | Reference; the seat decision is the citable output |
| Host-country secretariat offers (Belgium, Chile, China) | — | Reference-only (submissions, not law) |
| COP1 pre-session working documents and draft proposals (provisional agenda, organisation of work, annotated agenda, CHM/GEF/secretariat/programme notes, submitted draft decisions) | BBNJ/COP/1/2027/L.1; L.2; 3–7; INF/1; INF/2/Rev.2; plus submitted draft proposals | Reference-only — pre-session working material, not adopted law. Baseline captured 2026-12-23; ingest only adopted outputs under their final symbols after COP1 (11–22 January 2027). |
| Consolidated draft CHM study | — | Reference/operational (governing *rules* only when adopted) |
| **PrepCom Report — final, official symbol** | **A/AC.296/2026/9** | **Ingested 2026-08-02** as `un/prepcom/report-2026-3` version `2026-05-04` (supersedes `2026-04-02`); see GAPS G-4 |
| PrepCom Report — other five UN languages (ar/zh/fr/ru/es) | A/AC.296/2026/9 | **Queued for after COP1 (decision 2026-12-23; deferred since 2026-08-01):** activate once COP1 ends (22 January 2027) and adopted COP1 outputs have been triaged. Capture the final report in ar/zh/fr/ru/es as five sibling language records; every secondary instrument is English-only today. |
| Art. 12(2) pre-collection notifications (MGR) | Notification 2026-002, 2026-003, 2026-004 / BBNJ-MGR-TEMP-2026-001 to -005 | Out (reference) — information-sharing, not law, per the CHM/notifications rule. Surface now monitored (added to `monitoring/sources.json` 2026-08-01). Second pair recorded 2026-10-14 after both notification surfaces moved on 13 October 2026: **Notification 2026-003** (BBNJ/MGR/NTF/PRE/2026/2, listed 13 Oct 2026, no action required, full text `20261013BBNJNotification2026003.pdf`) and **BBNJ-MGR-TEMP-2026-002** (note verbale dated 13 October 2026 from the Permanent Mission of the United Kingdom of Great Britain and Northern Ireland, with attachment). Same decision, same reason: a State's pre-collection notice is evidence of activity, not law, so it is recorded here and not ingested. It moves the notifications layer, not the authoritative layer. 2026-12-23 sweep recorded the 15 December 2026 additions: **Notification 2026-004** (BBNJ/MGR/NTF/PRE/2026/3, listed 15 Dec 2026, no action required) and **BBNJ-MGR-TEMP-2026-003, BBNJ-MGR-TEMP-2026-004 and BBNJ-MGR-TEMP-2026-005** (Permanent Mission of Australia to the United Nations, 15 December 2026). Same in/out decision: recorded, not ingested. |
