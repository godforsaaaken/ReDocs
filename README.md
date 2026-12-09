# ReDocs

**Offline Document Reconstruction Studio.** Rebuilds scanned or digital
Indonesian administrative documents (letters, minutes, certificates) into clean,
editable Word files by filling reference templates and recovering logos, stamps,
and signatures. Everything runs on the user's own PC, with no internet needed.

> **Status: design phase (December 2026).** There is no pipeline code yet.
> The scripts in `scripts/` only collect test data.

## The idea in four lines

1. Open a PDF or image and check whether it holds real text or is only a picture.
2. Read the text with its position, and recover the logo, stamp, and signature.
3. Pick a reference template and fill it with what was recovered.
4. Review the doubtful fields beside the original, then save a Word file.

If no template fits, ReDocs falls back to a plain Word file with the text in
reading order.

## Where to read more

| File | What it is |
|---|---|
| [main_draft.md](./main_draft.md) | The full project brief: how it works, data shapes, tools, plan, risks, glossary |
| [progress.md](./progress.md) | Running log of what is done, decided, and next |
| [AGENTS/](./AGENTS/) | General working rules for AI coding assistants |

## Repository map

```
main_draft.md  progress.md  README.md
requirements.txt  requirements-dev.txt     pinned dependencies (install-tested on Linux only)
scripts/       test-data helpers (CORD sample downloader, public-document scraper and its tests)
AGENTS/        working rules for AI assistants
templates/     ignored by Git: reference templates may come from real documents
pairs/         ignored by Git: local test data
```

`src/`, `tests/`, and `docs/` are planned and do not exist yet.

## Data and privacy

Real documents never enter this repository. `templates/` and `pairs/` are
ignored by Git on purpose. Examples in reports use synthetic or redacted
documents. See section 8 of the brief for the full rules.

## Setup (for when code exists)

- Windows 10 or newer is the target. Building needs Python 3.12 or newer.
- `pip install -r requirements.txt`, or `requirements-dev.txt` for tests and
  packaging.
- Tesseract OCR and its Indonesian language data are installed separately
  (not through pip).

Nothing here is runnable yet.

## Licence

Not chosen yet. Third-party tools keep their own licences. Check them before
bundling anything into a release.
