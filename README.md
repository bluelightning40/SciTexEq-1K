# SciTexEq-1K

A corpus of 1,050 arXiv papers (Computer Science, Physics, Mathematics) with page-level annotation of
**text blocks** and **display mathematical equations** (bounding boxes, reading order, transcription, LaTeX).
Ground truth exists for **200 test papers** (3,471 page images at 300 DPI; 37,858 text blocks and 6,519 equations).
The remaining 850 papers carry automatic pre-annotation only.

> **Status: draft release.** Items marked **TODO** are decided by the authors before publication.

## Read this first: how the ground truth was produced

Each of the 200 test papers went through one protocol: automatic pre-annotation (Docling 2.145.0 + pix2tex 0.1.4),
independent correction by two annotators (A1, A2), then adjudication.

| Stage | Human | AI model (Claude Sonnet 5.5) |
|---|---|---|
| A1 (first annotator) | 200 papers | 0 |
| A2 (second annotator) | 4 papers | 196 papers |
| Adjudication | 4 papers | 196 papers (chose between the A1 and A2 versions; did not edit) |

Only 3 papers went through every stage with humans. The final labels are therefore **model-assisted, not
human-verified**. The provenance of every paper is in `annotations/provenance.json`; use it to select human-only
subsets. A1 kept 99.4% of pre-annotated LaTeX unchanged, so the pre-annotation (frequently wrong) can anchor the
labels, and baselines that share its components (Docling) may be favoured. A human audit of a random sample of
model decisions has not been done yet.

## Layout

| Path | Content |
|---|---|
| `annotations/final/` | **Final adjudicated ground truth**, one JSON per test paper (200) |
| `annotations/A1/`, `A2/`, `adjudikasi/` | Per-annotator corrections and adjudication decisions (needed to reproduce agreement figures) |
| `annotations/provenance.json` | Which papers had a human vs. AI second annotator / adjudicator |
| `annotations/koreksi_final.jsonl` | Log of post-adjudication corrections |
| `coco/scitexeq_test_coco.json` | COCO conversion of the final labels (3,471 images, 44,377 annotations) |
| `corpus/raw/{cs,math,physics}/` | Source PDFs (`<id>.pdf`) and arXiv metadata text (`<id>.txt`) for all 1,050 papers |
| `corpus/preannotation/` | Automatic pre-annotation JSON for all 1,050 papers (the only labels for the 850 non-test papers) |
| `corpus/metadata/` | Corpus list with per-paper license (`korpus_1050.csv`), selection features and lists |
| `evaluation/` | Inter-annotator agreement, baseline scores, COCO sanity checks (JSON) |
| `STATS.json` | Counts computed from the files in this release |

Page images are not included: they are regenerated from the PDFs at 300 DPI (2550×3300 px) with PyMuPDF and the
resulting pixel coordinates match the bounding boxes exactly. **TODO:** point to the rendering script in the code repository.

## Annotation schema

Each `annotations/final/<id>.json` holds `arxiv_id`, `metadata`, `split`, `pages[]`, and `entities[]`:

`type` (`text_block` | `equation`), `subtype` (`paragraph`, `section_header`, `list_item`, `caption`, `footnote`,
`reference`; equations: `display`), `bbox` `[x0, y0, x1, y1]` in 300-DPI pixels, `reading_order` (per page), `text`,
`latex`, `eq_number`, `page_num`, `annotation_source`, `annotator_id` (`ADJ:A1`, `ADJ:A2`, `ADJ:A1=A2`), `entity_id`.
Inline equations are not annotated; tables, figures, headers and footers receive no boxes. Reference lists are kept as
`text_block`.

## Splits

| Split | Papers | Labels |
|---|---|---|
| `test` | 200 (67 CS / 66 Physics / 67 Math) | Final adjudicated ground truth. Not to be used for training. |
| `train` | 850 | Pre-annotation only (800 training papers plus 50 held-out evaluation papers collected outside the main 1,000-paper run). **TODO:** confirm how the 50 are marked. |

## License

- **Source papers:** each paper keeps its original arXiv license, listed per paper in `corpus/metadata/korpus_1050.csv`:
  909 CC BY 4.0, 81 CC BY-NC-SA 4.0, 32 CC BY-SA 4.0, 28 CC0 1.0. Only licenses that permit redistribution with derived
  annotations were admitted. NonCommercial / ShareAlike terms of the CC BY-NC-SA and CC BY-SA papers carry over to their derivatives.
- **Annotations:** **TODO** (proposal: CC BY 4.0 for annotations only; decide whether CC BY-NC-SA / BY-SA papers are
  separated).
- **Code:** in a separate repository. **TODO:** license.

## Limitations

Ground truth covers 200 of 1,050 papers; the other 850 are unverified automatic labels. Three arXiv categories,
selected by most-recent-submission order, so the corpus reflects its collection period. Only text blocks and display
equations are annotated. The paper contains no personal data beyond author names and e-mail addresses that already
appear in the public arXiv PDFs.

## Citation

See `CITATION.cff`. **TODO:** DOI after archiving (e.g. Zenodo) and repository URL.
