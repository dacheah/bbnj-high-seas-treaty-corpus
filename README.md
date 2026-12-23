# BBNJ / High Seas Treaty Corpus

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.21279773.svg)](https://doi.org/10.5281/zenodo.21279773)

A neutral, authoritative, machine-readable record of the law governing the **conservation and
sustainable use of marine biological diversity of areas beyond national jurisdiction** — the
2023 **BBNJ Agreement** (the "High Seas Treaty"), which **entered into force on 17 January 2026**,
and its implementing framework.

Built **provenance-first**: every authoritative text carries its source, retrieval date, official
citation, authentic languages, an authoritative-status flag and a SHA-256 content hash; every
change is a new dated version; nothing generated is ever presented as authoritative.

## Browsable site

A static, provenance-beside-text site is generated into `site/` and **auto-deployed to GitHub Pages** (`.github/workflows/pages.yml`): https://dacheah.github.io/bbnj-high-seas-treaty-corpus/ — browsable site (auto-deployed on every push once Pages is enabled).

## Layout
```
authoritative/   LAYER 1 — official source texts (authentic language) + full provenance
derived/         LAYER 2 — structure, neutral concept tags, translations (unofficial, traceable)
schema/          the two JSON Schemas (integrity contract)
scripts/         the deterministic pipeline (ingest, build_derived, build_site, validate, watch)
docs/design/     the frozen design-lock (00–06) — the corpus constitution
docs/            source-coverage map, concept vocabulary
capture/         capture inputs + the reproducible cleaner (not authoritative)
monitoring/      sources watched for change
queue/           borderline scope candidates
site/            generated static browsable site (regenerable)
GAPS.md          the gap register — recorded, not hidden
```

## Current contents
- **The BBNJ Agreement in all six authentic UN languages** (Art. 76), as sibling records
  `un/bbnj-agreement-2023-<lang>`, all `2023-06-19`, each captured byte-exact as `original.pdf`:
  all six are `extracted_verified`. **English** and **Spanish** use the PDF text layer; **French**
  and **Russian** were recovered from non-Unicode display/decoded fonts and verified by residue
  scan, completeness check and page-image checks (GAPS G-2b); **Chinese** and **Arabic** were
  recovered by OCR and verified by dual-OCR reconciliation and page-image adjudication (GAPS G-2c).
- **UNCLOS implementing agreements:** the **1994 Part XI Agreement** (`un/agreement-partxi-1994`) and
  the **1995 Fish Stocks Agreement** (`un/fish-stocks-agreement-1995`) — so the corpus holds UNCLOS
  and all three of its implementing agreements (Part XI, Fish Stocks, and BBNJ). English,
  `extracted_verified`.
- **The parent convention (G-3):** the complete **UNCLOS (1982)** — Preamble + Articles 1–320 +
  Annexes I–IX (`un/unclos-1982`, `convention`, English, `extracted_verified`) — so BBNJ's
  cross-references (Part XV dispute settlement, Arts 287/298, the high-seas/Area regimes) resolve
  in-house.
- **The founding instruments & implementation layer (G-4):** the four General Assembly resolutions
  and one decision that govern the BBNJ process (A/RES/77/321, 78/272 — which establishes the
  Preparatory Commission — 79/271, 80/107; decision 78/560) and the **Preparatory Commission
  Report** (3rd session, 2026), in both the advance-unedited issue and the final official-symbol
  issue A/AC.296/2026/9 (2026-05-04), which supersedes the advance and is retained alongside it.
  English, `extracted_verified`, byte-exact PDFs. COP1 (11–22 January 2027) decisions are pending —
  tracked by a scheduled watch (monthly outside COP1; daily 10–31 January 2027).
- **All 16 authoritative records (15 instruments) are `authentic_text` and `extracted_verified`.**
  The 14 text-layer records re-derive byte-exact from their stored PDFs under the pinned CI
  toolchain; the two OCR records (zh, ar) are verified separately by dual-OCR reconciliation and
  excluded from the text-layer extraction gate.
- **Derived layer:** deterministic structure parse (79 BBNJ units: preamble + 76 articles + 2
  annexes; 924 structured units across the corpus) + neutral concept tags across 15 concepts
  (derived, unofficial: the flagship Agreement's 78 provisions are curated; all other records
  are rule-based).
- **Source watch:** 11 UN pages in `monitoring/sources.json`, all carrying baselines after the
  23 December 2026 sweep; monthly outside COP1, daily 10–31 January 2027.

## Derived cross-references

`derived/crosswalk-bbnj-unclos.md` — a model-generated, unofficial crosswalk resolving the BBNJ Agreement's references to "the Convention" to the actual UNCLOS provisions in this corpus (e.g. BBNJ Art. 60 → UNCLOS Part XV, Arts 287/298, Annexes V–VIII). Traceable to both texts' content hashes; confirm against the authoritative texts for anything operative.

## Reproduce
```
pip install -r scripts/requirements.txt
python3 scripts/validate_corpus.py     # integrity gate — must be green
python3 scripts/extract.py             # reproducibility gate — text re-derives byte-exact from original.pdf
python3 scripts/build_derived.py        # regenerate the derived layer
python3 scripts/build_site.py           # regenerate site/
```

## The one rule
Provenance and version integrity override convenience, always. See `docs/design/` and
`docs/maintainers-guide.md`.

Our contributions are CC BY 4.0. Source texts keep their own terms (UN materials: freely
reproducible with attribution, no warranty).
