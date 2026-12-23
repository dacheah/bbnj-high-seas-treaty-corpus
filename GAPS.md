# Gap register (BBNJ) — recorded, not hidden

# Fidelity status (updated 2026-12-23)

`text_fidelity` across the 16 authoritative records (15 instruments):
- **extracted_verified (16 records across 15 instruments):** UNCLOS (1982); the PrepCom Report (3rd
  session — BOTH the advance and the final A/AC.296/2026/9 issues); BBNJ Agreement
  (English, Spanish, **French**, **Russian**, **Chinese**, **Arabic**); GA resolutions 77/321, 78/272, 79/271, 80/107; decision
  78/560; the 1994 Part XI Agreement; the 1995 Fish Stocks Agreement.
  Method (text-layer records with a clean digital text layer): two independent extractors (pdftotext
  -raw + PyMuPDF) agree word-for-word, the stored text adds no words and drops only bibliographic
  noise, and a rendered-page spot-check confirms a clean text layer. **French & Russian** use a
  non-Unicode display/decoded font, so no independent second extractor exists; they were verified on
  **2026-07-11** by a full-text substitution-residue scan (zero residue) + completeness check +
  page-image visual confirmation, and for French an independent rapidocr reconciliation over a 10-page
  sample also matched. See G-2b.
- **extracted_unverified (0).**
- **Reproducibility (updated 2026-12-23):** `scripts/extract.py` re-derives every text-layer record
  from its stored `original.pdf` by committed code (`scripts/pipelines.py`) and checks the SHA-256 —
  **14/14 text-layer records reproduce byte-exact** under the pinned CI toolchain (Poppler 24.02.0,
  PyMuPDF 1.28.2), now a CI gate. The 2 OCR records (zh, ar) use a separate render+OCR pipeline and
  are excluded from the byte-exact text-layer gate.
- **Chinese — now `extracted_verified` (2026-07-11):** verbatim-verified by dual-OCR reconciliation
  against an independent Tesseract chi_sim second pass (97.9% two-engine character agreement); the primary
  OCR had garbled Article 1's definitions and dropped a preamble recital, both reconstructed from the page
  images, and every residual disagreement was adjudicated. See G-2c.
- **Arabic — now `extracted_verified` (2026-07-11):** verbatim-verified by dual-engine reconciliation
  against an independent **Google Cloud Vision** OCR (98.7% two-engine character agreement). The prior
  EasyOCR text had ~1900 errors — chiefly systematic Arabic-comma drops/mis-reads plus scattered letter
  errors (and the dropped Art. 4 numeral) — so the text was re-derived from the higher-fidelity Vision
  reading, corroborated by EasyOCR and spot-verified against the page images. See G-2c.
- **ocr_unverified (0).** All 16 authoritative records (15 distinct instruments) are `extracted_verified`.

Provenance principle: gaps are first-class facts. Each is tracked here until closed.

## G-1 — Agreement English text complete *(CLOSED 2026-07-03)*
- **Was:** the automated fetch truncated the English text at Article 73 (Arts 74–76 + Annexes I–II missing).
- **Closed by:** the maintainer supplied the byte-exact official English PDF; the **complete** authentic
  text (Preamble + Parts I–XII + Articles 1–76 + Annex I + Annex II) was re-derived from it, the original
  artifact upgraded to `original.pdf`, and the change recorded as dated `corrections[]` + a `verification{}`
  record (completeness verified: 76/76 articles, no gaps/dupes; both annexes present).
- **Residual:** none — see G-1b (now closed).

## G-1b — Full verbatim audit of the English text *(CLOSED 2026-07-03)*
- **Done:** audited the stored text against the byte-exact official PDF. Found the default PDF
  extraction had scrambled the reading order of hanging-indent enumerated lists (and had merged two
  Part II items, dropping a `(b)` enumerator and `sharing;`). Re-derived the text from a
  content-stream-order extraction (`pdftotext -raw`) that reads these correctly, cross-checked
  reading order against rendered PDF page images, and confirmed Articles 1–76 + both annexes are
  complete with no gaps/dupes. Also repaired all line-break hyphenation merges. Recorded as dated
  `corrections[]` + a `verification{}` record; **`text_fidelity` upgraded to `extracted_verified`.**

## G-2 — Five authentic-language texts *(CLOSED 2026-07-11)*
The Agreement is authentic in six UN languages (Art. 76). Each language is a sibling record
under `un/bbnj-agreement-2023-<lang>`, `version_id: 2023-06-19`, cross-linked to the English.
- **Spanish** (`-es`): clean native extraction (pdftotext -raw); complete; spot-verified against
  the official PDF pages → `extracted_verified`.
- **French** (`-fr`): body extracted faithfully; the PDF's display font for the title/headings uses
  non-Unicode glyph substitutions (e.g. B→%, G→*, è→q), repaired against the official French
  headings; full verbatim audit closed G-2b → `extracted_verified`.
- **Russian** (`-ru`): the embedded font maps Cyrillic/punctuation to non-Unicode code points;
  recovered via a deterministic decode (Cyrillic offset +0x1D6 + digit/punctuation/guillemet map)
  and repaired at the pipeline source; full verbatim audit closed G-2b → `extracted_verified`.
- **Chinese** (`-zh`) & **Arabic** (`-ar`): byte-exact PDFs captured; initial OCR was
  `ocr_unverified`; dual-OCR reconciliation and page-image adjudication closed G-2c →
  `extracted_verified` for both. All six authentic languages are now held and verified.

## G-2b — Full verbatim audit of the French & Russian texts *(CLOSED 2026-07-11)*
- **French — CLOSED.** Full-text scan for display-font substitution residue is clean (zero stray glyphs
  across ~164k chars; a clean all-French non-ASCII inventory), structure complete (Article premier +
  Arts 2–76 = 76, 12 Parties, 2 Annexes), and an independent rapidocr reconciliation over a 10-page
  stratified sample matched the stored text — every residual diff an OCR word-join or o-e ligature,
  including positive confirmation of the display-font "PARTIE II" heading. **`text_fidelity` →
  `extracted_verified`** (`verification{}` recorded).
- **Russian — CLOSED.** Verification surfaced two residual italic-font runs the +0x1D6 decode could not
  reach — the defined term «Сбор in situ» (had decoded to `LQ VLWX`, ×3) and the identifier "BBNJ" in
  curly quotes (quote glyphs had decoded to `³ ´`, ×7) — plus 75 leaked page-number footers (the
  form-feed byte had been mapped to `(` instead of a line break). All were **repaired at the reproducible
  pipeline source** (`scripts/pipelines.py`, `_RU_FIXES` + form-feed fix); the text was re-derived and
  re-hashed and `extract.py` remains byte-exact (14/14 text-layer records today). Confirmed against page images (title,
  Art. 13 defined term, Arts 75–76 authenticity clause). **`text_fidelity` → `extracted_verified`**
  (dated `corrections[]` + `verification{}` recorded).

## G-2c — Chinese & Arabic clean-text extraction *(CLOSED 2026-07-11)*
- **Initial OCR (2026-07-03/04).** The byte-exact PDFs were OCR'd because their embedded fonts yield
  no usable Unicode text. **Chinese:** rapidocr / PP-OCR on 200-dpi page renders, assembled and
  normalised (`capture/clean_zh.py`); complete coverage: 序言 + 第一–十二部分 + 第一–七十六条 +
  附件一/二. **Arabic:** EasyOCR `['ar']` on 300-dpi PyMuPDF renders (`capture/render_ocr_ar.py`,
  `clean_ar.py`); complete: title + الديباجة + المادة ١–٧٦ + المرفق الأول/الثاني. Both were initially
  `ocr_unverified`; the byte-exact PDF remains authoritative.
- **Completeness re-verified 2026-07-11 (both).** Programmatic enumeration confirms full structure
  (zh: 序言 + 第一–十二部分 + 第一–七十六条 + 附件一/二; ar: الديباجة + 76 article headings + المرفق الأول/الثاني +
  authenticity clause), with page-image spot-checks (zh: title + a dense body page, 9/9 phrases verbatim;
  ar: title + a body page). This check preceded the dual-OCR upgrade below; both records are now
  `extracted_verified`.
- **Dual-OCR verbatim pass 2026-07-11 (second independent engine = Tesseract 5.5, tessdata_best).**
  A second OCR of both PDFs (`capture/ocr_second_tesseract.py`) was reconciled against the primary
  (`capture/reconcile_ocr.py`). **Chinese:** 97.9% character agreement; the reconciliation exposed real
  primary corruption — Article 1 definitions (1),(5),(7),(12),(14) garbled and one preamble recital
  dropped — which were reconstructed from `capture/pages_zh/` page images, the residual single-char
  disagreements adjudicated (all Tesseract misreads), and the record upgraded to `extracted_verified`.
  **Arabic:** Tesseract ara was too weak (~78% word agreement), so a second pass with **Google Cloud Vision** was run instead. Vision vs EasyOCR agree on **98.7% of characters**, and at the disagreements Vision matches the official page images while EasyOCR does not (EasyOCR had systematically dropped the Arabic comma plus scattered letter errors). The Arabic text was re-derived from the Vision reading (structure preserved), corroborated by EasyOCR and spot-verified against the pages, and upgraded to `extracted_verified`. **All 16 records (15 instruments) are now verified.**


## G-3 — UNCLOS (parent convention) *(CLOSED — UNCLOS and both implementing agreements ingested 2026-07-04)*
- **Ingested:** the COMPLETE UNCLOS (1982) — `un/unclos-1982`, `document_type: convention`, Preamble +
  Parts I–XVII (Articles 1–320) + Annexes I–IX (and the Final Act annexes in the official PDF), English,
  byte-exact PDF, `extracted_verified`. Per design decision JC-2026-07-04-d (full text, not an
  excerpt). The BBNJ records' `related_documents: un/unclos-1982` cross-reference now resolves; the
  BBNJ-relevant provisions (Part XV; Arts 287/298; high-seas/Area regimes) are surfaced in the derived layer.
- **Fixed 2026-07-04:** the pdftotext space-drop artifacts were repaired by re-deriving from a PyMuPDF
  extraction (dual-extractor reconciliation) → `extracted_verified`. The other five UN languages are not yet captured.
- **1994 & 1995 implementing agreements — INGESTED 2026-07-04** (JC-2026-07-04-e): the 1994 Part XI
  Agreement (`un/agreement-partxi-1994`, A/RES/48/263 annex) and the 1995 Fish Stocks Agreement
  (`un/fish-stocks-agreement-1995`, A/CONF.164/37) — byte-exact ODS PDFs, English, `extracted_verified`.
  The parent framework is now complete: UNCLOS + all three of its implementing agreements (Part XI,
  Fish Stocks, BBNJ). English-only remains a low-priority follow-up; verbatim verification is complete.


## G-4 — PrepCom / COP1 outputs *(PrepCom layer ingested 2026-07-04; final report ingested 2026-08-02; COP1 pending)*
- **Ingested (6 new records, English, `extracted_verified` — byte-exact PDFs):** the adopted
  **Report of the Preparatory Commission** (3rd session, advance-unedited) and the five GA
  resolutions/decision that govern the process — A/RES/77/321, **78/272** (establishes the PrepCom),
  79/271, 80/107, and decision 78/560 (A/78/L.102). Document types `resolution` / `decision` /
  `prepcom_document`.
- **Queued (drafts, NOT law yet):** A/AC.296/2026/1–8 aids/draft decisions, host-country secretariat
  offers, and the CHM draft study — see `queue/candidates.md`; ingest the COP1-**adopted** versions.
  COP1 pre-session working documents (BBNJ/COP/1/2027/L.1, L.2, 3–7, INF/1, INF/2/Rev.2) are
  recorded reference-only/out.
- **Live layer — still pending:** COP1 (11–22 January 2027) will produce the first binding COP
  decisions. The scheduled watch (`bbnj-cop1-watch`: monthly outside COP1, daily 10–31 January 2027) + `monitoring/sources.json` track it;
  the final edited PrepCom Report has now been ingested as the superseding version (see below).
- **The final PrepCom Report has now appeared — found by the 2026-08-01 watch.** It is issued under the
  official symbol **A/AC.296/2026/9**, in all six UN languages (https://docs.un.org/en/a/ac.296/2026/9).
  This is exactly the superseding version the stored record (`un/prepcom/report-2026-3`, version
  `2026-04-02`, advance-unedited) was recorded as awaiting. **INGESTED 2026-08-02** as version
  `2026-05-04` (its printed Distr. date) of the same `corpus_id`; the two records are now linked by
  `supersedes` / `superseded_by`. Verified `extracted_verified`: two independent extractors agree at
  99.91%, the cleaning ADDS no word, and the 289 dropped tokens are page furniture only (80 running-head
  symbols, 81 job numbers, bare numerals) — no alphabetic content lost. **The editing was substantive:**
  the advance version cited General Assembly decision **78/650**; the final issue corrects this to
  **78/560** — the decision this corpus itself holds as `un/ga-decision/78-560`. Other changes are
  editorial (lower-cased "preparatory commission" in prose, a corrected description of the Co-Chair's
  role, shortened cross-references). Both versions are retained; the advance record's stale
  `provenance_note` (which still claimed `extracted_unverified`) was corrected in the same pass.
  **The other five languages (ar/zh/fr/ru/es) are queued for after COP1** (decision 2026-12-23: activate once COP1 ends on 22 January 2027 and adopted COP1 outputs are triaged; `queue/candidates.md`), consistent with every secondary instrument being English-only today.
- **Monitoring gap closed 2026-08-01:** the art. 12(2) MGR notifications sub-page
  (https://www.un.org/bbnjagreement/en/mgr-notifications) was covered by no source, which is how
  Notification 2026-002 / BBNJ-MGR-TEMP-2026-001 (Ireland, 16 July 2026) went unseen by the hash monitor.
  Added to `monitoring/sources.json` as a 7th source. The notification itself stays **out** of the
  authoritative layer (information-sharing, not law).
- **Source-monitor baselines closed 2026-12-23.** All 11 sources in `monitoring/sources.json` now
  carry `last_checked` and `last_sha256` (set by `python scripts/watch_sources.py`, which uses the
  monitor's own `content_hash()`; hand-written hashes would fire false changes). Four COP1 pages were
  added and baselined — documents, high-level segment, credentials and registration, trust fund — and
  the 23 December sweep triaged seven changed pages (MGR notifications reference-only; COP1 pre-session
  documents reference-only/out — see `queue/candidates.md`).
- **Residual:** all 16 records are `extracted_verified`. The secondary instruments (GA
  resolutions/decision, the PrepCom report, UNCLOS and the implementing agreements) are English-only;
  the final PrepCom report's other five UN languages (ar/zh/fr/ru/es) are queued for after COP1
  (decision 2026-12-23; `queue/candidates.md`), and COP1 decisions remain pending.

