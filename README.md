# SciTexEq-1K

A corpus of 1,050 arXiv papers (Computer Science, Physics, Mathematics) with page-level annotation of
**text blocks** and **display mathematical equations** (bounding boxes, reading order, transcription, LaTeX).
Ground truth exists for **200 test papers** (3,471 page images at 300 DPI; 37,858 text blocks and 6,519 equations).
The remaining 850 papers carry automatic pre-annotation only.

> **Status: draft release.** Items marked **TODO** are decided by the authors before publication.

## Read this first: how the ground truth was produced

Each of the 200 test papers went through one protocol: automatic pre-annotation (Docling 2.145.0 + pix2tex 0.1.4),
independent correction by two annotators (A1, A2), then adjudication.

## Layout

| Path | Content |
|---|---|
| `annotations/final/` | **Final adjudicated ground truth**, one JSON per test paper (200) |
| `annotations/A1/`, `A2/`, `adjudikasi/` | Per-annotator corrections and adjudication decisions (needed to reproduce agreement figures) |
| `coco/scitexeq_test_coco.json` | COCO conversion of the final labels (3,471 images, 44,377 annotations) |
| `corpus/raw/{cs,math,physics}/` | Source PDFs (`<id>.pdf`) and arXiv metadata text (`<id>.txt`) for all 1,050 papers |
| `corpus/preannotation/` | Automatic pre-annotation JSON for all 1,050 papers (the only labels for the 850 non-test papers) |
| `corpus/metadata/` | Corpus list with per-paper license (`korpus_1050.csv`), selection features and lists |
| `evaluation/` | Inter-annotator agreement, baseline scores, COCO sanity checks (JSON) |
| `STATS.json` | Counts computed from the files in this release |

Page images are not included: they are regenerated from the PDFs at 300 DPI with PyMuPDF, and the resulting pixel
coordinates match the bounding boxes exactly. Page size follows the PDF: US Letter pages render at 2550×3300 px and
A4 pages at 2480×3508 px (1,058 of the 3,471 test pages are A4). Always use the per-page `width` / `height` in `pages[]`;
do not assume a fixed size. **TODO:** point to the rendering script in the code repository.

Notes on metadata files:

- `korpus_1050.csv` is the authoritative per-paper license list. The `<id>.txt` files of the 441 papers from the
  initial collection (`sumber = awal`, 65 of them test papers) have no `license:` line.
- `page_counts.json` holds page counts for the initial 1,000-paper candidate run, not for this corpus: 441 of its
  entries are corpus papers, 559 are candidates that were not admitted, and the 609 papers added later
  (`sumber = tambahan`) are absent. Use `n_pages` in `korpus_1050.csv` for corpus papers.

## Annotation schema

Each `annotations/final/<id>.json` holds `arxiv_id`, `metadata`, `split`, `pages[]`, and `entities[]`:

`type` (`text_block` | `equation`), `subtype` (`paragraph`, `section_header`, `list_item`, `caption`, `footnote`,
`reference`; equations: `display`), `bbox` `[x0, y0, x1, y1]` in 300-DPI pixels, `reading_order` (per page), `text`,
`latex`, `eq_number`, `page_num`, `annotation_source`, `annotator_id` (`ADJ:A1`, `ADJ:A2`, `ADJ:A1=A2`), `entity_id`.
Inline equations are not annotated; tables, figures, headers and footers receive no boxes. Reference lists are kept as
`text_block`.

`annotator_id = ADJ:A1=A2` means the A1 and A2 entities were *matched* during adjudication, not that they are
identical: matching uses a box-overlap tolerance, and the stored values are A1's. Of 36,326 such entities, 677 differ
from the A2 version — 657 only in the box (241 with IoU between 0.5 and 0.9), 20 also in LaTeX or text.

## Splits

| Split | Papers | Labels |
|---|---|---|
| `test` | 200 (67 CS / 66 Physics / 67 Math) | Final adjudicated ground truth. Not to be used for training. |
| `train` | 850 | Pre-annotation only. Intended as 800 training papers plus 50 held-out evaluation papers, but no file marks the 50. **TODO:** mark them. |

The corpus comes from two collections (`sumber` in `korpus_1050.csv`): 441 papers from the initial 1,000-candidate run
(listed in `lisensi_pemeriksaan_awal.csv` and `page_counts.json`; 65 of them test papers) and 609 papers from a later
additional collection (135 of them test papers).

## License

- **Source papers:** each paper keeps its original arXiv license, listed per paper in `corpus/metadata/korpus_1050.csv`:
  909 CC BY 4.0, 81 CC BY-NC-SA 4.0, 32 CC BY-SA 4.0, 28 CC0 1.0. Only licenses that permit redistribution with derived
  annotations were admitted. NonCommercial / ShareAlike terms of the CC BY-NC-SA and CC BY-SA papers carry over to their derivatives.
- **Annotations:** **TODO** (proposal: CC BY 4.0 for annotations only; decide whether CC BY-NC-SA / BY-SA papers are
  separated).
- **Code:** in a separate repository. **TODO:** license.

## Limitations

Ground truth covers 200 of 1,050 papers; the other 850 are unverified automatic labels. Three disciplines (arXiv cs,
math and physics archives), selected by most-recent-submission order, so the corpus reflects its collection period.
Papers were collected by querying each discipline, so 38 of the 850 non-test papers have a primary category outside
their discipline folder (e.g. a `math/` paper with primary category `cs.*`); none of the 200 test papers do. Only text
blocks and display equations are annotated.

Known errors in the ground truth, found by comparing each text block with the PDF text layer inside its box (37,858
blocks; median similarity 1.00, 8 blocks below 0.5):

- `2611.00782`: table rows remain annotated as `paragraph` (e.g. `e270`, `e272`, `e280`, `e282`), although tables
  should receive no boxes; the post-adjudication correction removed only the empty table cells.
- `2610.38135` `e49`: the box covers list items ii–iv but the text is item iii only.
- `2610.37387` `e126`: the box spans a full line but the text is a truncated fragment.

In the pre-annotation, 21 equations have no LaTeX. Four test pages carry no annotation and appear in the COCO file as
images without annotations. The corpus contains no personal data beyond author names and e-mail addresses that already
appear in the public arXiv PDFs.

## Citation

See `CITATION.cff`. **TODO:** DOI after archiving (e.g. Zenodo) and repository URL.
