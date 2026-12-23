# Source-coverage map (BBNJ) — as of 2026-12-23

Honest inventory of official sources, what each publishes, formats, languages, terms, and the
gaps. Ingestion order: cleanest / most canonical first.

## Tier 1 — Core instrument (authoritative)
| Source | Publishes | Formats | Languages | Official? | Status here |
|---|---|---|---|---|---|
| UN BBNJ Agreement site (`un.org/bbnjagreement`) | The Agreement text | PDF | 6 UN languages | Yes | **All six languages ingested and `extracted_verified`** as sibling records `un/bbnj-agreement-2023-<lang>`: en and es from the text layer; fr and ru from repaired/decoded fonts (G-2b); zh and ar by OCR with dual-engine reconciliation (G-2c). |
| UN Treaty Collection XXI.10 | Status, signatures, ratifications, declarations, depositary notifications | HTML/PDF | en (+ others) | Yes (depositary) | Monitored and baselined (23 Dec 2026); not ingested into the authoritative layer |
| UNCLOS (1982) | Parent convention | PDF/HTML | 6 UN languages | Yes | **Ingested** complete English text (`un/unclos-1982`, `extracted_verified`); other five UN languages not yet captured |
| 1994 Part XI Agreement | UNCLOS implementing agreement | PDF | 6 UN languages | Yes | **Ingested** English (`un/agreement-partxi-1994`, `extracted_verified`) |
| 1995 Fish Stocks Agreement | UNCLOS implementing agreement | PDF | 6 UN languages | Yes | **Ingested** English (`un/fish-stocks-agreement-1995`, `extracted_verified`) |

## Tier 2 — Implementation instruments (authoritative + emerging)
| Source | Publishes | Status here |
|---|---|---|
| UNGA res. 78/272 | Establishes the Preparatory Commission | **Ingested** (`un/ga-resolution/A-RES-78-272`, `extracted_verified`); also resolutions 77/321, 79/271, 80/107 and decision 78/560 |
| Preparatory Commission documents (1st–3rd sessions) | Working docs, recommendations, reports | **3rd-session report ingested in both versions**: advance-unedited (2026-04-02) and final A/AC.296/2026/9 (2026-05-04, supersedes advance), both `extracted_verified`; other five languages of the final report queued for after COP1 |
| Conference of the Parties (COP1) | Decisions, rules of procedure, subsidiary-body instruments | **Live layer** — COP1 scheduled 11–22 January 2027; monitor and ingest as adopted; no COP decisions exist yet |
| Clearing-House Mechanism | Governing rules + operational reporting | Capture governing *rules* only; keep *data* out of the authoritative layer |

## Tier 3 — National + regional (authoritative)
National implementing legislation and regional (e.g. EU) measures — expected to grow; ingest from
official gazettes/registries as enacted, in the enacting language.

## Reference only (NOT authoritative-layer)
IOC-UNESCO, WRI, High Seas Alliance, IUCN explainers and Q&As — useful for plain-language concept
mapping; attribute; keep in derived/reference only.

## Known limits
- All 16 authoritative records are `authentic_text`, `extracted_verified`; 14 text-layer records
  re-derive byte-exact from their stored PDFs under the pinned CI toolchain, and the two OCR records
  (zh, ar) are verified separately by dual-OCR reconciliation and excluded from that gate.
- The sanctioned fetch tool caps large PDFs (~142k chars) and truncated the initial English capture
  at Article 73. That gap was closed on 2026-07-03 by the complete byte-exact official PDF; all
  core records now derive from byte-exact originals.
- Secondary instruments (GA resolutions/decision, the PrepCom report, UNCLOS and the implementing
  agreements) are currently English-only; other authentic UN languages are follow-ups, except the
  BBNJ Agreement itself, which is held in all six.
- CLOs/144A-style private materials do not arise here; all core sources are public UN documents.

## G-4 live-layer inventory (updated 2026-12-23)

**State of play:** COP1 is scheduled for **11–22 January 2027**, so no COP decisions exist yet.
PrepCom3 (23 Mar–2 Apr 2026) adopted its **Report**, forwarding recommendations + draft decisions to
COP1. Finalized G-4 instruments were captured as **byte-exact PDFs** (`capture/prepcom/EXPECTED-PDFS.md`),
the same standard as the treaty.

### Finalized / adopted (authoritative — all ingested and `extracted_verified`)
| Instrument | Symbol / source | Status |
|---|---|---|
| Report of the Preparatory Commission (3rd session), advance | un.org PDF (advance, unedited, 2 Apr 2026) | **Ingested** `un/prepcom/report-2026-3` version `2026-04-02`; superseded by the final issue |
| Report of the Preparatory Commission (3rd session), final | A/AC.296/2026/9 (4 May 2026; all six UN languages) | **Ingested** `un/prepcom/report-2026-3` version `2026-05-04`; supersedes the advance (other five languages queued for after COP1) |
| Resolution 78/272 (establishes the PrepCom) | A/RES/78/272 (24 Apr 2024) | **Ingested** `un/ga-resolution/A-RES-78-272`; ODS |
| Resolution 77/321 | A/RES/77/321 (1 Aug 2023) | **Ingested** `un/ga-resolution/A-RES-77-321`; ODS |
| Resolution 79/271 | A/RES/79/271 (4 Mar 2025) | **Ingested** `un/ga-resolution/A-RES-79-271`; ODS |
| Resolution 80/107 | A/RES/80/107 (9 Dec 2025) | **Ingested** `un/ga-resolution/A-RES-80-107`; ODS |
| Decision 78/560 | A/78/L.102 (13 Aug 2024) | **Ingested** `un/ga-decision/78-560`; ODS |

### Draft / negotiation aids (NOT authoritative — queued, may become COP1 decisions)
A/AC.296/2026/1–8 (Co-Chairs' "aids to discussion" and *draft* COP decisions: RoP for the COP,
financial rules, subsidiary-body ToRs, cooperation arrangements, voluntary trust fund / special fund,
GEF arrangements, secretariat seat). Host-country secretariat offers (Belgium, Chile, China) and the
Consolidated draft CHM study — reference/operational, not authoritative law. → `queue/candidates.md`.
COP1 pre-session working documents (BBNJ/COP/1/2027/L.1, L.2, 3–7, INF/1, INF/2/Rev.2) are also
recorded there as reference-only/out.

### The live layer (monitor → ingest as adopted)
COP1 decisions (Jan 2027) — rules of procedure, subsidiary-body instruments, financial rules — will be
the first binding COP outputs. They are monitored via `monitoring/sources.json` (11 sources, all
baselined 23 Dec 2026) plus a scheduled watch: monthly outside COP1, daily 10–31 January 2027.
