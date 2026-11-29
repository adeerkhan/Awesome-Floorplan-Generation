# Survey and review reading record

Date: 2026-11-28. Question: which reviews support the taxonomy, evaluation,
performance, and open-problem sections without laundering unread full text?

## Retrieval log

| Source | Endpoint / artifact | Result | Depth |
|---|---|---|---|
| SURVEY-001 | `https://api.crossref.org/works/10.1016/j.autcon.2025.106506` | Metadata and 149-reference record | metadata + table |
| SURVEY-001 | `https://api.openalex.org/works/doi:10.1016/j.autcon.2025.106506` | Metadata, OA closed, not retracted | metadata |
| SURVEY-001 | `https://api.semanticscholar.org/graph/v1/paper/DOI:10.1016/j.autcon.2025.106506?fields=title,year,abstract,authors,venue,externalIds,openAccessPdf,citationCount,publicationDate` | Abstract null; closed | metadata |
| SURVEY-001 | ScienceDirect PII page | HTTP 400 automated-access error | blocked |
| SURVEY-001 | Elsevier article API | Core metadata only; `openaccess: 0` | metadata |
| SURVEY-002 | `https://api.openalex.org/works/doi:10.1016/j.autcon.2022.104385` | Green OA link; not retracted | metadata |
| SURVEY-002 | `https://escholarship.org/content/qt42d0s4v3/qt42d0s4v3.pdf` through `extract-pdf.mjs` | HTTP 403; no text extracted | blocked |
| SURVEY-002 | `https://api.crossref.org/works/10.1016/j.autcon.2022.104385` | First request 429; retry succeeded | metadata + table |
| SURVEY-003 | `https://api.openalex.org/works/doi:10.1007/s42979-024-02907-0` | Closed; not retracted | metadata |
| SURVEY-003 | `https://api.crossref.org/works/10.1007/s42979-024-02907-0` | Metadata and 138-reference record | metadata + table |
| SURVEY-004 | `https://arxiv.org/html/2504.09694v1` | Full HTML; sections 3.5, 3.6, 6.1, 6.2 read | section |
| SURVEY-004 | `https://api.crossref.org/works/10.26599/cvm.2025.9450484` | Metadata and 175-reference record | metadata + table |
| SURVEY-004 | `https://github.com/jcliu0428/awesome-building-layout-generation` at `2c5d35ac8059012bf4adc4ae2f4be3e95b04a3cb` | README contains title only | repo |
| SURVEY-005 | `https://www.nature.com/articles/s44406-025-00002-8` | Full HTML; limitations/discussion/conclusions read | section |
| SURVEY-005 | `https://api.crossref.org/works/10.1038/s44406-025-00002-8` | Metadata, abstract, 139 references | metadata + table |
| SURVEY-006 | `https://api.openalex.org/works/doi:10.1080/13467581.2025.2512235` | Abstract inverted index read | abstract |
| SURVEY-006 | `https://www.tandfonline.com/doi/full/10.1080/13467581.2025.2512235` | HTTP 403 | blocked |
| SURVEY-006 | `https://api.crossref.org/works/10.1080/13467581.2025.2512235` | First request 429; retry succeeded; online/print dates resolved | metadata |

## Evidence accepted

- SURVEY-004 §3.3.1: raster and vector representations are distinct generation
  targets; vector methods preserve geometry/topology more directly.
- SURVEY-004 §3.5: realism, FID/diversity, graph edit distance, and boundary IoU
  measure different properties and should not be collapsed into one score.
- SURVEY-004 §3.6: the review's comparison favors vectorized methods on
  diversity/compatibility, but HouseDiffusion samples still show geometric and
  door-placement artifacts.
- SURVEY-004 §6.2: multi-modal input, LLM assistance, and cross-dataset
  generalization remain open.
- SURVEY-005 “Limitations of AFG-EEO”: small/residential focus, tool and region
  dependence, simulation cost, and neglected qualitative factors.
- SURVEY-005 “Future research”: early sustainability constraints, surrogate
  models, interoperability, and architect involvement.
- SURVEY-006 abstract: data-driven and knowledge-driven methods have
  complementary limitations; hybrid workflows are a research direction.

## Evidence not accepted

- No detailed claim from SURVEY-001's inaccessible body.
- No section-level claim from SURVEY-002 or SURVEY-003.
- No claim that SURVEY-004's linked repository is populated; the checked commit
  has only a title.
- No claim that a missing project/repo means none exists.

## Tooling note

The PDF reader was run from `/tmp/opencode/pdf-reader` with `pdf-parse` installed.
The failed eScholarship extraction produced no usable text and the source was not
deleted. The failed JSON record is retained at
`outputs/.drafts/weber-2022-review-pdf.json`.
