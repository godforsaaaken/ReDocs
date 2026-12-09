# ReDocs: Offline Document Reconstruction Studio

## Project brief (rewritten 8 December 2026)

**What this file is:** the single, plain-language description of the project:
what it is, how it works, what is decided, what is still open, and the plan.
It replaces the first exploratory brief, which was a list of ideas to discuss.

| | |
|---|---|
| **Status** | Design phase. No pipeline code exists yet. |
| **Platform** | Windows desktop, portable (unzip and run, no installer) |
| **Network** | Works fully offline. The internet is only used to download the program. |
| **Minimum machine (default, to confirm)** | Windows 10 or newer, 4 GB of RAM (Random Access Memory), CPU (Central Processing Unit) only, no graphics card needed |
| **Developer** | One person |
| **Report context** | Fieldwork internship (Praktik Kerja Lapangan, PKL) at DPRD Kota Cirebon (Dewan Perwakilan Rakyat Daerah, the city's regional people's representative council). Chapter 3 of the report is due 18 December 2026. |

Words in *italics* are explained in the glossary at the end. Every abbreviation
is spelled out the first time it appears.

---

## 1. The idea in plain words

Offices keep many documents as scans or PDFs (Portable Document Format files).
When staff need the content in Word again, they retype it, and the logo, stamp,
signature, and table layout are lost or rebuilt by hand.

ReDocs takes a different route. Instead of guessing a document's layout from
pixels, it uses a **reference template**: a Word file that already has the
correct layout, fonts, borders, and empty spots. ReDocs reads the variable
parts of the scan (names, numbers, dates, table rows), recovers the pictures
(logo, stamp, signature), and **fills the template**. The result is a clean,
editable Word file that looks like the original and contains the original's
content.

Two things make this different from a plain OCR (Optical Character Recognition)
tool, which only reads text out of a picture:

1. **Template-guided rebuild.** The template provides the layout and the fixed
   wording. OCR is only trusted for the small variable fields, and a person
   reviews the doubtful ones.
2. **Picture recovery.** Logos, stamps, and signatures come back as separate
   image files. In a born-digital PDF they are extracted unchanged. In a scan
   they are cut out by colour and shape.

---

## 2. The problem

A scan is only a picture. The original text, table cells, and Word formatting
are gone. Plain text recognition then causes familiar problems:

- Table cells come out in the wrong order, or the table disappears.
- Headings, labels, and body text become indistinguishable.
- Logos, stamps, and signatures are lost, or become noise in the text.
- The Word file is editable but no longer looks like the original.
- Retyping takes time and introduces mistakes.

The first user is the administrative staff at DPRD Kota Cirebon. How they
currently handle this must be observed and written down for report section 3.1;
it is not yet documented.

---

## 3. What is in the first version, and what is not

### In

1. Open a PDF (born-digital or scanned) or an image (PNG, JPEG).
2. Work out whether the PDF has real text (*born-digital*) or only page pictures
   (*scanned*).
3. Read text together with its position on the page.
4. Recover logos, stamps, and signatures as separate image files.
5. Let the user choose a template, then fill it with the recovered content.
6. Check values with simple rules and flag doubtful ones.
7. Show the original beside the result, let the user fix flagged fields, then
   save a Word file (DOCX, Office Open XML document) plus a small record file
   (JSON, JavaScript Object Notation).
8. A **fallback** for documents with no template: a plain Word file with the
   text in reading order, plus the recovered pictures saved separately.
9. Everything runs on the user's own PC, offline.

### Not in (deliberately)

| Left out | Why |
|---|---|
| Automatic page-layout and table detection | The template already says where things are, and guessing is the riskiest part |
| Automatic template recognition | The user picks the template. This is simpler and easy to explain |
| Excel (XLSX) output | Only if Word output proves solid. Report wording must match this decision |
| Handwriting recognition | Handwritten fields are marked for manual entry |
| Local LLM (Large Language Model, a small AI that can suggest corrections) | Added later only if measured errors justify its memory cost |
| Web or cloud versions | Decided against. A portable desktop app is simpler and keeps data local |
| Batch mode and polished interface | After the core works. Batch can be a simple loop |

### Three levels of output

| Level | Meaning | ReDocs |
|---|---|---|
| 1. Text | Text is recovered and editable | The fallback output |
| 2. Structure | Labels, values, tables, reading order | Reached through templates for known document types |
| 3. Looks | Fonts, borders, positions, pictures | Comes from the template itself, not from guessing the scan |

---

## 4. How it works

### 4.1 The six steps

```mermaid
flowchart TD
    A["1. Open the file and check its kind"] --> B["2. Get the content: text plus position"]
    B --> C["3. Recover the pictures: logo, stamp, signature"]
    C --> D["4. Choose a template (the user picks)"]
    D --> E["5. Fill the template and build the Word file"]
    E --> F["6. Review flagged fields, then save"]
```

Steps 4 and 6 are done by the user. The others are automatic.

### 4.2 Two paths: born-digital and scanned

```mermaid
flowchart TD
    S["File opened"] --> Q{"Real text inside the PDF?"}
    Q -- Yes --> D1["Read text and positions directly"]
    D1 --> D2["Pull out embedded pictures unchanged"]
    Q -- No --> C1["Clean up the image"]
    C1 --> C2["Read text with OCR"]
    C2 --> C3["Cut out pictures by colour and shape"]
    D2 --> P["Page list"]
    C3 --> P
```

- **Born-digital path:** no reading mistakes, because the text is already text.
  Pictures come out unchanged. This is the easy case and is built first.
- **Scanned path:** the page image is cleaned, then read by OCR. Mistakes are
  possible, so this is where review matters most. Stamps and signatures are
  separated by ink colour using HSV (Hue, Saturation, Value, a way of
  describing colour) and by shape. When that fails, the user draws a box by
  hand.
- **Straightening scans:** the earlier KK (Kartu Keluarga, family card)
  project found that aggressive rotation distorted tables. So alignment is
  translation-first (shift the page using fixed anchor words such as
  "Nomor"). Rotation is only applied if measurement shows it helps.

### 4.3 The page list: one shared shape

Both paths produce the same thing, a list of items per page. Everything after
that reads only the list, and does not care where an item came from. This is
what keeps the design simple: a better OCR engine or a new input path changes
one step, not the whole pipeline.

### 4.4 From page list to Word file

```mermaid
flowchart LR
    P["Page list"] --> T{"Template chosen?"}
    T -- Yes --> F["Fill fields, tables and pictures"]
    F --> V["Check values with rules"]
    V --> R["Review screen"]
    T -- No --> B["Fallback: plain Word file in reading order"]
    R --> O["Save Word file and JSON record"]
    B --> O
```

- **Matching fields:** each template field has a rectangle on the page. The
  field's value is the text items that fall inside the rectangle, joined in
  reading order.
- **Fixed text** (headings, legal wording) comes from the template, never from
  OCR, so OCR typos cannot enter it.
- **Tables** are repeating rows in the template. Rows are grouped by vertical
  position, and columns are split by horizontal ranges defined in the template.
- **Checks** are simple rules, for example "this is a date" or "this has
  exactly 16 digits". A value that fails is flagged for review.
- **Review statuses** (borrowed from the earlier KK project):
  `auto` (accepted), `review` (the user should look), `manual` (the user must
  enter it).
- **Integrity rule:** the original scan and the original recognised text are
  never overwritten. Corrections are stored separately.

### 4.5 Where accuracy comes from

In order of impact:

1. Skip OCR whenever the PDF already contains real text.
2. Prepare scanned images well (alignment, sharp resolution).
3. Limit each field to its own region and a validation rule, so mistakes show up.
4. A person reviews only the flagged fields.
5. A better OCR engine, swapped in last. The design makes this a one-function
   change.

---

## 5. The data shapes (draft v0.1, to be finalised in milestone M1)

Three small JSON files describe everything. Positions are **fractions of the
page** (0 to 1, left/top to right/bottom), so the scan's resolution does not
matter.

### 5.1 Page list (output of steps 1 to 3)

```json
{
  "source": "surat_tugas_001.pdf",
  "kind": "born_digital",
  "pages": [
    {
      "page": 1,
      "items": [
        {
          "id": "t1",
          "type": "text",
          "text": "SURAT TUGAS",
          "box": [0.30, 0.18, 0.70, 0.22],
          "confidence": null,
          "status": "auto"
        },
        {
          "id": "p1",
          "type": "picture",
          "picture_kind": "stamp",
          "file": "work/surat_tugas_001/p1_stamp.png",
          "origin": "embedded",
          "box": [0.60, 0.78, 0.82, 0.92],
          "status": "auto"
        }
      ]
    }
  ]
}
```

- `confidence` is `null` for born-digital text (nothing was guessed). For OCR it
  is a number from 0 to 1.
- `origin` is `embedded` (pulled from the PDF) or `cropped` (cut from a scan).
- `status` is `auto`, `review`, or `manual`.

### 5.2 Template spec (written once per document type, sits next to the .docx)

```json
{
  "template_id": "surat_tugas_v1",
  "docx": "surat_tugas_v1.docx",
  "fields": [
    { "name": "nomor_surat", "box": [0.55, 0.22, 0.90, 0.26], "rules": ["required"] },
    { "name": "tanggal", "box": [0.55, 0.26, 0.90, 0.30], "rules": ["required", "date_id"] }
  ],
  "assets": [
    { "name": "logo_img", "kind": "logo", "box": [0.08, 0.04, 0.22, 0.14] },
    { "name": "stempel_img", "kind": "stamp", "box": [0.60, 0.78, 0.82, 0.92] }
  ],
  "tables": [
    {
      "name": "peserta",
      "box": [0.08, 0.45, 0.92, 0.75],
      "columns": [
        { "name": "no", "x": [0.08, 0.15] },
        { "name": "nama", "x": [0.15, 0.60] },
        { "name": "jabatan", "x": [0.60, 0.92] }
      ]
    }
  ]
}
```

The Word template uses plain placeholder tags such as `{{ nomor_surat }}`,
`{{ logo_img }}`, and `{%tr for r in peserta %}` for repeating table rows
(docxtpl syntax). Rule names (`required`, `date_id`, `digits:16`,
`max_length:N`) are a small starter list and can grow.

### 5.3 Output record (saved beside the Word file)

```json
{
  "source": "surat_tugas_001.pdf",
  "template_id": "surat_tugas_v1",
  "fields": [
    { "name": "nomor_surat", "value": "090/123/DPRD", "original": "090/123/DPRD", "status": "auto" }
  ],
  "assets": [
    { "name": "stempel_img", "file": "work/surat_tugas_001/p1_stamp.png", "status": "auto" }
  ],
  "timing_seconds_per_page": 0.0
}
```

`original` keeps what was read before any correction. The values shown here are
examples, not measurements.

---

## 6. Tools

Exact pinned versions live in `requirements.txt` and `requirements-dev.txt`.
They were install-tested on Linux only. A Windows 10 test is still pending.

### 6.1 Chosen

| Job | Tool (full name) | Notes |
|---|---|---|
| Language | Python 3.12 or newer on the build machine | The portable folder carries its own Python |
| Open PDFs, read text and positions | pypdfium2 (Python binding for PDFium, the PDF engine used in Chrome) | |
| Pull pictures out of PDFs | pikepdf (Python library that reads PDF internals) | |
| Clean images, find stamps and signatures | OpenCV (Open Source Computer Vision Library) | `opencv-python-headless` |
| Image arrays and files | NumPy, Pillow | |
| Read text from scans (baseline) | Tesseract OCR with Indonesian language data (`ind`) | Installed separately, not through pip |
| Fill the Word template | docxtpl ("DOCX template", built on python-docx and Jinja2) | Places pictures inline only. Floating stamps need extra work |
| Plain Word fallback | python-docx | Listed directly because the fallback imports it |
| Packaging | PyInstaller, one-folder mode | One-file mode unpacks on every launch, which is slow on old PCs |

A Linux test bundle containing all runtime libraries built and ran correctly.
It was about 277 MB unzipped, mostly OpenCV. Real size on Windows is unknown.

### 6.2 To test before deciding

| Candidate | Why test it |
|---|---|
| OCRia-nano (LlamaIndex, released 23 Nov 2026; seven small models, 8.1 million parameters in total, runs on CPU inside LiteParse) | Gives text and bounding boxes. Reported numbers are the vendor's own, with no Indonesian results seen. Check the licence (modified Open RAIL-M for the weights) and Windows and Python support before relying on it |
| RapidOCR (OCR through ONNX Runtime, without the PaddlePaddle framework) | The likely middle path if Tesseract measures badly |
| PaddleOCR | Strong in the earlier KK project, but heavy to package on Windows. Only if the lighter engines fail |

The OCR step is one function that takes a page image and returns text lines
with a box and a confidence. That lets engines be swapped and compared fairly.

### 6.3 Deferred

PySide6 (Python bindings for Qt 6, a GUI, Graphical User Interface, toolkit),
built last. A small local browser page is an alternative for the review screen.
Also deferred: `openpyxl` (XLSX), `rapidfuzz` (fuzzy matching, if reference
lists are reused), `pdfplumber`, a local LLM.

### 6.4 Rejected, with reasons

| Rejected | Reason |
|---|---|
| PyMuPDF | AGPL (GNU Affero General Public License) imposes strict sharing rules if distributed |
| Web or WebAssembly app | Same or heavier runtime cost, extra rewrite risk, and no gain for offline use. Free hosting can still distribute the zip (GitHub Releases) |
| Python 3.8 and Windows 7 support | Would force old, insecure libraries for one machine. Treat such a PC as a worst-case benchmark only |

### 6.5 Similar existing work (researched Nov-Dec 2026, not exhaustive)

- **PaddleOCR (PP-StructureV3 and PaddleOCR-VL):** reportedly exports parsed
  results to Word. The closest baseline to compare against.
- **pdf2docx:** converts born-digital PDFs to Word. Does not handle scans.
- **Docling:** gives Markdown or JSON with reading order and tables, not a
  Word rebuild.
- **OCRia-nano with LiteParse:** fast CPU parsing with boxes. No template
  rebuild and, as far as seen, no stamp or signature recovery.
- **Commercial products** (ABBYY FineReader and similar): good, paid, closed.

We found no project that combines template-guided rebuild, stamp and signature
recovery, Indonesian documents, and offline CPU operation. That is not proof
that none exists. Write it as "to our knowledge".

---

## 7. Hardware, offline, and packaging rules

- Minimum target (default, to confirm): Windows 10, 4 GB RAM, CPU only.
- Preferred: 8 GB RAM.
- Process one page at a time.
- Nothing is uploaded anywhere. The program makes no network calls.
- The portable folder holds the program, Python, Tesseract and its Indonesian
  data. User settings and templates live in a data folder beside it, **never
  inside the downloadable zip**.
- **Windows 7 and a 1 GB Pentium PC cannot run this design.** Python stopped
  supporting Windows 7 after 3.8. If such a PC turns out to be a real target,
  the product becomes a small command-line tool with no review screen. Find out
  what the office actually uses.
- Do not claim acceptable speed or memory use until it is measured on target
  hardware.

---

## 8. Data, privacy, and licensing rules

1. Real documents never enter the repository. `templates/` and `pairs/` are
   ignored by Git. Better still, new data folders should be ignored by default
   (ignore everything, allow only `.gitkeep`) so a file cannot be added by
   accident. History is permanent: a file committed once stays in history.
2. Real DPRD or village documents stay on the owner's machine, are anonymised
   where possible, and are never pasted into online AI tools or shared folders.
3. Figures in the report use synthetic or redacted examples.
4. Templates derived from real documents are local only. The repository may
   hold fully synthetic templates for tests.
5. Public sources are used only within their terms. The scraper obeys
   `robots.txt`, waits between requests, and stays within allowed domains.
6. Check every licence before bundling: Tesseract and its language data,
   OCRia-nano weights, and any dataset.

### Test data tiers

| Tier | Data | Use |
|---|---|---|
| 1 | **Synthetic** documents made by a seeded generator (random fonts, layouts, stamps, scan damage) | Exact ground truth for free, repeatable |
| 2 | **Mock documents printed and scanned** badly on purpose, with made-up content | Real scanner and camera noise with nothing sensitive |
| 3 | **Public documents**: regulations from BPK JDIH (`peraturan.bpk.go.id`) and KPU JDIH; CORD v2 receipts (an OCR smoke test only, since receipts are not letters); public stamp and signature datasets (SignverOD, StaVer, others, with licences to check) | Realism and technique checks. The three regulation PDFs already fetched have real text on page 1 |
| 4 | **Real DPRD documents**, if permission is given | Last, local, anonymised |

An earlier project (Data_pulls) digitised scanned family cards and has labelled
output. It could become a benchmark, but only if the data-handling agreement
allows keeping the scans, they stay outside any folder an AI coding tool can
read, and a random sample of the labels is checked by hand first (the labels
may contain uncorrected errors from the tool that produced them).

---

## 9. How we will measure it

| Measure | Meaning |
|---|---|
| CER (Character Error Rate) | Share of characters read wrongly |
| WER (Word Error Rate) | Share of words read wrongly |
| Field accuracy | Share of template fields that match the truth |
| Table accuracy | Share of table cells that match the truth |
| Picture recovery | Found? Correct box? Usable cut-out? (a human rating at first) |
| Time per page | Seconds, on stated hardware |
| Peak RAM | Highest memory use during a run |
| Reliability | Failed pages, crashes, incomplete exports |

Rules:

- Report results per tier and say plainly which tier produced each number.
  Synthetic results are an upper bound for real scans.
- Compare Tesseract, OCRia-nano, and (if needed) RapidOCR on the **same field
  crops** and the same pages.
- Only the born-digital path involves no OCR. Report the two paths separately.
- Five documents or fewer is a small sample. Say so as a limitation.
- High text accuracy alone does not mean a document was rebuilt well. Always
  check the resulting Word file.

---

## 10. Plan

### Phase 0: up to 18 December 2026 (enough to write report chapter 3)

Goal: one working born-digital slice, plus the three data shapes, so the design
chapter describes something that exists. Day estimates are unmeasured.

| # | When | Work | Done when |
|---|---|---|---|
| M0 | 8 Dec | Repo housekeeping: add this brief, `requirements.txt`, `requirements-dev.txt`; make data folders ignored by default | Clean repo, decisions written down |
| M1 | 8-9 Dec | Finalise the page list and template spec | A loader reads one hand-written example of each |
| M2 | 9-10 Dec | Seeded generator for 3 document types (surat tugas, berita acara, sertifikat) with logo, stamp, signature, plus ground-truth JSON | 3 PDFs and truth files exist in `pairs/synth/` |
| M3 | 10-13 Dec | Born-digital slice: check kind, read text and positions, extract pictures, build page list, fill template, write DOCX | One command makes a correct Word file from the synthetic surat tugas. Time per page recorded |
| M4 | 13-14 Dec | Fallback Word output and field rules. Optional: Tesseract timing on the 25 CORD images | Fallback works. Timing and RAM numbers saved |
| M5 | 15-16 Dec | Freeze schemas, screen list, and a list of what works and what does not | All facts for chapter 3 are written down |

In parallel (not code): observe staff at DPRD for report section 3.1, and ask
for blank forms or letterhead templates, which carry no personal data.

**If time runs short, cut in this order:** optional timing runs, field rules,
fallback, then the second and third document types. Never cut M1 or M3.

### Phase 1: 19 December 2026 to 18 January 2027

Scanned path (cleanup, OCR, stamp and signature cut-out with a manual box
fallback), engine comparison, review screen, then a one-folder Windows build
tested on Windows 10. Batch mode last.

### Phase 2: February 2027

Final report and defence.

---

## 11. Risks and open decisions

### Risks

| Risk | Effect | What to do |
|---|---|---|
| No real DPRD samples yet | Cannot test on real scans | Use tiers 1 to 3 now, ask for blank forms |
| Scanned path may read poorly | Weak results on poor scans | Measure early, compare engines, keep the review step |
| Black stamps or stamps over text resist colour separation | Bad cut-outs | Manual box editor. Report failures honestly |
| docxtpl places pictures inline only | A stamp cannot float over text | Place stamps in a table cell for now, note the limitation |
| Making one template per document type takes effort | Slows coverage | Start with three types, measure the effort |
| Windows build untested | Packaging surprises, large folder | Build on Windows 10 early in Phase 1 |
| One developer, short time | Slips | Follow the cut order above |
| New tools (OCRia-nano) are unproven here | Wrong bet | Treat as an experiment behind the OCR function |

### Decisions

| Decision | State |
|---|---|
| Portable desktop app, not web | Decided |
| Template-guided rebuild with a plain-text fallback | Decided |
| User picks the template (no auto-detection) | Decided |
| Positions as fractions of the page | Decided |
| OCR behind one swappable function, Tesseract as baseline | Decided |
| No local LLM, no handwriting in the first version | Decided |
| Alignment translation-first, rotation only if measured | Decided |
| PyMuPDF excluded | Decided |
| Word output only (XLSX later) | **Default. Confirm.** Report chapter 1 currently mentions XLSX |
| Minimum machine: Windows 10, 4 GB | **Default. Confirm** with the office |
| First document types: surat tugas, berita acara, sertifikat | **Default. Confirm** |
| Review screen: PySide6 or a local browser page | Open, decide in Phase 1 |

If a local LLM is ever added, its suggestions are shown as suggestions only. The
original text stays recoverable, and nothing is replaced without the user's
approval. It must never invent names, numbers, addresses, or dates.

---

## 12. Planned repository layout

```
README.md  main_draft.md  progress.md
requirements.txt  requirements-dev.txt
src/redocs/    pagelist.py  probe.py  digital.py  template.py  render.py  validate.py
cli.py
tests/
docs/          schema and decision notes
scripts/       download_cord_test_sample.py  scraper.py  test_scraper.py
AGENTS/        working rules for AI coding assistants (general, to be customised)
templates/     (ignored by Git: real templates)
pairs/         (ignored by Git: local data)
```

Folders under `src/` and `tests/` do not exist yet.

---

## 13. Glossary

| Short | Full form | Plain meaning |
|---|---|---|
| OCR | Optical Character Recognition | Software that reads text out of a picture |
| PDF | Portable Document Format | A file type that looks the same everywhere |
| DOCX | Word document (Office Open XML) | The file type Microsoft Word saves |
| XLSX | Excel workbook (Office Open XML) | The file type Microsoft Excel saves |
| JSON | JavaScript Object Notation | A plain-text way to store labelled data |
| HSV | Hue, Saturation, Value | A way to describe colour that helps pick out red or blue ink |
| CER / WER | Character / Word Error Rate | Share of characters / words read wrongly |
| CPU / RAM | Central Processing Unit / Random Access Memory | The computer's processor / short-term memory |
| GUI | Graphical User Interface | A program used with windows and buttons |
| LLM | Large Language Model | An AI that writes and corrects text |
| AGPL | GNU Affero General Public License | A licence with strict sharing rules |
| PKL | Praktik Kerja Lapangan | Fieldwork internship |
| DPRD | Dewan Perwakilan Rakyat Daerah | Regional People's Representative Council |
| KK | Kartu Keluarga | Indonesian family card |
| BPK / KPU JDIH | Badan Pemeriksa Keuangan / Komisi Pemilihan Umum, Jaringan Dokumentasi dan Informasi Hukum | Public legal-document libraries of those bodies |
| Born-digital | (not an abbreviation) | A PDF made on a computer, so it holds real text |
| Scanned | (not an abbreviation) | A PDF or image that is only a picture of a page |
| Template | (not an abbreviation) | A Word file with placeholders that the tool fills in |
| Page list | (not an abbreviation) | The shared list of text and picture items, with positions, that every step reads |
| Fallback | (not an abbreviation) | The simpler plan used when the main plan does not apply |

---

## 14. For anyone reviewing this

Be sceptical. Separate what is verified from what is assumed. Check current
licences, platform support, and model availability yourself. Do not accept
speed, memory, or accuracy claims without hardware and data context. Most
numbers in this file are plans, not results. The immediate objective is a
small, honest, working slice and a report chapter that describes it accurately.
