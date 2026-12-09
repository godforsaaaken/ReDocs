# Progress

**Last updated:** 2026-12-08

## Status snapshot (8 December 2026)

- **Phase:** design (Phase 0, up to 18 December). Report chapter 3 is due
  18 December 2026. Full plan: section 10 of [main_draft.md](./main_draft.md).
- **Code:** no pipeline code yet. `scripts/` only holds test-data helpers.
- **Data (local, Git-ignored):** 3 public regulation PDFs (born-digital) and
  25 CORD v2 receipt scans.
- **Not yet in the repository:** `requirements.txt` and `requirements-dev.txt`
  (written and install-tested, see below). They are added together with this
  update.
- **Not verified:** everything on Windows. All testing so far was on Linux.

## Decisions (recorded 2026-12-08)

- Portable Windows desktop app. A web or WebAssembly version was considered and
  rejected (same or heavier runtime cost, extra rewrite risk).
- Template-guided rebuild is the main approach. Plain Word fallback when no
  template fits. The user picks the template.
- Two input paths (born-digital and scanned) feed one shared "page list", with
  positions stored as fractions of the page.
- OCR sits behind one function. Tesseract is the baseline. OCRia-nano and
  RapidOCR are to be compared on the same crops. PaddleOCR only if needed.
- No local LLM and no handwriting in the first version.
- Scan alignment is translation-first. Rotation only if measurement shows a
  benefit (a lesson from the earlier family-card project).
- PyMuPDF excluded because of its AGPL licence.
- Defaults still to confirm: Word output only (report chapter 1 mentions
  XLSX), minimum machine Windows 10 with 4 GB RAM, first document types
  (surat tugas, berita acara, sertifikat).

## Done since 26 November (outside the code)

- Simplified the architecture to six steps and two input paths, with flowcharts.
  Documented in the brief.
- Compared similar tools (PaddleOCR, pdf2docx, Docling, OCRia-nano). Found none
  that combines template rebuild, stamp and signature recovery, Indonesian
  documents, and offline CPU use. This is "to our knowledge", not proof.
- Wrote `requirements.txt` and `requirements-dev.txt`. Installed them in a fresh
  Linux virtual environment: all libraries import and `pip check` is clean.
  A one-folder PyInstaller test bundle built and ran (about 277 MB unzipped,
  mostly OpenCV).
- Listed candidate public sources for test data (brief, section 8). None has
  text ground truth for scanned Indonesian letters.
- Reviewed reusing labelled scans from the earlier family-card project. Only
  with a data-handling check, outside any AI-readable folder, and after
  hand-verifying a sample of the labels.

## Next (up to 18 December)

Milestones M0 to M5 in section 10 of the brief:

1. **M0** repo housekeeping, add these files, make data folders ignored by default
2. **M1** finalise the page list and template spec
3. **M2** seeded synthetic document generator
4. **M3** born-digital slice from PDF to Word file, with timing
5. **M4** fallback output and field rules
6. **M5** freeze schemas and write down what works

In parallel: observe staff at DPRD for report section 3.1, and ask for blank
forms or letterhead templates.

## Earlier work (to 26 November)

### Government document scraper

- Reviewed `scripts/scraper.py`; added domain-limited redirect handling,
  HTTPS-downgrade rejection, robots checks on redirect targets, fail-closed
  handling for unavailable/unexpected robots responses, and CLI input checks.
- Added four unit tests for redirect scope, HTTPS downgrade, and robots
  enforcement.
- All four unit tests pass; Pylance reports no syntax errors or diagnostics
  for the scraper or its tests.
- A crawl of BPK-hosted detail pages was skipped because the scraper could not
  obtain an allowed robots decision from that host; it did not attempt to
  bypass the restriction.
- The Cirebon DPRD JDIH endpoint returned HTTP 502 and `jdihn.go.id` failed TLS
  certificate verification during access checks; neither was bypassed.
- Dry-ran and then retrieved three public regulations from the official
  `peraturan.go.id` portal: one Kemendagri and one ANRI regulation plus a
  second Kemendagri regulation. The PDFs and their provenance/checksum
  manifest are local under `pairs/gov-docs/`, which is Git-ignored.
- Confirmed all three PDFs have extractable text on page 1 (74, 111, and 131
  pages respectively), so they are useful public layout/legal-document
  examples but are not verified as scanned-image OCR samples.
- This is a small targeted sample, not the complete 20–30 document benchmark.

### Repository setup

- Added a root `.gitignore` rule to exclude `templates/` from version control.
- Added a root `.gitignore` rule to exclude the entire `pairs/` folder from
  version control; local dataset files are preserved.
- Configured the `origin` remote and this repository's Git author identity.
- Verified `templates/` and `pairs/` are ignored.
- Reviewed [redocs_dataset_sourcing_budget_explorer.html](./redocs_dataset_sourcing_budget_explorer.html)
  for terminal download feasibility. Public Hugging Face sources can generally
  be fetched via `hf`/`huggingface_hub`; Kaggle requires account/API setup;
  government PDF and template links need source URL and terms verification.
- Added a Python-standard-library downloader for the first 25 CORD v2 test
  rows and acquired their images and ground-truth JSON (2.6 MB total).
- Verified all 25 JPEGs and annotations exist and all manifest SHA-256 hashes
  match. The downloaded data is excluded from Git; the downloader and
  retrieval notes remain separate from the data files.
- The explorer's generated script contains placeholder actions and unverified
  size/license claims, so it should not be run wholesale without checking each
  source.

### Completed

- Reviewed the project brief in [main_draft.md](./main_draft.md) and the
  guidance in [AGENTS/](./AGENTS/).
- Confirmed the workspace had no dataset assets.
- Created a metadata-only dataset source inventory at
  [pairs/datasets/README.md](./pairs/datasets/README.md).
- Shortlisted CORD v2 as the closest public Indonesian-language image dataset,
  while recording its receipt-only limitation and license.
- Recorded auxiliary layout/table benchmarks and sources requiring further
  license, provenance, privacy, or size review.
- The initial catalog pass did not download dataset files; the CORD test
  sample was acquired afterward as recorded above.

### Current scope and constraints

- Initial dataset interest: general Indonesian scanned documents.
- Handwriting is excluded from the initial benchmark.
- Public datasets only; keep data local and verify rights and provenance.
- The project brief targets a small 20–30 document benchmark and an offline
  Windows prototype with CPU-only operation.
- No broad public Indonesian scanned-document dataset with image-level OCR
  and layout ground truth has been verified so far.

### Open items carried over from the earlier Next list

- Decide whether receipt-specific CORD is acceptable for the first local
  experiment, or whether to investigate a narrower document type.
- Recheck dataset terms before redistribution and keep the sample's
  receipt-specific limitation explicit.
- Other explorer datasets remain unacquired where they require Kaggle
  credentials, have unclear licensing, or lack a verified direct download
  source.

- Update this log whenever a project milestone is completed.
