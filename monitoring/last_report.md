# Source monitor report — 2026-12-01T06:10:15Z

_monitor v3.11 · schema mode off (whole-page fallback)_

2 changed · 0 suspect · 0 schema-suspect · 0 manual-review · 0 error · 7 total

## 🔶 CHANGED (2)
- **UN Treaty Collection — XXI.10 status**
    - was `sha256:21d7490f0d92cfe3b51cd8c4717468e9b7660ab89ca3afc2aadd8472ba8307ad`
    - now `sha256:b36d5ca355db3aacec875053e59c390f4737f55fa58c8a7f510c5413425e3582`
- **UN BBNJ — Preparatory Commission (third session docs)**
    - was `sha256:c0898179b776c91589be90537ae8b4d964d752e3c0093bb8c329f6a3dc38e5de`
    - now `sha256:d91f79060c0774ba8be1fa5e153aa1facf494b94e292d8dd6666bdb239f9ba56`
    - diff: `monitoring/snapshots/pages/un-bbnj-preparatory-commission-third-session-docs.change-20261201-061015.md`

## ✅ unchanged (5)
- **UN BBNJ — Text of the Agreement**
- **UN BBNJ — GA resolutions and decisions**
- **UN BBNJ — Preparatory Commission (first session docs)**
- **UN BBNJ — Notifications**
- **UN BBNJ — Notifications under article 12 (MGR)**

_Automation only watches and queues. A flag may be a genuinely new or amended instrument OR a cosmetic page update — the maintainer triages. **MANUAL** sources are JavaScript apps a stdlib fetch cannot see. **SUSPECT** means too little text to trust. **SCHEMA SUSPECT** means selectors probably broke. Nothing is ingested automatically._

_Each page source's comparable text is retained at `monitoring/snapshots/pages/`, and a CHANGED source leaves a bounded word-level diff note beside it as `…/<slug>.change-<YYYYMMDD-HHMMSS>.md` — one per movement. A flag can therefore be triaged after the fact, from a clone, long after the page itself has moved on._
