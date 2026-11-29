# Featured surveys and reviews

Checked 2026-11-28. These reviews provide the literature context for the curated
paper tables. A review can be relevant without being floorplan-only; its scope is
recorded explicitly.

## Overview

| ID | Review | Year / venue | Scope | Full-text depth | Project / code |
|---|---|---|---|---|---|
| SURVEY-001 | [Generative AI approaches for architectural design automation](https://doi.org/10.1016/j.autcon.2025.106506) | 2025, *Automation in Construction* 180:106506 | Generative AI across architectural design automation; floorplan work is one part | Metadata + reference table; full text blocked | Author publication list verified; no paper-specific repo found |
| SURVEY-002 | [Automated floorplan generation in architectural design: A review of methods and applications](https://doi.org/10.1016/j.autcon.2022.104385) | 2022, *Automation in Construction* 140:104385 | Floorplan generation paradigms and applications | Metadata; OA PDF fetch blocked | No project/repo identified in checked metadata |
| SURVEY-003 | [From Algorithms to Architecture: Computational Methods for House Floorplan Generation](https://doi.org/10.1007/s42979-024-02907-0) | 2024, *SN Computer Science* 5:589 | Procedural and deep generative house-floorplan methods | Metadata + reference table; full text closed | No project/repo identified in checked metadata |
| SURVEY-004 | [Computer-Aided Layout Generation for Building Design: A Review](https://doi.org/10.26599/cvm.2025.9450484) | 2025, *Computational Visual Media* 11(4):677–707 | Floorplans, scene layouts, building-level and site-level layouts | Full HTML sections 3.5, 3.6, 6.1–6.2 | [Associated repo](https://github.com/jcliu0428/awesome-building-layout-generation) checked; only a title at the checked commit |
| SURVEY-005 | [A review of artificial intelligence methodologies in computational automated generation of high performance floorplans](https://doi.org/10.1038/s44406-025-00002-8) | 2025, *npj Clean Energy* 1:2 | Floorplan generation with energy-efficiency optimization | Full HTML limitations, discussion, conclusions, future research | No paper-specific repo identified |
| SURVEY-006 | [Generative design for architectural spatial layouts: a review of technical approaches](https://doi.org/10.1080/13467581.2025.2512235) | Online 2025; print 2026, *Journal of Asian Architecture and Building Engineering* 25(4):2775–2795 | Data-driven and knowledge-driven spatial-layout generation | Abstract through OpenAlex; publisher full text blocked | No project/repo identified in checked metadata |

All six are published journal articles. OpenAlex reported `is_retracted: false`
for each on 2026-11-28; no expression-of-concern notice was identified in the
checked metadata.

---

## SURVEY-001 — Generative AI approaches for architectural design automation

| Field | Record |
|---|---|
| Authors | Adeer Khan, Seongju Chang, Hojong Chang |
| Year | 2025; online 2025-09-10; issue December 2025 |
| Venue | *Automation in Construction*, 180, 106506, Elsevier |
| DOI | [10.1016/j.autcon.2025.106506](https://doi.org/10.1016/j.autcon.2025.106506) |
| PII | S0926580525005461 |
| Type | Review article; published |
| Taxonomy | Surveys and reviews; generative architectural design; floorplan-related |
| Method | Literature review of generative AI for architectural design automation. Precise full-text taxonomy claims are partial because the publisher full text was inaccessible. |
| Input → output | Literature corpus → categorized review and research directions |
| Paper status | DOI and metadata verified; publisher page and full text blocked in this environment |
| Project | No dedicated project page identified. The [author publication list](https://adeerkhan.github.io/#publications) links the DOI. |
| Repository | No paper-specific repository identified in the checked publisher metadata or author publication list. This is not proof that none exists. |
| Metadata evidence | Crossref work record; OpenAlex `W4414094750`; Semantic Scholar DOI record |
| Read depth | Metadata, reference table, publisher snippet, author publication list |
| Code scrutiny | Not applicable unless a repository is supplied |

### Scrutiny notes

- Crossref and OpenAlex agree on the authors, title, journal, DOI, volume, and
  year. The Crossref issue date is December 2025; OpenAlex records the online
  date as 2025-09-10.
- The paper's reference list contains floorplan-specific work, including
  FloorplanGAN, HouseDiffusion, House-GAN++, RPLAN-related generation, and
  reconstruction datasets. This supports its relevance to this index, but it is
  broader than floorplan generation alone.
- The Semantic Scholar API returned `abstract: null` and
  `openAccessPdf.status: CLOSED`. A search-result abstract beginning “The design
  of spatial layouts is a classic challenge...” matches the abstract of SURVEY-006.
  It is therefore not used as evidence about this paper.
- Citation counts disagree by index on 2026-11-28: OpenAlex 48, Semantic Scholar
  37, Crossref `is-referenced-by-count` 37. They are not averaged or presented as
  a single count.
- ScienceDirect returned an automated-access error. The Elsevier article API
  confirmed core metadata and `openaccess: 0` but did not provide the abstract
  or body. Full-text claims remain blocked.
- Related author repositories are inspected separately in
  [`related-implementations.md`](related-implementations.md); none is labeled as
  this review's implementation.

---

## SURVEY-002 — Automated floorplan generation in architectural design

**Metadata.** Ramon Elias Weber, Caitlin Mueller, and Christoph F. Reinhart;
*Automation in Construction* 140:104385 (2022);
[DOI](https://doi.org/10.1016/j.autcon.2022.104385).

**Scope and method.** Review of floorplan-generation methods and applications.
The checked Crossref record contains 134 references spanning shape grammars,
procedural modeling, optimization, graph methods, and learning-based generation.
That reference table supports the classification, but the article body was not
read.

**Access.** OpenAlex lists a green OA copy at eScholarship. The PDF fetch returned
HTTP 403, so full-text access is `blocked`, not “no free copy.” No project or
repository was identified in the checked metadata.

**Use in this index.** Background for the procedural → graph/learning trajectory;
not used for detailed performance claims.

---

## SURVEY-003 — From Algorithms to Architecture

**Metadata.** Azmeraw Bekele Yenew and Beakal Gizachew Assefa; *SN Computer
Science* 5:589 (2024); online 2024-05-27;
[DOI](https://doi.org/10.1007/s42979-024-02907-0).

**Scope and method.** Review of computational house-floorplan generation. The
title and 138-reference Crossref record establish coverage of procedural,
optimization, GAN, diffusion, graph, and reconstruction work. OpenAlex classifies
it as closed access; no full text was read.

**Use in this index.** Supports the distinction between procedural and deep
generative methods at metadata/reference depth. Detailed claims about the
paper's conclusions remain `partial`.

---

## SURVEY-004 — Computer-Aided Layout Generation for Building Design

**Metadata.** Jiachen Liu, Yuan Xue, Haomiao Ni, Rui Yu, Zihan Zhou, and Sharon X.
Huang; *Computational Visual Media* 11(4):677–707 (2025);
[DOI](https://doi.org/10.26599/cvm.2025.9450484);
[arXiv:2504.09694v1](https://arxiv.org/abs/2504.09694v1).

**Read sections.**

- §3.3.1 separates rasterized and vectorized floorplan representations.
- §3.5 defines realism, FID/diversity, graph compatibility, and boundary IoU.
- §3.6 reports that raster GAN methods lag vectorized approaches in diversity
  and compatibility in the review's comparison, while HouseDiffusion improves
  generation quality but still shows door-placement and wall artifacts in
  qualitative samples.
- §6.1 identifies the shift from CNNs toward Transformers and from raster toward
  vectorized representations.
- §6.2 names multi-modal input, LLM-assisted workflows, cross-dataset
  generalization, and foundation models as open directions.

**Project/code scrutiny.** The paper links
[`jcliu0428/awesome-building-layout-generation`](https://github.com/jcliu0428/awesome-building-layout-generation).
At commit
[`2c5d35ac8059012bf4adc4ae2f4be3e95b04a3cb`](https://github.com/jcliu0428/awesome-building-layout-generation/tree/2c5d35ac8059012bf4adc4ae2f4be3e95b04a3cb),
the repository contains only a README with the project title. The link is
verified; the curated resource is not populated in that snapshot.

**Use in this index.** Primary source for the task/representation taxonomy and
the evaluation section. Its comparisons are reported as the review's findings,
not as independently re-run benchmarks.

---

## SURVEY-005 — High-performance floorplans

**Metadata.** Ahmed Meselhy and Amal Almalkawi; *npj Clean Energy* 1:2 (2025);
published online 2025-04-16;
[DOI](https://doi.org/10.1038/s44406-025-00002-8).

**Read sections.** The full HTML was read for “Limitations of AFG-EEO,”
“Discussion,” “Conclusions,” and “Future research.”

**Findings used.**

- The review frames high-performance floorplan generation as three coupled
  stages: generation, performance evaluation, and optimization.
- It reports that current AFG-EEO methods are mainly applied to small,
  residential/single-story projects; mixed-use, school, and hospital applications
  are under-investigated.
- It identifies tool/region dependence, simulation cost, hardware requirements,
  and weak treatment of qualitative/user-experience factors as limitations.
- It calls for earlier sustainability constraints, surrogate modeling,
  interoperability, and active architect involvement.

**Project/code scrutiny.** No paper-specific repository was identified. The
article states that no datasets were generated or analyzed.

**Use in this index.** Primary source for the performance-driven and
human-in-the-loop sections.

---

## SURVEY-006 — Generative design for architectural spatial layouts

**Metadata.** Shurui Yan, Chen Wu, and Yixin Zhang; *Journal of Asian Architecture
and Building Engineering* 25(4):2775–2795. Published online 2025-06-09; print
issue 2026-07-04; [DOI](https://doi.org/10.1080/13467581.2025.2512235).

**Read depth.** The OpenAlex abstract was read directly. Publisher full-text
access returned HTTP 403, so section-level claims beyond the abstract are not
made.

**Abstract findings used.** The review separates data-driven and knowledge-driven
methods. It identifies dataset expansion, human-value alignment, explainability,
translation of architectural knowledge into programs, computational efficiency,
and hybrid data/knowledge workflows as research needs.

**Year scrutiny.** The DOI contains 2025 and Crossref records online publication
on 2025-06-09, but the print issue is dated 2026-07-04. Both dates are recorded
rather than silently choosing one.

**Project/code scrutiny.** No project or repository was identified in the checked
metadata.

---

## Sources

- SURVEY-001: <https://api.crossref.org/works/10.1016/j.autcon.2025.106506>,
  <https://api.openalex.org/works/doi:10.1016/j.autcon.2025.106506>,
  <https://www.sciencedirect.com/science/article/abs/pii/S0926580525005461>,
  <https://adeerkhan.github.io/#publications>
- SURVEY-002: <https://api.crossref.org/works/10.1016/j.autcon.2022.104385>,
  <https://api.openalex.org/works/doi:10.1016/j.autcon.2022.104385>,
  <https://escholarship.org/uc/item/42d0s4v3>
- SURVEY-003: <https://api.crossref.org/works/10.1007/s42979-024-02907-0>,
  <https://api.openalex.org/works/doi:10.1007/s42979-024-02907-0>
- SURVEY-004: <https://arxiv.org/html/2504.09694v1>,
  <https://api.crossref.org/works/10.26599/cvm.2025.9450484>,
  <https://api.openalex.org/works/doi:10.26599/cvm.2025.9450484>,
  <https://github.com/jcliu0428/awesome-building-layout-generation>
- SURVEY-005: <https://www.nature.com/articles/s44406-025-00002-8>,
  <https://api.crossref.org/works/10.1038/s44406-025-00002-8>,
  <https://api.openalex.org/works/doi:10.1038/s44406-025-00002-8>
- SURVEY-006: <https://api.crossref.org/works/10.1080/13467581.2025.2512235>,
  <https://api.openalex.org/works/doi:10.1080/13467581.2025.2512235>
